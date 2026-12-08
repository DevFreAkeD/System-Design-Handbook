# Problem: URL Shortener

> **Who is this for?** Beginners practicing system design problems.
>
> **What you will design:** A service like bit.ly / tinyurl that turns long URLs into short links and redirects users quickly.
>
> **Core concepts in this problem:** Hashing / Base62, ID generation, read-heavy caching, database choice.
>
> **Related:** [Caching](../fundamentals/02-caching.md) · [Databases](../fundamentals/03-databases-sql-vs-nosql.md) · [CDN](../fundamentals/06-cdn-and-content-delivery.md) · [API Gateway & Rate Limiting](../fundamentals/09-api-gateway-and-rate-limiting.md) · [Redis](../technologies/01-redis.md) · [PostgreSQL](../technologies/02-postgresql.md)

---

## Table of Contents

1. [Problem Statement](#1-problem-statement)
2. [Requirements](#2-requirements)
3. [Capacity Estimation (Quick)](#3-capacity-estimation-quick)
4. [APIs](#4-apis)
5. [High-Level Design](#5-high-level-design)
6. [Core Concept 1: Hashing / Base62](#6-core-concept-1-hashing--base62)
7. [Core Concept 2: ID Generation](#7-core-concept-2-id-generation)
8. [Core Concept 3: Read-Heavy Caching](#8-core-concept-3-read-heavy-caching)
9. [Core Concept 4: Database Choice](#9-core-concept-4-database-choice)
10. [Data Model](#10-data-model)
11. [End-to-End Flows](#11-end-to-end-flows)
12. [Putting It All Together](#12-putting-it-all-together)
13. [Trade-offs and Edge Cases](#13-trade-offs-and-edge-cases)
14. [Edge-Cases Checklist](#14-edge-cases-checklist)
15. [Quick Recap](#15-quick-recap)
16. [Practice Questions](#16-practice-questions)

---

## 1. Problem Statement

Build a URL shortener.

User gives:

```text
https://www.example.com/products/shoes/nike-air-max-very-long-path?...
```

System returns:

```text
https://short.ly/aZ3x9K
```

When someone opens the short link, they are redirected to the original long URL.

```mermaid
flowchart LR
    U[User] -->|long URL| API[Shortener API]
    API -->|short URL| U
    V[Visitor] -->|GET short.ly/aZ3x9K| Redir[Redirect Service]
    Redir -->|302 Location: long URL| V
```

---

## 2. Requirements

### Functional

1. Create a short URL from a long URL
2. Redirect short URL to long URL
3. Short codes should be unique
4. Optional: custom alias, expiry, basic click count

### Non-Functional

| Need | Why |
|------|-----|
| Very low latency redirects | Users click short links constantly |
| High availability | Links should not break |
| Read-heavy | Redirects >> creates |
| Scale | Millions of links + huge click QPS |

### Out of scope for first version

- full analytics dashboard
- advanced spam detection
- QR generation UI

---

## 3. Capacity Estimation (Quick)

Assume:

- 100 million new URLs / month
- Read:write ≈ 100:1
- Store each mapping ≈ 500 bytes

Rough storage:

```text
100M * 500 bytes ≈ 50 GB / month
≈ 600 GB / year (before replication/indexes)
```

Redirect QPS is the hot path. Design for fast reads first.

---

## 4. APIs

### Create short URL

```http
POST /api/v1/shorten
Content-Type: application/json

{
  "longUrl": "https://example.com/very/long",
  "ttlDays": 365
}
```

Response:

```json
{
  "shortUrl": "https://short.ly/aZ3x9K",
  "code": "aZ3x9K"
}
```

### Redirect

```http
GET /aZ3x9K
```

Response:

```http
HTTP/1.1 302 Found
Location: https://example.com/very/long
```

Use `302` if links can change/expire.  
Use `301` only if you want browsers/CDN to cache redirect permanently (harder to update later).

---

## 5. High-Level Design

```mermaid
flowchart TB
    Client[Client / Browser] --> GW[API Gateway]
    GW --> WriteAPI[Shorten Service]
    GW --> ReadAPI[Redirect Service]
    WriteAPI --> DB[(Database)]
    ReadAPI --> Cache[(Redis Cache)]
    Cache -->|miss| DB
    WriteAPI --> Cache
```

Two paths:

1. **Write path:** create mapping
2. **Read path:** resolve code → long URL → redirect

Most traffic is the read path.

---

## 6. Core Concept 1: Hashing / Base62

Short links need a compact code like `aZ3x9K`.

### Why Base62?

Base62 charset:

```text
0-9  → 10 chars
a-z  → 26 chars
A-Z  → 26 chars
Total = 62
```

Base62 is URL-safe and compact (no `+`, `/`, special symbols).

### How long should the code be?

| Code length | Combinations (62^n) | Enough for? |
|-------------|---------------------|-------------|
| 5 | ~916 million | small/medium |
| 6 | ~56.8 billion | large systems |
| 7 | ~3.5 trillion | very large |

Many designs pick **6–8 characters**.

### Approach A: Hash the long URL

1. Take MD5/SHA/Murmur hash of long URL
2. Convert part of hash into Base62
3. Take first 6–8 chars as code

```mermaid
flowchart LR
    L[Long URL] --> H[Hash]
    H --> B[Base62 encode]
    B --> C[Take 6 chars]
```

#### Pros

- same long URL can map to same short code (optional dedupe)
- no central counter needed

#### Cons

- collisions possible (two URLs → same short code)
- need collision handling (rehash with salt, or lengthen code)

```text
if code exists and points to different URL:
  salt + hash again / generate new candidate
```

### Approach B: Integer ID → Base62 (usually better)

1. Generate unique numeric ID
2. Encode that ID in Base62
3. That becomes the short code

```text
ID 125 → Base62 → "21"
ID 1_000_000_000 → Base62 → some short string
```

```mermaid
flowchart LR
    ID[Unique integer ID] --> B62[Base62 encode]
    B62 --> Code[Short code]
```

#### Why this is popular

- unique ID ⇒ unique code (no hash collision)
- short deterministic encoding
- easy to reason about capacity by ID space

### Mini Base62 intuition

Base10 uses digits `0-9`.  
Base62 uses `0-9a-zA-Z`.

So large numbers become short strings. Perfect for short URLs.

---

## 7. Core Concept 2: ID Generation

If we use `ID → Base62`, ID generation becomes the heart of the write path.

### Option 1: Database auto-increment

```text
INSERT → DB returns id=1001
code = base62(1001)
```

#### Pros

- simple
- unique

#### Cons

- single DB sequence can become write bottleneck
- harder across multiple DB shards
- predictable IDs (can enumerate short links)

### Option 2: UUID

Generate UUID, then encode/truncate.

#### Pros

- easy in distributed services
- no central counter

#### Cons

- long/ugly if used raw
- truncation increases collision risk
- not as compact as sequential Base62 IDs

### Option 3: Range / ticket servers (good interview answer)

A central ID service gives each shortener instance a range:

```text
Server A gets 1 to 1,000,000
Server B gets 1,000,001 to 2,000,000
```

Each server assigns IDs locally from its range.

```mermaid
flowchart LR
    Ticket[ID Range Service] -->|range 1..1M| App1[Shortener App 1]
    Ticket -->|range 1M+1..2M| App2[Shortener App 2]
    App1 --> Enc1[Base62]
    App2 --> Enc2[Base62]
```

#### Pros

- high write throughput
- unique IDs without hashing collisions
- works with multiple app servers

#### Cons

- range service must be highly available
- if a server dies mid-range, some IDs may be skipped (usually acceptable)

### Option 4: Snowflake-style IDs

64-bit IDs made from time + worker id + sequence.

#### Pros

- distributed friendly
- sortable by time

#### Cons

- more moving parts
- still need Base62 encoding for short codes

### Practical choice for this problem

| Scale | ID strategy |
|-------|-------------|
| Small | DB auto-increment + Base62 |
| Medium/large | Range allocator / Snowflake + Base62 |
| Hash-based design | Hash + Base62 + collision retry |

**Interview-friendly default:**

> Unique ID generator + Base62 encoding, with Redis cache on redirect path.

---

## 8. Core Concept 3: Read-Heavy Caching

URL shorteners are classic **read-heavy** systems.

```text
Create once → redirected thousands/millions of times
```

### Why cache?

Redirect must be fast. DB on every click is expensive.

```mermaid
sequenceDiagram
    participant User
    participant App
    participant Redis
    participant DB

    User->>App: GET /aZ3x9K
    App->>Redis: GET url:aZ3x9K
    alt Cache HIT
        Redis-->>App: long URL
        App-->>User: 302 redirect
    else Cache MISS
        Redis-->>App: nil
        App->>DB: SELECT long_url WHERE code=...
        DB-->>App: long URL
        App->>Redis: SET url:aZ3x9K longURL (TTL)
        App-->>User: 302 redirect
    end
```

### What to cache

| Key | Value |
|-----|-------|
| `url:aZ3x9K` | `https://example.com/very/long` |

Optional:

- click counters in Redis (flush async to DB)
- negative cache for invalid codes (short TTL) to protect DB

### Cache strategy

Use **cache-aside**:

1. read cache
2. on miss, read DB
3. populate cache
4. on create/update, write DB then set/invalidate cache

### TTL ideas

| Data | TTL idea |
|------|----------|
| Normal mapping | hours to days |
| Viral/hot links | keep hot by LRU + long TTL |
| Expired links | do not cache as valid; cache "gone" briefly |

### CDN note

Be careful with `301` + CDN caching.  
For mutable/expirable short links, `302` + app/Redis caching is safer.

---

## 9. Core Concept 4: Database Choice

You need a durable mapping:

```text
short_code → long_url
```

### What the DB must do well

1. Fast lookup by `short_code` (unique key)
2. Reliable unique writes
3. Handle large table growth
4. Optional expiry metadata / user id / created_at

### Option comparison

| DB choice | Fits when | Why |
|-----------|-----------|-----|
| **PostgreSQL / MySQL** | Strong default for most designs | Simple schema, unique constraints, reliable |
| **DynamoDB / key-value NoSQL** | Very high scale, key lookup only | `code` as partition key is natural |
| **Cassandra** | Huge write/read scale, simple access pattern | Good for key lookup at large scale |
| **MongoDB** | Flexible metadata docs | Works, but not uniquely necessary here |

### Recommended beginner choice

**PostgreSQL (or MySQL) + Redis**

Why:

- mapping is simple and relational-friendly
- unique index on `code` prevents duplicates
- transactions help when saving ID/code safely
- Redis handles read-heavy redirect path

```mermaid
flowchart LR
    Write[Create short URL] --> PG[(PostgreSQL)]
    Read[Redirect] --> Redis[(Redis)]
    Redis -->|miss| PG
```

### When to move beyond one SQL DB

- billions of links
- extreme QPS
- global low-latency needs

Then consider:

- shard by `code` hash
- or migrate hot path mappings to distributed KV store
- keep Redis/CDN layers in front

### What not to do

- Do not put all redirects only in Redis with no DB (restart/data loss risk)
- Do not choose MongoDB only because "NoSQL scales"
- Do not skip unique constraints on short codes

---

## 10. Data Model

### SQL example

```sql
CREATE TABLE urls (
  id           BIGINT PRIMARY KEY,
  code         VARCHAR(16) NOT NULL UNIQUE,
  long_url     TEXT NOT NULL,
  created_at   TIMESTAMPTZ NOT NULL DEFAULT now(),
  expires_at   TIMESTAMPTZ NULL,
  click_count  BIGINT NOT NULL DEFAULT 0
);

CREATE UNIQUE INDEX idx_urls_code ON urls(code);
```

### Key points

- `code` must be unique and indexed
- `id` can feed Base62 encoding
- `expires_at` supports TTL links
- `click_count` can be updated async from Redis for performance

---

## 11. End-to-End Flows

### Create flow (ID + Base62)

```mermaid
sequenceDiagram
    participant U as User
    participant API as Shorten API
    participant ID as ID Generator
    participant DB as PostgreSQL
    participant R as Redis

    U->>API: POST longUrl
    API->>ID: Next unique ID
    ID-->>API: 1256789
    API->>API: code = Base62(1256789)
    API->>DB: INSERT id, code, long_url
    API->>R: SET url:code long_url
    API-->>U: short.ly/code
```

### Redirect flow (cache first)

```mermaid
sequenceDiagram
    participant V as Visitor
    participant API as Redirect API
    participant R as Redis
    participant DB as PostgreSQL

    V->>API: GET /code
    API->>R: GET url:code
    alt HIT
        R-->>API: long_url
    else MISS
        API->>DB: lookup code
        DB-->>API: long_url
        API->>R: cache long_url
    end
    API-->>V: 302 Location long_url
```

---

## 12. Putting It All Together

```mermaid
flowchart TB
    Users --> GW[API Gateway + Rate Limit]
    GW --> Create[Shorten Service]
    GW --> Redirect[Redirect Service]
    Create --> IDGen[ID Generator]
    Create --> DB[(PostgreSQL)]
    Create --> Redis[(Redis)]
    Redirect --> Redis
    Redis -->|miss| DB
    Redirect --> Async[Async click counter / analytics]
```

### Design choices summary

| Area | Choice | Why |
|------|--------|-----|
| Short code | Base62 | Compact URL-safe string |
| ID | Range/Snowflake/DB sequence | Unique codes without hash collisions |
| Redirect speed | Redis cache-aside | Read-heavy path |
| Source of truth | PostgreSQL | Durable mapping + unique index |
| Abuse control | Rate limit on create | Prevent spam |

### System design sentence

> "We generate a unique ID, encode it with Base62 to form the short code, store the mapping in PostgreSQL as source of truth, and serve redirects from Redis because the workload is heavily read-dominated."

---

## 13. Trade-offs and Edge Cases

| Topic | Decision / handling |
|-------|---------------------|
| Hash vs ID encoding | ID+Base62 avoids hash collisions |
| Predictable codes | Add random salt / keep IDs non-guessable if needed |
| Custom aliases | Extra unique constraint + moderation |
| Expiry | Check `expires_at` before redirect |
| Duplicate long URLs | Optional dedupe by hash of long URL |
| Hot links going viral | Redis keeps them fast; DB protected |
| Cache stampede | Soft TTL / lock / singleflight style refresh |
| Deleted links | Invalidate Redis key + return 404/410 |

---

## 14. Edge-Cases Checklist

Use this as an interview self-check. Tick each item you explicitly covered.

### Input and validation
- [ ] Empty / malformed long URL rejected
- [ ] Extremely long URL handled (size limit)
- [ ] Unsupported protocols blocked (`javascript:`, etc.)
- [ ] Custom alias conflicts with existing codes

### Code generation
- [ ] Hash collisions handled (if hash-based)
- [ ] Unique constraint on short code enforced
- [ ] Predictable/enumerable codes considered (security)
- [ ] ID generator failure / range exhaustion handled

### Redirect path
- [ ] Unknown code returns 404/410
- [ ] Expired links do not redirect
- [ ] Deleted links invalidate cache
- [ ] Viral hot key stays fast via Redis

### Cache and consistency
- [ ] Cache miss rebuilds from DB
- [ ] Cache stampede protection considered
- [ ] Create/update keeps DB as source of truth
- [ ] `301` vs `302` choice explained for CDN/browser caching

### Scale and abuse
- [ ] Rate limit on create API
- [ ] Spam / malicious link creation considered
- [ ] DB growth / sharding plan mentioned for huge scale

---

## 15. Quick Recap

| Concept | One-line takeaway |
|---------|-------------------|
| Base62 | Turns numbers into short URL-safe codes |
| Hashing approach | Easy, but handle collisions |
| ID → Base62 | Clean unique-code strategy |
| ID generation | Sequence / ranges / Snowflake |
| Read-heavy | Optimize redirect path first |
| Redis | Cache hot `code → long URL` |
| PostgreSQL | Durable source of truth |
| 302 redirect | Good default for flexible links |

### Remember this sentence

> **URL shortener = unique short code generation + durable mapping + ultra-fast read path.**

---

## 16. Practice Questions

1. Why is Base62 commonly used instead of Base64 for short codes?
2. What is the main risk of generating codes by hashing the long URL?
3. Why do many designs prefer `ID → Base62`?
4. Compare DB auto-increment IDs vs range-based ID allocation.
5. Why is Redis so important in this problem?
6. Why not store mappings only in Redis?
7. Would you choose PostgreSQL or a key-value store first, and why?
8. Why might `301` redirects be dangerous with CDN caching?

Write answers in your own words.
