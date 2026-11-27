# How to Choose Messaging (RabbitMQ / Kafka / Related)

> **Who is this for?** Anyone preparing for system design interviews who gets asked: *"Why RabbitMQ? Why Kafka? Why not just Redis?"*
>
> **What you will learn:** A repeatable decision process for async messaging, when to choose RabbitMQ / Kafka / SQS / Redis Streams / Pub-Sub style tools, how to answer in interviews, anti-patterns, plus examples.
>
> **Related:** [Message Queues](../fundamentals/05-message-queues.md) · [RabbitMQ](../technologies/05-rabbitmq.md) · [Kafka](../technologies/04-kafka.md) · [Redis](../technologies/01-redis.md)

---

## Table of Contents

1. [The Interview Question Behind Every Messaging Choice](#1-the-interview-question-behind-every-messaging-choice)
2. [Clarify Requirements First](#2-clarify-requirements-first)
3. [The Decision Checklist](#3-the-decision-checklist)
4. [Decision Flow](#4-decision-flow)
5. [Tool Map (What Each One Is Good At)](#5-tool-map-what-each-one-is-good-at)
6. [RabbitMQ vs Kafka (Deep Comparison)](#6-rabbitmq-vs-kafka-deep-comparison)
7. [Where Redis / SQS / Pub-Sub Fit](#7-where-redis--sqs--pubsub-fit)
8. [Can One System Use Multiple Messaging Tools?](#8-can-one-system-use-multiple-messaging-tools)
9. [Interview Answer Template](#9-interview-answer-template)
10. [Example 1: Ecommerce Order Side Effects](#10-example-1-ecommerce-order-side-effects)
11. [Example 2: Clickstream + Analytics Pipeline](#11-example-2-clickstream--analytics-pipeline)
12. [Example 3: Simple SaaS Background Jobs](#12-example-3-simple-saas-background-jobs)
13. [Anti-Patterns Interviewers Catch](#13-anti-patterns-interviewers-catch)
14. [One-Page Cheat Sheet](#14-one-page-cheat-sheet)
15. [Practice Questions](#15-practice-questions)
16. [Quick Recap](#16-quick-recap)

---

## 1. The Interview Question Behind Every Messaging Choice

Interviewers rarely want a brand logo. They want to hear:

> Can you match **workload type + retention/replay needs + routing needs + scale** to a messaging tool?

Bad answer:

> "I'll use Kafka because it is scalable."

Good answer:

> "For order side effects like email and webhook retries, RabbitMQ (or SQS) is enough as a work queue with ACK/DLQ. For clickstream and multi-team event replay into analytics, Kafka fits better as a durable event log."

Same interview. Much stronger signal.

```mermaid
flowchart LR
    Q[Why this messaging tool?] --> A[Workload type]
    A --> B[Replay / routing / scale needs]
    B --> C[Default pick]
    C --> D[Fallback if requirements change]
```

---

## 2. Clarify Requirements First

Ask (or state assumptions) before naming a tool:

1. Is this a **job/task** or an **event stream**?
2. Does the user need the result **now**, or can it be async?
3. Do we need **replay** of old events (hours/days later)?
4. Do many independent services need the **same event**?
5. Do we need complex **routing** (by type/pattern)?
6. Expected volume: hundreds/sec or millions/sec?
7. Ops preference: managed cloud service vs self-host?
8. Failure handling: retries, DLQ, idempotency plan?

If these are unclear, your tool choice is guessing.

---

## 3. The Decision Checklist

| Question | If YES, lean toward |
|----------|---------------------|
| Background jobs with workers? | RabbitMQ / SQS / Redis queue |
| Flexible routing by key/pattern? | RabbitMQ |
| Durable event log + replay? | Kafka |
| Many independent consumers of same event history? | Kafka |
| Very simple delayed jobs already on Redis stack? | Redis Streams / Lists / BullMQ |
| Fully managed queue with minimal ops? | SQS (or cloud equivalents) |
| Tiny app, almost no async needs? | Maybe no broker yet |

### Always true

- Prefer async for side effects
- Keep request path thin
- Design consumers as **idempotent** (at-least-once is common)

---

## 4. Decision Flow

```mermaid
flowchart TD
    Start[Need async messaging?] --> Q0{Can it be a direct DB/API call?}
    Q0 -->|Yes, immediate read/write| NoQ[No queue needed]
    Q0 -->|No, side effect / pipeline| Q1{Need durable event log + replay + many independent readers?}

    Q1 -->|Yes| Kafka[Kafka]
    Q1 -->|No| Q2{Need flexible routing / classic work queues / retries-DLQ?}

    Q2 -->|Yes| Q3{Want managed cloud queue with less broker topology?}
    Q3 -->|Yes| SQS[SQS / cloud queue]
    Q3 -->|No| RMQ[RabbitMQ]

    Q2 -->|Maybe lightweight only| Q4{Already invested in Redis and load is moderate?}
    Q4 -->|Yes| Redis[Redis Streams / job library]
    Q4 -->|No| RMQ
```

### Plain English version

1. If immediate response needs DB data → no messaging tool
2. If event history/replay/high fanout stream → Kafka
3. If task queue + routing + retries → RabbitMQ (or SQS if managed simplicity wins)
4. If small/moderate jobs and Redis already exists → Redis-based jobs can be enough

---

## 5. Tool Map (What Each One Is Good At)

| Tool | Mental model | Best at | Not the best at |
|------|--------------|---------|-----------------|
| **RabbitMQ** | Smart post office | Task queues, routing, retries | Long replayable event log at huge scale |
| **Kafka** | Durable CCTV / ledger of events | Event streaming, replay, pipelines | Simple tiny job queues |
| **SQS** | Managed mailbox queue | Simple reliable cloud jobs | Complex routing topology / replay log |
| **Redis Streams/Lists** | Fast in-memory stream/list | Lightweight jobs, already-Redis stacks | Hard durable multi-team event backbone |
| **Pub/Sub services** | Broadcast pipe | Notify many subscribers | Strict work-queue competing consumers only |

```mermaid
flowchart LR
    Jobs[Jobs / tasks] --> RMQ[RabbitMQ / SQS]
    Events[Event log / replay] --> K[Kafka]
    Light[Lightweight async] --> R[Redis Streams]
    Broadcast[Simple broadcast] --> P[Pub/Sub]
```

---

## 6. RabbitMQ vs Kafka (Deep Comparison)

| Point | RabbitMQ | Kafka |
|-------|----------|-------|
| Core model | Messages routed to queues | Append-only event log by partitions |
| After consume | Queue work is completed | Data retained by policy |
| Replay | Limited / not center of design | First-class |
| Routing | Excellent (direct/topic/fanout) | Mostly topic + keys + consumer logic |
| Consumer model | Workers consume queues | Consumer groups read partitions |
| Ordering | Per-queue patterns / design | Per partition |
| Typical unit | Job/task/command/event delivery | Event stream record |
| Ops complexity | Medium | Often higher |
| Best interview use | Side effects, retries, workflows | Event-driven backbone, analytics ingest |

### Choose RabbitMQ when you say

> "I need workers to process tasks reliably with routing and retries."

### Choose Kafka when you say

> "I need many systems to read a durable stream of events, including later replay."

---

## 7. Where Redis / SQS / Pub-Sub Fit

### Redis Streams / Redis job libs (BullMQ etc.)

Use when:

- already using Redis
- job volume is moderate
- simplicity matters
- short/medium lived jobs

Avoid as global event bus for many domains at huge scale.

### SQS (or similar managed queues)

Use when:

- cloud-managed simplicity matters
- classic job queue is enough
- you do not need Rabbit-like exchange topology

### Cloud Pub/Sub

Use when:

- push-style fanout across services is the main need
- managed broadcast/event delivery fits the cloud ecosystem

### Important

Redis Pub/Sub alone is **not** the same as Kafka:

- Redis Pub/Sub is usually fire-and-forget for online subscribers
- Kafka keeps a durable log for replay

---

## 8. Can One System Use Multiple Messaging Tools?

Yes. Large systems often do.

Example mix:

| Need | Tool |
|------|------|
| Email/SMS/webhook jobs | RabbitMQ or SQS |
| Clickstream + CDC + analytics | Kafka |
| Short internal jobs already on Redis | Redis Streams / BullMQ |

```mermaid
flowchart TB
    API[API] --> RMQ[RabbitMQ<br/>side-effect jobs]
    API --> K[(Kafka<br/>domain/event streams)]
    API --> Redis[(Redis<br/>lightweight jobs/cache)]
```

Do not add all three on day one without need. Start simple. Split when requirements diverge.

---

## 9. Interview Answer Template

Use this structure:

1. **Workload:** job queue vs event stream
2. **Requirements:** replay, routing, volume, fanout
3. **Choice:** tool name
4. **Why:** 1-2 precise reasons
5. **Failure handling:** ACK/retry/DLQ or offsets/idempotency
6. **Scale path:** what changes at 10x

### Template fill-in

> "This is mainly **[jobs / event streaming]**. We need **[routing/retries OR replay/fanout]**. So I will use **[RabbitMQ/Kafka/SQS/Redis]**. Consumers will be idempotent with **[DLQ/offset lag monitoring]**. If traffic grows, I will scale by **[more consumers / more partitions / split topics-queues]**."

---

## 10. Example 1: Ecommerce Order Side Effects

### Need

After order creation:

- send email
- call warehouse webhook
- generate invoice PDF

### Choice

**RabbitMQ or SQS**

### Why

- classic side-effect jobs
- retries + DLQ matter
- full event replay lake is not required for v1

### Interview lines

> "Order write stays in DB for correctness. Side effects go to RabbitMQ work queues. Webhook failures retry, then DLQ."

Optional later:

- also publish `ORDER_PLACED` to Kafka if analytics/event backbone becomes important

---

## 11. Example 2: Clickstream + Analytics Pipeline

### Need

- every click/view event
- multiple consumers: fraud, recommendations, warehouse/lake
- reprocess last 3 days after a bug

### Choice

**Kafka**

### Why

- high volume stream
- durable retention
- independent consumer groups
- replay

### Interview lines

> "Kafka topics keyed by userId for per-user order. Analytics and risk services use separate consumer groups. Retention keeps enough history for replay."

RabbitMQ can move events, but Kafka matches the replay/stream requirement more naturally.

---

## 12. Example 3: Simple SaaS Background Jobs

### Need

- password reset emails
- CSV export jobs
- low/medium volume
- team already runs Redis

### Choice

**Redis-based jobs (Streams / BullMQ) or SQS**

### Why

- simple
- enough reliability for this stage
- low ops overhead

### When to upgrade

- complex routing topologies → RabbitMQ
- company-wide event streaming + replay → Kafka

---

## 13. Anti-Patterns Interviewers Catch

| Anti-pattern | Why it hurts | Better |
|--------------|--------------|--------|
| "Kafka for every email" | Overkill complexity | Queue/job tool |
| "Redis Pub/Sub as durable bus" | Can lose messages if no subscriber | Kafka or durable queue |
| No idempotency | Duplicate emails/charges risk | Event/job IDs |
| Giant payloads in messages | Broker pain | Store blob, send URL |
| Using messaging for live balance reads | Extra delay | Direct DB/API read |
| One shared queue for all workloads | Heavy jobs block light jobs | Split by type |
| Choosing tool by hype | Weak interview signal | Match requirements |

---

## 14. One-Page Cheat Sheet

```text
Jobs + retries + routing     → RabbitMQ
Managed simple jobs          → SQS
Durable stream + replay      → Kafka
Lightweight Redis already    → Redis Streams / job lib
Immediate user read/write    → No broker
```

```mermaid
flowchart TD
    A[Async need?] -->|Event log + replay| K[Kafka]
    A -->|Task queue + routing| R[RabbitMQ]
    A -->|Managed task queue| S[SQS]
    A -->|Small Redis jobs| RS[Redis Streams]
```

### One sentence each

- **RabbitMQ:** reliable task delivery and routing
- **Kafka:** durable event streaming and replay
- **SQS:** managed work queue
- **Redis Streams:** lightweight async when Redis is already central

---

## 15. Practice Questions

1. A service must send emails and retry webhook calls. Kafka or RabbitMQ first? Why?
2. You need to reprocess 2 days of click events into a new analytics service. Which tool fits best?
3. Why is Redis Pub/Sub alone risky as a durable business event bus?
4. How would you explain consumer lag (Kafka) vs queue depth (RabbitMQ) in plain words?
5. Give a system that might correctly use both RabbitMQ and Kafka.
6. What questions do you ask before choosing a messaging tool in an interview?
7. Why are idempotent consumers required even with ACK/offsets?

Write answers in your own words.

---

## 16. Quick Recap

| Idea | Takeaway |
|------|----------|
| First classify workload | Job/task vs event stream |
| RabbitMQ | Broker for routed jobs/messages |
| Kafka | Event log for streaming + replay |
| SQS | Managed job queue |
| Redis Streams | Lightweight option |
| Best interview skill | Match requirements, not hype |

### Remember this sentence

> **Use RabbitMQ for flexible work queues and routing. Use Kafka when you need a durable, replayable event stream for many consumers. Use simpler tools when the problem is still simple.**
