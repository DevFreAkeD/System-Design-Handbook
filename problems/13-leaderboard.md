# Problem: Leaderboard

> **Who is this for?** Beginners practicing system design problems.
>
> **What you will design:** A real-time leaderboard system for games or contests. Players earn scores, and the app shows top N players, a player's rank, and nearby rivals.
>
> **Core concepts in this problem:** Redis sorted sets, ranking queries, sharding dense leaderboards, score updates, ties, pagination.
>
> **Related:** [Redis](../technologies/01-redis.md) · [Caching](../fundamentals/02-caching.md) · [Sharding & Partitioning](../fundamentals/07-sharding-and-partitioning.md) · [Unique ID Generator](07-unique-id-generator.md)

---

## Table of Contents

- [Problem: Leaderboard](#problem-leaderboard)
  - [Table of Contents](#table-of-contents)
  - [1. Problem Statement](#1-problem-statement)
  - [2. Requirements](#2-requirements)
    - [Functional](#functional)
    - [Non-Functional](#non-functional)
    - [Out of scope for v1](#out-of-scope-for-v1)
  - [3. Capacity Estimation](#3-capacity-estimation)
  - [4. APIs](#4-apis)
    - [Submit score](#submit-score)
    - [Top N](#top-n)
    - [My rank](#my-rank)
  - [5. High-Level Design](#5-high-level-design)
  - [6. Core Concept 1: Redis Sorted Sets](#6-core-concept-1-redis-sorted-sets)
  - [7. Core Concept 2: Rank and Nearby Players](#7-core-concept-2-rank-and-nearby-players)
  - [8. Core Concept 3: Ties and Deterministic Ordering](#8-core-concept-3-ties-and-deterministic-ordering)
  - [9. Core Concept 4: Sharding Large Leaderboards](#9-core-concept-4-sharding-large-leaderboards)
    - [Strategies](#strategies)
  - [10. Core Concept 5: Durability and History](#10-core-concept-5-durability-and-history)
  - [11. Data Model](#11-data-model)
  - [12. End-to-End Flows](#12-end-to-end-flows)
    - [Score update](#score-update)
    - [Read top 100](#read-top-100)
  - [13. Putting It All Together](#13-putting-it-all-together)
    - [System design sentence](#system-design-sentence)
  - [14. Trade-offs](#14-trade-offs)
  - [15. Edge-Cases Checklist](#15-edge-cases-checklist)
    - [Correctness](#correctness)
    - [Scale](#scale)
    - [Time windows](#time-windows)
    - [Failure](#failure)
  - [16. Quick Recap](#16-quick-recap)
    - [Remember this sentence](#remember-this-sentence)
  - [17. Practice Questions](#17-practice-questions)

---

## 1. Problem Statement

Design a leaderboard for a mobile game:

```text
Top 10 this week
  1. Neha    15200
  2. Ravi    14950
  3. Asha    14950
  ...
You are rank #4821 with score 3200
Players near you: #4819 ... #4823
```

```mermaid
flowchart LR
    Play[Player finishes match] --> Score[Update score]
    Score --> Board[Leaderboard]
    Board --> Top[Top N]
    Board --> Rank[My rank + neighbors]
```

The hard parts are **fast rank queries at scale**, **dense score updates**, and **fair tie-breaking**.

---

## 2. Requirements

### Functional

1. Submit or update a player's score for a leaderboard (global, weekly, friends)
2. Get top N players
3. Get a player's absolute rank
4. Get players around me (for example +/- 5 ranks)
5. Support multiple leaderboards (modes, seasons, weekly resets)

### Non-Functional

| Need | Why |
|------|-----|
| Very low latency reads (under 50 ms) | Rank shows on every match end screen |
| High update QPS | Millions of matches finishing |
| Correct ranking under concurrency | Two updates must not corrupt order |
| Time-boxed boards | Weekly reset without long downtime |
| Cost-efficient | Billions of players cannot all live in one huge SQL ORDER BY |

### Out of scope for v1

- Anti-cheat ML beyond basic validation
- Tournament bracket elimination trees

---

## 3. Capacity Estimation

Assumptions:

- 50 million monthly players, 5 million DAU
- 20 matches per DAU per day with a score update each
- Global leaderboard plus weekly leaderboard

Math:

```text
Score updates: 5M x 20 = 100M/day ≈ 1,150/s average, ~5,000/s peak
Top-100 reads: often cached; still tens of thousands/s on big events
Players on one seasonal board: 20M entries
```

Key insight:

> **SQL `ORDER BY score DESC LIMIT 10` is fine for top 10 with an index, but `SELECT COUNT(*) WHERE score > mine` for rank on every request does not scale.** Use a data structure that stores order explicitly (Redis sorted set).

---

## 4. APIs

### Submit score

```http
POST /v1/leaderboards/{boardId}/scores
{
  "playerId": "u_77",
  "score": 14950,
  "matchId": "m_901" 
}
```

### Top N

```http
GET /v1/leaderboards/{boardId}/top?limit=100
```

### My rank

```http
GET /v1/leaderboards/{boardId}/players/u_77
```

```json
{
  "playerId": "u_77",
  "score": 3200,
  "rank": 4821,
  "nearby": [
    { "rank": 4819, "playerId": "u_12", "score": 3210 },
    { "rank": 4820, "playerId": "u_44", "score": 3205 },
    { "rank": 4821, "playerId": "u_77", "score": 3200 }
  ]
}
```

---

## 5. High-Level Design

```mermaid
flowchart TB
    Game[Game Servers] --> API[Leaderboard API]
    API --> Redis[(Redis Sorted Sets)]
    API --> Validate[Score validation + idempotency]
    Validate --> PG[(PostgreSQL<br/>match results audit)]
    API --> Cache[(CDN / Redis cache for Top 100)]
    Cron[Weekly reset job] --> Redis
    Cron --> Archive[(Archive cold boards to S3 / SQL)]
```

Hot path: **Redis**. PostgreSQL keeps an audit of match scores for disputes and rebuilds.

---

## 6. Core Concept 1: Redis Sorted Sets

A sorted set stores unique members with a score, ordered by score.

```text
ZADD lb:global:season3 14950 u_77
ZINCRBY lb:global:season3 50 u_77     # if relative gains
ZREVRANGE lb:global:season3 0 99 WITHSCORES   # top 100
ZREVRANK lb:global:season3 u_77               # rank (0-based)
ZSCORE lb:global:season3 u_77
```

| Operation | Complexity | Use |
|-----------|------------|-----|
| ZADD / ZINCRBY | O(log N) | Update score |
| ZREVRANGE | O(log N + M) | Top M |
| ZREVRANK | O(log N) | Absolute rank |

**Real life:** A ski-lift scoreboard that always keeps racers sorted by time. Inserting a new time places you in the correct slot without resorting everyone from scratch.

---

## 7. Core Concept 2: Rank and Nearby Players

```text
rank = ZREVRANK(board, playerId) + 1
nearby = ZREVRANGE(board, rank-6, rank+4)   # careful with 0-based indexes
```

Flow:

1. Get player's rank with `ZREVRANK`
2. Compute window `[rank - K, rank + K]`
3. `ZREVRANGE` that window with scores
4. Hydrate display names from a player profile cache

For friends-only leaderboards, keep a smaller sorted set per user (`lb:friends:{userId}`) updated when friends' scores change, or compute on read if the friends list is tiny (under 200).

---

## 8. Core Concept 3: Ties and Deterministic Ordering

Two players with score `14950` need a stable order.

Options:

| Approach | How | Pros |
|----------|-----|------|
| Composite score | `score * LARGE + (MAX_TS - timestamp)` | Earlier high score ranks higher |
| Lexicographic member | Redis ties broken by member string | Simple, but playerId order may feel unfair |
| Separate tie-break field | Store `(score, last_update, playerId)` in app logic | Clear rules |

Example composite (higher score first; earlier achievement wins ties):

```text
redisScore = score * 1e10 + (9_999_999_999 - unixTimestamp)
```

Document the rule: "Higher score wins. If equal, who reached it first ranks higher."

---

## 9. Core Concept 4: Sharding Large Leaderboards

One Redis sorted set can hold tens of millions of members, but:

- Memory limits
- Hot boards during global events
- Different regions want regional boards

### Strategies

| Strategy | Idea | Trade-off |
|----------|------|-----------|
| Shard by playerId | `hash(playerId) % N` sets | Top-N needs merge of N heaps |
| Regional boards | `lb:na`, `lb:eu`, `lb:asia` | Natural; global top needs merge |
| Tiered boards | Top 10k in Redis, rest approximated | Complex; good for huge scale |
| Only keep top M | Drop players below rank 100k | Saves memory; deep ranks unavailable |

**Merging top N across shards:** each shard returns top N, you merge-sort the K*N candidates. Fine for top 100 with 16 shards.

Absolute global rank across shards is harder. Approaches:

1. Approximate rank with histograms / count-min style buckets
2. Keep one global set for players above a score threshold
3. Accept regional ranks only

Interview tip: start with **one sorted set per leaderboard**, then add sharding when N grows.

---

## 10. Core Concept 5: Durability and History

Redis is fast but can lose data if not configured carefully.

| Practice | Why |
|----------|-----|
| Write match result to PostgreSQL first (or dual-write with outbox) | Source of truth for disputes |
| Idempotency on `matchId` | Retries do not double-add score |
| AOF / replication for Redis | Survive node failure |
| Rebuild job | `ZADD` from SQL if Redis is wiped |
| Weekly archive | Snapshot top 10k to S3, `DEL` old key, create new week key |

```text
lb:weekly:2026-W50   -> active
lb:weekly:2026-W49   -> read-only archive, then delete after snapshot
```

---

## 11. Data Model

```text
match_scores (PostgreSQL)
  match_id PK
  board_id
  player_id
  score_delta or absolute_score
  created_at
  UNIQUE(match_id)

Redis
  lb:{boardId}              sorted set  member=playerId, score=redisScore
  lb:{boardId}:top100       string/JSON cache of hydrated top list
  player:{id}:profile       name, avatar (cache)
```

---

## 12. End-to-End Flows

### Score update

```mermaid
sequenceDiagram
    participant G as Game Server
    participant API as Leaderboard API
    participant PG as PostgreSQL
    participant R as Redis

    G->>API: POST score (matchId, playerId, score)
    API->>PG: Insert match_scores (idempotent on matchId)
    alt Duplicate matchId
        PG-->>API: Conflict
        API-->>G: 200 already processed
    else New match
        API->>R: ZADD / ZINCRBY board
        API->>R: DEL top100 cache
        API-->>G: new rank
    end
```

### Read top 100

1. Try `lb:{board}:top100` cache
2. On miss: `ZREVRANGE 0 99`, hydrate names, cache 1-5 seconds
3. Return

Short TTL is enough; leaderboards can be slightly stale for display.

---

## 13. Putting It All Together

### System design sentence

> "Each leaderboard is a Redis sorted set for O(log N) updates and rank queries. Match results are persisted in PostgreSQL for durability and rebuilds. Top N is cached briefly, ties use a composite score, and huge boards shard by region with merge for global top lists."

---

## 14. Trade-offs

| Decision | Benefit | Cost |
|----------|---------|------|
| Redis sorted set | Fast rank and top N | Memory; durability needs care |
| Absolute score ZADD | Simple | Must send total score, not always delta |
| ZINCRBY deltas | Easy incremental points | Harder if clients send absolute scores |
| Cache top 100 for 2 s | Protects Redis on stampedes | Slightly stale podium |
| Shard and merge | Scales members | Global exact rank is harder |

---

## 15. Edge-Cases Checklist

### Correctness
- [ ] Duplicate `matchId` does not apply score twice
- [ ] Negative scores / impossible scores rejected
- [ ] Tie-break rule defined and tested
- [ ] Player leaving game removed with `ZREM` if needed

### Scale
- [ ] Top N path uses cache under load
- [ ] Shard merge correctness for top N
- [ ] Memory monitored per board key

### Time windows
- [ ] Weekly reset does not block reads (switch key name)
- [ ] Old board archived before delete
- [ ] Timezone for "week" is explicit (UTC)

### Failure
- [ ] Redis flush recoverable from PostgreSQL
- [ ] Partial failure: SQL written but Redis not updated -> repair worker
- [ ] Rank API degrades to cached top list if deep rank unavailable

---

## 16. Quick Recap

| Concept | One-line takeaway |
|---------|-------------------|
| Sorted set | Members ordered by score in O(log N) |
| ZREVRANK | Absolute rank without scanning |
| Composite score | Stable tie-breaking |
| Top N cache | Stops read stampedes |
| SQL audit | Durability and rebuild |

### Remember this sentence

> **A leaderboard is a Redis sorted set for live ranks, backed by durable match records and short-lived caches for the podium.**

---

## 17. Practice Questions

1. Why is `SELECT COUNT(*) FROM scores WHERE score > ?` a bad way to compute rank at high QPS?
2. Which Redis commands give you top 10 and a player's rank?
3. How can two players with the same score get a deterministic order?
4. How do you reset a weekly leaderboard without downtime?
5. What goes wrong if score updates are not idempotent on `matchId`?

Write answers in your own words.
