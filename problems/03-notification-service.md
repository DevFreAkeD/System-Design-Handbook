# Problem: Notification Service

> **Who is this for?** Beginners practicing system design problems.
>
> **What you will design:** A notification service that sends messages to users over multiple channels (push, email, SMS, in-app), with reliable delivery using queues, retries, idempotency, and priority.
>
> **Core concepts in this problem:** Queues, retries, idempotency, multi-channel, priority.
>
> **Related:** [Message Queues](../fundamentals/05-message-queues.md) · [Availability & Fault Tolerance](../fundamentals/08-availability-and-fault-tolerance.md) · [API Gateway & Rate Limiting](../fundamentals/09-api-gateway-and-rate-limiting.md) · [Kafka](../technologies/04-kafka.md) · [RabbitMQ](../technologies/05-rabbitmq.md) · [How to Choose Messaging](../decision-guides/02-how-to-choose-messaging.md)

---

## Table of Contents

1. [Problem Statement](#1-problem-statement)
2. [Requirements](#2-requirements)
3. [APIs](#3-apis)
4. [High-Level Design](#4-high-level-design)
5. [Core Concept 1: Queues](#5-core-concept-1-queues)
6. [Core Concept 2: Retries](#6-core-concept-2-retries)
7. [Core Concept 3: Idempotency](#7-core-concept-3-idempotency)
8. [Core Concept 4: Multi-Channel](#8-core-concept-4-multi-channel)
9. [Core Concept 5: Priority](#9-core-concept-5-priority)
10. [Data Model](#10-data-model)
11. [End-to-End Flows](#11-end-to-end-flows)
12. [Putting It All Together](#12-putting-it-all-together)
13. [Trade-offs and Edge Cases](#13-trade-offs-and-edge-cases)
14. [Edge-Cases Checklist](#14-edge-cases-checklist)
15. [Quick Recap](#15-quick-recap)
16. [Practice Questions](#16-practice-questions)

---

## 1. Problem Statement

Design a **Notification Service**.

Other services (orders, auth, billing, chat) ask it to notify users:

```text
"Order shipped" → Push + Email
"OTP is 482913" → SMS (high priority)
"New comment on your post" → In-app + Push
"Weekly newsletter" → Email (low priority)
```

The service must:

- accept notification requests quickly
- send via the right channels
- retry failures safely
- avoid duplicate sends
- respect priority

```mermaid
flowchart LR
    Order[Order Service] --> Notif[Notification Service]
    Auth[Auth Service] --> Notif
    Chat[Chat Service] --> Notif
    Notif --> Push[Push]
    Notif --> Email[Email]
    Notif --> SMS[SMS]
    Notif --> InApp[In-App]
```

---

## 2. Requirements

### Functional

1. Send notifications to a user on one or more channels
2. Support templates (OTP, order shipped, etc.)
3. Track delivery status (queued / sent / failed)
4. Support user preferences (opt-in/opt-out where allowed)
5. Support priority (OTP > order update > promo)
6. Support retries for transient provider failures

### Non-Functional

| Need | Why |
|------|-----|
| Async processing | Caller should not wait for SMS/email provider |
| Reliable delivery | Important messages should not disappear |
| High throughput | Campaigns + product events create spikes |
| Low latency for high priority | OTP/security alerts must be fast |
| Idempotent sends | Providers/retries can duplicate |

### Out of scope for v1

- full marketing automation studio
- complex A/B experimentation platform
- fancy cross-channel journey builder

---

## 3. APIs

### Send notification

```http
POST /api/v1/notifications
Content-Type: application/json
Idempotency-Key: evt_order_55_shipped

{
  "userId": "user_42",
  "template": "ORDER_SHIPPED",
  "channels": ["PUSH", "EMAIL"],
  "priority": "HIGH",
  "data": {
    "orderId": "ord_55",
    "trackingId": "TRK123"
  }
}
```

Response:

```json
{
  "notificationId": "ntf_9f3a",
  "status": "QUEUED"
}
```

### Get status

```http
GET /api/v1/notifications/ntf_9f3a
```

```json
{
  "notificationId": "ntf_9f3a",
  "status": "SENT",
  "channelResults": [
    { "channel": "PUSH", "status": "SENT" },
    { "channel": "EMAIL", "status": "SENT" }
  ]
}
```

---

## 4. High-Level Design

```mermaid
flowchart TB
    Producers[Order / Auth / Chat Services] --> API[Notification API]
    API --> DB[(Notification DB)]
    API --> Q[(Message Queues by priority/channel)]
    Q --> WPush[Push Workers]
    Q --> WEmail[Email Workers]
    Q --> WSMS[SMS Workers]
    Q --> WInApp[In-App Workers]
    WPush --> Prov1[FCM / APNs]
    WEmail --> Prov2[SES / SendGrid]
    WSMS --> Prov3[Twilio / MSG91]
    WInApp --> DB
```

### Why this shape?

1. API accepts quickly and returns `QUEUED`
2. Queues absorb spikes
3. Workers talk to slow/flaky external providers
4. Priority + channel separation keep OTP from waiting behind newsletters

---

## 5. Core Concept 1: Queues

Notification sending is classic async work.

### Why queues?

| Without queue | With queue |
|---------------|------------|
| API waits for SMS provider | API enqueues and returns fast |
| Provider outage fails user request | Retry later from queue |
| Traffic spike melts providers | Workers drain at controlled rate |

```mermaid
sequenceDiagram
    participant Order as Order Service
    participant API as Notification API
    participant Q as Queue
    participant W as Email Worker
    participant P as Email Provider

    Order->>API: Send ORDER_SHIPPED
    API->>Q: Enqueue job
    API-->>Order: 202 QUEUED
    Q->>W: Deliver job
    W->>P: Send email
    P-->>W: OK
```

### Queue topology options

#### Option A: One queue for everything

Simple, but low-priority bulk can block OTP.

#### Option B: Split by priority (recommended start)

```text
q.notifications.critical
q.notifications.high
q.notifications.low
```

#### Option C: Split by channel

```text
q.push
q.email
q.sms
q.inapp
```

#### Option D: Priority + channel (best at scale)

```text
q.sms.critical
q.email.high
q.email.low
q.push.high
...
```

```mermaid
flowchart LR
    API[Notification API] --> Crit[(critical queue)]
    API --> High[(high queue)]
    API --> Low[(low queue)]
    Crit --> W1[Workers]
    High --> W2[Workers]
    Low --> W3[Workers]
```

### Tool choice (short)

| Need | Tool |
|------|------|
| Task jobs + retries + routing | RabbitMQ / SQS |
| Event log + many consumers | Kafka |
| Small/medium app already on Redis | Redis Streams / BullMQ |

For this problem, **RabbitMQ or SQS-style work queues** are a strong default.

---

## 6. Core Concept 2: Retries

External providers fail. Retries are mandatory.

### Transient vs permanent failures

| Type | Example | Action |
|------|---------|--------|
| Transient | timeout, 429, 500 from provider | Retry with backoff |
| Permanent | invalid phone/email, unsubscribed | Do not retry; mark failed |

### Retry with exponential backoff

```text
Attempt 1: immediate
Attempt 2: after 10s
Attempt 3: after 30s
Attempt 4: after 2 min
Attempt 5: after 10 min
```

Add **jitter** so workers do not retry in sync and stampede the provider.

```mermaid
flowchart TD
    Send[Send to provider] --> R{Result}
    R -->|success| Done[Mark SENT]
    R -->|transient fail| T{Retries left?}
    T -->|Yes| Wait[Wait backoff + jitter]
    Wait --> Send
    T -->|No| DLQ[Dead Letter Queue]
    R -->|permanent fail| Fail[Mark FAILED]
```

### Dead Letter Queue (DLQ)

After max retries, move job to DLQ for inspection/replay.

Examples:

- provider outage lasted too long
- bad template payload
- unexpected error

### Provider rate limits

Retries should respect provider quotas. Combine with:

- per-provider worker concurrency limits
- token-bucket style send rate controls

---

## 7. Core Concept 3: Idempotency

Retries and at-least-once queues can deliver the same job more than once.

Without idempotency:

```text
OTP SMS sent twice
Payment receipt emailed 3 times
```

### What is idempotency here?

> Sending the same logical notification twice should not create duplicate user-facing messages.

### Idempotency keys

Caller sends a stable key:

```text
Idempotency-Key: order_55_shipped_email
```

or derive one:

```text
hash(userId + template + referenceId + channel)
```

### How it works

```mermaid
sequenceDiagram
    participant API
    participant DB
    participant Worker
    participant Provider

    API->>DB: Insert notification if key not seen
    alt Duplicate key
        DB-->>API: Return existing notificationId
    else New
        DB-->>API: Created
        API->>Worker: Enqueue
        Worker->>DB: Mark IN_PROGRESS if still sendable
        Worker->>Provider: Send
        Worker->>DB: Mark SENT
    end
```

### Practical checks

1. Unique constraint on idempotency key in DB
2. Worker checks status before send (`QUEUED` / `FAILED_RETRYABLE` only)
3. Provider-side idempotency keys when supported
4. Store provider message IDs to reconcile callbacks

### Real-life analogy

If a waiter submits the same order ticket twice, kitchen should recognize the ticket number and not cook two meals.

---

## 8. Core Concept 4: Multi-Channel

One notification event may fan out to multiple channels.

### Channels

| Channel | Good for | Notes |
|---------|----------|-------|
| Push | mobile alerts | needs device tokens |
| Email | receipts, newsletters | templates + unsubscribe |
| SMS | OTP, critical alerts | costly, strict rate limits |
| In-App | inbox/bell notifications | store in DB for later read |
| WhatsApp / etc. | regional messaging | provider-specific rules |

```mermaid
flowchart TB
    Event[ORDER_SHIPPED event] --> Dec[Notification Service]
    Dec --> Pref{User preferences + rules}
    Pref --> PushQ[Push job]
    Pref --> EmailQ[Email job]
    Pref --> InAppQ[In-App job]
```

### Fan-out models

#### 1) One job per channel (recommended)

Create separate queue jobs:

- `ntf_9f3a:PUSH`
- `ntf_9f3a:EMAIL`

Pros:

- retries isolated (email fail does not block push success)
- different worker pools/rates per channel

#### 2) One job does all channels

Simpler, but one slow channel delays others and retry logic gets messy.

### Preference and compliance rules

Before enqueue:

1. Is channel enabled for this template?
2. Did user opt out of promos?
3. Is quiet hours policy applicable?
4. Is this channel mandatory (OTP/security)?

Example:

```text
OTP → SMS allowed even if promo SMS is disabled
NEWSLETTER → must respect email unsubscribe
```

### Template rendering

Keep content templates separate from channel transport.

```text
template: ORDER_SHIPPED
data: {orderId, trackingId}
renderer → subject/body/push title/sms text
```

---

## 9. Core Concept 5: Priority

Not all notifications are equal.

| Priority | Examples | Target latency |
|----------|----------|----------------|
| CRITICAL | OTP, security alert, fraud | seconds |
| HIGH | order shipped, ride updates | near real time |
| LOW | promotions, reminders, digests | minutes OK |

### How to implement priority

#### 1) Separate queues (best practical approach)

Workers for critical queues are always scaled and never starved by low-priority bulk.

```mermaid
flowchart LR
    API --> CQ[(critical)]
    API --> HQ[(high)]
    API --> LQ[(low)]
    CQ --> CW[Critical workers]
    HQ --> HW[High workers]
    LQ --> LW[Low workers]
```

#### 2) Priority field inside one queue

Some brokers support priority messages. Can work, but busy low-priority load can still interfere depending on setup.

### Priority + multi-channel example

```text
OTP:
  priority = CRITICAL
  channel  = SMS
  queue    = q.sms.critical

ORDER_SHIPPED:
  priority = HIGH
  channels = PUSH, EMAIL
  queues   = q.push.high, q.email.high

WEEKLY_DEALS:
  priority = LOW
  channel  = EMAIL
  queue    = q.email.low
```

### Starvation caution

If low priority never runs during heavy high traffic, marketing emails stall. Keep dedicated worker capacity for low queues too, just smaller.

---

## 10. Data Model

### notifications

| Column | Meaning |
|--------|---------|
| `id` | notification id |
| `idempotency_key` | unique request key |
| `user_id` | recipient |
| `template` | template code |
| `priority` | CRITICAL/HIGH/LOW |
| `status` | QUEUED/SENT/PARTIAL/FAILED |
| `created_at` | created time |

### notification_deliveries (per channel)

| Column | Meaning |
|--------|---------|
| `id` | delivery id |
| `notification_id` | parent |
| `channel` | PUSH/EMAIL/SMS/IN_APP |
| `status` | QUEUED/SENT/FAILED |
| `attempt_count` | retries so far |
| `provider` | FCM/SES/Twilio... |
| `provider_msg_id` | external id |
| `last_error` | latest failure reason |

### user_preferences

```text
user_id, channel, category, enabled
```

### Why split notification vs delivery?

Because one event can succeed on push and fail on email. Multi-channel needs per-channel state.

---

## 11. End-to-End Flows

### OTP SMS (critical path)

```mermaid
sequenceDiagram
    participant Auth
    participant API as Notification API
    participant DB
    participant Q as q.sms.critical
    participant W as SMS Worker
    participant Tw as SMS Provider

    Auth->>API: Send OTP (Idempotency-Key)
    API->>DB: Insert notification + SMS delivery if new
    API->>Q: Enqueue SMS job
    API-->>Auth: QUEUED
    Q->>W: Job
    W->>Tw: Send SMS
    Tw-->>W: OK
    W->>DB: Mark SENT
```

### Order shipped (multi-channel)

```mermaid
flowchart TD
    API[Receive ORDER_SHIPPED] --> Save[Save notification]
    Save --> Pref[Apply preferences]
    Pref --> P[Enqueue PUSH high]
    Pref --> E[Enqueue EMAIL high]
    Pref --> I[Enqueue IN_APP high]
    P --> WP[Push worker]
    E --> WE[Email worker]
    I --> WI[In-app worker]
```

Each channel retries independently.

---

## 12. Putting It All Together

```mermaid
flowchart TB
    Services[Producer Services] --> GW[API Gateway + rate limits]
    GW --> NotifAPI[Notification API]
    NotifAPI --> DB[(Postgres)]
    NotifAPI --> QCrit[(Critical queues)]
    NotifAPI --> QHigh[(High queues)]
    NotifAPI --> QLow[(Low queues)]
    QCrit --> WorkersC[Critical workers]
    QHigh --> WorkersH[High workers]
    QLow --> WorkersL[Low workers]
    WorkersC --> Providers[Push / Email / SMS providers]
    WorkersH --> Providers
    WorkersL --> Providers
    Providers --> CB[Callbacks / delivery receipts]
    CB --> NotifAPI
    WorkersH --> DLQ[(DLQ)]
```

### Design choices summary

| Area | Choice | Why |
|------|--------|-----|
| Intake | Sync API + async queue | Fast producer response |
| Queues | Split by priority (and channel at scale) | Protect OTP from promo backlog |
| Retries | Exponential backoff + jitter + DLQ | Handle flaky providers |
| Idempotency | Idempotency-Key + DB uniqueness + worker guards | No duplicate sends |
| Multi-channel | One delivery job per channel | Independent success/failure |
| Priority | Separate queues + worker pools | Latency guarantees for critical alerts |

### System design sentence

> "Producers submit idempotent notification requests to an API that enqueues per-channel jobs into priority queues; workers send through providers with backoff retries and DLQ, so OTP stays fast while bulk email scales independently."

---

## 13. Trade-offs and Edge Cases

| Topic | Handling |
|-------|----------|
| Provider outage | Retry/backoff; circuit breaker; DLQ | 
| Duplicate producer events | Idempotency key unique constraint |
| User opted out of promo | Drop/skip channel before enqueue |
| Wrong channel data (no device token) | Mark channel failed permanently |
| Huge campaign spike | Separate low-priority queues + throttle | 
| Partial success | Status `PARTIAL` if some channels sent |
| Callback arrives late | Update delivery by provider_msg_id |
| PII in logs | Mask phone/email in worker logs |
| Exactly-once desire | Aim at-least-once + idempotent send |

### Failure isolation tip

Keep email provider issues from taking down SMS OTP by using different queues and worker pools.

---

## 14. Edge-Cases Checklist

Use this as an interview self-check. Tick each item you explicitly covered.

### Intake and idempotency
- [ ] Duplicate producer requests handled with Idempotency-Key
- [ ] Unique DB constraint prevents double-create
- [ ] Worker checks status before send (no double SMS/email)
- [ ] Provider idempotency keys used when available

### Queues and retries
- [ ] Transient vs permanent failures distinguished
- [ ] Exponential backoff + jitter configured
- [ ] Max retry limit exists
- [ ] DLQ captures poison / repeatedly failing jobs
- [ ] Provider rate limits considered in worker concurrency

### Multi-channel
- [ ] One delivery job/record per channel
- [ ] Partial success supported (push sent, email failed)
- [ ] Missing device token / invalid email handled
- [ ] User opt-out / unsubscribe respected for promos
- [ ] Mandatory channels (OTP) can override promo preferences

### Priority and isolation
- [ ] OTP/critical alerts not blocked by newsletters
- [ ] Separate queues / worker pools for priorities
- [ ] Low-priority starvation considered
- [ ] Email outage cannot delay SMS OTP path

### Data and privacy
- [ ] Delivery callbacks update correct records
- [ ] PII (phone/email) masked in logs
- [ ] Quiet hours policy considered for non-critical sends

---

## 15. Quick Recap

| Concept | One-line takeaway |
|---------|-------------------|
| Queues | Async buffer between API and providers |
| Retries | Recover from transient provider failures |
| Backoff + jitter | Avoid retry storms |
| DLQ | Quarantine repeatedly failing jobs |
| Idempotency | Same logical notify ≠ duplicate message |
| Multi-channel | Fan-out with per-channel delivery state |
| Priority | Critical alerts get dedicated fast lanes |

### Remember this sentence

> **A solid notification system is an idempotent, priority-aware queue pipeline that fans out to multiple channels and retries safely.**

---

## 16. Practice Questions

1. Why should notification sending be async behind a queue?
2. Why split OTP and newsletter into different queues?
3. What is the difference between transient and permanent provider failures?
4. How does an idempotency key prevent duplicate OTP SMS?
5. Why create one delivery record/job per channel instead of one combined job?
6. How do quiet hours / unsubscribe preferences change enqueue decisions?
7. What belongs in a DLQ for this system?
8. Give a design where email outage does not delay OTP SMS.

Write answers in your own words.
