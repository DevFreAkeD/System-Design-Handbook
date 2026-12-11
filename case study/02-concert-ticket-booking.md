# System Design Case Study: Concert Ticket Booking (BookMyShow / Ticketmaster)

> **Who is this for?** Beginners learning system design who want to see a full interview-style case study from start to finish.
>
> **What you will learn:** How to design a concert ticket booking platform where **2 million fans** rush to buy **50,000 seats** at the exact same second, using a **virtual waiting room**, **temporary seat holds**, **strict concurrency control**, and **idempotent payments** without double-booking a single seat.
>
> **Disclaimer:** This is a **hypothetical learning case study**. Numbers and architecture are educational assumptions, not real BookMyShow or Ticketmaster infrastructure.
>
> **Related:** [Databases (SQL vs NoSQL)](../fundamentals/03-databases-sql-vs-nosql.md) · [CAP Theorem & Consistency](../fundamentals/04-cap-theorem-and-consistency.md) · [API Gateway & Rate Limiting](../fundamentals/09-api-gateway-and-rate-limiting.md) · [Redis](../technologies/01-redis.md) · [PostgreSQL](../technologies/02-postgresql.md) · [Apache Kafka](../technologies/04-kafka.md)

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

A global pop star announces a single stadium concert in Mumbai with **50,000 seats**. Tickets go live on Sunday at **12:00 PM**.

At 11:59:59, **2 million fans** have the app open and are tapping "Book Now". Within 5 minutes, all 50,000 seats will be sold out.

Normal days on a ticketing site are quiet. On-sale drops are the opposite: **extreme contention** on a tiny, fixed inventory:

- Two fans click Seat A12 at the exact same millisecond. Only **one** can get it.
- A fan locks Seat A12, starts entering their UPI PIN, and their phone dies. That seat must return to the pool automatically after 10 minutes.
- Scalper bots try to grab 10,000 seats in seconds.

### What is in scope?

- Event browsing and interactive seat map viewing
- Virtual waiting room for high-demand ticket drops
- Temporary seat holds (10-minute checkout window)
- Payment confirmation and QR ticket generation
- Automatic expiry of unpaid holds

### What is out of scope?

- Ticket resale / secondary marketplace
- Dynamic surge pricing algorithms
- Full venue seating-chart editor for organizers

---

### 1.1 Functional Requirements

1. **Browse events and seat maps:** Users view event details, price tiers, and which seats are `AVAILABLE`, `HELD`, or `BOOKED`.
2. **Virtual waiting room:** During high-demand drops, users wait in a fair queue and are admitted in controlled batches.
3. **Select and hold seats:** An admitted user selects up to 4 seats and holds them exclusively for **10 minutes**.
4. **Pay and confirm:** User pays via an external payment gateway (UPI, card, wallet). On success, seats become `BOOKED` and a signed QR ticket is issued.
5. **Auto-release expired holds:** If payment is not completed within 10 minutes, held seats automatically become `AVAILABLE` again.

---

### 1.2 Non-Functional Requirements

| Need | Target | Why |
|------|--------|-----|
| Zero double-booking | 100% strict (ACID) | Selling one seat twice ruins trust and causes legal/refund nightmares |
| High read throughput | 500,000+ seat-map reads/s | Millions of fans refresh the seat map |
| Controlled write throughput | 5,000+ seat-lock attempts/s | Admitted users race for the best seats |
| Low lock latency | Under 300 ms (p95) | Checkout must feel snappy |
| Fairness & bot protection | Queue + per-user limits | Stops bots from hoarding inventory |
| High availability | 99.95%+ | Downtime at 12:00 PM loses millions in revenue |

**Consistency note:**
- **Seat map display** can be **eventually consistent** (1 to 2 seconds stale is fine).
- **Seat locking and booking** must be **strongly consistent** (zero double-booking).

---

### 1.3 Capacity Estimation

#### Assumptions

- 2,000,000 concurrent fans at 12:00 PM
- 50,000 total seats in the stadium
- Average 2 seats per booking = **25,000 total bookings** for the whole event
- Waiting room admits **5,000 users/minute** (~83 users/second) into the booking flow
- Seat map payload (compressed JSON of 50,000 seat statuses): ~100 KB per stadium (or ~5 KB per section)

#### 1) Peak read QPS (without waiting room)

```text
2,000,000 users polling every 5 seconds = 400,000 reads/s
```

With the waiting room, only ~15,000 active users are inside the seat map at once, plus ~2M users polling a lightweight queue-position endpoint (cached at CDN/Redis).

#### 2) Peak write QPS (seat holds)

