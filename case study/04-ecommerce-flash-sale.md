# System Design Case Study: E-Commerce Flash Sale (Flipkart Big Billion Days / Prime Day)

> **Who is this for?** Beginners learning system design who want to understand how e-commerce platforms survive midnight flash sales without overselling inventory.
>
> **What you will learn:** How to sell **100,000 discounted phones** to **5 million shoppers** at 12:00 AM using **atomic Redis inventory counters**, **sharded hot keys**, **async order processing via Kafka**, **idempotent checkout**, and **graceful degradation**.
>
> **Disclaimer:** This is a **hypothetical learning case study**. Numbers and architecture are educational assumptions, not real Flipkart or Amazon infrastructure.
>
> **Related:** [Caching](../fundamentals/02-caching.md) · [Message Queues](../fundamentals/05-message-queues.md) · [Sync vs Async](../decision-guides/06-sync-vs-async.md) · [Redis](../technologies/01-redis.md) · [PostgreSQL](../technologies/02-postgresql.md) · [Apache Kafka](../technologies/04-kafka.md)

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

At 12:00 AM during a festival sale, a flagship phone goes live at 40% off. There are **100,000 units** in stock, and **5 million shoppers** are tapping "Buy Now" at the exact same second.

Unlike concert tickets (where Seat A12 and Seat B4 are distinct), all 100,000 phones are **identical (fungible) inventory**. That lets us use ultra-fast atomic counters instead of individual row locks.

The three core risks:

1. **Overselling:** Selling 100,500 phones when only 100,000 exist.
2. **Hot-row contention:** 100,000 buyers updating the exact same `sku_id = phone_123` row in SQL at once.
3. **Blast radius:** A flash-sale meltdown must **not** crash normal shopping on the rest of the website.

### What is in scope?

- Static deal page & countdown timer
- Atomic inventory reservation with per-user purchase limit (max 1 unit)
- Async order creation and payment processing
- Returning inventory on payment failure/expiry

### What is out of scope?

- Full product catalog search and recommendations
- Warehouse logistics and courier dispatch

---

### 1.1 Functional Requirements

1. **Browse deal:** Display product details, price, countdown, and "In Stock / Sold Out" status.
2. **Per-user limit:** Each user can buy at most **1 unit** of a flash-sale SKU.
3. **Atomic reservation:** Reserve 1 unit immediately on "Buy Now" without overselling.
4. **Order & payment:** Create an order and allow 10 minutes to complete payment.
5. **Release unpaid stock:** If payment fails or times out, return the unit to available stock.

---

### 1.2 Non-Functional Requirements

| Need | Target | Why |
|------|--------|-----|
| Zero overselling | 100% strict | Overselling forces order cancellations and hurts trust |
| Pre-sale page reads | 1,000,000+ reads/s | 5M shoppers refreshing before midnight |
| Peak "Buy Now" attempts | 100,000+ req/s | Massive spike at 12:00:00 AM |
| Fast rejection when sold out | Under 50 ms | Dropping 4.9M extra requests must be nearly free |
| Fault isolation | Separate cluster | Regular e-commerce checkout stays 100% unaffected |

---

### 1.3 Capacity Estimation

#### Assumptions

- 5,000,000 shoppers on the deal page at 11:59:59 PM
- 100,000 units of `phone_123` available
- 100,000+ "Buy Now" requests in the first 2 seconds
- 4,900,000 losing requests must be rejected quickly once stock hits 0

#### 1) Pre-sale read QPS

```text
5,000,000 users refreshing every 5 seconds = 1,000,000 reads/s (served 100% by CDN)
```

#### 2) Peak write QPS (reservation)

```text
100,000 to 500,000 req/s hitting the Flash Sale API in the first 2-3 seconds
```

#### 3) Order DB write QPS (after Kafka smoothing)

```text
100,000 winning orders drained over 20 seconds = 5,000 PostgreSQL inserts/s (very comfortable!)
```

Key insight:

> **A single PostgreSQL row (`UPDATE inventory SET qty = qty - 1 WHERE sku_id = 123`) serializes on one lock and tops out at a few thousand writes/s.** Moving the inventory gatekeeper to Redis + Kafka decouples the 100k/s spike from PostgreSQL.

---

## Step 2: Design (Basic -> HLD -> LLD)

### 2.1 Basic Design (Start Simple)

```mermaid
flowchart LR
    U[5M Shoppers] --> API[Order API]
    API --> DB[(PostgreSQL<br/>1 hot row: phone_123)]
```

#### Why this fails at 12:00:00 AM
1. 1,000,000 reads/s + 100,000 updates/s all hit the same database row.
2. Row-lock wait queues explode, connection pools saturate, and normal shoppers on other products get 503 errors too.

---

### 2.2 High-Level Design (HLD)

