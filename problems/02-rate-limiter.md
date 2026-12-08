# Problem: Rate Limiter

> **Who is this for?** Beginners practicing system design problems.
>
> **What you will design:** A rate limiter that controls how many requests a client can make in a time window, used by APIs/gateways to stop abuse and protect backends.
>
> **Core concepts in this problem:** Token bucket, sliding window, Redis, distributed counters.
>
> **Related:** [API Gateway & Rate Limiting](../fundamentals/09-api-gateway-and-rate-limiting.md) · [Caching](../fundamentals/02-caching.md) · [Availability & Fault Tolerance](../fundamentals/08-availability-and-fault-tolerance.md) · [Redis](../technologies/01-redis.md)

---

## Table of Contents

1. [Problem Statement](#1-problem-statement)
2. [Requirements](#2-requirements)
3. [Where Rate Limiting Sits](#3-where-rate-limiting-sits)
4. [APIs / Decision Interface](#4-apis--decision-interface)
5. [High-Level Design](#5-high-level-design)
6. [Core Concept 1: Token Bucket](#6-core-concept-1-token-bucket)
7. [Core Concept 2: Sliding Window](#7-core-concept-2-sliding-window)
8. [Core Concept 3: Redis for Rate Limiting](#8-core-concept-3-redis-for-rate-limiting)
9. [Core Concept 4: Distributed Counters](#9-core-concept-4-distributed-counters)
10. [Fixed Window vs Sliding Window vs Token Bucket](#10-fixed-window-vs-sliding-window-vs-token-bucket)
11. [What Key Do We Limit On?](#11-what-key-do-we-limit-on)
12. [End-to-End Flows](#12-end-to-end-flows)
13. [Putting It All Together](#13-putting-it-all-together)
14. [Trade-offs and Edge Cases](#14-trade-offs-and-edge-cases)
15. [Edge-Cases Checklist](#15-edge-cases-checklist)
16. [Quick Recap](#16-quick-recap)
17. [Practice Questions](#17-practice-questions)

---

## 1. Problem Statement

Design a **Rate Limiter**.

Example rule:

```text
User 42 can call the API at most 100 times per minute
```

If the user is within limit → allow request.  
If the user exceeds limit → reject with `429 Too Many Requests`.

```mermaid
flowchart LR
    C[Client] --> RL{Rate Limiter}
    RL -->|under limit| API[API / Service]
    RL -->|over limit| R429[429 Too Many Requests]
```

This is one of the most common system design interview problems because it tests algorithms + distributed state + Redis.

---

## 2. Requirements

### Functional

1. Allow or deny a request based on a rule
2. Support limits like `N requests / T seconds`
3. Support different keys: userId, IP, API key, route
4. Return useful limit metadata when possible
5. Work across many servers (distributed)

### Non-Functional

| Need | Why |
|------|-----|
| Very low latency | Runs on every request |
| High availability | Limiter down should not always break the whole API |
| Correct enough under concurrency | Two servers should not both over-allow |
| Scalable | Millions of keys / high QPS |

### Example rules

| Endpoint | Rule |
|----------|------|
| `POST /login` | 5 / 10 min / user or IP |
| `POST /otp/send` | 3 / 10 min / phone |
| `GET /feed` | 120 / min / user |
| Partner API key | 10,000 / hour / key |

---

## 3. Where Rate Limiting Sits

```mermaid
flowchart TB
    Client --> Edge[CDN / WAF]
    Edge --> GW[API Gateway]
    GW --> RL[Rate Limiter]
    RL --> Svc[Backend Services]
    RL --> Redis[(Redis)]
```

Common placements:

| Layer | Role |
|-------|------|
| CDN / WAF | Coarse IP/bot limits |
| API Gateway | Central API limits |
| Service middleware | Business-specific limits (OTP/login) |
| Shared Redis | Source of distributed counters |

For this problem, design a **central rate limiter service/library** backed by Redis, used by gateway/services.

---

## 4. APIs / Decision Interface

Even if implemented as a library, think in this API shape:

### Check limit

```http
POST /v1/ratelimit/check
{
  "key": "user:42",
  "route": "GET:/feed",
  "cost": 1
}
```

Response (allowed):

```json
{
  "allowed": true,
  "limit": 100,
  "remaining": 73,
  "resetSec": 42
}
```

Response (blocked):

```json
{
  "allowed": false,
  "limit": 100,
  "remaining": 0,
  "retryAfterSec": 18
}
```

Client-facing API then returns:

```text
HTTP 429 Too Many Requests
Retry-After: 18
```

---

## 5. High-Level Design

```mermaid
flowchart TB
    GW[API Gateway / Service] --> RL[Rate Limiter Module]
    RL --> Redis[(Redis counters / buckets)]
    RL -->|allow| Next[Continue request]
    RL -->|deny| Deny[Return 429]
```

### Design goals

1. Fast decision (mostly one Redis round trip)
2. Shared state across all app instances
3. Clear algorithm choice per use case
4. Safe behavior under Redis failure (fail-open vs fail-closed policy)

---

## 6. Core Concept 1: Token Bucket

Token bucket is the most popular practical algorithm.

### Idea

- A bucket holds up to `capacity` tokens
- Each request consumes `1` token (or more if costly)
- Tokens refill at a steady rate (example: 10 tokens/sec)
- If no tokens left → reject

```mermaid
flowchart TD
    B[Bucket with tokens] --> Q{Request comes}
    Q -->|token available| Allow[Allow + consume token]
    Q -->|empty| Reject[Reject 429]
    Refill[Refill over time] --> B
```

### Example

```text
capacity = 100
refill = 100 tokens / 60 sec  (about 1.67/sec)
```

User can burst up to 100 quickly, then must wait as tokens refill.

### Real-life analogy

A food court meal card:

- card can hold max 10 credits
- each order spends 1 credit
- credits reload slowly every few minutes
- no credits → wait

### Pros

- allows controlled bursts
- smooth average rate
- easy to explain in interviews
- maps well to Redis (store tokens + last refill timestamp)

### Cons

- needs careful atomic update under concurrency
- tuning capacity/refill matters

### Redis-style state for one key

```text
key = rl:tb:user:42:GET:/feed
value = {
  tokens: 73.5,
  lastRefillTs: 1730000000
}
```

On each request:

1. compute tokens to add since `lastRefillTs`
2. cap at capacity
3. if tokens >= cost → consume and allow
4. else deny

Use a Redis Lua script / atomic operation so two servers do not over-consume.

---

## 7. Core Concept 2: Sliding Window

Sliding window limits based on the **last T seconds**, not a blunt fixed clock minute.

### Why not only fixed window?

Fixed window example:

```text
Limit = 100 / minute
```

Attack/burst problem:

```text
00:00:50 → 100 requests
00:01:01 → 100 requests
```

In ~2 seconds, user sent 200 requests around the boundary.

### Sliding Window Log (precise)

Store timestamp of each request and count how many fall in the last T seconds.

```mermaid
flowchart LR
    Now[Now = 10:00:30] --> W[Look back 60 sec]
    W --> C[Count requests from 10:00:00 to 10:00:30]
```

#### Pros

- accurate
- no sharp boundary burst

#### Cons

- memory heavy if you store every request timestamp at huge scale

Redis option: sorted set of timestamps.

```text
ZADD rl:sw:user:42 1730000010 1730000010
ZREMRANGEBYSCORE ... -inf (now-60)
ZCARD ...
```

### Sliding Window Counter (approximate, efficient)

Combine previous window + current window with weighting.

Example:

```text
Limit per 60 sec
Current minute has 20 requests
Previous minute had 80 requests
Elapsed in current minute = 25%

Estimated = 80 * (1-0.25) + 20 = 80
```

#### Pros

- much cheaper than full log
- smoother than fixed window

#### Cons

- approximation, not perfect

### Interview tip

Say:

> Exact sliding log is most accurate. Sliding counter is a practical efficient compromise. Token bucket is best when bursts are desired.

---

## 8. Core Concept 3: Redis for Rate Limiting

Why Redis is the default store for distributed rate limiting:

| Redis strength | Why it matters here |
|----------------|---------------------|
| In-memory speed | Decision must be fast |
| Atomic ops / Lua | Prevent race conditions |
| TTL | Auto-clean old keys |
| Shared across nodes | All gateway instances see same count |
| Rich structures | counters, hashes, sorted sets |

```mermaid
flowchart LR
    GW1[Gateway 1] --> Redis[(Redis)]
    GW2[Gateway 2] --> Redis
    GW3[Gateway 3] --> Redis
```

Without Redis (local memory only):

```text
Each server allows 100/min
3 servers ⇒ user may get ~300/min
```

That breaks the global rule.

### Redis patterns by algorithm

| Algorithm | Redis structure |
|-----------|-----------------|
| Fixed window | `INCR` + `EXPIRE` |
| Token bucket | Hash (`tokens`, `ts`) + Lua |
| Sliding log | Sorted set of timestamps |
| Sliding counter | Two counters (prev + curr) |

### Simple fixed-window Redis example

```text
key = rl:fw:user:42:2026-12-08T10:01
INCR key
EXPIRE key 60   (if first time)
if value > 100 → deny
```

Fast and common, but has boundary burst issue.

---

## 9. Core Concept 4: Distributed Counters

A **distributed counter** is a shared count that many servers update correctly.

Rate limiting is basically:

```text
distributed counter + time window rule + allow/deny decision
```

### Why distribution hard?

Race example without atomicity:

```text
Count = 99
Server A reads 99
Server B reads 99
Both allow → count becomes 101  (over limit)
```

### How Redis helps

Redis single-threaded command execution + atomic `INCR` / Lua scripts make check-and-update safe.

```mermaid
sequenceDiagram
    participant A as Gateway A
    participant B as Gateway B
    participant R as Redis

    A->>R: atomic check-and-consume
    R-->>A: allow (100→99 tokens)
    B->>R: atomic check-and-consume
    R-->>B: deny (no tokens left)
```

### Design rules for distributed counters

1. Keep critical section atomic (Lua / `INCR`)
2. Use one logical key per limit identity
3. Add TTL so keys do not live forever
4. Avoid read-then-write in app code without locks
5. Decide fail-open vs fail-closed if Redis is down

### Sharding counters at huge scale

If one Redis is not enough:

- Redis Cluster
- key by `hash(userId)` so load spreads
- separate Redis for rate limiting from cache if needed

---

## 10. Fixed Window vs Sliding Window vs Token Bucket

| Algorithm | Burst behavior | Accuracy | Cost | Best for |
|-----------|----------------|----------|------|----------|
| Fixed window | Boundary burst risk | Medium | Very low | Simple limits |
| Sliding window log | Smooth | Highest | Higher memory | Strict accuracy |
| Sliding window counter | Mostly smooth | High | Low | Large-scale fairness |
| Token bucket | Controlled burst | High | Low | Most API gateways |

```mermaid
flowchart TD
    Need[Choose algorithm] --> Q1{Allow bursts?}
    Q1 -->|Yes| TB[Token Bucket]
    Q1 -->|No / smoother hard cap| Q2{Need exact timestamps?}
    Q2 -->|Yes| SL[Sliding Log]
    Q2 -->|No| SC[Sliding Counter]
```

### Practical recommendation for this problem

- Default API limits → **Token Bucket** in Redis
- Strict fairness without bursts → **Sliding Window Counter**
- Teaching/demo exactness → Sliding Log

---

## 11. What Key Do We Limit On?

```text
rate limit identity = who/what we count
```

| Key | Example |
|-----|---------|
| `userId` | logged-in traffic |
| `ip` | anonymous traffic |
| `apiKey` | partner integrations |
| `phone` | OTP send |
| `userId + route` | expensive endpoints stricter |

### Policy examples

```text
rl:tb:user:42:GET:/feed
rl:tb:ip:1.2.3.4:POST:/login
rl:tb:phone:99999:POST:/otp
rl:tb:key:abcd:GLOBAL
```

Different routes should often have different limits.

---

## 12. End-to-End Flows

### Allow path (token bucket)

```mermaid
sequenceDiagram
    participant C as Client
    participant GW as Gateway
    participant RL as Rate Limiter
    participant R as Redis
    participant API as Service

    C->>GW: Request + user token
    GW->>RL: check(user:42, route)
    RL->>R: atomic token-bucket consume
    R-->>RL: allowed, remaining=72
    RL-->>GW: allow
    GW->>API: forward request
    API-->>C: 200 OK
```

### Deny path

```mermaid
sequenceDiagram
    participant C as Client
    participant GW as Gateway
    participant RL as Rate Limiter
    participant R as Redis

    C->>GW: Request
    GW->>RL: check(...)
    RL->>R: atomic consume
    R-->>RL: denied, retryAfter=15
    RL-->>GW: deny
    GW-->>C: 429 + Retry-After: 15
```

---

## 13. Putting It All Together

```mermaid
flowchart TB
    Clients --> Edge[CDN / WAF coarse limits]
    Edge --> GW[API Gateway]
    GW --> Auth[Auth]
    Auth --> RL[Rate Limiter Library]
    RL --> Redis[(Redis Cluster<br/>distributed counters)]
    RL -->|allow| Services[Backend Services]
    RL -->|deny| R429[429 Too Many Requests]
```

### Suggested design choices

| Area | Choice | Why |
|------|--------|-----|
| Algorithm | Token bucket default | Burst + average rate control |
| Strict routes | Sliding window | Fair hard cap |
| Store | Redis | Fast shared atomic counters |
| Enforcement | Gateway + sensitive service checks | Defense in depth |
| Response | 429 + Retry-After | Good client behavior |

### System design sentence

> "We enforce per-user and per-route limits with a Redis-backed token bucket so all gateway instances share distributed counters atomically; for stricter endpoints we use a sliding window, and breached requests get 429 with Retry-After."

---

## 14. Trade-offs and Edge Cases

| Topic | Handling |
|-------|----------|
| Redis latency spike | Keep scripts tiny; local soft fallback optional |
| Redis outage | Choose fail-open (availability) or fail-closed (safety) by endpoint |
| Clock skew | Prefer Redis server time in Lua where needed |
| Multi-region | Region-local limiters first; global limits are harder |
| Hot keys (celebrity user) | Key split / separate tier / higher capacity carefully |
| Costly endpoints | `cost > 1` tokens per request |
| Login brute force | Stricter IP + account limits together |
| Double counting retries | Idempotent client requests should not bypass intentionally, but count honestly |

### Fail-open vs fail-closed

| Mode | Behavior if Redis down | Use when |
|------|------------------------|----------|
| Fail-open | Allow request | Non-sensitive reads |
| Fail-closed | Deny request | Login/OTP/payment-sensitive routes |

---

## 15. Edge-Cases Checklist

Use this as an interview self-check. Tick each item you explicitly covered.

### Correctness
- [ ] Multi-instance race conditions handled with atomic Redis ops / Lua
- [ ] Fixed-window boundary burst discussed
- [ ] Token refill / sliding window math explained clearly
- [ ] Per-route costs (`cost > 1`) considered for expensive APIs

### Identity and rules
- [ ] Limits by userId / IP / API key / phone chosen correctly per endpoint
- [ ] Login/OTP have stricter policies than feed/read APIs
- [ ] Shared NAT IPs considered when using IP limits
- [ ] Partner tiers / different quotas supported

### Failure modes
- [ ] Redis outage policy chosen (fail-open vs fail-closed)
- [ ] Redis latency spike does not block forever (timeouts)
- [ ] Clock skew addressed (prefer Redis server time)
- [ ] Hot keys (celebrity users) considered

### Client experience
- [ ] Returns `429 Too Many Requests`
- [ ] Includes `Retry-After` or reset metadata
- [ ] Clients advised to back off instead of hammering

### Distributed design
- [ ] Local in-memory counters rejected as global solution
- [ ] Shared distributed counters via Redis explained
- [ ] Multi-region limiting complexity acknowledged

---

## 16. Quick Recap

| Concept | One-line takeaway |
|---------|-------------------|
| Rate limiter | Allow/deny based on request budget |
| Token bucket | Tokens refill over time; great default |
| Sliding window | Fairer than fixed minute buckets |
| Fixed window | Simple but boundary bursts |
| Redis | Shared ultra-fast limiter state |
| Distributed counters | Atomic shared counts across nodes |
| 429 | Standard over-limit response |

### Remember this sentence

> **A production rate limiter is an algorithm (token bucket / sliding window) plus distributed counters in Redis, enforced at the gateway on every request.**

---

## 17. Practice Questions

1. Why are local in-memory counters not enough behind 5 gateway pods?
2. Explain token bucket with a real-life analogy.
3. What boundary problem does fixed window have?
4. When would you choose sliding window over token bucket?
5. Why are Redis Lua scripts / atomic ops important here?
6. What is a distributed counter in this context?
7. Should login limiting fail-open or fail-closed if Redis is down? Why?
8. Design keys for:
   - feed API per user
   - OTP per phone
   - partner API per key

Write answers in your own words.
