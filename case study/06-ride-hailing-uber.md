# System Design Case Study: Ride-Hailing & Live Matching (Uber / Ola)

> **Who is this for?** Beginners learning system design who want to see how real-time location tracking and driver-rider matching work at city scale.
>
> **What you will learn:** How to ingest **500,000+ driver GPS pings per second**, index moving drivers with **geospatial indexes (Geohash / H3)**, match riders to nearby drivers without **double-assigning a driver**, and stream live trip location updates.
>
> **Disclaimer:** This is a **hypothetical learning case study**. Numbers and architecture are educational assumptions, not real Uber or Ola infrastructure.
>
> **Related:** [Sharding & Partitioning](../fundamentals/07-sharding-and-partitioning.md) · [Caching](../fundamentals/02-caching.md) · [Redis](../technologies/01-redis.md) · [PostgreSQL](../technologies/02-postgresql.md) · [Apache Kafka](../technologies/04-kafka.md)

---

## How to Read This Document

We follow **3 big steps** (the same order you should use in a system design interview):

| Step | What we do |
|------|------------|
| **1** | Understand the problem, requirements, and do capacity math |
| **2** | Start with a simple design, then grow it into HLD + LLD |
| **3** | Handle edge cases, bottlenecks, trade-offs, and failures |

---

## Table of Contents

