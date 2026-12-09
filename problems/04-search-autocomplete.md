# Problem: Search Autocomplete / Typeahead

> **Who is this for?** Beginners practicing system design problems.
>
> **What you will design:** A typeahead service that suggests top queries as the user types (like Google search suggestions).
>
> **Core concepts in this problem:** Trie, top-K, offline aggregation, caching.
>
> **Related:** [Caching](../fundamentals/02-caching.md) · [CDN & Content Delivery](../fundamentals/06-cdn-and-content-delivery.md) · [Sharding & Partitioning](../fundamentals/07-sharding-and-partitioning.md) · [API Gateway & Rate Limiting](../fundamentals/09-api-gateway-and-rate-limiting.md) · [Redis](../technologies/01-redis.md) · [Kafka](../technologies/04-kafka.md)

---

## Table of Contents

1. [Problem Statement](#1-problem-statement)
2. [Requirements](#2-requirements)
3. [Capacity Estimation (Quick)](#3-capacity-estimation-quick)
4. [APIs](#4-apis)
5. [High-Level Design](#5-high-level-design)
6. [Core Concept 1: Trie](#6-core-concept-1-trie)
7. [Core Concept 2: Top-K](#7-core-concept-2-top-k)
8. [Core Concept 3: Offline Aggregation](#8-core-concept-3-offline-aggregation)
9. [Core Concept 4: Caching](#9-core-concept-4-caching)
10. [Online Path vs Offline Path](#10-online-path-vs-offline-path)
11. [Data Model](#11-data-model)
12. [End-to-End Flows](#12-end-to-end-flows)
13. [Putting It All Together](#13-putting-it-all-together)
14. [Trade-offs and Edge Cases](#14-trade-offs-and-edge-cases)
15. [Edge-Cases Checklist](#15-edge-cases-checklist)
16. [Quick Recap](#16-quick-recap)
17. [Practice Questions](#17-practice-questions)

---

## 1. Problem Statement

Design **Search Autocomplete / Typeahead**.

As the user types:

```text
"ni"
```

system returns top suggestions quickly:

```text
nike
nike shoes
nikon camera
...
```

```mermaid
flowchart LR
    U[User types "ni"] --> API[Autocomplete API]
    API --> S[Top suggestions]
    S --> U
```

Goal: ultra-fast prefix lookup of the most popular / relevant completions.

---

## 2. Requirements

### Functional

1. Given a prefix, return top-K suggestions
2. Suggestions ranked by popularity (and optionally personalization later)
3. Support create/update of query frequencies from search logs
4. Filter unsafe/banned terms
5. Optional: personal history + trending boosts

### Non-Functional

| Need | Why |
|------|-----|
| Very low latency | Runs on every keystroke |
| High QPS | Many users typing at once |
| Fresh enough results | Popularity changes over time |
| Availability | Search box should not break |

### Typical assumptions

- Return top 5–10 suggestions
- Prefix length usually 1–20 chars
- Results can be eventually consistent with latest trends

---

## 3. Capacity Estimation (Quick)

Example assumptions:

- 50M DAU
- Average 20 keystrokes with autocomplete per active searcher/day
- Peak QPS can be very high on the read path

Important insight:

> Autocomplete is extremely **read-heavy** and latency-sensitive. Ranking updates can be computed offline.

---

## 4. APIs

### Get suggestions

```http
GET /v1/autocomplete?prefix=ni&limit=10
```

Response:

```json
{
  "prefix": "ni",
  "suggestions": [
    { "query": "nike", "score": 980112 },
    { "query": "nike shoes", "score": 771204 },
    { "query": "nikon", "score": 512001 }
  ]
}
```

### Ingest search event (internal)

```http
POST /v1/search-events
{
  "query": "nike shoes",
  "userId": "u42",
  "ts": 1730000000
}
```

Clients usually call only the GET API. Event ingest is backend/log pipeline.

---

## 5. High-Level Design

Split into two planes:

1. **Online path** = serve suggestions fast
2. **Offline path** = aggregate logs and rebuild top-K data

```mermaid
flowchart TB
    User[User keystrokes] --> API[Autocomplete API]
    API --> Cache[(Cache / CDN edge)]
    Cache -->|miss| TrieSvc[Trie / prefix index service]
    TrieSvc --> Results[Top-K suggestions]

    Logs[Search logs] --> Agg[Offline aggregation]
    Agg --> TopK[Top-K per prefix]
    TopK --> Build[Build Trie / serving snapshots]
    Build --> TrieSvc
    Build --> Cache
```

This is the key system design idea:

> Do heavy ranking offline. Keep online path simple and cached.

---

## 6. Core Concept 1: Trie

A **Trie** (prefix tree) stores strings so prefix search is fast.

### Real-life analogy

A dictionary organized letter by letter:

```text
n
└─ i
   ├─ k
   │  └─ e → "nike"
   └─ c
      └─ o
         └─ n → "nikon"
```

### Why Trie fits autocomplete

| Need | Trie help |
|------|-----------|
| Prefix lookup | Walk characters of prefix |
| Shared prefixes | Memory-efficient for common stems |
| Fast typeahead | O(prefix length) to reach node |

```mermaid
flowchart TD
    Root((root)) --> N[n]
    N --> I[i]
    I --> K[k]
    K --> E[e]
    E --> Nike["nike (freq)"]
    I --> C[c]
    C --> O[o]
    O --> N2[n]
    N2 --> Nikon["nikon (freq)"]
```

### Important optimization for production

Do **not** store every possible full phrase traversal at query time and sort globally.

At each Trie node (or for each prefix), store **precomputed top-K suggestions**.

```text
Node "ni" holds:
  1. nike
  2. nike shoes
  3. nikon
```

Then online request becomes:

1. walk Trie to prefix node
2. return node's top-K list

That makes query time tiny.

### Trie vs alternatives

| Approach | Pros | Cons |
|----------|------|------|
| Trie + top-K at node | Very fast prefix service | Memory + rebuild complexity |
| DB `LIKE 'ni%'` | Simple | Too slow at high QPS |
| Search engine prefix fields | Flexible relevance | Heavier online path |
| Sorted set per prefix in Redis | Easy caching/serving | Many keys; need generation pipeline |

At interview level, Trie + cached top-K is the classic answer.

---

## 7. Core Concept 2: Top-K

Autocomplete does not return all matches. It returns the **best K**.

### Ranking signals (beginner set)

| Signal | Meaning |
|--------|---------|
| Frequency | How often query is searched |
| Recency | Recent spikes / trending |
| Click-through | Suggestion usefulness |
| Personalization | User history (optional later) |

For v1, use frequency score:

```text
score(query) = search_count over time window
```

### How top-K is maintained

#### Online naive way (bad at scale)

1. find all queries with prefix
2. sort by score
3. take top 10

Too expensive per keystroke.

#### Offline / incremental way (good)

For each prefix, maintain top-K using:

- heap (min-heap of size K)
- or sorted list during aggregation job

```mermaid
flowchart LR
    Candidates[Candidate queries for prefix "ni"] --> Heap[Keep top 10 heap]
    Heap --> Node[Store on Trie node / cache key]
```

### Example

Prefix `ni` candidates:

| Query | Count |
|-------|-------|
| nike | 980112 |
| nike shoes | 771204 |
| nikon | 512001 |
| nintendo | 220011 |
| nigerian recipes | 1200 |

Top-3 = nike, nike shoes, nikon.

### Top-K at every prefix length

Also compute for:

```text
n
ni
nik
nike
```

Because users request suggestions after each character.

---

## 8. Core Concept 3: Offline Aggregation

Search systems continuously produce logs:

```text
user searched "nike shoes"
user searched "nikon lens"
...
```

Aggregating this live for every possible prefix on the request path is too heavy.

### Offline aggregation pipeline

```mermaid
flowchart TB
    App[Search app] --> Logs[Click/query logs]
    Logs --> Stream[Kafka / log storage]
    Stream --> Batch[Batch job hourly/daily]
    Batch --> Agg[Aggregate query frequencies]
    Agg --> Prefix[Generate prefix → top-K]
    Prefix --> Artifact[Serving snapshot]
    Artifact --> Online[Autocomplete servers / Redis / CDN]
```

### What the job does

1. Count query frequency in a time window (example: last 7 days)
2. Optionally apply decay for recency
3. For each query, update all its prefixes
4. Keep top-K per prefix
5. Build a Trie snapshot or Redis keys
6. Publish new version to online servers

### Example aggregation

Raw logs:

```text
nike
nike
nike shoes
nikon
nike
```

Aggregated:

```text
nike -> 3
nike shoes -> 1
nikon -> 1
```

Prefix materialization:

```text
n  -> [nike, nike shoes, nikon]
ni -> [nike, nike shoes, nikon]
nik -> [nike, nike shoes, nikon]
nike -> [nike, nike shoes]
```

### Why offline is perfect here

| Online need | Offline helps |
|-------------|---------------|
| Low latency | Precompute answers |
| Stable top lists | Rebuild on schedule |
| Huge log volume | Batch/stream processing |
| Eventual freshness | Hourly updates often enough |

Realtime personalization can still be mixed in lightly at serve time.

---

## 9. Core Concept 4: Caching

Caching is critical because the same prefixes are requested repeatedly (`"a"`, `"an"`, `"app"`...).

### Cache layers

```mermaid
flowchart TB
    Client --> Edge[CDN / edge cache for popular prefixes]
    Edge --> App[Autocomplete service]
    App --> Redis[(Redis prefix → top-K)]
    Redis -->|miss| Trie[Trie snapshot / local memory]
```

### What to cache

| Key | Value |
|-----|-------|
| `ac:ni` | JSON top-K suggestions |
| `ac:nik` | JSON top-K suggestions |

### Why cache works so well

- high repeat prefix traffic
- results are not strongly real-time
- top lists can be slightly stale

### TTL / invalidation ideas

| Strategy | When |
|----------|------|
| TTL 5–60 minutes | Simple freshness |
| Versioned cache keys `ac:v23:ni` | Atomic dataset switch after rebuild |
| Warm top prefixes | Preload `"a".."z"`, common 2-letter prefixes |

### Browser caching

Frontend can debounce keystrokes and cache recent prefix results locally for a few seconds to reduce QPS.

---

## 10. Online Path vs Offline Path

| Path | Responsibility |
|------|----------------|
| Online | Prefix lookup + return top-K fast |
| Offline | Aggregate logs + compute top-K + build artifacts |

```mermaid
flowchart LR
    subgraph Online
      Q[Query prefix] --> C[Cache]
      C --> T[Trie / index]
      T --> R[Top-K response]
    end

    subgraph Offline
      L[Logs] --> A[Aggregate]
      A --> P[Prefix top-K]
      P --> B[Build snapshot]
      B --> Online
    end
```

### Interview-friendly sentence

> "We precompute prefix → top-K offline from search logs, store it in a Trie/serving cache, and make the online path a pure low-latency lookup."

---

## 11. Data Model

### Query frequency table (offline warehouse / DB)

| Field | Meaning |
|-------|---------|
| `query` | full search phrase |
| `count` | frequency in window |
| `updated_at` | last aggregation time |

### Prefix top-K table / artifact

| Field | Meaning |
|-------|---------|
| `prefix` | e.g. `ni` |
| `suggestions` | ordered list of queries |
| `version` | dataset version |

### Trie node logical model

```text
node {
  char,
  children,
  topK: [{query, score}]
}
```

### Redis serving model (simple alternative)

```text
SET ac:v23:ni '["nike","nike shoes","nikon"]'
```

---

## 12. End-to-End Flows

### Online suggestion flow

```mermaid
sequenceDiagram
    participant U as User
    participant API as Autocomplete API
    participant Cache as Redis/CDN
    participant Trie as Trie Service

    U->>API: GET /autocomplete?prefix=ni
    API->>Cache: get ac:ni
    alt HIT
        Cache-->>API: top-K
    else MISS
        API->>Trie: lookup prefix ni
        Trie-->>API: top-K
        API->>Cache: set ac:ni
    end
    API-->>U: suggestions
```

### Offline rebuild flow

```mermaid
sequenceDiagram
    participant Logs
    participant Job as Aggregation Job
    participant Store as Artifact Store
    participant Online as Online Servers

    Logs->>Job: last 24h/7d search events
    Job->>Job: count queries + build prefix top-K
    Job->>Store: write snapshot v24
    Online->>Store: load v24
    Online->>Online: switch version + warm cache
```

---

## 13. Putting It All Together

```mermaid
flowchart TB
    Users --> GW[API Gateway + rate limit]
    GW --> AC[Autocomplete Service]
    AC --> Redis[(Redis cache)]
    AC --> Trie[In-memory Trie snapshot]
    UsersSearch[Search Service] --> Kafka[(Search logs)]
    Kafka --> ETL[Offline aggregation]
    ETL --> TopK[Prefix top-K dataset]
    TopK --> Build[Trie builder]
    Build --> Trie
    Build --> Redis
```

### Design choices summary

| Area | Choice | Why |
|------|--------|-----|
| Index | Trie with top-K at nodes | Fast prefix lookup |
| Ranking | Top-K by frequency (+ optional recency) | Simple and effective |
| Computation | Offline aggregation | Keeps online path light |
| Serving | Redis + local Trie snapshot | Ultra-low latency |
| Freshness | Periodic rebuild | Eventual update is OK |

### System design sentence

> "We aggregate search logs offline into prefix → top-K lists, load them into a Trie/serving cache, and answer keystroke requests from cache for low-latency typeahead."

---

## 14. Trade-offs and Edge Cases

| Topic | Handling |
|-------|----------|
| Very short prefixes (`"a"`) | Heavier caching + strict top-K only |
| Rare prefixes | Return fewer results or fallback |
| Banned/unsafe queries | Filter during aggregation and serve-time |
| Personalization | Merge personal top queries lightly at serve time |
| Trending spikes | Use shorter aggregation windows / decay |
| Memory growth of Trie | Limit depth, prune rare queries, shard by prefix |
| Rebuild switch | Blue/green versioned snapshots |
| Typos | Optional fuzzy layer later (not required for v1) |
| Multilingual scripts | Unicode-aware normalization |

### Sharding tip

Shard Trie/cache by prefix first character(s):

```text
shard for a-f, g-m, n-s, t-z
```

Helps horizontal scale of serving nodes.

---

## 15. Edge-Cases Checklist

Use this as an interview self-check. Tick each item you explicitly covered.

### Query input
- [ ] Empty prefix handled
- [ ] Very short prefixes (`a`, `an`) capped/cached heavily
- [ ] Very long prefixes handled (limit length)
- [ ] Case / unicode normalization defined
- [ ] Special characters / emoji policy defined

### Ranking and results
- [ ] Top-K size fixed and explained
- [ ] Rare prefixes can return fewer than K
- [ ] Banned / unsafe suggestions filtered
- [ ] Trending spike freshness strategy discussed
- [ ] Personalization (if any) does not destroy latency

### Online serving
- [ ] Online path is lookup-only (no heavy aggregation)
- [ ] Cache hit/miss behavior explained
- [ ] Trie node stores precomputed top-K
- [ ] Debounce on client to reduce QPS mentioned

### Offline pipeline
- [ ] Aggregation window chosen (hourly/daily)
- [ ] Prefix materialization covered for all prefix lengths
- [ ] Snapshot versioning / blue-green switch planned
- [ ] Rebuild failure does not take down old serving version

### Scale and reliability
- [ ] Memory growth of Trie addressed (prune/shard)
- [ ] Hot prefixes warmed in Redis/CDN
- [ ] Rate limiting on autocomplete API considered
- [ ] Fallback when prefix unknown / no suggestions

---

## 16. Quick Recap

| Concept | One-line takeaway |
|---------|-------------------|
| Trie | Prefix tree for fast typeahead lookup |
| Top-K | Return only best suggestions, precomputed |
| Offline aggregation | Build popularity from logs asynchronously |
| Caching | Serve repeated prefixes with ultra-low latency |
| Online path | Lookup only |
| Offline path | Count, rank, rebuild |

### Remember this sentence

> **Autocomplete is a precomputed prefix → top-K system: Trie for lookup, offline jobs for ranking, cache for speed.**

---

## 17. Practice Questions

1. Why is a plain SQL `LIKE 'ni%'` usually a bad online autocomplete design at scale?
2. How does storing top-K on each Trie node make queries faster?
3. What does offline aggregation produce for prefix `"ni"`?
4. Why can autocomplete results be slightly stale?
5. How do Redis and CDN help this system?
6. What happens when a query suddenly becomes trending?
7. How would you avoid unsafe suggestions?
8. Explain online path vs offline path in one paragraph.

Write answers in your own words.
