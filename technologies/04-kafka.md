# Apache Kafka (Complete Guide)

> **Who is this for?** Beginners who already know *message queues*, and now want to understand Kafka deeply.
>
> **Related fundamental:** [Message Queues](../fundamentals/05-message-queues.md)
>
> **What you will learn:** What Kafka is, topics/partitions/offsets, producers/consumers/consumer groups, replication, retention, common patterns, pros/cons, and when to use it, with easy examples and diagrams.

---

## Table of Contents

1. [What is Kafka?](#1-what-is-kafka)
2. [Why Kafka Exists](#2-why-kafka-exists)
3. [Kafka vs Normal Message Queue](#3-kafka-vs-normal-message-queue)
4. [Core Mental Model](#4-core-mental-model)
5. [Topics](#5-topics)
6. [Partitions](#6-partitions)
7. [Offsets](#7-offsets)
8. [Brokers and Clusters](#8-brokers-and-clusters)
9. [Producers](#9-producers)
10. [Consumers and Consumer Groups](#10-consumers-and-consumer-groups)
11. [Replication and ISR](#11-replication-and-isr)
12. [Retention (Kafka Keeps History)](#12-retention-kafka-keeps-history)
13. [Delivery Semantics](#13-delivery-semantics)
14. [Ordering Guarantees](#14-ordering-guarantees)
15. [Common Use Cases](#15-common-use-cases)
16. [Kafka Patterns in System Design](#16-kafka-patterns-in-system-design)
17. [ZooKeeper / KRaft (Simple View)](#17-zookeeper--kraft-simple-view)
18. [Schema and Message Design Tips](#18-schema-and-message-design-tips)
19. [Monitoring Basics](#19-monitoring-basics)
20. [Pros and Cons](#20-pros-and-cons)
21. [Kafka vs RabbitMQ vs Redis Streams](#21-kafka-vs-rabbitmq-vs-redis-streams)
22. [When to Use Kafka](#22-when-to-use-kafka)
23. [Putting It All Together](#23-putting-it-all-together)
24. [Common Mistakes](#24-common-mistakes)
25. [Quick Recap](#25-quick-recap)
26. [Practice Questions](#26-practice-questions)

---

## 1. What is Kafka?

**Apache Kafka** is a distributed **event streaming** platform.

In simple words:

> Kafka is like a durable, high-speed log of events that many services can write to and read from, independently.

### Real-life example

Think of Kafka as a giant shared notebook for a company:

- Sales writes events ("order placed")
- Warehouse reads them
- Email team reads them
- Analytics reads them
- Nobody has to call each other directly every time
- Old pages can still be re-read for some time

```mermaid
flowchart LR
    Orders[Order Service] --> K[(Kafka)]
    Payments[Payment Service] --> K
    K --> Email[Email Service]
    K --> Analytics[Analytics]
    K --> Search[Search Indexer]
```

### One line to remember

**Kafka = durable event log for high-throughput streaming between systems.**

---

## 2. Why Kafka Exists

Modern systems create lots of events:

- user signed up
- order placed
- payment success
- click happened
- location updated

If every service calls every other service directly, you get a fragile spider web.

```mermaid
flowchart TB
    subgraph Bad[Direct spaghetti calls]
      A1[Service A] --> B1[Service B]
      A1 --> C1[Service C]
      A1 --> D1[Service D]
      B1 --> C1
      B1 --> D1
    end
```

Kafka helps by becoming the central event backbone:

```mermaid
flowchart LR
    A[Service A] --> K[(Kafka)]
    B[Service B] --> K
    K --> C[Service C]
    K --> D[Service D]
    K --> E[Service E]
```

### Kafka is great at

- high write throughput
- many consumers reading the same data
- keeping events for a while (replay)
- decoupling microservices

---

## 3. Kafka vs Normal Message Queue

| Point | Typical queue (example RabbitMQ/SQS style) | Kafka |
|-------|---------------------------------------------|-------|
| Main idea | Work to be done by a worker | Event log / stream |
| After read | Often removed when consumed | Kept for retention time |
| Many readers of same event | Possible with pub/sub setup | Natural (independent consumer groups) |
| Replay old messages | Limited / not the main model | Core strength |
| Best for | Task jobs | Event streaming, pipelines, activity feeds backend |

### Real-life

- Queue = ticket rail in kitchen (once cooked, ticket is done)
- Kafka = CCTV recording / ledger (many teams can rewatch/replay)

Both are useful. Different jobs.

---

## 4. Core Mental Model

```text
Producer → Topic (split into Partitions) → Consumers
```

Key words:

| Term | Meaning |
|------|---------|
| Topic | Named stream/category of events |
| Partition | Ordered slice of a topic |
| Offset | Position of a message inside a partition |
| Broker | Kafka server node |
| Consumer group | Team of consumers sharing work |

```mermaid
flowchart TB
    Prod[Producers] --> Topic[Topic: orders]
    Topic --> P0[Partition 0]
    Topic --> P1[Partition 1]
    Topic --> P2[Partition 2]
    P0 --> CG[Consumer Group]
    P1 --> CG
    P2 --> CG
```

---

## 5. Topics

A **topic** is a named feed of messages.

Examples:

- `orders.placed`
- `payments.completed`
- `user.clicks`
- `inventory.updated`

### Real-life

Topic = a TV channel.  
Different channels for news, sports, movies.

Producers publish to a topic. Consumers subscribe to topics they care about.

---

## 6. Partitions

A topic is split into **partitions** for scale and parallelism.

```mermaid
flowchart LR
    T[Topic: orders] --> P0[Partition 0<br/>msg 0,1,2...]
    T --> P1[Partition 1<br/>msg 0,1,2...]
    T --> P2[Partition 2<br/>msg 0,1,2...]
```

### Why partitions matter

1. **Scale writes/reads** across brokers
2. **Parallel consumers** (one consumer can take one or more partitions)
3. **Ordering inside a partition**

### Partition key

Producers often send a key (example: `orderId` or `userId`).

Same key → same partition → ordered events for that key.

```text
key = user_42 → always partition 1
```

**Real life:** All tickets for Table 5 stay on the same chef rail, so that table's order stays in sequence.

---

## 7. Offsets

Each message in a partition gets an **offset** (0, 1, 2, 3...).

```text
Partition 0:
offset 0: order-101 created
offset 1: order-101 paid
offset 2: order-108 created
```

Consumers track "how far I have read" using offsets.

```mermaid
flowchart LR
    M0[0] --> M1[1] --> M2[2] --> M3[3] --> M4[4]
    C[Consumer] -.->|committed offset = 2| M2
```

### Why this is powerful

- consumer can pause and continue later
- consumer can rewind and replay
- different consumer groups can be at different positions

---

## 8. Brokers and Clusters

A **broker** is one Kafka server.  
A **cluster** is multiple brokers working together.

```mermaid
flowchart TB
    Clients[Producers / Consumers] --> B1[(Broker 1)]
    Clients --> B2[(Broker 2)]
    Clients --> B3[(Broker 3)]
```

Partitions are distributed across brokers so the system can handle more data and stay available if one broker dies (with replication).

---

## 9. Producers

A **producer** writes events into Kafka topics.

### What a producer decides

- which topic
- which key (optional but important for ordering)
- message value (JSON / Avro / Protobuf, etc.)
- ack level (how strong confirm is)

### Ack ideas (simple)

| ack setting | Meaning |
|-------------|---------|
| ack=0 | Fire and forget (fast, can lose) |
| ack=1 | Leader got it |
| ack=all | Leader + replicas got it (safer) |

### Example event

```json
{
  "eventId": "evt_9981",
  "type": "ORDER_PLACED",
  "orderId": "ord_55",
  "userId": "user_42",
  "amount": 1499,
  "ts": "2026-11-19T10:00:00Z"
}
```

---

## 10. Consumers and Consumer Groups

A **consumer** reads messages.

A **consumer group** is a team of consumers that share the work of reading a topic.

### Important Kafka rule

> For one consumer group, each partition is consumed by only one consumer in that group at a time.

```mermaid
flowchart TB
    T[Topic with 3 partitions] --> G[Consumer Group: billing]
    G --> C1[Consumer 1<br/>Partition 0]
    G --> C2[Consumer 2<br/>Partition 1]
    G --> C3[Consumer 3<br/>Partition 2]
```

### Two groups reading same topic

Different groups get their own full copy of the stream (independently).

```mermaid
flowchart LR
    T[orders topic] --> G1[Group: email-service]
    T --> G2[Group: analytics-service]
```

**Real life:**  
One CCTV recording. Security team watches from minute 10. Analytics team watches from minute 0. Both can watch fully, separately.

### Scaling consumers

- more partitions → more parallel consumers possible in one group
- consumers > partitions in one group → some consumers stay idle

---

## 11. Replication and ISR

Kafka copies partitions to multiple brokers for safety.

- **Leader** partition handles reads/writes
- **Followers** replicate data
- **ISR** = In-Sync Replicas (followers that are caught up)

```mermaid
flowchart LR
    L[(Leader Broker)] -->|replicate| F1[(Follower)]
    L -->|replicate| F2[(Follower)]
```

If leader dies, a healthy follower can become new leader.

### Beginner takeaway

Replication is why Kafka can survive broker failures without losing the whole topic.

---

## 12. Retention (Kafka Keeps History)

Unlike many queues that delete after consume, Kafka keeps messages based on **retention policy**:

- time based (example: 7 days)
- size based (example: max GB per partition)

Even after all consumers read a message, it can still remain until retention expires.

```mermaid
flowchart LR
    Write[Messages written] --> Log[Partition log]
    Log --> Keep[Kept for retention period]
    Keep --> Expire[Old messages deleted later]
```

### Why this matters

- replay after a bug fix
- new service can read old events
- analytics can reprocess

**Caution:** Kafka is not your forever database by default. Retention is usually limited unless designed carefully (including compaction use cases).

### Log compaction (simple idea)

For some topics (example: user latest profile), Kafka can keep the **latest value per key** instead of full history forever.

---

## 13. Delivery Semantics

Same ideas as queues, with Kafka flavor:

| Semantic | Meaning |
|----------|---------|
| At-most-once | Can lose, no reprocessing |
| At-least-once | May reprocess duplicates |
| Exactly-once | Stronger processing guarantees (more complex setup) |

### Practical beginner advice

Most systems design for **at-least-once** + **idempotent consumers**.

Example: if `ORDER_PLACED` is seen twice, do not create two shipments. Use `eventId` / `orderId` dedupe.

---

## 14. Ordering Guarantees

Kafka guarantees order **inside a partition**, not across the whole topic.

```text
Same key → same partition → ordered
Different keys → may be different partitions → no global order
```

### Design tip

If order matters for a user/order:

```text
partition key = userId or orderId
```

If you need global order for everything, Kafka becomes less parallel and harder. Avoid unless truly required.

---

## 15. Common Use Cases

| Use case | Why Kafka fits |
|----------|----------------|
| Microservice event bus | Decouple services |
| Activity tracking / clickstream | High volume events |
| Log aggregation | Many sources, many readers |
| Stream processing | Real-time transforms |
| CDC pipelines (DB change events) | Sync data to search/analytics |
| Notifications fanout backend | Many downstream consumers |
| Metrics / telemetry pipelines | Continuous data flow |

### Example: Ecommerce

```mermaid
flowchart TB
    Checkout[Checkout Service] -->|ORDER_PLACED| K[(Kafka)]
    K --> Inventory[Inventory Service]
    K --> Email[Email Service]
    K --> Fraud[Fraud Checks]
    K --> Warehouse[Warehouse Systems]
    K --> BI[Analytics / Lake]
```

---

## 16. Kafka Patterns in System Design

### 16.1 Event-driven microservices

Services publish domain events. Other services react.

### 16.2 CQRS / read model updates

Writes go to primary DB + events.  
Read models/search indexes update from Kafka.

### 16.3 Fanout

One event, many independent consumer groups.

### 16.4 Replay for recovery

Bug in consumer? Fix code, reset offsets, reprocess.

### 16.5 Buffer between systems

Protect slow downstream systems from traffic spikes.

```mermaid
flowchart LR
    Fast[Fast producers] --> K[(Kafka buffer)] --> Slow[Slower consumers]
```

---

## 17. ZooKeeper / KRaft (Simple View)

Older Kafka used **ZooKeeper** for cluster metadata/coordination.  
Newer Kafka moves to **KRaft** mode (Kafka managing its own metadata).

### Beginner view

You do not need deep ZooKeeper internals for first system design answers.

Just know:

> Kafka cluster needs a metadata/coordination mechanism so brokers agree on leaders, membership, and topic config.

---

## 18. Schema and Message Design Tips

1. Include clear `eventId`, `type`, `timestamp`
2. Use stable keys for ordering (`userId`, `orderId`)
3. Prefer compact event payloads
4. Large files go to object storage; Kafka gets the URL/reference
5. Use schemas (Avro/Protobuf/JSON Schema) in serious systems
6. Make consumers idempotent
7. Version events carefully (` MagUpdatedV1`, etc.)

### Bad

```json
{ "data": "something happened" }
```

### Better

```json
{
  "eventId": "evt_123",
  "type": "PAYMENT_SUCCESS",
  "paymentId": "pay_77",
  "orderId": "ord_55",
  "amount": 1499,
  "currency": "INR",
  "ts": "2026-11-19T10:05:00Z"
}
```

---

## 19. Monitoring Basics

Watch these early:

| Signal | Why |
|--------|-----|
| Consumer lag | Consumers falling behind |
| Broker disk usage | Retention + volume pressure |
| Under-replicated partitions | Durability risk |
| Produce/consume error rates | Pipeline health |
| Request latency | Hot partitions / overload |
| Partition count vs consumer count | Parallelism fit |

### Consumer lag in plain words

> Messages are piling up faster than your group can process.

**Real life:** Orders coming in faster than kitchen can cook.

---

## 20. Pros and Cons

### Pros

| Pro | Why it matters |
|-----|----------------|
| High throughput | Handles large event volume |
| Durable log | Replay and recovery |
| Multiple independent consumers | Natural fanout |
| Strong partition scaling model | Horizontal growth |
| Great for event-driven architecture | Decouples services |
| Mature ecosystem | Connect, Streams, cloud offerings |

### Cons

| Con | Why it matters |
|-----|----------------|
| Operational complexity | Not the simplest first queue |
| Overkill for tiny apps | Extra moving parts |
| Ordering is per partition | Global order is hard |
| Need careful message design | Bad keys create hot partitions |
| Exactly-once is not "free/simple" | Requires careful setup |
| Not ideal as primary task delay queue replacement for every job | Sometimes RabbitMQ/SQS is simpler |

---

## 21. Kafka vs RabbitMQ vs Redis Streams

| | Kafka | RabbitMQ | Redis Streams |
|--|-------|----------|---------------|
| Model | Distributed commit log | Message broker | Stream in Redis |
| Replay | Excellent | Limited | Possible but different |
| Throughput focus | Very high | High, flexible routing | High for many cases |
| Best for | Event streaming / pipelines | Task queues + routing patterns | Lightweight streaming/jobs |
| Complexity | Higher | Medium | Lower if Redis already used |

### Quick chooser

```mermaid
flowchart TD
    Start[Need async messaging?] --> Q1{Need durable event log + replay + many independent readers?}
    Q1 -->|Yes| Kafka[Kafka]
    Q1 -->|No| Q2{Need classic job queue / flexible routing?}
    Q2 -->|Yes| RQ[RabbitMQ / SQS]
    Q2 -->|Maybe lightweight| RS[Redis Streams / Lists]
```

---

## 22. When to Use Kafka

### Use Kafka when

- many services must react to the same events
- event volume is large
- replay matters
- you are building event-driven microservices / data pipelines
- clickstream, CDC, analytics ingestion is central

### Avoid Kafka as first choice when

- you only need simple background email jobs
- team is small and system is tiny
- you mainly need a request-response call
- a simple queue already solves the problem cleanly

---

## 23. Putting It All Together

```mermaid
flowchart TB
    App[App / API Services] -->|produce events| K[(Kafka Cluster)]
    K --> G1[Consumer Group: notifications]
    K --> G2[Consumer Group: search-indexer]
    K --> G3[Consumer Group: analytics]
    App --> DB[(Primary DB)]
    G2 --> Search[(Search / Elastic)]
    G3 --> Lake[(Data Lake / Warehouse)]
```

### Example flow: Place Order

1. Order service writes order in DB
2. Produces `ORDER_PLACED` into Kafka topic `orders`
3. Notification group sends email/SMS
4. Inventory group reserves stock
5. Analytics group records funnel metrics
6. If notification service was down, it catches up later from offsets

### System design sentence

> "We use Kafka as the event backbone: services publish domain events to topics, consumer groups process independently, and partition keys preserve per-entity order."

---

## 24. Common Mistakes

| Mistake | Better approach |
|---------|-----------------|
| Using Kafka for every tiny job | Start simpler if event log is unnecessary |
| Too few partitions | Plan partitions for expected parallelism |
| Bad key causing hot partition | Choose key with better spread |
| Huge payloads in messages | Store blob elsewhere, send reference |
| No idempotency | Dedupe with event IDs |
| Ignoring consumer lag | Alert on lag and processing time |
| Expecting global ordering | Design for per-key ordering |
| Treating Kafka as permanent DB by accident | Set retention intentionally |

---

## 25. Quick Recap

| Term | One-line takeaway |
|------|-------------------|
| Kafka | Distributed event streaming log |
| Topic | Named event stream |
| Partition | Ordered split of a topic |
| Offset | Message position in partition |
| Producer | Writes events |
| Consumer group | Team sharing topic work |
| Retention | How long events are kept |
| Replay | Re-read old events |
| ISR | In-sync replicas |

### Remember this sentence

> **Kafka stores a scalable, durable stream of events so many services can publish once and consume independently, with replay when needed.**

---

## 26. Practice Questions

1. How is Kafka different from a normal job queue?
2. What is a partition, and why does it enable scaling?
3. Why do we use a key like `userId` when producing events?
4. What does consumer lag mean?
5. Can two consumer groups both read the same Kafka message? Explain.
6. Why is order guaranteed per partition, not across the whole topic?
7. Give one use case where Kafka is better than Redis Lists.
8. Give one use case where RabbitMQ/SQS may be simpler than Kafka.
9. Why should consumers be idempotent in Kafka systems?
10. What happens if consumers in one group are more than partitions?

Write answers in your own words.

---

### Related reading

- [Message Queues](../fundamentals/05-message-queues.md)
- [Redis](./01-redis.md)
- [CAP Theorem & Consistency](../fundamentals/04-cap-theorem-and-consistency.md)