```mermaid
flowchart TB
    Users[5M Shoppers] --> CDN[CDN<br/>Static Deal Page + Countdown]
    Users --> GW[API Gateway + Bot Filter + Rate Limit]

    GW --> FlashSvc[Flash Sale Service<br/>Isolated Cluster + Local SoldOut Flag]
    FlashSvc --> Redis[(Redis Cluster<br/>Atomic Lua Stock + User Set)]
    FlashSvc --> Kafka[(Kafka: flash-orders)]

    Kafka --> OrderWorker[Order Workers]
    OrderWorker --> OrderDB[(PostgreSQL<br/>Orders + Ledger)]
    OrderWorker --> Pay[Payment Service]
    OrderWorker --> Notif[Notification Service]
```

#### Component responsibilities

| Component | Job |
|-----------|-----|
| CDN | Serves static deal page HTML, images, and JS countdown (absorbs 1M reads/s) |
| API Gateway | Rate limits per user/IP, blocks bots, checks auth |
| Flash Sale Service | Isolated cluster; checks local `soldOut` flag, runs Redis Lua script, publishes winning reservations to Kafka |
| Redis Cluster | Holds atomic stock counter(s) and `buyers` set for per-user deduplication |
| Kafka | Buffers 100,000 winning reservations so PostgreSQL writes at a smooth 5,000/s |
| Order Workers + PostgreSQL | Persists durable `PENDING_PAYMENT` orders and handles payment webhooks/expiry |

---

### 2.3 Core Workflows

#### A) Pre-Sale Preparation (11:50 PM)

1. Warm the CDN with the static deal page and product images.
2. Load flash-sale inventory into Redis: `SET stock:phone_123 100000` (or split across 10 shards if extreme TPS is expected).
3. Ensure the Flash Sale Service is pre-scaled in its own isolated cluster (bulkhead pattern).

#### B) Atomic Reservation via Redis Lua Script

```mermaid
sequenceDiagram
    participant U as Shopper
    participant F as Flash Sale Service
    participant R as Redis (Lua)
    participant K as Kafka
    participant W as Order Worker

    U->>F: POST /v1/flash/buy {skuId, userId}
    F->>F: Check local in-memory soldOut flag
    F->>R: EVAL atomic_reserve.lua
    alt Stock > 0 and user has not bought
        R-->>F: 1 (RESERVED)
        F->>K: Publish ReservationCreated
        F-->>U: 202 Accepted {reservationId}
        K->>W: Create PENDING_PAYMENT order in PostgreSQL
    else Stock == 0
        R-->>F: -1 (SOLD_OUT)
        F->>F: Set local soldOut = true (for 5 s)
        F-->>U: 409 Sold Out
    end
```

#### C) Sharded Hot Keys (Scaling Beyond 100k/s)

If one SKU gets 500,000 req/s, split 100,000 units across **10 Redis shards** (10,000 units each):
- `stock:phone_123:0` = 10,000 ... `stock:phone_123:9` = 10,000
- Route each request to `shard = userId % 10`. If that shard hits 0, fall back to a non-empty shard. This multiplies throughput by 10x.

---

### 2.4 Low-Level Design (LLD)

#### 2.4.1 Atomic Redis Lua Script

```lua
-- KEYS[1] = stock:phone_123
-- KEYS[2] = buyers:phone_123 (Set of userIds who reserved)
-- ARGV[1] = userId

if redis.call("SISMEMBER", KEYS[2], ARGV[1]) == 1 then
  return -2 -- ALREADY_BOUGHT
end

local stock = tonumber(redis.call("GET", KEYS[1]) or "0")
if stock <= 0 then
  return -1 -- SOLD_OUT
end

redis.call("DECR", KEYS[1])
redis.call("SADD", KEYS[2], ARGV[1])
return 1 -- RESERVED
```

#### 2.4.2 Representative APIs

**Reserve flash-sale item:**
```http
POST /v1/flash/buy
Authorization: Bearer <user_jwt>

{
  "skuId": "phone_123"
}
```

```json
{
  "reservationId": "res_8812a",
  "status": "PROCESSING",
  "pollUrl": "/v1/flash/reservations/res_8812a"
}
```

#### 2.4.3 Order Table & Expiry Return

```sql
CREATE TABLE flash_orders (
  order_id        UUID PRIMARY KEY,
  reservation_id  UUID UNIQUE NOT NULL,
  user_id         BIGINT NOT NULL,
  sku_id          VARCHAR(64) NOT NULL,
  status          VARCHAR(20) NOT NULL, -- PENDING_PAYMENT, PAID, EXPIRED
  expires_at      TIMESTAMPTZ NOT NULL,
  created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  UNIQUE (user_id, sku_id)              -- DB-level safety net against duplicate buys
);
```

If payment is not completed within 10 minutes, an Expiry Worker marks the order `EXPIRED` and runs `INCR stock:phone_123` + `SREM buyers:phone_123 userId` in Redis so another shopper can buy it.