1. [Step 1: Understand the Problem](#step-1-understand-the-problem)
2. [Functional Requirements](#11-functional-requirements)
3. [Non-Functional Requirements](#12-non-functional-requirements)
4. [Capacity Estimation](#13-capacity-estimation)
5. [Step 2: Design (Basic -> HLD -> LLD)](#step-2-design-basic---hld---lld)
6. [Basic Design (Start Simple)](#21-basic-design-start-simple)
7. [High-Level Design (HLD)](#22-high-level-design-hld)
8. [Core Workflows](#23-core-workflows)
9. [Low-Level Design (LLD)](#24-low-level-design-lld)
10. [Technology Selection](#25-technology-selection)
11. [Step 3: Edge Cases, Trade-offs, Bottlenecks](#step-3-edge-cases-trade-offs-bottlenecks)
12. [Failure Handling & Disaster Recovery](#31-failure-handling--disaster-recovery)
13. [Monitoring & Observability](#32-monitoring--observability)
14. [Cost Estimation (Rough)](#33-cost-estimation-rough)
15. [Architecture Trade-offs](#34-architecture-trade-offs)
16. [Edge-Cases Checklist](#35-edge-cases-checklist)
17. [Quick Recap](#quick-recap)
18. [Practice Questions](#practice-questions)

---

## Step 1: Understand the Problem

### The Story (in plain English)

Priya opens the app in Bengaluru and taps **Request Ride**. Within a few seconds, the system finds the best nearby available driver, sends them an offer, locks the match when they accept, and streams the driver's car moving on Priya's map in real time.

The two hardest engineering challenges:

1. **High-frequency moving data:** Millions of drivers send GPS coordinates every 4 seconds. You cannot update a normal SQL B-tree index 500,000 times per second.
2. **Exclusive matching:** Two riders standing near the same driver must never be assigned that same driver at the same time.

### What is in scope?

- Live driver GPS ingestion and geospatial indexing
- Nearby driver search and ETA ranking
- Exclusive driver-rider matching with offer timeouts
- Live trip tracking and trip state management

### What is out of scope?

- Turn-by-turn map rendering and road-graph construction
- Driver onboarding, background checks, and payouts

---

### 1.1 Functional Requirements

1. **Driver location updates:** Active drivers send `(lat, lng)` GPS pings every 4 seconds.
2. **Nearby drivers & fare estimate:** Riders see nearby available cars and an estimated fare/ETA.
3. **Ride matching:** System finds the best available nearby driver and sends a 15-second ride offer.
4. **Fallback on reject/timeout:** If the driver rejects or ignores the offer, immediately offer to the next best driver.
5. **Live trip tracking:** Stream driver location to the rider until trip completion.

---

### 1.2 Non-Functional Requirements

| Need | Target | Why |
|------|--------|-----|
| Location write throughput | 500,000+ GPS updates/s | Millions of active drivers globally |
| Match latency | Under 5 seconds | Riders cancel if matching feels slow |
| Zero double-assignment | Strict per driver | One driver cannot accept two trips at once |
| High availability | 99.99% | Core real-time transport service |
| Regional isolation | Sharded by city | Outage in Bengaluru must not affect Delhi |

---

### 1.3 Capacity Estimation

#### Assumptions

- 2,000,000 active drivers online at peak globally
- Each driver sends a GPS ping every 4 seconds (~100 bytes per driver record in RAM)
- 1,000,000 ride requests per hour (~280/s average, ~1,000/s peak)

#### 1) Location write QPS

```text
2,000,000 drivers / 4 seconds = 500,000 GPS updates/s
```

#### 2) Memory for live driver locations

```text
2,000,000 drivers x 100 bytes = 200 MB total RAM!
```

#### 3) GPS history storage (for disputes & analytics)

```text
500,000 pings/s x 50 bytes = 25 MB/s ≈ 2.1 TB/day (stored in Kafka -> Cassandra/S3)
```

Key insight:

> **The current location of every active driver on Earth fits in just ~200 MB of RAM!** Keep live locations in an in-memory geospatial index (Redis GEO or an in-memory H3 service sharded by city), and only persist historical GPS trails asynchronously via Kafka.

---

## Step 2: Design (Basic -> HLD -> LLD)

### 2.1 Basic Design (Start Simple)

```mermaid
flowchart LR
    Drivers[2M Drivers] -->|GPS every 4s| API[Location API]
    API --> DB[(PostgreSQL)]
    Riders[Riders] -->|Find nearby| DB
```

#### Why this fails at city scale
1. 500,000 `UPDATE drivers SET lat = ..., lng = ...` per second will crush PostgreSQL.
2. Scanning all drivers with a distance formula (`WHERE sqrt((lat-x)^2 + (lng-y)^2) < 3km`) is too slow.

---

### 2.2 High-Level Design (HLD)

```mermaid
flowchart TB
    Drivers[Driver Apps] -->|WebSocket / HTTP| LocGW[Location Ingestion]
    LocGW --> GeoIndex[(In-Memory Geo Index<br/>Redis GEO / H3<br/>Sharded by City)]
    LocGW --> Kafka[(Kafka: location-stream)]

    Riders[Rider Apps] --> GW[API Gateway]
    GW --> TripSvc[Trip Service]
    GW --> MatchSvc[Matching Service]

    MatchSvc --> GeoIndex
    MatchSvc --> ETA[Routing / ETA Service]
    MatchSvc --> Lock[(Redis Driver Lock)]
    MatchSvc -->|Push Offer| WS[WebSocket / Push Gateway]

    TripSvc --> TripDB[(PostgreSQL<br/>Sharded by City)]
    Kafka --> History[(Cassandra / S3<br/>Trip GPS History)]
```

#### Component responsibilities

| Component | Job |
|-----------|-----|
| Location Ingestion | Receives 500k GPS pings/s, updates city Geo Index, publishes to Kafka |
| In-Memory Geo Index | Maps H3/Geohash cells to available `driver_id`s (sharded by city) |
| Matching Service | Queries nearby drivers, ranks by road ETA, locks a driver, sends offer |
| Redis Driver Lock | Short-lived exclusive lock (`SET NX EX 20`) preventing double-assignment |
| Trip Service + PostgreSQL | Durable source of truth for trip state (`REQUESTED -> ACCEPTED -> COMPLETED`) |
| Kafka -> Cassandra / S3 | Stores historical GPS breadcrumbs for fare disputes and surge pricing |

---

### 2.3 Core Workflows

#### A) Geospatial Indexing (Geohash / H3 Hexagons)

Instead of scanning every driver in the city, divide the map into small cells (using **Geohash** squares or Uber's **H3** hexagons):

1. When a driver pings `(lat, lng)`, compute their cell ID (for example `h3_8861892513fffff`) and store `driver_id` in that cell in RAM.
2. When Priya requests a ride, look up her cell **plus the 6 neighboring cells** (this solves the **cell boundary problem** where a driver is 50 meters away across a cell edge).
3. Pass the top 20 candidate drivers to the **ETA Service** to rank by real road driving time, not straight-line distance.

#### B) Exclusive Driver Matching Workflow

```mermaid
sequenceDiagram
    participant R as Rider
    participant M as Matching Service
    participant G as Geo Index
    participant L as Redis Lock
    participant D as Driver App
    participant DB as Trip DB

    R->>M: Request ride (pickup lat/lng)
    M->>G: Find available drivers within 3 km
    G-->>M: [D1, D2, D3] (ranked by road ETA)
    M->>L: SET lock:driver:D1 trip_99 NX EX 20
    L-->>M: OK (D1 exclusively locked for 20s)
    M->>D: Send ride offer (15s timer)
    alt Driver accepts
        D-->>M: ACCEPT trip_99
        M->>DB: UPDATE trip SET status = ACCEPTED, driver_id = D1 WHERE status = MATCHING
        M->>G: Remove D1 from available index
        M-->>R: Driver D1 is on the way!
    else Driver rejects or 15s timeout
        M->>L: Release lock:driver:D1
        M->>M: Try next driver D2
    end
```

---

### 2.4 Low-Level Design (LLD)

#### 2.4.1 Redis Geo Commands (Simple Implementation)

```text
-- Driver sends GPS update (city = blr)
GEOADD drivers:available:blr 77.5946 12.9716 driver_42
SET driver:heartbeat:42 1 EX 30

-- Rider searches within 3 km
GEOSEARCH drivers:available:blr FROMLONLAT 77.5950 12.9720 BYRADIUS 3 km ASC COUNT 20
```

#### 2.4.2 Trip Table (PostgreSQL, Sharded by `city_id`)

```sql
CREATE TABLE trips (
  trip_id        UUID PRIMARY KEY,
  city_id        INT NOT NULL,
  rider_id       BIGINT NOT NULL,
  driver_id      BIGINT,
  status         VARCHAR(20) NOT NULL, -- REQUESTED, MATCHING, ACCEPTED, ARRIVED, IN_PROGRESS, COMPLETED, CANCELLED
  pickup_lat     DOUBLE PRECISION NOT NULL,
  pickup_lng     DOUBLE PRECISION NOT NULL,
  fare_paise     BIGINT,
  created_at     TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

#### 2.4.3 Representative API

```http
POST /v1/trips/request
Authorization: Bearer <rider_jwt>

{
  "cityId": 101,
  "pickup": { "lat": 12.9716, "lng": 77.5946 },
  "dropoff": { "lat": 12.9352, "lng": 77.6245 },
  "vehicleType": "SEDAN"
}
```

---

### 2.5 Technology Selection

| Component | Choice | Why |
|-----------|--------|-----|
| Live driver index | Redis GEO or In-Memory H3 | 500k+ writes/s, fits in ~200 MB RAM |
| Driver exclusivity lock | Redis (`SET NX EX`) | Atomic, self-expiring if driver ignores offer |
| Trip records & billing | PostgreSQL (sharded by city) | ACID state transitions, fare accuracy |
| GPS history & surge | Kafka -> Cassandra / S3 | Append-only audit trail + real-time demand/supply |

---

## Step 3: Edge Cases, Trade-offs, Bottlenecks

### Critical Scenarios

1. **Driver app loses internet while waiting:**
   The 30-second heartbeat TTL expires, automatically evicting the stale driver from the available index so riders never get matched to offline cars.
2. **Driver accepts right as the 15-second timer expires:**
   The DB update `UPDATE trips SET status = 'ACCEPTED', driver_id = D1 WHERE trip_id = $1 AND status = 'MATCHING'` ensures only **one** driver can win the trip.
3. **City Redis shard restarts:**
   Because active drivers ping every 4 seconds, the entire city's live location index **self-heals in ~4 seconds** without needing disk persistence!

### 3.1 Failure Handling & Disaster Recovery

| Failure | Impact | Mitigation |
|---------|--------|------------|
| City Geo Index node crashes | Brief 4 s gap in nearby cars | Drivers re-populate index automatically on next 4 s ping |
| ETA routing service slow | Matching slows down | Fall back to straight-line Haversine distance ranking |
| Surge demand (rain / concert exit) | Supply exhausted in one cell | Compute surge multiplier per H3 cell from Kafka demand/supply streams |

### 3.2 Monitoring & Observability

- **Location pipeline:** GPS ingestion rate/s, stale-driver evictions
- **Matching:** p50/p95 match time, driver acceptance %, "no driver found" %
- **City health:** active supply vs demand ratio per H3 hexagon

### 3.3 Cost Estimation (Rough)

- **Redis Geo Cluster (sharded by city):** ~$1,000 to $2,000/month
- **PostgreSQL (city shards):** ~$3,000/month
- **Kafka + S3/Cassandra GPS archive:** ~$2,000 to $4,000/month

### 3.4 Architecture Trade-offs

| Decision | Benefit | Cost |
|----------|---------|------|
| In-memory geo index (no disk sync) | 500k+ writes/s cheaply; self-heals in 4 s | 4 s warm-up after a shard restart |
| Sequential offers (1 driver at a time) | Clean driver UX | Slightly slower match if first driver ignores |
| Broadcast offers (3 drivers at once) | Faster match | Bad UX for the 2 drivers who tap Accept and lose |
| Sharding by city | Natural fault & load isolation | Cross-city trips need boundary handling |

### 3.5 Edge-Cases Checklist

- [ ] Two riders cannot be assigned the same driver (`SET NX` lock + DB `WHERE status = 'MATCHING'`)
- [ ] Cell boundary problem solved by querying rider's cell + neighboring cells
- [ ] Offline/crashed drivers removed automatically via heartbeat TTL
- [ ] Late driver acceptance after 15 s timeout is rejected cleanly
- [ ] Location index self-heals in ~4 seconds after a node restart
- [ ] Sharded by city so one city's outage does not affect others

---

## Quick Recap

| Concept | One-line takeaway |
|---------|-------------------|
| In-memory geo index | 2M active drivers fit in ~200 MB RAM |
| Geohash / H3 cells | Turns slow full-city scans into O(1) cell lookups |
| `SET NX EX` lock | Prevents double-assigning one driver to two riders |
| Heartbeat TTL | Automatically cleans up offline drivers |
| City sharding | Isolates load and failures geographically |

### Remember this sentence

> **Keep live driver locations in an in-memory geospatial index sharded by city, lock drivers briefly during matching, and store durable trip state in PostgreSQL.**

---

## Practice Questions

1. Why does storing live driver locations in RAM (instead of PostgreSQL) work so well here, and what happens if a Redis node restarts?
2. What is the "cell boundary problem" in Geohash/H3, and how do we solve it?
3. How does `SET lock:driver:D1 trip_99 NX EX 20` prevent two riders from being matched to the same driver?
4. What is the trade-off between sending a ride offer to 1 driver at a time vs broadcasting to 3 drivers at once?
5. Why is sharding by `city_id` a better fit for Uber/Ola than sharding by `driver_id`?
