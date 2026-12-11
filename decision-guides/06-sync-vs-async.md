# Sync vs Async (Direct Call vs Queue vs Event)

> **Who is this for?** Anyone preparing for system design interviews who gets asked: *"Should Service A call Service B directly, put a job in a queue, or publish an event?"*
>
> **What you will learn:** How to decide between **Synchronous direct calls** (REST/gRPC), **Async Task Queues** (RabbitMQ/SQS), and **Async Event Streams** (Kafka/Pub-Sub), trade-offs of each, failure handling, interview templates, anti-patterns, and real examples.
>
> **Related:** [Message Queues](../fundamentals/05-message-queues.md) · [Availability & Fault Tolerance](../fundamentals/08-availability-and-fault-tolerance.md) · [Kafka](../technologies/04-kafka.md) · [RabbitMQ](../technologies/05-rabbitmq.md) · [How to Choose Messaging](./02-how-to-choose-messaging.md)

---

## Table of Contents

1. [The Interview Question Behind Sync vs Async](#1-the-interview-question-behind-sync-vs-async)
2. [Clarify Requirements First](#2-clarify-requirements-first)
3. [The Three Communication Styles](#3-the-three-communication-styles)
4. [Real-Life Analogy](#4-real-life-analogy)
5. [The Decision Checklist](#5-the-decision-checklist)
6. [Decision Flow](#6-decision-flow)
7. [Direct Call vs Queue vs Event (Deep Comparison)](#7-direct-call-vs-queue-vs-event-deep-comparison)
8. [When Direct Call (Sync) Wins](#8-when-direct-call-sync-wins)
9. [When Task Queue (Async Command) Wins](#9-when-task-queue-async-command-wins)
10. [When Event (Async Broadcast / Stream) Wins](#10-when-event-async-broadcast--stream-wins)
11. [The Hybrid Pattern (How Most Real APIs Work)](#11-the-hybrid-pattern-how-most-real-apis-work)
12. [Reliability Patterns (Timeouts, Outbox, Idempotency)](#12-reliability-patterns-timeouts-outbox-idempotency)
13. [Interview Answer Template](#13-interview-answer-template)
14. [Example 1: User Signup](#14-example-1-user-signup)
15. [Example 2: Ecommerce Checkout](#15-example-2-ecommerce-checkout)
16. [Example 3: Video Upload (YouTube Style)](#16-example-3-video-upload-youtube-style)
17. [Anti-Patterns Interviewers Catch](#17-anti-patterns-interviewers-catch)
18. [One-Page Cheat Sheet](#18-one-page-cheat-sheet)
19. [Practice Questions](#19-practice-questions)
20. [Quick Recap](#20-quick-recap)

---

## 1. The Interview Question Behind Sync vs Async

When two services need to communicate, you have three main choices:

1. **Sync Direct Call** (HTTP / REST / gRPC)
2. **Async Queue** (send a specific job/command to a worker)
3. **Async Event** (announce "something happened" so any interested service can react)

Interviewers want to know:

> Do you keep the **critical user path fast and reliable**, while moving slow or decoupled work to the right async pattern?

Bad answer:

> "I'll connect all services with REST APIs" (or "I'll put Kafka between every single service").

Good answer:

> "Checking inventory and charging the card happen synchronously because the user needs confirmation now. Sending the receipt email goes to a task queue because it is a specific retryable job. Publishing `ORDER_PLACED` goes to an event stream so analytics, loyalty, and warehouse can react independently without Order Service knowing about them."

```mermaid
flowchart LR
    Q[Service A -> Service B] --> A[Need answer right now?]
    A -->|Yes| Sync[Direct Call<br/>HTTP / gRPC]
    A -->|No| B[1 specific worker or many listeners?]
    B -->|Specific task| Queue[Task Queue]
    B -->|Announce fact| Event[Event Stream / Pub-Sub]
```

---

## 2. Clarify Requirements First

Before choosing how two services talk, ask:

1. Does the caller need the **result right now** to continue?
2. How **long** does the work take (10 ms vs 30 seconds)?
3. What happens if the downstream service is **down for 2 minutes**?
4. Is Service A telling **one specific service** to do a job ("Send this email"), or announcing a **fact** ("Order 55 was placed") to whoever cares?
5. Could **new services** need this data later without changing Service A?
6. Is there a **traffic spike** risk (flash sale, launch day)?

---

## 3. The Three Communication Styles

### 1) Direct Call (Synchronous)

Service A calls Service B and **waits** for the response.

```mermaid
sequenceDiagram
    participant A as Service A
    participant B as Service B
    A->>B: GET /user/42 (wait...)
    B-->>A: 200 OK {user}
```

### 2) Task Queue (Async Command)

Service A puts a **job** in a queue ("do this work") and moves on. A worker picks it up later.

```mermaid
flowchart LR
    A[Service A] -->|Job: SEND_EMAIL| Q[(Queue)]
    Q --> W[Email Worker]
```

### 3) Event (Async Broadcast / Stream)

Service A publishes a **fact** ("something happened"). Zero, one, or ten services can listen independently.

```mermaid
flowchart LR
    A[Order Service] -->|Event: ORDER_PLACED| T[(Event Topic)]
    T --> S1[Analytics]
    T --> S2[Loyalty Points]
    T --> S3[Fraud Check]
```

---

## 4. Real-Life Analogy

| Style | Real-life analogy | Key trait |
|-------|-------------------|-----------|
| **Direct call (Sync)** | Phone call | Both people must be free right now; you wait for the answer |
| **Queue (Async command)** | Leaving a to-do slip on a teammate's desk | Clear task for one specific team; they do it when free |
| **Event (Async broadcast)** | Announcement on the office PA system | Broadcast a fact; whoever cares takes action on their own |

---

## 5. The Decision Checklist

| Situation | Best choice |
|-----------|-------------|
| User is waiting for the data right now (login, get profile, check balance)? | **Direct call (Sync)** |
| Need immediate validation before accepting request (valid coupon, card auth)? | **Direct call (Sync)** |
| Heavy / slow work (video transcoding, PDF invoice, resizing images)? | **Queue (Async)** |
| Calling flaky third-party APIs (email, SMS, webhooks) that need retries? | **Queue (Async)** |
| Traffic spikes that would overload a downstream service? | **Queue or Event (Async)** |
| One action triggers 3+ unrelated services (analytics, warehouse, loyalty, search)? | **Event (Async)** |
| Future teams might subscribe to this data without modifying the producer? | **Event (Async)** |
| Need to replay historical facts later? | **Event Stream (Kafka)** |

---

## 6. Decision Flow

```mermaid
flowchart TD
    Start[Service A needs Service B] --> Q1{Does the user / caller need<br/>the result immediately?}
    Q1 -->|Yes| Q2{Is the operation fast<br/>under ~100-500ms?}
    Q2 -->|Yes| Sync[Direct Call<br/>REST / gRPC]
    Q2 -->|No, takes seconds/minutes| AsyncStart[Accept request -> 202 Accepted<br/>Enqueue job + poll/webhook/WS]

    Q1 -->|No, background work| Q3{Is it a command to ONE worker<br/>or a fact for MANY services?}
    Q3 -->|Command to one worker| Queue[Task Queue<br/>RabbitMQ / SQS / Redis Queue]
    Q3 -->|Fact for many services| Event[Event Stream / Pub-Sub<br/>Kafka / Event Bus]
```

### Notice the "slow sync" trap

What if the user *wants* a result, like "Export 500,000 rows to CSV", and it takes 40 seconds?

Do **not** hold an HTTP request open for 40 seconds (it causes 504 Gateway Timeouts!).

Instead:

1. Return `202 Accepted` with a `jobId` synchronously.
2. Process the export asynchronously via a **Queue**.
3. Let the client poll `GET /jobs/{jobId}` or notify via WebSocket/email when ready.

---

## 7. Direct Call vs Queue vs Event (Deep Comparison)

| Point | Direct Call (Sync) | Task Queue (Async) | Event Stream (Async) |
|-------|--------------------|--------------------|----------------------|
| Coupling | Tight (caller knows callee + waits) | Medium (caller knows job contract) | Loose (producer does not know consumers) |
| Latency for caller | Depends on callee | Very low (just enqueue) | Very low (just publish) |
| If receiver is down | Caller fails immediately | Jobs wait safely in queue | Events wait safely in log |
| Message intent | Request / Response | Command ("Do X") | Fact ("X happened") |
| Consumers per message | 1 | 1 worker gets each job | Many independent consumer groups |
| Debugging / tracing | Easier (linear call stack) | Medium (need correlation IDs) | Harder (distributed event flow) |
| Consistency | Immediate | Eventual | Eventual |
| Typical tech | HTTP/REST, gRPC | RabbitMQ, SQS, BullMQ | Kafka, SNS/Pub-Sub |

---

## 8. When Direct Call (Sync) Wins

Choose **Sync** when:

1. **Read paths:** User asks "What are my orders?" or "What is my balance?"
2. **Immediate validation:** Checking password, validating JWT, verifying seat availability before confirming.
3. **Simple low-hop workflows:** Only 1 fast service call; adding a broker would be over-engineering.
4. **Clear failure feedback needed now:** "Card declined" must be shown immediately on checkout.

### How to keep Sync safe

- Always set **timeouts** (never wait forever)
- Limit **retries** (only on safe/idempotent calls, with backoff)
- Add **circuit breakers** for flaky dependencies
- Avoid long chains (`A -> B -> C -> D -> E` breaks availability fast!)

```text
Availability math reminder:
If 5 services in a sync chain are each 99% available:
0.99^5 = 95.1% availability!
```

---

## 9. When Task Queue (Async Command) Wins

Choose a **Task Queue** when:

1. The producer has a **clear specific job** to get done:
   - `SEND_WELCOME_EMAIL`
   - `GENERATE_INVOICE_PDF`
   - `RESIZE_VIDEO`
   - `DELIVER_WEBHOOK`
2. You want **competing consumers** (10 workers sharing 10,000 jobs).
3. You need **retries + exponential backoff + Dead Letter Queue (DLQ)**.
4. You want to **smooth spikes** so downstream APIs do not melt.

### Key mental cue

If you name the message like a **verb** (`SEND_EMAIL`, `RESIZE_IMAGE`), it usually fits a **Task Queue**.

---

## 10. When Event (Async Broadcast / Stream) Wins

Choose **Events** when:

1. Something important happened in the business:
   - `USER_SIGNED_UP`
   - `ORDER_PLACED`
   - `PAYMENT_SUCCEEDED`
   - `DRIVER_LOCATION_UPDATED`
2. **Multiple independent services** need to react without the producer knowing them.
3. You want **extensibility**: next quarter, a new Fraud or Loyalty service can subscribe without touching Order Service code.
4. You want **replay** (Kafka retention) to backfill a new service or recover from a consumer bug.

### Key mental cue

If you name the message in **past tense** (`ORDER_PLACED`, `VIDEO_UPLOADED`), it usually fits an **Event**.

---

## 11. The Hybrid Pattern (How Most Real APIs Work)

Almost every production endpoint uses **Sync for the core step** + **Async for side effects**.

```mermaid
sequenceDiagram
    participant U as User
    participant API as Order API
    participant DB as Primary DB
    participant Pay as Payment Gateway
    participant Bus as Queue / Event Bus
    participant W as Background Services

    U->>API: POST /orders
    API->>Pay: Charge card (SYNC - must know now)
    Pay-->>API: Success
    API->>DB: Save Order (SYNC)
    API->>Bus: Publish ORDER_PLACED (ASYNC)
    API-->>U: 201 Order Confirmed!
    Note over Bus,W: Runs in background after user gets response
    Bus->>W: Email receipt, notify warehouse, update analytics
```

This gives the user a fast, accurate response while keeping the system resilient.

---

## 12. Reliability Patterns (Timeouts, Outbox, Idempotency)

If you propose Async in an interview, mention these three patterns:

### 1) Transactional Outbox (avoid lost events)

**Problem:** API saves order in DB, then crashes before publishing `ORDER_PLACED` to Kafka/RabbitMQ.

**Fix:** Write the order AND an `outbox_events` row in the **same DB transaction**. A background relay publishes outbox rows to the broker.

```mermaid
flowchart LR
    API --> TX[One DB Transaction:<br/>INSERT orders + INSERT outbox]
    TX --> Relay[Outbox Relay / CDC]
    Relay --> Broker[(Kafka / RabbitMQ)]
```

### 2) Idempotent consumers

Async delivery is usually **at-least-once**. Consumers may see the same job/event twice. Always dedupe using `eventId` or `idempotencyKey`.

### 3) Correlation IDs

Pass a `requestId` / `traceId` through direct calls, queue messages, and events so you can debug a single user request across services.

---

## 13. Interview Answer Template

Use this structure:

1. **Split the flow** into **critical path (Sync)** vs **background work (Async)**
2. **Explain Sync steps** (why user must wait + timeouts)
3. **Choose Queue vs Event** for each async step (command vs broadcast fact)
4. **Mention reliability** (outbox pattern, retries + DLQ, idempotency)

### Template fill-in

> "The critical steps **[A and B]** run **synchronously** so the user gets immediate confirmation. Slow or non-critical tasks like **[sending email / generating PDF]** go to a **task queue** for retries and spike smoothing. Domain facts like **[ORDER_PLACED]** are published as **events** so downstream services (**[analytics, notifications, search]**) stay loosely coupled. We use the outbox pattern and idempotent consumers so no events are lost or double-processed."

---

## 14. Example 1: User Signup

| Step | Style | Why |
|------|-------|-----|
| Validate input + save user in DB | **Sync** | User must know if email is already taken |
| Hash password + issue login token | **Sync** | User needs to be logged in now |
| Send verification / welcome email | **Async Queue** | Specific retryable job; flaky email provider should not fail signup |
| Notify CRM + Analytics + Fraud | **Async Event** (`USER_SIGNED_UP`) | Multiple independent consumers |

---

## 15. Example 2: Ecommerce Checkout

| Step | Style | Why |
|------|-------|-----|
| Reserve stock + authorize payment | **Sync** | Cannot confirm order without payment/stock |
| Save order record | **Sync** | Source of truth |
| Generate PDF invoice + send receipt | **Async Queue** | Heavy / external calls with retries |
| Notify warehouse, loyalty, analytics, search stock update | **Async Event** (`ORDER_PLACED`) | Fanout to many independent domains |

---

## 16. Example 3: Video Upload (YouTube Style)

| Step | Style | Why |
|------|-------|-----|
| Request presigned upload URL | **Sync** | Fast metadata check |
| Upload raw video file to Object Storage | **Direct client upload** | Keeps API servers free |
| Transcode into 360p, 720p, 1080p, 4K | **Async Queue** | Takes minutes; competing GPU/CPU workers |
| Video ready -> update search, notify subscribers, feed | **Async Event** (`VIDEO_PUBLISHED`) | Many subscribers react independently |

---

## 17. Anti-Patterns Interviewers Catch

| Anti-pattern | Why it hurts | Better choice |
|--------------|--------------|---------------|
| Long synchronous microservice chain (`A -> B -> C -> D`) | High latency + cascading failures | Keep sync path short; make side effects async |
| Sending emails/SMS synchronously inside checkout | Slow provider fails the whole order | Put behind a task queue |
| Using async queues for simple live reads ("Get balance") | Pointless latency and complexity | Direct synchronous read |
| Holding HTTP open for 60s heavy jobs | 504 Gateway Timeouts | Return `202 Accepted` + async queue + poll/notify |
| Calling 6 services via REST from `OrderService` on order creation | OrderService breaks whenever Analytics is down | Publish one `ORDER_PLACED` event |
| Publishing to Kafka without Outbox/CDC | Lost events on crash after DB commit | Use Transactional Outbox or CDC |
| Forgetting idempotency on async consumers | Duplicate emails, double loyalty points | Dedupe by event/job ID |

---

## 18. One-Page Cheat Sheet

```text
Need answer right now & fast (<500ms) -> Direct Call (Sync: REST / gRPC)
Slow work for 1 specific worker       -> Task Queue (Command: SEND_EMAIL)
Fact for many independent services    -> Event Stream (Fact: ORDER_PLACED)
Slow work user wants result for       -> 202 Accepted + Queue + Poll/WebSocket
```

```mermaid
flowchart LR
    Now[Need answer now] --> Sync[Direct Call]
    Job[Verb: Do job] --> Queue[Task Queue]
    Fact[Past tense: Fact happened] --> Event[Event Stream]
```

### One sentence each

- **Direct Call (Sync):** Fast request-response when the caller cannot continue without the answer.
- **Task Queue:** Decoupled background jobs with retries and worker scaling.
- **Event:** Decoupled domain facts broadcast to multiple independent services.

---

## 19. Practice Questions

1. Why is calling an email provider synchronously inside a signup API a bad idea?
2. What is the difference between a **command** (`SEND_EMAIL`) and an **event** (`ORDER_PLACED`)?
3. If a report export takes 45 seconds, how should the API handle it without timing out?
4. Why does a 5-service synchronous call chain hurt availability?
5. How does the Transactional Outbox pattern prevent lost events?
6. Give one step in a food delivery checkout that should be Sync, one that should use a Queue, and one that should use an Event.
7. When is a simple synchronous direct call *better* than adding a message broker?

Write answers in your own words.

---

## 20. Quick Recap

| Idea | Takeaway |
|------|----------|
| Sync Direct Call | Best for reads, immediate validations, and critical confirmations |
| Async Task Queue | Best for slow jobs, external retries, and spike smoothing |
| Async Event | Best for decoupling multiple services reacting to business facts |
| Hybrid API | Keep critical path sync and thin; push side effects async |
| Reliability | Timeouts on sync; Outbox + retries + idempotency on async |

### Remember this sentence

> **Use synchronous calls when the user needs an immediate answer, task queues for specific background jobs, and events when multiple services should react independently to a fact.**