```text
5,000 admitted users/min, each trying 2-3 seat selections = ~250 to 500 hold writes/s
Burst peak (multiple events at once) = ~5,000 hold writes/s
```

#### 3) Storage

```text
50,000 seats x 200 bytes = 10 MB per stadium event!
25,000 bookings x 1 KB   = 25 MB per stadium event
Even across 10,000 events/year: < 500 GB total (fits easily in PostgreSQL)
```

Key insight:

> **Storage is tiny (10 MB per concert!). The real problem is concurrency and traffic spikes, not data size.**

---

## Step 2: Design (Basic -> HLD -> LLD)

### 2.1 Basic Design (Start Simple)

```mermaid
flowchart LR
    U[2M Fans] --> API[Booking API]
    API --> DB[(PostgreSQL)]
    API --> Pay[Payment Gateway]
```

#### What this naive design does
Every user queries `SELECT * FROM event_seats WHERE event_id = 901`, picks a seat, and the API opens a DB transaction, calls the payment gateway, and commits.

#### Why this fails at 12:00 PM
1. **Read meltdown:** 400,000 reads/s hit PostgreSQL directly and max out CPU.
2. **Connection exhaustion:** Payment gateways take 2 to 5 seconds. Holding a PostgreSQL transaction open during an external HTTP call exhausts the connection pool in under 1 second.
3. **Lock storms:** Thousands of users try to lock the same front-row seats at once, causing deadlocks and timeouts.

---

### 2.2 High-Level Design (HLD)

```mermaid
flowchart TB
    Users[2M Fans] --> CDN[CDN<br/>Event Pages + Static Venue SVG]
    Users --> Edge[API Gateway + Bot Filter + Rate Limit]

    Edge --> WR[Virtual Waiting Room<br/>Redis Queue + Signed Admission Token]
    WR -->|Admitted users only| BookSvc[Booking Service]

    BookSvc --> MapCache[(Redis Seat Map Cache)]
    BookSvc --> DB[(PostgreSQL<br/>Source of Truth)]
    BookSvc --> Pay[Payment Gateway]

    BookSvc --> Kafka[(Kafka: booking-events)]
    Kafka --> TicketSvc[Ticket & QR Service]
    Kafka --> Notif[Email / SMS / WhatsApp]
    Kafka --> MapSync[Seat Map Cache Updater]
    MapSync --> MapCache
```

#### Component responsibilities

| Component | Job |
|-----------|-----|
| CDN | Serves static event info, venue SVG layouts, and waiting room HTML |
| API Gateway | Rate limiting, CAPTCHA/bot filtering, JWT verification |
| Virtual Waiting Room | Queues 2M users in Redis and issues short-lived signed admission tokens at a safe rate |
| Redis Seat Map Cache | Serves seat availability (`AVAILABLE/HELD/BOOKED`) at 100k+ reads/s |
| Booking Service | Validates admission token, locks seats atomically in PostgreSQL, initiates payment |
| PostgreSQL | Source of truth for `event_seats` and `bookings` with ACID row locks |
| Kafka | Decouples QR generation, notifications, and seat-map cache updates |

---

### 2.3 Core Workflows

#### A) Virtual Waiting Room Workflow

1. Before 12:00 PM, fans enter the waiting room and receive a random/FIFO queue position stored in Redis (`ZADD queue:event_901 <timestamp> <user_id>`).
2. At 12:00 PM, an **Admission Controller** monitors Booking DB latency and pops batches of users (for example, 5,000/min).
3. Admitted users receive a **signed JWT admission token** valid for 10 minutes.
4. Every call to `POST /v1/bookings/hold` requires this token. Users who try to bypass the waiting room get `403 Forbidden`.

#### B) Two-Phase Seat Hold & Payment Workflow

Never hold a database transaction open while waiting for payment. Split it into **Hold** (fast DB transaction) and **Pay** (external call + webhook):

```mermaid
sequenceDiagram
    participant U as Fan
    participant B as Booking Service
    participant DB as PostgreSQL
    participant P as Payment Gateway
    participant K as Kafka

    U->>B: POST /v1/bookings/hold [A12, A13] + admission_token
    B->>DB: BEGIN + SELECT ... ORDER BY seat_id FOR UPDATE
    DB-->>B: Rows locked (status = HELD, hold_until = now + 10m)
    B->>DB: INSERT booking (PENDING) + COMMIT
    B-->>U: 201 Hold Created (booking_id, expires_at)

    U->>P: Complete UPI / Card payment (outside DB lock)
    P-->>B: Webhook: payment_succeeded (idempotency_key)
    B->>DB: BEGIN + UPDATE booking = CONFIRMED, seats = BOOKED + COMMIT
    B->>K: Publish BookingConfirmed
    K-->>U: Send QR Ticket via Email / App
```

