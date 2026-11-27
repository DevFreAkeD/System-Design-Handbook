# RabbitMQ (Complete Guide)

> **Who is this for?** Beginners who already know *message queues*, and now want to understand RabbitMQ deeply.
>
> **Related fundamental:** [Message Queues](../fundamentals/05-message-queues.md)
>
> **Related decision guide:** [How to Choose Messaging (RabbitMQ / Kafka / related)](../decision-guides/02-how-to-choose-messaging.md)
>
> **What you will learn:** What RabbitMQ is, exchanges/queues/bindings, routing patterns, acknowledgements, retries/DLQ, scaling ideas, pros/cons, and when to use it, with easy examples and diagrams.

---

## Table of Contents

1. [What is RabbitMQ?](#1-what-is-rabbitmq)
2. [Why RabbitMQ Exists](#2-why-rabbitmq-exists)
3. [Core Mental Model](#3-core-mental-model)
4. [Producer, Exchange, Queue, Consumer](#4-producer-exchange-queue-consumer)
5. [Bindings and Routing Keys](#5-bindings-and-routing-keys)
6. [Exchange Types](#6-exchange-types)
7. [Messages and Acknowledgements](#7-messages-and-acknowledgements)
8. [Prefetch and Fair Dispatch](#8-prefetch-and-fair-dispatch)
9. [Durability and Persistence](#9-durability-and-persistence)
10. [Retries and Dead Letter Queues](#10-retries-and-dead-letter-queues)
11. [Common Messaging Patterns](#11-common-messaging-patterns)
12. [Exchanges + Queues in Real Apps](#12-exchanges--queues-in-real-apps)
13. [Scaling RabbitMQ](#13-scaling-rabbitmq)
14. [RabbitMQ vs Kafka (Short)](#14-rabbitmq-vs-kafka-short)
15. [Common Use Cases](#15-common-use-cases)
16. [Pros and Cons](#16-pros-and-cons)
17. [When to Use RabbitMQ](#17-when-to-use-rabbitmq)
18. [Putting It All Together](#18-putting-it-all-together)
19. [Common Mistakes](#19-common-mistakes)
20. [Quick Recap](#20-quick-recap)
21. [Practice Questions](#21-practice-questions)

---

## 1. What is RabbitMQ?

**RabbitMQ** is a popular open-source **message broker**.

In simple words:

> RabbitMQ receives messages from producers, routes them using rules, stores them in queues, and delivers them to consumers.

### Real-life example

Think of RabbitMQ as a smart post office:

- People drop letters (producers)
- Sorting rules decide where letters go (exchanges + bindings)
- Letters wait in mailboxes (queues)
- Delivery workers pick them up (consumers)

```mermaid
flowchart LR
    P[Producer] --> E[Exchange<br/>sorting rules]
    E --> Q1[(Queue A)]
    E --> Q2[(Queue B)]
    Q1 --> C1[Consumer 1]
    Q2 --> C2[Consumer 2]
```

### One line to remember

**RabbitMQ = flexible broker for task queues and routed messaging.**

---

## 2. Why RabbitMQ Exists

Apps often need background work and service decoupling:

- send email after signup
- process image after upload
- notify multiple services when an order is placed
- retry failed webhook calls

Direct service-to-service calls make systems fragile.

RabbitMQ helps by:

- buffering work
- routing messages smartly
- retrying failed processing
- letting producers and consumers scale separately

---

## 3. Core Mental Model

Kafka feels like a durable event log.  
RabbitMQ feels like a **smart mail routing system**.

```text
Producer → Exchange → (routing rules) → Queue(s) → Consumer(s)
```

| Piece | Role |
|-------|------|
| Producer | Sends message |
| Exchange | Receives message and decides routing |
| Binding | Rule linking exchange to queue |
| Queue | Stores messages until consumed |
| Consumer | Processes messages |

```mermaid
flowchart TB
    Prod[Producer] --> Ex[Exchange]
    Ex -->|binding rules| QA[(Queue: emails)]
    Ex -->|binding rules| QB[(Queue: sms)]
    QA --> C1[Email worker]
    QB --> C2[SMS worker]
```

---

## 4. Producer, Exchange, Queue, Consumer

### Producer

Publishes a message to an **exchange** (not usually directly "thinking only queue", though default exchange exists).

### Exchange

The sorting center. It does not keep messages long-term like a queue. It routes them.

### Queue

The mailbox where messages wait.

### Consumer

Worker that pulls/receives messages and processes them.

### Real-life

- Producer = customer dropping parcel
- Exchange = sorting machine
- Queue = destination bag for a city route
- Consumer = delivery person

---

## 5. Bindings and Routing Keys

A **binding** connects an exchange to a queue, often with a **routing key** pattern.

Example:

```text
Exchange: order.events
Queue: email.q
Binding routing key: order.placed
```

When producer publishes with routing key `order.placed`, message can go to `email.q`.

```mermaid
flowchart LR
    P["Publish key=order.placed"] --> X[Exchange]
    X -->|"bind key=order.placed"| Q1[(email.q)]
    X -->|"bind key=order.cancelled"| Q2[(cancel.q)]
```

---

## 6. Exchange Types

This is RabbitMQ's superpower: flexible routing.

### 6.1 Direct exchange

Route by exact routing key match.

```text
key=email → email queue
key=sms → sms queue
```

**Real life:** Labeled mailboxes by exact name.

### 6.2 Fanout exchange

Send a copy to **all** bound queues. Ignores routing key.

```mermaid
flowchart LR
    P[Producer] --> F[Fanout Exchange]
    F --> Q1[(Queue 1)]
    F --> Q2[(Queue 2)]
    F --> Q3[(Queue 3)]
```

**Best for:** broadcast events ("order placed" to many teams)

### 6.3 Topic exchange

Route by pattern matching (`*` one word, `#` many words).

```text
order.*     matches order.placed, order.shipped
order.#     matches order.placed.india.mumbai
*.error     matches payment.error, email.error
```

**Best for:** flexible event categories

### 6.4 Headers exchange

Route by message headers instead of routing key (less common for beginners).

### Exchange cheat sheet

| Exchange | Routing style | Good for |
|----------|---------------|----------|
| Direct | Exact key | Simple task routing |
| Fanout | Broadcast all | Notify many queues |
| Topic | Pattern keys | Multi-category events |
| Headers | Header rules | Special cases |

---

## 7. Messages and Acknowledgements

### Message

Usually small JSON with a job/event:

```json
{
  "type": "SEND_EMAIL",
  "to": "asha@mail.com",
  "template": "welcome"
}
```

### Acknowledgement (ACK)

After a consumer processes a message successfully, it sends ACK.

- **ACK** → broker can remove/forget that delivery
- **NACK / reject** → can requeue or send elsewhere
- If consumer crashes before ACK → message can be redelivered

```mermaid
sequenceDiagram
    participant Q as Queue
    participant C as Consumer

    Q->>C: Deliver message
    C->>C: Process work
    alt Success
        C->>Q: ACK
    else Failure / crash
        Note over Q,C: No ACK → redelivery possible
    end
```

### Beginner truth

RabbitMQ commonly gives **at-least-once** delivery behavior in practical setups. Make consumers idempotent.

---

## 8. Prefetch and Fair Dispatch

If one consumer grabs too many messages at once, other consumers may sit idle while one is overloaded.

**Prefetch** limits how many unacked messages a consumer can hold.

```text
prefetch = 1 to 20 (common starting range depending on workload)
```

```mermaid
flowchart LR
    Q[(Queue)] --> C1[Consumer A busy]
    Q --> C2[Consumer B free]
    Note1[Prefetch helps fair sharing]
```

**Real life:** Do not hand 50 plates to one waiter while another waits empty-handed.

---

## 9. Durability and Persistence

If RabbitMQ restarts, will messages survive?

Important pieces:

| Setting idea | Meaning |
|--------------|---------|
| Durable queue | Queue definition survives restart |
| Persistent message | Message marked to be stored to disk |
| Durable exchange | Exchange survives restart |

### Practical note

For important jobs (payments side effects, invoices), use durable queues + persistent messages + careful publisher confirms.

For low-value ephemeral notifications, lighter settings may be enough.

---

## 10. Retries and Dead Letter Queues

### Retry

If email API is temporarily down, requeue/retry with care.

### Dead Letter Queue (DLQ / Dead Letter Exchange)

After repeated failures, route message to a failed-message place for inspection.

```mermaid
flowchart TD
    Q[(main.q)] --> W[Worker]
    W -->|success ACK| Done[Done]
    W -->|fail too many times| DLX[Dead Letter Exchange]
    DLX --> DLQ[(dlq.main)]
```

### Backoff tip

Avoid instant infinite retries. Use delayed retry patterns or controlled retry queues.

---

## 11. Common Messaging Patterns

### 11.1 Work queue (competing consumers)

Multiple workers share one queue. Each message goes to one worker.

```mermaid
flowchart LR
    P[API] --> Q[(jobs.q)]
    Q --> W1[Worker 1]
    Q --> W2[Worker 2]
    Q --> W3[Worker 3]
```

### 11.2 Pub/Sub with fanout

One publish, many queues get a copy.

### 11.3 Routing with direct/topic

Send different message types to different workers.

### 11.4 RPC over RabbitMQ (advanced/careful)

Request/reply using correlation IDs. Possible, but do not overuse for normal API calls.

---

## 12. Exchanges + Queues in Real Apps

### Example: Order placed

```mermaid
flowchart TB
    OrderAPI[Order API] -->|order.placed| TX[Topic Exchange: order.events]
    TX -->|order.*| EmailQ[(email.q)]
    TX -->|order.placed| InventoryQ[(inventory.q)]
    TX -->|order.#| AnalyticsQ[(analytics.q)]
    EmailQ --> EmailW[Email worker]
    InventoryQ --> InvW[Inventory worker]
    AnalyticsQ --> AnW[Analytics worker]
```

### Example: Image upload pipeline

1. API stores image in object storage
2. Publishes `image.uploaded`
3. Workers: virus-scan, resize, thumbnail, moderation

---

## 13. Scaling RabbitMQ

### Scale consumers first

Add more workers on the same queue for higher throughput.

### Scale by feature queues

Separate queues for email, SMS, image processing so one heavy workload does not block others.

### Clustering / quorum queues (ops level)

RabbitMQ supports clustering and replicated queue types for availability. Exact mode depends on version and setup.

### Beginner scaling path

1. durable setup for important jobs
2. more consumers + prefetch tuning
3. split queues by workload
4. then deepen HA/ops setup

---

## 14. RabbitMQ vs Kafka (Short)

| Point | RabbitMQ | Kafka |
|-------|----------|-------|
| Best mental model | Smart broker / mail sorter | Durable event log |
| Primary strength | Flexible routing + task queues | High-throughput streams + replay |
| Message after consume | Usually done/removed from queue intent | Kept by retention |
| Complex routing | Excellent (exchanges) | App/topic design oriented |
| Replay old events | Not the main design center | Core strength |
| Simple background jobs | Excellent fit | Often overkill |

Detailed chooser: [Decision Guide](../decision-guides/02-how-to-choose-messaging.md)

---

## 15. Common Use Cases

| Use case | Why RabbitMQ fits |
|----------|-------------------|
| Email / SMS / push jobs | Classic work queue |
| Webhook delivery with retries | ACK + retry + DLQ |
| Image/pdf processing pipelines | Competing consumers |
| Microservice command/task distribution | Flexible routing |
| Fanout notifications | Fanout/topic exchanges |
| Rate-smoothed background work | Queue absorbs spikes |

---

## 16. Pros and Cons

### Pros

| Pro | Why it matters |
|-----|----------------|
| Flexible routing | Direct/topic/fanout are powerful |
| Great for task queues | Natural job processing model |
| Mature and widely used | Lots of client libraries |
| ACK + retry + DLQ patterns | Reliable background processing |
| Easy to understand for many teams | Broker mental model is intuitive |
| Good for moderate event fanout | Works well in many business apps |

### Cons

| Con | Why it matters |
|-----|----------------|
| Not ideal as massive replayable event log | Kafka fits better there |
| Very high throughput event streaming is not its main identity | Can be pushed, but Kafka often wins |
| Ops + topology design still needed | Exchanges/queues can get messy |
| Large fanout + huge retention history needs are harder | Different tool maybe better |
| Exactly-once end-to-end is still hard | Design idempotent consumers |

---

## 17. When to Use RabbitMQ

### Use RabbitMQ when

- you need background jobs and retries
- routing rules matter (by type/key/pattern)
- multiple workers should share tasks
- you want a classic message broker
- replay of multi-day event history is not the main requirement

### Avoid as first choice when

- you need a company-wide event streaming backbone with replay
- clickstream / CDC / analytics log volume is central
- you only need a tiny in-app job queue and Redis-based queue is already enough
- you need request-response for user-facing reads (just call DB/API)

---

## 18. Putting It All Together

```mermaid
flowchart TB
    API[API Servers] --> RMQ[RabbitMQ]
    API --> DB[(Database)]
    RMQ --> Email[Email workers]
    RMQ --> Media[Media workers]
    RMQ --> Hooks[Webhook workers]
    Hooks --> DLQ[(Dead letter queue)]
```

### System design sentence

> "We use RabbitMQ to decouple side effects from the request path: API writes critical state to the database, publishes tasks to exchanges, workers consume from queues with ACK/retry/DLQ, and scale by adding consumers."

---

## 19. Common Mistakes

| Mistake | Better approach |
|---------|-----------------|
| No ACK handling discipline | Explicit success ACK / failure handling |
| Infinite instant retries | Backoff + DLQ |
| One giant queue for all work | Split by workload type |
| Huge payloads in messages | Store files elsewhere, send references |
| No idempotency | Dedupe by job/event ID |
| Overcomplicated exchange topology on day 1 | Start simple, grow routing as needed |
| Using RabbitMQ where Kafka replay is required | Choose the right tool |

---

## 20. Quick Recap

| Term | One-line meaning |
|------|------------------|
| RabbitMQ | Message broker for routed async work |
| Exchange | Routes messages by rules |
| Queue | Holds messages for consumers |
| Binding | Link between exchange and queue |
| Routing key | Label used for routing |
| ACK | Consumer confirms processing |
| Prefetch | Limits unacked messages per consumer |
| DLQ | Place for repeatedly failed messages |
| Fanout | Broadcast to all bound queues |
| Topic exchange | Pattern-based routing |

### Remember this sentence

> **RabbitMQ shines when you need flexible routing and reliable background job delivery between services.**

---

## 21. Practice Questions

1. What is the difference between an exchange and a queue?
2. When would you choose a fanout exchange?
3. What does ACK protect you from?
4. Why is prefetch important with multiple consumers?
5. How does a DLQ help operations teams?
6. Give one use case better for RabbitMQ than Kafka.
7. Give one use case better for Kafka than RabbitMQ.
8. Why should consumers still be idempotent with RabbitMQ?

Write answers in your own words.

---

### Related reading

- [Message Queues](../fundamentals/05-message-queues.md)
- [Kafka](./04-kafka.md)
- [How to Choose Messaging](../decision-guides/02-how-to-choose-messaging.md)
