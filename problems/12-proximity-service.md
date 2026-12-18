# Problem: Proximity Service (Nearby / Yelp)

> **Who is this for?** Beginners practicing system design problems.
>
> **What you will design:** A "places near me" service. Given a user's location, return restaurants, ATMs, or shops within a radius, ranked by distance and rating.
>
> **Core concepts in this problem:** Geohash / quadtree / H3 indexing, radius search, ranking, sharding by geography, caching hot areas.
>
> **Related:** [Ride-Hailing Case Study](../case%20study/06-ride-hailing-uber.md) · [Sharding & Partitioning](../fundamentals/07-sharding-and-partitioning.md) · [Redis](../technologies/01-redis.md) · [Elasticsearch](../technologies/06-elasticsearch.md) · [Caching](../fundamentals/02-caching.md)

---

## Table of Contents

- [Problem: Proximity Service (Nearby / Yelp)](#problem-proximity-service-nearby--yelp)
  - [Table of Contents](#table-of-contents)
  - [1. Problem Statement](#1-problem-statement)
  - [2. Requirements](#2-requirements)
    - [Functional](#functional)
    - [Non-Functional](#non-functional)
    - [Out of scope for v1](#out-of-scope-for-v1)
  - [3. Capacity Estimation](#3-capacity-estimation)
  - [4. APIs](#4-apis)
    - [Search nearby](#search-nearby)
    - [Upsert place](#upsert-place)
  - [5. High-Level Design](#5-high-level-design)
  - [6. Core Concept 1: Why Naive Distance Search Fails](#6-core-concept-1-why-naive-distance-search-fails)
  - [7. Core Concept 2: Geohash Indexing](#7-core-concept-2-geohash-indexing)
  - [8. Core Concept 3: Radius Search and Neighbors](#8-core-concept-3-radius-search-and-neighbors)
    - [Redis GEO (shortcut)](#redis-geo-shortcut)
  - [9. Core Concept 4: Ranking and Filters](#9-core-concept-4-ranking-and-filters)
  - [10. Core Concept 5: Sharding and Caching](#10-core-concept-5-sharding-and-caching)
    - [Shard by geography](#shard-by-geography)
    - [Cache hot grids](#cache-hot-grids)
  - [11. Data Model](#11-data-model)
  - [12. End-to-End Flows](#12-end-to-end-flows)
    - [Nearby search](#nearby-search)
    - [Add place](#add-place)
  - [13. Putting It All Together](#13-putting-it-all-together)
    - [System design sentence](#system-design-sentence)
  - [14. Trade-offs](#14-trade-offs)
  - [15. Edge-Cases Checklist](#15-edge-cases-checklist)
    - [Geo correctness](#geo-correctness)
    - [Data and filters](#data-and-filters)
    - [Scale](#scale)
    - [Dynamic vs static](#dynamic-vs-static)
  - [16. Quick Recap](#16-quick-recap)
    - [Remember this sentence](#remember-this-sentence)
  - [17. Practice Questions](#17-practice-questions)

---

## 1. Problem Statement

Design "nearby places":

```text
User at (12.97, 77.59) asks: restaurants within 2 km open now, rating >= 4
Return: ranked list with distance, rating, and basic info
```

```mermaid
flowchart LR
    User[User GPS] --> API[Nearby API]
    API --> Index[Geo Index]
    Index --> Results[Top places in radius]
```

Same building block as Uber's driver search, but places are **mostly static** (restaurants move rarely), so the index is read-heavy and easier to cache.

---

## 2. Requirements

### Functional

1. Add / update / remove a place (business listing)
2. Search places near a lat/lng within radius R
3. Filter by category, open now, price, rating
4. Sort by distance, rating, or relevance
5. Return place details and pagination

### Non-Functional

| Need | Why |
|------|-----|
| p95 latency under 200 ms | Map UI feels live |
| Support millions of places | City to country scale |
| High read QPS | Every map pan can trigger a search |
| Eventual consistency OK for new listings | A new cafe can appear after a few seconds |
| Accurate enough distance | Haversine or projected distance for ranking |

### Out of scope for v1

- Turn-by-turn navigation
- Live delivery partner tracking (dynamic geo)

---

## 3. Capacity Estimation

Assumptions:

- 50 million places worldwide
- 10 million nearby searches per day (peak 3x)
- Average return 20 results
- Place update rate: 10,000/day (slow compared to reads)

Math:

```text
Search QPS: 10M / 86,400 ≈ 115/s average, ~350/s peak (single app)
Popular consumer apps: easily 10,000+/s at peak -> design for 10k-50k/s with cache
Storage: 50M places x 2 KB ≈ 100 GB metadata
```

Key insight:

> **Reads dominate. Build a geo index optimized for "points in radius", and cache results for popular downtown grids.**

---

## 4. APIs

### Search nearby

```http
GET /v1/places/nearby?lat=12.9716&lng=77.5946&radiusMeters=2000&category=restaurant&minRating=4&limit=20&cursor=...
```

```json
{
  "items": [
    {
      "placeId": "p_88",
      "name": "Cafe Coffee Day",
      "distanceMeters": 350,
      "rating": 4.3,
      "location": { "lat": 12.9720, "lng": 77.5950 }
    }
  ],
  "nextCursor": "..."
}
```

### Upsert place

```http
POST /v1/places
{
  "name": "Cafe Coffee Day",
  "category": "restaurant",
  "lat": 12.9720,
  "lng": 77.5950,
  "rating": 4.3
}
```

---

## 5. High-Level Design

```mermaid
flowchart TB
    App[Mobile / Web] --> API[Places API]
    API --> Search[Nearby Search Service]
    Search --> Geo[(Geo Index<br/>Geohash -> placeIds)]
    Search --> PlaceCache[(Redis place cards)]
    PlaceCache -->|miss| DB[(Places DB)]
    API --> Write[Listing Service]
    Write --> DB
    Write --> Indexer[Geo Index Updater]
    Indexer --> Geo
```

---

## 6. Core Concept 1: Why Naive Distance Search Fails

```sql
SELECT * FROM places
WHERE category = 'restaurant'
  AND haversine(lat, lng, $userLat, $userLng) < 2000
ORDER BY distance;
```

Problems:

- Full table scan or huge index range over all restaurants
- Haversine on millions of rows per request
- Cannot serve 10k QPS

You need a structure that first **narrows candidates** to a few grid cells, then computes exact distance only on that small set.

---

## 7. Core Concept 2: Geohash Indexing

**Geohash** encodes a lat/lng into a short string. Nearby points often share a prefix.

| Precision | Approx cell size |
|-----------|------------------|
| 5 chars | ~5 km |
| 6 chars | ~1.2 km |
| 7 chars | ~150 m |

Example:

```text
User:   12.9716, 77.5946  -> geohash6 = tdr1v2
Cafe:   12.9720, 77.5950  -> geohash6 = tdr1v2  (same cell)
```

Index:

```text
geo:tdr1v2 -> [placeId_88, placeId_91, ...]
```

Alternatives: **quadtrees**, **R-trees**, **H3 hexagons** (Uber). In interviews, Geohash or H3 is enough.

**Real life:** City map folded into labeled squares. To find cafes near you, open your square and the squares around it, not the whole country atlas.

---

## 8. Core Concept 3: Radius Search and Neighbors

A user near the edge of a geohash cell can have nearby places in the next cell. Always query:

**center cell + 8 neighbors** (9 cells total)

```mermaid
flowchart TB
    subgraph Cells
      NW & N & NE
      W & C[User cell] & E
      SW & S & SE
    end
```

Algorithm:

1. Compute geohash at a precision that matches radius (or pick precision dynamically)
2. Fetch place IDs from 9 cells
3. Load place coordinates
4. Filter by exact Haversine distance <= R
5. Apply business filters (open now, rating)
6. Sort and paginate

For large radii, use coarser geohash precision so you do not explode the cell count. For tiny radii, use finer precision.

### Redis GEO (shortcut)

Redis `GEOSEARCH` / `GEORADIUS` does this internally and is a strong v1 answer for millions of places per shard.

```text
GEOADD places:restaurant 77.5950 12.9720 p_88
GEOSEARCH places:restaurant FROMLONLAT 77.5946 12.9716 BYRADIUS 2 km ASC COUNT 20
```

---

## 9. Core Concept 4: Ranking and Filters

Typical ranking score:

```text
score = 0.5 * distanceScore + 0.3 * ratingScore + 0.2 * popularityScore
```

| Filter | Where to apply |
|--------|----------------|
| Category | Separate geo index per category, or filter after fetch |
| minRating | Filter after fetch (or maintain rating buckets) |
| openNow | Needs hours table; filter in app layer |
| price | Filter after fetch |

If a category is huge (all "shops" in a mega city), **per-category geo indexes** keep candidate sets small.

---

## 10. Core Concept 5: Sharding and Caching

### Shard by geography

| Shard key | Benefit |
|-----------|---------|
| Country / region | Natural isolation |
| Coarse geohash prefix (first 3-4 chars) | Even spread, local queries hit one shard |

A search rarely crosses shards if radius is small. For rare cross-boundary queries, fan out to 2 shards and merge.

### Cache hot grids

Downtown searches repeat constantly:

```text
cache key: nearby:tdr1v2:restaurant:r2000:min4
TTL: 60 to 300 seconds
```

Invalidate or TTL-expire when listings in those cells update (optional precision).

---

## 11. Data Model

```text
places
  place_id PK
  name, category, lat, lng
  geohash6, geohash7
  rating, price_level
  hours JSON
  updated_at

geo_index (or Redis GEO)
  geohash -> list of place_ids
  optionally per category: geo:restaurant:tdr1v2
```

---

## 12. End-to-End Flows

### Nearby search

```mermaid
sequenceDiagram
    participant App
    participant API
    participant Geo as Geo Index
    participant Cache as Place Cache

    App->>API: GET nearby lat,lng,r=2km
    API->>API: Compute geohash + 8 neighbors
    API->>Geo: MGET cell memberships
    Geo-->>API: Candidate placeIds
    API->>Cache: Batch get place cards
    API->>API: Exact distance filter + rank
    API-->>App: Top 20 results
```

### Add place

1. Write to Places DB
2. Compute geohashes
3. Add to geo index (Redis `GEOADD` or cell lists)
4. Bust nearby cache keys for that cell (or wait for TTL)

---

## 13. Putting It All Together

### System design sentence

> "We index places by Geohash (or Redis GEO), query the user cell plus neighbors, filter by exact distance and business rules, and cache hot downtown grids. Places metadata lives in a DB; the geo index is optimized for read-heavy nearby lookups."

---

## 14. Trade-offs

| Decision | Benefit | Cost |
|----------|---------|------|
| Geohash grid | Simple, scalable candidate narrowing | Edge/neighbor logic required |
| Redis GEO | Fast, built-in radius search | Memory; shard for huge datasets |
| Per-category indexes | Smaller candidate sets | More write fan-out on upsert |
| Short TTL cache | Huge QPS win downtown | New places appear after a delay |
| Eventual index update | Fast listing writes | Brief stale nearby results |

---

## 15. Edge-Cases Checklist

### Geo correctness
- [ ] Neighbor cells included (boundary problem)
- [ ] Radius vs geohash precision chosen so candidates are sufficient
- [ ] Exact Haversine (or equal) filter after grid fetch
- [ ] International date line / pole edge cases mentioned if global

### Data and filters
- [ ] Closed businesses filtered by hours timezone
- [ ] Soft-deleted places removed from geo index
- [ ] Duplicate listings (same venue) handled

### Scale
- [ ] Hot city centers cached
- [ ] Shard by region/geohash prefix
- [ ] High-density cells (thousands of places) still cap candidates before ranking

### Dynamic vs static
- [ ] Design called out as static places (not live drivers)
- [ ] Update path refreshes geo index idempotently

---

## 16. Quick Recap

| Concept | One-line takeaway |
|---------|-------------------|
| Naive SQL distance | Does not scale |
| Geohash / H3 | Grid index for candidate places |
| 9 cells | Fixes boundary misses |
| Exact distance | Applied only on candidates |
| Geo shard + cache | Handles map QPS |

### Remember this sentence

> **Nearby search is grid index first, exact distance second, with neighbor cells and caching for hot areas.**

---

## 17. Practice Questions

1. Why is `WHERE haversine(...) < 2000` over all restaurants too slow?
2. What is the geohash boundary problem, and how do 8 neighbors fix it?
3. When would you use a finer geohash precision vs a coarser one?
4. How does Redis `GEOSEARCH` help in a v1 design?
5. Why shard by geography instead of by `place_id` hash for this product?

Write answers in your own words.