#### C) Automatic Hold Expiry Workflow

What if the fan closes their browser without paying?

1. Every `HELD` seat stores `hold_until = NOW() + INTERVAL '10 minutes'`.
2. **Read-time check (instant):** The seat-hold SQL treats `status = 'HELD' AND hold_until < NOW()` as `AVAILABLE`, so a seat is immediately reusable the exact second it expires.
3. **Background Sweeper (every 15 seconds):** Cleans up expired rows (`UPDATE event_seats SET status = 'AVAILABLE', booking_id = NULL WHERE status = 'HELD' AND hold_until < NOW()`) and marks the booking `EXPIRED`, then updates the Redis seat-map cache.

---

### 2.4 Low-Level Design (LLD)

#### 2.4.1 Data Models (PostgreSQL)

```sql
CREATE TABLE event_seats (
  event_id     BIGINT NOT NULL,
  seat_id      VARCHAR(20) NOT NULL,
  section      VARCHAR(30) NOT NULL,
  price_paise  INT NOT NULL,
  status       VARCHAR(15) NOT NULL, -- AVAILABLE, HELD, BOOKED
  booking_id   UUID,
  hold_until   TIMESTAMPTZ,
  PRIMARY KEY (event_id, seat_id)
);

CREATE INDEX idx_event_seats_expiry
  ON event_seats (event_id, hold_until)
  WHERE status = 'HELD';

CREATE TABLE bookings (
  booking_id       UUID PRIMARY KEY,
  user_id          BIGINT NOT NULL,
  event_id         BIGINT NOT NULL,
  status           VARCHAR(15) NOT NULL, -- PENDING, CONFIRMED, EXPIRED, CANCELLED, REFUNDED
  amount_paise     INT NOT NULL,
  idempotency_key  VARCHAR(64) UNIQUE NOT NULL,
  created_at       TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  expires_at       TIMESTAMPTZ NOT NULL
);
```

#### 2.4.2 Atomic Seat Hold Query (Deadlock-Free)

```sql
BEGIN;

SELECT seat_id
FROM event_seats
WHERE event_id = $1
  AND seat_id = ANY($2)
  AND (status = 'AVAILABLE' OR (status = 'HELD' AND hold_until < NOW()))
ORDER BY seat_id   -- Always lock in sorted order to prevent deadlocks!
FOR UPDATE;

-- Application checks: returned row count == requested seat count
-- If fewer rows returned: ROLLBACK and return 409 Conflict ("Seat already taken")

UPDATE event_seats
SET status = 'HELD', booking_id = $3, hold_until = NOW() + INTERVAL '10 minutes'
WHERE event_id = $1 AND seat_id = ANY($2);

INSERT INTO bookings (booking_id, user_id, event_id, status, amount_paise, idempotency_key, expires_at)
VALUES ($3, $4, $1, 'PENDING', $5, $6, NOW() + INTERVAL '10 minutes');

COMMIT;
```

**Why `ORDER BY seat_id` matters:**
If User 1 locks `A12` then `A13`, and User 2 locks `A13` then `A12`, both wait forever (deadlock). Sorting seat IDs guarantees every transaction acquires locks in the exact same order.

#### 2.4.3 Representative APIs

**Hold seats:**
```http
POST /v1/bookings/hold
Authorization: Bearer <user_jwt>
X-Admission-Token: <waiting_room_jwt>
Idempotency-Key: req_99f1a2

{
  "eventId": 901,
  "seatIds": ["A12", "A13"]
}
```

```json
{
  "bookingId": "b_7f82a1",
  "status": "PENDING",
  "amountPaise": 1200000,
  "expiresAt": "2026-12-10T12:12:00Z"
}
```

**Get section seat map (cached in Redis):**
```http
GET /v1/events/901/sections/NORTH-1/seats
```

#### 2.4.4 Caching & Scaling Strategy

- **Venue SVG & event details:** Cached on CDN (`Cache-Control: public, max-age=3600`).
- **Section seat map:** Stored in Redis as a Hash (`HGETALL seatmap:901:NORTH-1`), updated asynchronously via Kafka whenever seats are held, booked, or expired.
- **Database scaling:** Partition `event_seats` by `event_id` so multiple mega-concerts on the same day live on separate shards.

---

### 2.5 Technology Selection

| Component | Choice | Why |
|-----------|--------|-----|
| Source of truth | PostgreSQL | ACID transactions, `SELECT ... FOR UPDATE`, zero double-booking |
| Waiting room & seat map cache | Redis | Fast sorted sets for queues, absorbs 100k+ reads/s |
| Event bus | Apache Kafka | Decouples QR generation, emails, and cache updates |
| Static assets | CDN | Offloads event pages and venue graphics |

