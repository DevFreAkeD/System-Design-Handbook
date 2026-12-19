# Problem: Distributed Key-Value Store

> **Who is this for?** Beginners practicing system design problems.
>
> **What you will design:** A Dynamo-style distributed key-value store: `put(key, value)` and `get(key)` across many nodes, with replication, consistent hashing, and tunable quorum consistency.
>
> **Core concepts in this problem:** Consistent hashing and virtual nodes, replication factor, quorum (R/W/N), hinted handoff, anti-entropy, CAP trade-offs, versioning / vector clocks.
>
> **Related:** [CAP Theorem & Consistency](../fundamentals/04-cap-theorem-and-consistency.md) · [Sharding & Partitioning](../fundamentals/07-sharding-and-partitioning.md) · [Cassandra](../technologies/07-cassandra.md) · [Availability & Fault Tolerance](../fundamentals/08-availability-and-fault-tolerance.md) · [How to Choose Consistency](../decision-guides/04-how-to-choose-consistency.md)

---

## Table of Contents

- [Problem: Distributed Key-Value Store](#problem-distributed-key-value-store)
  - [Table of Contents](#table-of-contents)
  - [1. Problem Statement](#1-problem-statement)
  - [2. Requirements](#2-requirements)
    - [Functional](#functional)
    - [Non-Functional](#non-functional)
    - [Out of scope for v1](#out-of-scope-for-v1)
  - [3. Capacity Estimation](#3-capacity-estimation)
  - [4. APIs](#4-apis)
  - [5. High-Level Design](#5-high-level-design)
  - [6. Core Concept 1: Consistent Hashing](#6-core-concept-1-consistent-hashing)
    - [Virtual nodes (vnodes)](#virtual-nodes-vnodes)
  - [7. Core Concept 2: Replication](#7-core-concept-2-replication)
  - [8. Core Concept 3: Quorum (R, W, N)](#8-core-concept-3-quorum-r-w-n)
  - [9. Core Concept 4: Versioning and Conflicts](#9-core-concept-4-versioning-and-conflicts)
    - [Options](#options)
  - [10. Core Concept 5: Failure Recovery](#10-core-concept-5-failure-recovery)
  - [11. Data Model and Node Internals](#11-data-model-and-node-internals)
  - [12. End-to-End Flows](#12-end-to-end-flows)
    - [Put with N=3, W=2](#put-with-n3-w2)
    - [Get with R=2](#get-with-r2)
  - [13. Putting It All Together](#13-putting-it-all-together)
    - [System design sentence](#system-design-sentence)
  - [14. Trade-offs](#14-trade-offs)
  - [15. Edge-Cases Checklist](#15-edge-cases-checklist)
    - [Placement](#placement)
    - [Consistency](#consistency)
    - [Failures](#failures)
    - [Ops](#ops)
  - [16. Quick Recap](#16-quick-recap)
    - [Remember this sentence](#remember-this-sentence)
  - [17. Practice Questions](#17-practice-questions)

---

## 1. Problem Statement

Design a distributed KV store like Dynamo / Cassandra / Riak:

```text
put("user:42", "{...}")
get("user:42") -> "{...}"
```

Goals: scale horizontally, survive node failures, keep latency low.

```mermaid
flowchart LR
    Client --> Coord[Coordinator node]
    Coord --> N1[Node A]
    Coord --> N2[Node B]
    Coord --> N3[Node C]
```

---

## 2. Requirements

### Functional

1. `put(key, value)` and `get(key)`
2. Optional `delete(key)`
3. Configurable replication factor N
4. Tunable consistency per request (optional)

### Non-Functional

| Need | Why |
|------|-----|
| Horizontal scale | Add nodes as data grows |
| High availability | Reads/writes during failures |
| Low latency | Single-digit ms for small values |
| Bounded inconsistency window | Eventual consistency with repair |
| No single leader SPOF (Dynamo-style) | Survive any one node |

### Out of scope for v1

- Secondary indexes and complex queries
- Multi-key ACID transactions

---

## 3. Capacity Estimation

Assumptions:

- 100 million keys, average value 1 KB
- Replication factor N = 3
- 10,000 reads/s, 2,000 writes/s

```text
Raw data:   100M x 1 KB = 100 GB
With N=3:   300 GB (+ indexes / overhead ≈ 0.5-1 TB comfortable cluster)
```

Key insight:

> **Partitioning and replication dominate the design.** Local storage engines (LSM / hashmap) are secondary in an interview.

---

## 4. APIs

```http
PUT /v1/kv/{key}
Content-Type: application/octet-stream

<value bytes>

GET /v1/kv/{key}
-> 200 + value + version metadata

DELETE /v1/kv/{key}
```

Optional headers: `X-Consistency: quorum | one | all`

---

## 5. High-Level Design

```mermaid
flowchart TB
    Client --> Any[Any node can be coordinator]
    Any --> Ring[Consistent hash ring]
    Ring --> P1[Primary replica]
    Ring --> P2[Replica 2]
    Ring --> P3[Replica 3]
    P1 --> Disk[(Local SSTables / commit log)]
    P2 --> Disk2[(Local store)]
    P3 --> Disk3[(Local store)]
```

Client can send a request to any node. That node becomes **coordinator**, finds responsible replicas on the ring, and collects quorum responses.

---

## 6. Core Concept 1: Consistent Hashing

Hash both nodes and keys onto a ring (for example 0..2^128).

- Key `K` maps to the first node clockwise from `hash(K)`
- Adding/removing a node only moves nearby keys (not the whole dataset)

### Virtual nodes (vnodes)

Each physical server owns many virtual positions on the ring. Benefits:

- Better load balance
- Smoother rebalance when a node joins
- Heterogeneous hardware (big box gets more vnodes)

```mermaid
flowchart LR
    K[hash key] --> R[Ring]
    R --> V1[vnode A1]
    R --> V2[vnode B3]
    R --> V3[vnode C2]
```

---

## 7. Core Concept 2: Replication

Replication factor **N** = number of copies.

Walk clockwise from the primary and pick the next **N-1** distinct physical nodes (skip vnodes on the same machine if possible). Preference list example:

```text
key "user:42" -> nodes [A, B, C]
```

Writes go to those N nodes. Reads may contact one or more depending on quorum.

---

## 8. Core Concept 3: Quorum (R, W, N)

| Symbol | Meaning |
|--------|---------|
| N | Replica count |
| W | How many replicas must ACK a write |
| R | How many replicas must respond to a read |

**Strong quorum rule:** if `R + W > N`, then a read is guaranteed to see the latest successful write (overlapping replica).

Common choice: `N=3, R=2, W=2`

| Setting | Behavior |
|---------|----------|
| W=1, R=1 | Fast, highly available, stale reads likely |
| W=2, R=2 | Balanced (typical) |
| W=3, R=3 | Stronger, fails if any replica is down |

This is the CAP dial for a KV store: lower W/R favors availability; higher favors consistency.

---

## 9. Core Concept 4: Versioning and Conflicts

Concurrent writes to different replicas can create conflicts (network partition).

### Options

| Technique | Idea |
|-----------|------|
| Last-write-wins (timestamp) | Simple; can lose updates |
| Vector clocks | Detect concurrent versions; return siblings to client |
| Per-key Lamport / session | Weaker but simpler |

Interview-friendly answer:

> "We attach a version (vector clock). On read, if siblings exist, return all and let the app merge, or use LWW for cases where last timestamp is acceptable."

---

## 10. Core Concept 5: Failure Recovery

| Mechanism | Purpose |
|-----------|---------|
| **Sloppy quorum + hinted handoff** | If a target replica is down, write to another node with a hint; replay when it returns |
| **Read repair** | On quorum read, if replicas disagree, push newest version to stale ones |
| **Anti-entropy (Merkle trees)** | Background sync compares replica trees and repairs ranges |

```mermaid
flowchart LR
    W[Write] -->|B down| A[Store on A with hint for B]
    A -->|B back| B[Replay hinted write]
```

---

## 11. Data Model and Node Internals

Each node locally looks like a tiny store:

1. Append to **commit log** (durability)
2. Update in-memory **memtable**
3. Flush to immutable **SSTables** on disk
4. Compact SSTables in background

Tombstones mark deletes until compaction GC.

---

## 12. End-to-End Flows

### Put with N=3, W=2

```mermaid
sequenceDiagram
    participant C as Client
    participant Coord as Coordinator
    participant A as Node A
    participant B as Node B
    participant D as Node C

    C->>Coord: PUT key=user:42
    Coord->>A: store
    Coord->>B: store
    Coord->>D: store
    A-->>Coord: ACK
    B-->>Coord: ACK
    Note over Coord: W=2 satisfied
    Coord-->>C: 200 OK
```

### Get with R=2

1. Coordinator asks 2+ replicas
2. Compares versions
3. Returns newest; triggers read repair if needed

---

## 13. Putting It All Together

### System design sentence

> "Keys land on a consistent-hash ring with virtual nodes. We store N replicas and use quorum R/W for tunable consistency. Failures are handled with hinted handoff and anti-entropy, and concurrent writes are detected with version vectors or LWW."

---

## 14. Trade-offs

| Decision | Benefit | Cost |
|----------|---------|------|
| Leaderless (Dynamo) | No failover pause | Conflict resolution needed |
| Leader-follower | Simpler reads from leader | Leader is a hotspot / SPOF risk |
| High W/R | Stronger consistency | Lower availability |
| LWW | Simple | Silent lost updates |
| Vector clocks | Detect conflicts | Client merge complexity |

---

## 15. Edge-Cases Checklist

### Placement
- [ ] Virtual nodes for balance
- [ ] Replicas on different physical hosts / racks
- [ ] Rebalance streams data when nodes join/leave

### Consistency
- [ ] Quorum math explained (`R + W > N`)
- [ ] Stale read scenario when `R + W <= N`
- [ ] Conflict strategy chosen (LWW vs siblings)

### Failures
- [ ] Hinted handoff for temporary outages
- [ ] Read repair on divergent values
- [ ] Merkle anti-entropy for long partitions
- [ ] Tombstone GC and delete correctness

### Ops
- [ ] Hot key problem acknowledged (cache or split)
- [ ] Large value limits (or chunk externally)
- [ ] Clock skew impact on LWW called out

---

## 16. Quick Recap

| Concept | One-line takeaway |
|---------|-------------------|
| Consistent hashing | Minimal remapping when nodes change |
| N replicas | Copies for durability and HA |
| Quorum R/W | Dial between consistency and availability |
| Hinted handoff | Writes continue during brief outages |
| Anti-entropy | Background heal for replicas |

### Remember this sentence

> **A distributed KV store hashes keys to a ring, replicates them N ways, and uses quorum and repair protocols to balance CAP trade-offs.**

---

## 17. Practice Questions

1. Why does consistent hashing move less data than `hash(key) % N` when a node is added?
2. If N=3, W=1, R=1, what can go wrong?
3. What does `R + W > N` guarantee?
4. When would you pick LWW over vector clocks?
5. How does hinted handoff differ from anti-entropy repair?

Write answers in your own words.

