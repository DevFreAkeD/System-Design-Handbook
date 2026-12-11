# Problem: Unique ID Generator

> **Who is this for?** Beginners practicing system design problems.
>
> **What you will design:** A service or library that gives every app server the ability to create globally unique IDs for orders, posts, and messages, quickly and without a central bottleneck.
>
> **Core concepts in this problem:** Uniqueness across machines, Snowflake layout, worker ID assignment, clock skew, time-sortable IDs, ticket server alternative.
>
> **Related:** [URL Shortener](01-url-shortner.md) · [Sharding & Partitioning](../fundamentals/07-sharding-and-partitioning.md) · [Availability & Fault Tolerance](../fundamentals/08-availability-and-fault-tolerance.md) · [Databases (SQL vs NoSQL)](../fundamentals/03-databases-sql-vs-nosql.md)

---

## Table of Contents

- [Problem: Unique ID Generator](#problem-unique-id-generator)
  - [Table of Contents](#table-of-contents)
  - [1. Problem Statement](#1-problem-statement)
  - [2. Requirements](#2-requirements)
    - [Functional](#functional)
    - [Non-Functional](#non-functional)
  - [3. Capacity Estimation](#3-capacity-estimation)
  - [4. Approaches Compared](#4-approaches-compared)
  - [5. Snowflake Layout](#5-snowflake-layout)
    - [Worked example](#worked-example)
  - [6. High-Level Design](#6-high-level-design)
  - [7. Core Concept 1: Worker ID Assignment](#7-core-concept-1-worker-id-assignment)
    - [Options](#options)
    - [Lease-based assignment](#lease-based-assignment)
  - [8. Core Concept 2: Clock Skew](#8-core-concept-2-clock-skew)
    - [Safe pseudocode](#safe-pseudocode)
    - [Operational rules](#operational-rules)
  - [9. Core Concept 3: Time-Sortable IDs](#9-core-concept-3-time-sortable-ids)
    - [The trade-off: leakage](#the-trade-off-leakage)
  - [10. Core Concept 4: Ticket Server Alternative](#10-core-concept-4-ticket-server-alternative)
    - [Two ticket servers to avoid one SPOF](#two-ticket-servers-to-avoid-one-spof)
  - [11. Choosing the Right Scheme](#11-choosing-the-right-scheme)
  - [12. End-to-End Flow](#12-end-to-end-flow)
  - [13. Trade-offs](#13-trade-offs)
  - [14. Edge-Cases Checklist](#14-edge-cases-checklist)
    - [Uniqueness](#uniqueness)
    - [Clock](#clock)
    - [Format and clients](#format-and-clients)
    - [Availability](#availability)
    - [Migration and leakage](#migration-and-leakage)
  - [15. Quick Recap](#15-quick-recap)
    - [Remember this sentence](#remember-this-sentence)
  - [16. Practice Questions](#16-practice-questions)

---

## 1. Problem Statement

Design a service that generates **unique IDs** for many kinds of records:

```text
order_id   = 7028173659148288
post_id    = 7028173659148291
message_id = 7028173659148305
```

Requirements in one line:

> Every ID must be unique across the whole system, created fast, and never depend on one central server for every single ID.

```mermaid
flowchart LR
    S1[App server 1] --> ID1[Unique ID]
    S2[App server 2] --> ID2[Unique ID]
    S3[App server 3] --> ID3[Unique ID]
    ID1 --> Store[(Database)]
    ID2 --> Store
    ID3 --> Store
```

---

## 2. Requirements

### Functional

1. Generate a new unique ID on demand
2. Work across many servers and data centers
3. IDs fit in a 64-bit integer (for database indexes)

### Non-Functional

| Need | Why |
|------|-----|
| Uniqueness with zero duplicates | Duplicate order IDs cause data corruption |
| High throughput (10,000+ IDs/s per server) | Busy services generate IDs constantly |
| Low latency (no network call per ID) | ID creation sits on the request path |
| No single point of failure | One ID server outage must not stop the company |
| Roughly time-sortable | Better index locality and easier debugging |
| Not easy to guess | Sequential IDs leak business volume |

---

## 3. Capacity Estimation

Assumptions:

- 1 million IDs per second across the whole fleet
- Each server generates about 10,000 IDs per second
- The system should last at least 50 years

Math for the Snowflake layout (64 bits):

```text
Timestamp: 41 bits of milliseconds
           2^41 ms ≈ 2.2 trillion ms ≈ 69.7 years

Worker ID: 10 bits
           2^10 = 1,024 machines

Sequence:  12 bits
           2^12 = 4,096 IDs per millisecond per machine
           4,096 per ms ≈ 4.1 million IDs/s per machine (theoretical maximum)
```

So 1 million IDs/s needs only a few machines, and the design has lots of headroom.

---

## 4. Approaches Compared

| Approach | How it works | Pros | Cons |
|----------|--------------|------|------|
| DB auto-increment | Database assigns the next number | Simple, ordered | Single DB becomes the bottleneck; hard across shards |
| Ticket server | A central DB hands out ID ranges or sequences | Simple, centralized | Ticket server can be a SPOF unless duplicated |
| UUID v4 | 122 random bits | No coordination at all | Long, random (bad for index locality), not sortable |
| UUID v7 / ULID | Timestamp plus random bits | Time-sortable, no coordination | 128 bits, bigger indexes |
| **Snowflake** | Timestamp plus worker ID plus sequence | 64-bit, sortable, fast, no per-ID network call | Needs worker ID assignment and clock care |

**Default answer for distributed systems:** Snowflake-style IDs.

---

## 5. Snowflake Layout

One 64-bit ID is split into four parts:

```text
+---+----------------------------------------+------------+--------------+
| 1 | 41 bits: ms since custom epoch         | 10 bits:   | 12 bits:     |
|   |                                        | worker ID  | sequence     |
| 0 |                                        |            |              |
+---+----------------------------------------+------------+--------------+
  sign  timestamp                              machine      counter
```

- **Sign bit (1):** kept at 0 so the ID stays positive
- **Timestamp (41):** milliseconds since a custom epoch (for example 2026-01-01)
- **Worker ID (10):** which machine created it
- **Sequence (12):** counter for IDs created in the same millisecond on that machine

### Worked example

Suppose the timestamp is `T` ms since epoch, worker ID is 7, and sequence is 42:

```text
lower 22 bits = (7 << 12) | 42 = 28,672 + 42 = 28,714
ID            = (T << 22) | 28,714
```

Shifting the timestamp by 22 bits makes room for the worker and sequence fields.

---

## 6. High-Level Design

```mermaid
flowchart LR
    Coord[("etcd or ZooKeeper<br/>worker ID leases")] -.->|assign worker ID at startup| A
    Coord -.->|assign worker ID at startup| B
    A["App server A<br/>worker 1"] --> GenA[Local Snowflake generator]
    B["App server B<br/>worker 2"] --> GenB[Local Snowflake generator]
    GenA --> IdA[64-bit unique ID]
    GenB --> IdB[64-bit unique ID]
```

Key design choice:

> Each app server generates IDs **locally in memory**. The only network calls happen at startup (get a worker ID) and occasionally (renew the lease).

This removes the central bottleneck entirely.

---

## 7. Core Concept 1: Worker ID Assignment

Every running generator needs a **unique 10-bit worker ID** at the same time.

### Options

| Method | Risk |
|--------|------|
| Manual config file | Human error creates duplicates |
| Hash of IP address | Two machines can collide; containers share IPs |
| Kubernetes pod ordinal | Works well, but needs stable pod naming |
| etcd or ZooKeeper lease | Automatic, self-cleaning when a machine dies |

### Lease-based assignment

1. Server starts and registers an ephemeral key, for example `workers/` plus the first free slot.
2. It receives worker ID 7 and keeps a lease alive with heartbeats.
3. If the server dies, the lease expires and worker ID 7 returns to the pool.

Important:

> A worker ID must never be handed to a new process while the old process could still generate IDs. The lease TTL must be longer than the time a machine could keep running while disconnected.

---

## 8. Core Concept 2: Clock Skew

Snowflake depends on the **clock**. The most dangerous scenario is the clock moving **backwards** (for example, after an NTP correction).

```text
Last ID issued at:  12:00:00.500
Clock moves back to 12:00:00.200
New ID at ms 200 with sequence reset to 0 could repeat an old ID
```

### Safe pseudocode

```text
on generate():
  now = current time in ms
  if now < lastTimestamp:
      if lastTimestamp - now <= 5:
          sleep until lastTimestamp        (small backward jump: wait it out)
      else:
          fail fast and raise an alert     (large jump: do not issue IDs)
  if now == lastTimestamp:
      sequence = (sequence + 1) mod 4096
      if sequence == 0:
          wait for the next millisecond    (more than 4096 IDs this ms)
  else:
      sequence = 0
  lastTimestamp = now
  return ((now - EPOCH) << 22) | (workerId << 12) | sequence
```

```mermaid
flowchart TD
    Start[Generate ID] --> Now[Read clock]
    Now --> Back{Clock moved backwards?}
    Back -->|Small jump, 5 ms or less| Wait[Wait until caught up]
    Back -->|Large jump| Fail[Fail fast and alert]
    Back -->|No| Same{Same millisecond as last ID?}
    Same -->|Yes| Seq[Increment sequence]
    Seq --> Full{Sequence overflowed?}
    Full -->|Yes| NextMs[Wait for next millisecond]
    Full -->|No| Emit[Emit ID]
    Same -->|No| Reset[Reset sequence to 0]
    Reset --> Emit
    Wait --> Now
```

### Operational rules

- Monitor clock sync on every machine
- Prefer slewing (gradual correction) over stepping the clock
- Choose an epoch recently, so the 41-bit timestamp lasts decades

---

## 9. Core Concept 3: Time-Sortable IDs

Snowflake IDs grow roughly with time. This brings benefits:

| Benefit | Why it matters |
|---------|----------------|
| Index locality | New rows append near each other in B-trees |
| Pagination by ID | `WHERE id < last_seen` works like a timeline |
| Debugging | Sorting IDs sorts by creation time |
| Sharding | Can route by time ranges when needed |

### The trade-off: leakage

Snowflake IDs reveal:

- Approximately when the record was created
- Which worker created it
- Roughly how many records were created (volume)

If volume must stay private, use a random-looking ID (UUID v4) or encode a Snowflake ID with an extra mapping layer.

---

## 10. Core Concept 4: Ticket Server Alternative

A **ticket server** is a small central database used only for IDs.

```text
CREATE TABLE tickets (
  id BIGINT AUTO_INCREMENT PRIMARY KEY,
  stub CHAR(1) NOT NULL UNIQUE
);

-- each request: REPLACE INTO tickets (stub) VALUES ('a'); return LAST_INSERT_ID()
```

### Two ticket servers to avoid one SPOF

- Server A hands out odd IDs (1, 3, 5, ...) using `auto_increment_increment = 2, offset = 1`
- Server B hands out even IDs (2, 4, 6, ...) using offset 2

Each server stays simple, and if one is down, the other still serves IDs (with a different parity).

**Good for:** small to medium systems that want simple sequential numbers.  
**Limit:** every ID still needs a database round trip, which becomes a bottleneck at large scale.

---

## 11. Choosing the Right Scheme

```mermaid
flowchart TD
    Start[Need unique IDs] --> Q1{Single database,<br/>moderate volume?}
    Q1 -->|Yes| DBSeq[DB auto-increment]
    Q1 -->|No| Q2{Need numeric 64-bit and<br/>time-sortable?}
    Q2 -->|Yes| Snow[Snowflake]
    Q2 -->|No| Q3{Need no coordination at all<br/>and IDs can be long?}
    Q3 -->|Yes| UUID[UUID v4]
    Q3 -->|Sortable, string is fine| ULID[UUID v7 or ULID]
```

| Situation | Choice |
|-----------|--------|
| Small app, one database | DB auto-increment |
| Several services, want simple sequential IDs | Ticket server pair |
| Large distributed system, numeric IDs, sortable | Snowflake |
| Need unguessable, no coordination | UUID v4 |
| Sortable string IDs, JavaScript-friendly | UUID v7 or ULID |

---

## 12. End-to-End Flow

```mermaid
sequenceDiagram
    participant App as App server
    participant Coord as etcd
    participant Gen as Local generator
    participant DB as Order DB

    App->>Coord: Start: request worker ID lease
    Coord-->>App: worker ID 7 (lease TTL 30 s)
    loop every 10 seconds
        App->>Coord: Renew lease
    end
    App->>Gen: Create order
    Gen-->>App: ID 7028173659148288
    App->>DB: INSERT order with ID
```

Notice that the order creation path never waits on the coordinator for each ID.

---

## 13. Trade-offs

| Decision | Benefit | Cost |
|----------|---------|------|
| Snowflake (local generation) | Very fast, no per-ID network call | Needs clocks and worker IDs managed |
| Time-sortable IDs | Good index locality and pagination | Reveals creation time and volume |
| 64-bit numeric IDs | Compact, works in SQL BIGINT | JavaScript precision issues (see checklist) |
| Ticket server | Simple and sequential | Round trip per ID, needs HA pair |
| UUID v4 | No coordination | Random inserts hurt index performance |

---

## 14. Edge-Cases Checklist

Use this as an interview self-check. Tick each item you explicitly covered.

### Uniqueness
- [ ] Two running processes never hold the same worker ID at the same time
- [ ] Worker ID lease expiry and restart are handled safely
- [ ] Sequence overflow inside one millisecond is handled (wait for next ms)
- [ ] Clock moving backwards is detected and handled

### Clock
- [ ] NTP or clock sync is monitored on every machine
- [ ] Small backward jumps are waited out
- [ ] Large backward jumps fail fast and raise an alert
- [ ] Epoch chosen recently to extend the lifetime of the 41-bit timestamp

### Format and clients
- [ ] JavaScript precision: IDs above 2^53 - 1 are sent as strings in JSON
- [ ] APIs return IDs as strings to avoid silent rounding in browsers
- [ ] Database column is BIGINT (signed) or the sign bit is kept at 0
- [ ] Sorting by string IDs gives the same order as numeric sorting (fixed width)

### Availability
- [ ] ID generation does not need a network call per ID
- [ ] Coordinator outage only blocks new workers from starting, not running generators
- [ ] Ticket server pair (if used) avoids a single point of failure

### Migration and leakage
- [ ] Mixing old auto-increment IDs with new Snowflake IDs is handled
- [ ] Business volume leakage is considered (order counts exposed through IDs)
- [ ] Index performance is compared against random UUID v4 for large tables

---

## 15. Quick Recap

| Concept | One-line takeaway |
|---------|-------------------|
| Snowflake | 64-bit ID = timestamp + worker ID + sequence |
| Worker ID | Unique machine number, assigned by a lease |
| Sequence | Counter inside one millisecond on one machine |
| Clock skew | Backward clock jumps can create duplicates |
| Time-sortable | Good for indexes and pagination, but leaks timing |
| Ticket server | Simple central sequence, needs HA pair |
| UUID v4 | No coordination, but random and unsorted |

### Remember this sentence

> **Generate IDs locally from time, machine, and a counter, and guard the clock and the worker ID so no two machines ever produce the same number.**

---

## 16. Practice Questions

1. Why is "one database auto-increment for every ID" a bottleneck at scale?
2. How many bits does each part of a Snowflake ID use, and what is the total?
3. Why does the Snowflake design allow about 4,096 IDs per millisecond per machine?
4. What goes wrong if the clock moves backwards and the sequence restarts at 0?
5. Why should a worker ID lease expire only after the old process is definitely dead?
6. Why must a 64-bit ID be sent as a string to a JavaScript browser?
7. Give one case where UUID v4 is the better choice, even though it is random.

Write answers in your own words.