---

## Step 3: Edge Cases, Trade-offs, Bottlenecks

### Critical Scenarios

1. **Late payment webhook (arrives at 10m 05s):**
   The 10-minute hold expired and another fan bought Seat A12. On webhook receipt, we check `bookings.status` inside a transaction. If the booking is `EXPIRED` and the seat is already taken, we **do not** double-book; we trigger an **automatic full refund** and notify the user. (Pro tip: give a hidden 60-second grace buffer in the sweeper so payments at 9m 59s succeed cleanly.)
2. **Duplicate payment webhook:**
   Payment gateways retry webhooks on network glitches. Checking `idempotency_key` / `status == 'CONFIRMED'` ensures we return `200 OK` without issuing duplicate tickets.
3. **Scalper bots hoarding holds:**
   Enforce max 4 seats per user/phone number, require CAPTCHA before entering the waiting room, and rate-limit hold attempts per account.

### 3.1 Failure Handling & Disaster Recovery

| Failure | Impact | Mitigation |
|---------|--------|------------|
| Redis seat-map cache down | Users see stale or missing map | Fall back to PostgreSQL read replicas with strict rate limiting |
| Payment gateway slow or down | Checkout stalls | Circuit breaker + fallback to secondary payment gateway |
| Booking DB primary fails | Writes pause briefly | Multi-AZ synchronous standby promotes in <30 s; waiting room pauses admissions automatically |
| Kafka lag spikes | Delayed QR emails | Users can still view their confirmed booking directly from PostgreSQL in the app |

### 3.2 Monitoring & Observability

- **Waiting room:** queue depth, admission rate/min, invalid token attempts
- **Database:** p99 hold transaction latency, lock wait time, deadlock count (target: 0)
- **Business:** holds/sec, hold-to-paid conversion %, expired holds, late-payment auto-refunds

### 3.3 Cost Estimation (Rough)

- **PostgreSQL (Multi-AZ high-CPU instance):** ~$1,500/month
- **Redis Cluster (waiting room + seat maps):** ~$800/month
- **CDN + WAF / Bot Protection:** ~$2,000 to $5,000 per mega-drop
- **App servers (auto-scaled for 2-hour drop):** ~$500 per event

### 3.4 Architecture Trade-offs

| Decision | Benefit | Cost |
|----------|---------|------|
| Virtual waiting room | Protects DB, fair queue | Fans wait before seeing the seat map |
| 1-2 s stale Redis seat map | Handles 500k+ reads/s cheaply | A green seat may return `409 Conflict` on click |
| Pessimistic DB row locks | Zero double-booking, simple code | Lower raw write TPS than in-memory locks |
| 10-minute hold window | Enough time for UPI/OTP | Temporarily hides seats from other buyers |

### 3.5 Edge-Cases Checklist

- [ ] Two fans click Seat A12 at the same millisecond (only one succeeds)
- [ ] Multi-seat lock uses `ORDER BY seat_id` to eliminate deadlocks
- [ ] Hidden 60-second grace buffer before sweeper releases holds, plus auto-refund if payment still arrives late
- [ ] Duplicate payment webhook is idempotent
- [ ] Direct calls to `/bookings/hold` without a valid waiting-room token are rejected
- [ ] Per-user seat cap (max 4) and bot protection prevent hold hoarding

---

## Quick Recap

| Concept | One-line takeaway |
|---------|-------------------|
| Waiting room | Turns a 2M-fan spike into a steady stream |
| Cached seat map | Absorbs massive reads; DB enforces truth on write |
| Two-phase hold | Lock seat with a TTL, pay outside the DB transaction |
| Sorted row locks | Eliminates deadlocks on multi-seat bookings |
| Idempotent webhooks | Safe against retries and late payments |

### Remember this sentence

> **Protect the database with a waiting room and cached seat maps, then let PostgreSQL row locks guarantee that each seat is sold at most once.**

---

## Practice Questions

1. Why should you never keep a PostgreSQL transaction open while waiting for the payment gateway?
2. Why does `ORDER BY seat_id` before `SELECT ... FOR UPDATE` prevent deadlocks?
3. What happens if a user's UPI payment succeeds at 10 minutes and 5 seconds, right after their 10-minute hold expired?
4. Why is it okay for the seat map cache to be 1 to 2 seconds stale, while the seat-lock API must be strongly consistent?
5. How would you stop a scalper bot from holding 500 seats for 10 minutes without paying?