---

### 2.5 Technology Selection

| Component | Choice | Why |
|-----------|--------|-----|
| Deal page | CDN | Absorbs 1M+ reads/s before midnight |
| Inventory gatekeeper | Redis + Lua | Atomic, microsecond decrements, 100k+ ops/s |
| Order buffer | Apache Kafka | Smooths 100k/s burst into steady 5k/s DB writes |
| Order source of truth | PostgreSQL | Durable orders, unique constraints, payments |

---

## Step 3: Edge Cases, Trade-offs, Bottlenecks

### Critical Scenarios

1. **Crash between Redis decrement and Kafka publish:**
   1 unit is decremented in Redis, but no Kafka message is sent (a "leaked" unit). A **Reconciliation Job** runs every 2 minutes, comparing `buyers:phone_123` in Redis against `flash_orders` in PostgreSQL, and restores any uncreated units.
2. **Stock sells out in 2 seconds, 4.9M users keep clicking:**
   Once Redis returns `SOLD_OUT`, each API server sets a local in-memory flag `soldOut = true` (TTL 5 seconds) so it rejects millions of clicks in <1 ms without even touching Redis.
3. **Redis primary fails mid-sale:**
   Pause the flash sale for 10 seconds, promote replica, reconcile `remaining = 100,000 - COUNT(active orders in PostgreSQL)`, and resume with zero overselling.

### 3.1 Failure Handling & Disaster Recovery

| Failure | Impact | Mitigation |
|---------|--------|------------|
| Redis primary crashes | Potential loss of recent decrements | Reconcile stock from PostgreSQL before reopening |
| Kafka consumer lags | Orders take a few seconds to appear | `202 Accepted` + client polls `/reservations/{id}` |
| Payment gateway slow | High pending orders | Offer multiple payment methods + 10-min expiry |
| Bot farm attacks | Real shoppers lose out | Per-user rate limits, device fingerprinting, CAPTCHA |

### 3.2 Monitoring & Observability

- **Redis:** remaining stock, Lua execution latency, ops/sec
- **Kafka:** consumer lag on `flash-orders`
- **Business:** reservations/sec, payment conversion rate, reconciliation drift (Redis vs PostgreSQL)

### 3.3 Cost Estimation (Rough)

- **CDN (static deal page):** ~$1,000 per sale event
- **Redis Cluster (high-throughput):** ~$600/month
- **Kafka + PostgreSQL + auto-scaled Flash API:** ~$1,500 to $3,000/month

### 3.4 Architecture Trade-offs

| Decision | Benefit | Cost |
|----------|---------|------|
| Redis Lua instead of DB row lock | 100x higher write throughput | Requires reconciliation with PostgreSQL |
| Async order creation (`202 Accepted`) | PostgreSQL never melts | Shopper sees "Processing..." for 1-2 s |
| Local `soldOut` flag on API servers | Zero load on Redis after sell-out | Up to 5 s delay before expired stock becomes visible again |
| Isolated flash-sale cluster | Protects normal e-commerce checkout | Extra infrastructure to operate |

### 3.5 Edge-Cases Checklist

- [ ] One user cannot buy 2 units by double-clicking (Redis Set + DB `UNIQUE(user_id, sku_id)`)
- [ ] Stock never goes negative (checked atomically inside Lua)
- [ ] Unpaid/expired orders return stock to Redis safely
- [ ] Crash between Redis decrement and Kafka publish is healed by reconciliation
- [ ] Product page is served from CDN, not the app database
- [ ] Flash-sale cluster is isolated from regular checkout

---

## Quick Recap

| Concept | One-line takeaway |
|---------|-------------------|
| Hot-row problem | One SQL row cannot take 100k updates/s |
| Redis Lua script | Checks user limit + decrements stock atomically |
| Sharded counters | Splits one hot SKU across multiple Redis shards |
| Kafka buffer | Smooths 100k/s burst into steady PostgreSQL writes |
| Local sold-out flag | Drops millions of extra clicks in <1 ms |

### Remember this sentence

> **Use a CDN for pre-sale reads, Redis Lua scripts for atomic inventory gating, and Kafka to drain winning orders into PostgreSQL at a safe pace.**

---

## Practice Questions

1. Why does `UPDATE inventory SET qty = qty - 1 WHERE sku_id = 123` fail during a 100,000 req/s flash sale?
2. Why do we use a Redis Lua script instead of calling `GET` and `DECR` as two separate commands?
3. What happens if the Flash Sale Service crashes right after Redis decrements stock but before publishing to Kafka?
4. How does splitting 100,000 units into 10 Redis keys (`stock:phone:0` to `stock:phone:9`) help, and what small edge case does it introduce when one shard hits 0?
5. Why should the flash-sale service run in an isolated cluster separate from normal e-commerce checkout?
