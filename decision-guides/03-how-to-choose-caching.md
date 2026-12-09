# How to Choose Caching (CDN vs Redis vs App Cache)

> **Who is this for?** Anyone preparing for system design interviews who gets asked: *"Where will you cache this? Why Redis instead of CDN or in-memory cache?"*
>
> **What you will learn:** A clear framework to pick the right caching layer (Browser, CDN, App/Local memory, Redis/Distributed cache, DB buffer), how layers work together, invalidation choices, interview templates, anti-patterns, and real examples.
>
> **Related:** [Caching](../fundamentals/02-caching.md) · [CDN & Content Delivery](../fundamentals/06-cdn-and-content-delivery.md) · [Redis](../technologies/01-redis.md) · [URL Shortener](../problems/01-url-shortner.md)

---

## Table of Contents

1. [The Interview Question Behind Every Cache Choice](#1-the-interview-question-behind-every-cache-choice)
2. [Clarify Requirements First](#2-clarify-requirements-first)
3. [The Caching Layers Map](#3-the-caching-layers-map)
4. [The Decision Checklist](#4-the-decision-checklist)
5. [Decision Flow](#5-decision-flow)
6. [CDN vs Redis vs App Cache (Deep Comparison)](#6-cdn-vs-redis-vs-app-cache-deep-comparison)
7. [Browser Cache and Database Cache (Where They Fit)](#7-browser-cache-and-database-cache-where-they-fit)
8. [Can One System Use All Layers Together?](#8-can-one-system-use-all-layers-together)
9. [Choosing TTL and Invalidation Strategy](#9-choosing-ttl-and-invalidation-strategy)
10. [Interview Answer Template](#10-interview-answer-template)
11. [Example 1: Ecommerce Product Page](#11-example-1-ecommerce-product-page)
12. [Example 2: Social Media Feed & Profile](#12-example-2-social-media-feed--profile)
13. [Example 3: URL Shortener Redirects](#13-example-3-url-shortener-redirects)
14. [Anti-Patterns Interviewers Catch](#14-anti-patterns-interviewers-catch)
15. [One-Page Cheat Sheet](#15-one-page-cheat-sheet)
16. [Practice Questions](#16-practice-questions)
17. [Quick Recap](#17-quick-recap)

---

## 1. The Interview Question Behind Every Cache Choice

Interviewers do not want you to shout "Add Redis!" at every box on the whiteboard. They want to hear:

> Can you place the right copy of data at the right layer, based on **who reads it, how often it changes, and whether it is public or private**?

Bad answer:

> "I'll put everything in Redis so it is fast."

Good answer:

> "Product images and JS bundles are public and rarely change, so CDN handles them near the user. Product details and user sessions are shared across many app servers, so Redis fits best. Tiny static config like country codes can sit in app memory with a short refresh."

Same interview. Very different signal.

```mermaid
flowchart LR
    Q[Where to cache?] --> A[Public or Private?]
    A --> B[Shared across servers?]
    B --> C[How often does it change?]
    C --> D[Pick the layer]
```

---

## 2. Clarify Requirements First

Before picking a cache layer, ask (or state assumptions):

1. Is this data **public** (same for everyone) or **private/personalized** (different per user)?
2. Is it a **file/media asset** or **structured app data**?
3. Are users **global** or mostly in one region?
4. How many **app servers** run behind the load balancer?
5. How **stale** can the data be (0 seconds, 5 seconds, 10 minutes, 1 day)?
6. What is the **read:write ratio**?
7. How large is the hot dataset (MBs, GBs, TBs)?

If data is write-heavy or must never be stale, caching might cause more bugs than speed.

---

## 3. The Caching Layers Map

Every request travels through layers. Caching closer to the user is faster and saves more backend work.

```mermaid
flowchart LR
    U[User] --> B[1. Browser / Client Cache]
    B --> CDN[2. CDN / Edge Cache]
    CDN --> App[3. App / Local Memory Cache]
    App --> Redis[4. Distributed Cache<br/>Redis / Memcached]
    Redis --> DB[(5. Database + Buffer Pool)]
```

### Real-life analogy: Getting water

| Layer | Real-life analogy |
|-------|-------------------|
| Browser cache | Water bottle in your hand |
| CDN | Corner shop on your street |
| App local cache | Water jug on your office desk |
| Redis | Shared office fridge for the whole floor |
| Database | Municipal water tank |

Closer means faster, but harder to update everywhere at once.

---

## 4. The Decision Checklist

| Question | If YES, lean toward |
|----------|---------------------|
| Static files (images, video, CSS, JS, downloads)? | **CDN** (+ Browser cache) |
| Public API/HTML page identical for all global users? | **CDN** (with short TTL) |
| Shared across many app servers (sessions, hot DB rows, counters)? | **Redis** (Distributed cache) |
| Need TTL, rate limits, leaderboards, locks, or atomic counters? | **Redis** |
| Tiny, almost-static lookup data (feature flags, currency list) read 100k/sec? | **App local cache** (with short TTL) |
| Ultra-low latency (<0.1 ms) where even a Redis network hop is too slow? | **App local cache** (+ Redis as L2) |
| Private money balance / strict seat lock? | **No cache** (read primary DB directly) |

---

## 5. Decision Flow

```mermaid
flowchart TD
    Start[Should we cache this?] --> Q0{Is it read-heavy and<br/>some staleness is okay?}
    Q0 -->|No| NoCache[Do not cache<br/>Read DB directly]
    Q0 -->|Yes| Q1{Public static file or<br/>same response for all users?}

    Q1 -->|Yes| CDN[Use CDN + Browser Cache]
    Q1 -->|No| Q2{Tiny static config or<br/>extreme QPS hot key?}

    Q2 -->|Yes| Local[App Local Cache L1<br/>+ short TTL]
    Q2 -->|No| Redis[Redis Distributed Cache]

    Local --> Optional[Optional: Redis as L2]
```

### Plain English summary

1. **Public files or shared public pages** -> CDN (+ Browser)
2. **Shared backend data across multiple servers** -> Redis
3. **Tiny ultra-hot read-only config** -> App local cache
4. **Strict real-time financial/locking reads** -> Skip cache

---

## 6. CDN vs Redis vs App Cache (Deep Comparison)

| Point | CDN | Redis (Distributed Cache) | App Cache (In-Process RAM) |
|-------|-----|---------------------------|----------------------------|
| Where it lives | Global edge POPs near users | Separate cache cluster near backend | Inside each app server's RAM |
| Latency | Low globally (close to user) | ~1 ms (one local network hop) | Microseconds (no network hop) |
| Shared across app servers? | Yes (global edges) | Yes (single logical view) | No (each server has its own copy) |
| Best data type | Images, videos, JS/CSS, public HTML | User profiles, sessions, hot DB rows, counters | Tiny config, country lists, ultra-hot L1 keys |
| Private user data? | Usually risky / avoid unless signed | Yes (common) | Yes, if scoped carefully |
| Cache invalidation | Hard / slower (purge or versioned URLs) | Easy (`DEL key` / update) | Hard across N servers (each has its own copy) |
| Survives app restart? | Yes | Yes | No (lost on restart) |
| Memory / storage limit | Huge (TB+ files) | Limited by cluster RAM | Limited by each app container's RAM |
| Cost profile | Bandwidth + requests | RAM cost | Uses app server RAM |

### One-line identity for each

- **CDN:** "Move public files closer to users around the world."
- **Redis:** "Shared fast memory for all backend servers."
- **App cache:** "Fastest possible lookup inside one server's own RAM."

---

## 7. Browser Cache and Database Cache (Where They Fit)

### Browser / Mobile Cache

- Lives on the user's device.
- Controlled with `Cache-Control`, `ETag`, and versioned file names (`app.v42.js`).
- **Best for:** logos, fonts, scripts, already-downloaded profile pictures.
- **Limit:** You cannot force-delete it from someone's phone immediately.

### Database Internal Cache (Buffer Pool)

- Postgres, MySQL, and MongoDB already cache hot disk pages in RAM.
- **Good:** Happens automatically.
- **Limit:** Still costs DB CPU, query parsing, and connection slots. Under heavy read load, you still add Redis in front.

---

## 8. Can One System Use All Layers Together?

Yes. Most production systems use **multi-layer caching**.

```mermaid
flowchart TB
    User --> Browser[Browser Cache<br/>static assets]
    Browser --> CDN[CDN<br/>images, videos, JS]
    User --> LB[Load Balancer]
    LB --> App1[App Server 1<br/>L1 local config cache]
    LB --> App2[App Server 2<br/>L1 local config cache]
    App1 --> Redis[(Redis L2<br/>sessions, profiles, hot rows)]
    App2 --> Redis
    App1 --> DB[(Primary DB)]
    App2 --> DB
```

### L1 + L2 caching (App Cache + Redis)

For an extreme hot key (example: a celebrity profile or site config read 50,000 times/sec):

- **L1 (App local cache):** TTL = 5 to 10 seconds. Absorbs massive bursts with zero network cost.
- **L2 (Redis):** TTL = 10 minutes. Shared truth across servers on L1 miss.
- **Origin (DB):** Source of truth on L2 miss.

Use L1 + L2 only when Redis alone is getting hammered by hot keys. Otherwise, Redis alone is simpler and cleaner.

---

## 9. Choosing TTL and Invalidation Strategy

Picking the layer is half the job. The other half is keeping data fresh.

| Layer | Best freshness strategy |
|-------|-------------------------|
| Browser + CDN | Versioned URLs (`hero.v8.jpg`, `app.a1b2c.js`) + long TTL |
| Redis | Cache-aside + TTL + `DEL key` on DB write |
| App local cache | Short TTL (seconds to a few minutes) so stale copies die fast |

### Stale tolerance guide

| Tolerance | Design choice |
|-----------|---------------|
| 0 seconds (must be exact) | Do not cache, or invalidate synchronously from single source |
| Few seconds | App local L1 (short TTL) or Redis + invalidation |
| Few minutes | Redis cache-aside with TTL |
| Hours / days | CDN + Browser cache (with versioned filenames) |

---

## 10. Interview Answer Template

Use this structure when explaining caching:

1. **Identify read-heavy data** (separate public files vs dynamic app data vs strict reads)
2. **Assign each layer** (CDN vs Redis vs App cache vs No cache)
3. **State caching pattern** (usually cache-aside for Redis, pull + versioned URLs for CDN)
4. **Explain invalidation + TTL**
5. **Mention one failure mode** (cache stampede, cold start, or stale private data)

### Template fill-in

> "Static media like **[images/videos]** goes on a **CDN** with versioned URLs for global low latency. Hot backend reads like **[profiles/product details/sessions]** go into **Redis** using cache-aside with a **[TTL]** and explicit invalidation on write. **[Tiny config / extreme hot keys]** can optionally use a short-TTL **app local cache**. Strict paths like **[payments/balance]** bypass cache and read the primary database."

---

## 11. Example 1: Ecommerce Product Page

A single product page mixes multiple kinds of data:

| Piece of page | Cache layer | Why |
|---------------|-------------|-----|
| Product photos | **CDN + Browser** | Large public files, rarely change |
| Product title, description, specs | **Redis** | Read-heavy, shared across app servers, updated occasionally |
| Currency / tax rate table | **App local cache** | Tiny, read on every page, refreshes every few minutes |
| Live stock count during checkout | **No cache (Primary DB)** | Must be exact to avoid overselling |
| User's shopping cart | **Redis** (or DB) | Fast per-user reads/writes across servers |

```mermaid
flowchart TB
    Page[Product Page Request] --> Img[Photos -> CDN]
    Page --> Info[Specs -> Redis]
    Page --> Tax[Tax rules -> App Memory]
    Page --> Stock[Checkout stock -> Primary DB]
```

---

## 12. Example 2: Social Media Feed & Profile

| Piece | Cache layer | Why |
|-------|-------------|-----|
| Reels / post photos | **CDN** | Bandwidth heavy, global users |
| Precomputed home feed page 1 | **Redis** | Per-user fast reads, shared across servers |
| Celebrity profile metadata (extreme hot key) | **App L1 (5s TTL) + Redis L2** | Protects Redis from single hot-key meltdown |
| Blocked-user / privacy check | **DB or carefully invalidated Redis** | Stale privacy data is dangerous |

---

## 13. Example 3: URL Shortener Redirects

| Piece | Cache layer | Why |
|-------|-------------|-----|
| `short_code -> long_url` | **Redis** | 100:1 read-heavy; shared across redirect servers |
| Viral short link (1M clicks/min) | **App L1 (short TTL) + Redis** | Prevents one Redis shard from getting hot |
| Permanent `301` redirect | **CDN / Browser** (careful!) | Fastest, but you lose click tracking and cannot easily update the URL later |
| Flexible `302` redirect | **Redis** (not CDN) | Keeps click counts and expiry checks accurate |

---

## 14. Anti-Patterns Interviewers Catch

| Anti-pattern | Why it hurts | Better choice |
|--------------|--------------|---------------|
| Caching private user data on a public CDN | User A sees User B's account (security incident) | Keep private data in Redis or DB |
| Using app local cache for login sessions behind a load balancer | User hits Server 2 and gets logged out | Use Redis for shared sessions |
| Caching images/videos inside Redis | RAM is expensive and fills up fast | Object storage + CDN |
| Caching payment balance | Double-spend or wrong balance shown | Read primary DB |
| No TTL on cache keys | Stale data lives forever; memory leaks | Always set TTL + eviction policy (LRU) |
| Ignoring cache stampede | Key expires, 10k requests hit DB at once | Jittered TTL, locking, or background refresh |
| Adding L1 + L2 + CDN on day 1 for a tiny app | Unnecessary complexity and stale bugs | Start with DB -> add Redis -> add CDN -> add L1 only if needed |

---

## 15. One-Page Cheat Sheet

```text
Public files (images, video, JS, CSS)    -> CDN + Browser cache
Shared backend data (sessions, DB rows)  -> Redis
Tiny ultra-hot config / L1 hot-key shield -> App local cache (short TTL)
Strict money / inventory / locks         -> No cache (Primary DB)
```

```mermaid
flowchart LR
    Public[Public files] --> CDN[CDN]
    Shared[Shared app data] --> Redis[Redis]
    Hot[Tiny ultra-hot read] --> App[App Local Cache]
    Strict[Strict correctness] --> DB[Primary DB]
```

### One sentence each

- **CDN:** Cache public content near users worldwide.
- **Redis:** Cache shared dynamic data near backend servers.
- **App cache:** Cache tiny, ultra-hot reads inside server RAM with short TTL.

---

## 16. Practice Questions

1. You have 5 app servers behind a load balancer. Why is app local cache a bad choice for user login sessions?
2. Why should product photos go on a CDN instead of Redis?
3. When would you put an app local cache *in front* of Redis?
4. An ecommerce site shows "Only 1 item left!" Should checkout stock come from Redis or the primary DB? Why?
5. How do versioned filenames (`logo.v3.png`) solve CDN cache invalidation?
6. What can go wrong if you cache a personalized `/profile` response on a CDN without careful rules?
7. A site has a list of 195 countries read on every request. Which cache layer fits best and why?

Write answers in your own words.

---

## 17. Quick Recap

| Idea | Takeaway |
|------|----------|
| Browser / CDN | Best for public static assets close to users |
| Redis | Default shared cache for backend services |
| App local cache | Microsecond speed for tiny config or L1 hot-key protection |
| No cache | Right choice for strict financial/locking reads |
| Best interview skill | Match data type, sharing needs, and staleness tolerance to the layer |

### Remember this sentence

> **Put public files on a CDN, shared backend data in Redis, tiny ultra-hot lookups in app memory, and keep strict transactional reads on the primary database.**
