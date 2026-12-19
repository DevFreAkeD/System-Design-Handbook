# Problem: Distributed Job Scheduler

> **Who is this for?** Beginners practicing system design problems.
>
> **What you will design:** A cron-like scheduler that runs millions of jobs across many workers: one-time jobs, recurring schedules, retries with backoff, and no double-runs when two workers race.
>
> **Core concepts in this problem:** Cron expressions, job leases, exactly-once-ish execution, idempotent handlers, retries and DLQ, partitioning the schedule.
>
> **Related:** [Message Queues](../fundamentals/05-message-queues.md) · [Availability & Fault Tolerance](../fundamentals/08-availability-and-fault-tolerance.md) · [Sync vs Async](../decision-guides/06-sync-vs-async.md) · [Redis](../technologies/01-redis.md) · [PostgreSQL](../technologies/02-postgresql.md) · [Kafka](../technologies/04-kafka.md) · [Notification Service](03-notification-service.md)

---

## Table of Contents

- [Problem: Distributed Job Scheduler](#problem-distributed-job-scheduler)
  - [Table of Contents](#table-of-contents)
  - [1. Problem Statement](#1-problem-statement)
  - [2. Requirements](#2-requirements)
    - [Functional](#functional)
    - [Non-Functional](#non-functional)
    - [Out of scope for v1](#out-of-scope-for-v1)
  - [3. Capacity Estimation](#3-capacity-estimation)
  - [4. APIs](#4-apis)
    - [Create job](#create-job)
    - [Control](#control)
  - [5. High-Level Design](#5-high-level-design)
  - [6. Core Concept 1: Job Model and Cron](#6-core-concept-1-job-model-and-cron)
  - [7. Core Concept 2: Scheduling Tick and Due Queue](#7-core-concept-2-scheduling-tick-and-due-queue)
  - [8. Core Concept 3: Leases (Exactly-Once-ish)](#8-core-concept-3-leases-exactly-once-ish)
    - [Lease algorithm](#lease-algorithm)
  - [9. Core Concept 4: Retries, Backoff, and DLQ](#9-core-concept-4-retries-backoff-and-dlq)
  - [10. Core Concept 5: Sharding the Scheduler](#10-core-concept-5-sharding-the-scheduler)
  - [11. Data Model](#11-data-model)
  - [12. End-to-End Flows](#12-end-to-end-flows)
    - [Recurring job fires](#recurring-job-fires)
  - [13. Putting It All Together](#13-putting-it-all-together)
    - [System design sentence](#system-design-sentence)
  - [14. Trade-offs](#14-trade-offs)
  - [15. Edge-Cases Checklist](#15-edge-cases-checklist)
    - [Correctness](#correctness)
    - [Failure](#failure)
    - [Scale](#scale)
  - [16. Quick Recap](#16-quick-recap)
    - [Remember this sentence](#remember-this-sentence)
  - [17. Practice Questions](#17-practice-questions)

---

## 1. Problem Statement

Design a distributed job scheduler (like cron at cloud scale):

```text
Job: "send weekly digest"
Schedule: every Monday 09:00 IST
Handler: email-service / digest
```

When Monday 09:00 hits, **exactly one worker** should run it (or at most once with safe retries), even if 50 scheduler nodes are alive.

```mermaid
flowchart LR
    API[Create / update jobs] --> Store[(Job store)]
    Store --> Sched[Scheduler nodes]
    Sched --> Queue[Due job queue]
    Queue --> Workers[Workers]
    Workers --> Handler[Downstream services]
```

---

## 2. Requirements

### Functional

1. Create one-time and recurring jobs (cron or fixed interval)
2. Pause, resume, and cancel jobs
3. Execute job handlers via HTTP webhook or queue message
4. Retry failed runs with backoff
5. View run history and next run time

### Non-Functional

| Need | Why |
|------|-----|
| No double execution for the same run (best effort) | Duplicate charges / duplicate emails |
| High availability | Missed crons break business SLAs |
| Scale to millions of jobs | SaaS / multi-tenant |
| Predictable delay (seconds, not minutes) | "Run at 09:00" should not mean 09:15 |
| Auditable history | Debug "why did this fire twice?" |

### Out of scope for v1

- Full workflow DAG engine (Airflow-style dependencies)
- Sub-second real-time streaming triggers

---

## 3. Capacity Estimation

Assumptions:

- 10 million registered jobs
- 5% fire per day on average = 500,000 runs/day
- Peak: New Year / Monday morning burst = 50,000 due jobs in one minute ≈ **833/s**
- History kept 30 days

```text
Job metadata: 10M x 1 KB ≈ 10 GB
Run history:  500k/day x 30 x 500 bytes ≈ 7.5 GB/month
```

Key insight:

> **Polling every job every second does not scale.** Index jobs by `next_run_at` and only claim those that are due.

---

## 4. APIs

### Create job

```http
POST /v1/jobs
{
  "name": "weekly-digest",
  "cron": "0 9 * * 1",
  "timezone": "Asia/Kolkata",
  "handler": { "type": "http", "url": "https://email/digest" },
  "payload": { "template": "weekly" },
  "retry": { "maxAttempts": 5, "backoffSeconds": 60 }
}
```

### Control

```http
POST /v1/jobs/{jobId}/pause
POST /v1/jobs/{jobId}/resume
DELETE /v1/jobs/{jobId}
GET /v1/jobs/{jobId}/runs?limit=20
```

---

## 5. High-Level Design

```mermaid
flowchart TB
    Client --> API[Scheduler API]
    API --> DB[(Jobs DB<br/>next_run_at indexed)]
    API --> Hist[(Run history)]

    Tick[Scheduler tickers<br/>sharded] --> DB
    Tick -->|claim due jobs| Queue[(Kafka / Redis queue)]
    Queue --> W[Workers]
    W --> Lease[(Lease store Redis/DB)]
    W --> Target[HTTP / consumer handlers]
    W --> Hist
```

Split roles:

| Role | Job |
|------|-----|
| API | CRUD jobs, compute next run |
| Ticker | Finds due jobs, enqueues run intents |
| Worker | Acquires lease, executes handler, records result |

---

## 6. Core Concept 1: Job Model and Cron

```text
job_id
schedule_type: CRON | INTERVAL | ONCE
cron / interval_seconds / run_at
timezone
handler + payload
status: ACTIVE | PAUSED | CANCELLED
next_run_at
attempt_policy
```

On success of a recurring job, set:

```text
next_run_at = cron_parser.next(after = now, tz)
```

**Always store `next_run_at` in UTC** and convert with the job's timezone when computing. DST bugs are classic interview traps.

---

## 7. Core Concept 2: Scheduling Tick and Due Queue

Every ticker loop (for example every 1 second):

```sql
SELECT job_id FROM jobs
WHERE status = 'ACTIVE' AND next_run_at <= NOW()
ORDER BY next_run_at
LIMIT 500
FOR UPDATE SKIP LOCKED;
```

Then for each row:

1. Create a `job_run` row with status `PENDING` and unique `(job_id, scheduled_for)`
2. Advance `next_run_at` to the following occurrence (even before execution finishes)
3. Publish `run_id` to the worker queue

`SKIP LOCKED` lets many tickers share one DB without blocking each other.

**Why advance `next_run_at` before execution?**
So a slow handler does not cause the same cron minute to enqueue again every tick.

---

## 8. Core Concept 3: Leases (Exactly-Once-ish)

True exactly-once across networks is impossible. Aim for **at-most-once delivery + idempotent handlers**, or **at-least-once with a lease**.

### Lease algorithm

```text
Worker pops run_id
Try: UPDATE job_runs SET status='RUNNING', locked_by=worker, lease_until=now+30s
     WHERE run_id=? AND status IN ('PENDING','FAILED_RETRYABLE')
If no row updated -> another worker owns it; stop
Execute handler
If success: status=SUCCESS
If fail: status=FAILED_RETRYABLE or DEAD; schedule retry
Heartbeat: extend lease_until while still running
```

If a worker dies, lease expires and another worker may reclaim the run (**at-least-once**). Handlers must be **idempotent** (use `run_id` as idempotency key downstream).

```mermaid
sequenceDiagram
    participant T as Ticker
    participant Q as Queue
    participant W1 as Worker 1
    participant W2 as Worker 2
    participant DB as Runs DB

    T->>Q: enqueue run_99
    Q->>W1: deliver run_99
    Q->>W2: redeliver run_99
    W1->>DB: claim lease run_99
    DB-->>W1: OK
    W2->>DB: claim lease run_99
    DB-->>W2: reject (already locked)
```

---

## 9. Core Concept 4: Retries, Backoff, and DLQ

| Attempt | Action |
|---------|--------|
| 1..N-1 fail | `next_attempt_at = now + backoff * 2^attempt + jitter` |
| N fails | Move to **Dead Letter** for human inspection |
| Success | Persist result, clear lease |

Use **jitter** so 10,000 failing jobs do not retry in the same second (retry storm).

---

## 10. Core Concept 5: Sharding the Scheduler

| Strategy | How | Benefit |
|----------|-----|---------|
| Hash `job_id` | Ticker owns shard `hash % N` | Even load |
| Time buckets | Due-time partitions | Smooth polls |
| Queue partitions | Kafka partition by `job_id` | Ordered runs per job |

**Per-job ordering:** for one `job_id`, avoid overlapping runs unless `allow_parallel` is true. Check `RUNNING` before claim, or use a job-level mutex.

---

## 11. Data Model

```text
jobs
  job_id PK
  cron, timezone, handler_json, payload_json
  status, next_run_at, shard_id
  max_attempts, backoff_seconds

job_runs
  run_id PK
  job_id
  scheduled_for
  status  -- PENDING, RUNNING, SUCCESS, FAILED_RETRYABLE, DEAD
  attempt
  locked_by, lease_until
  error_message
  UNIQUE (job_id, scheduled_for)
```

---

## 12. End-to-End Flows

### Recurring job fires

```mermaid
sequenceDiagram
    participant Tick as Ticker
    participant DB as Jobs DB
    participant Q as Queue
    participant W as Worker
    participant H as Handler

    Tick->>DB: Claim due jobs (SKIP LOCKED)
    Tick->>DB: Insert job_run + bump next_run_at
    Tick->>Q: Publish run_id
    W->>DB: Acquire lease
    W->>H: POST with Idempotency-Key=run_id
    H-->>W: 200
    W->>DB: Mark SUCCESS
```

---

## 13. Putting It All Together

### System design sentence

> "Jobs store `next_run_at` in a DB. Sharded tickers claim due rows with `SKIP LOCKED`, enqueue run intents, and advance the next time immediately. Workers take short leases so crashes can retry safely, and handlers use `run_id` for idempotency."

---

## 14. Trade-offs

| Decision | Benefit | Cost |
|----------|---------|------|
| Advance `next_run_at` before run | No duplicate enqueue | If enqueue fails, need repair |
| At-least-once + idempotency | Simple, reliable | Handler must tolerate retries |
| DB as source of truth | Strong audit | Polling limits QPS |
| Kafka between ticker and worker | Smooth spikes | Extra moving part |

---

## 15. Edge-Cases Checklist

### Correctness
- [ ] Unique `(job_id, scheduled_for)` prevents duplicate runs for the same tick
- [ ] Lease expiry recovers dead workers
- [ ] Handler called with idempotency key
- [ ] Overlapping runs disabled by default for the same job
- [ ] Timezone / DST handled when computing next run

### Failure
- [ ] Ticker crash mid-claim: `SKIP LOCKED` / transaction boundaries safe
- [ ] Enqueue failed after bumping `next_run_at`: reconciler re-enqueues pending runs
- [ ] Retry storms prevented with jitter
- [ ] Dead-letter queue for poison jobs

### Scale
- [ ] Index on `(status, next_run_at)`
- [ ] Tickers sharded
- [ ] History retention / archival policy

---

## 16. Quick Recap

| Concept | One-line takeaway |
|---------|-------------------|
| `next_run_at` | Index of what is due; do not scan all jobs |
| SKIP LOCKED | Many tickers share one due set |
| Lease | Makes execution exclusive for a while |
| Idempotency | Safe under at-least-once delivery |
| Backoff + jitter | Retries without stampedes |

### Remember this sentence

> **A distributed scheduler claims due jobs by time, leases each run so only one worker executes it, and relies on idempotent handlers for safe retries.**

---

## 17. Practice Questions

1. Why is polling every job every second a bad design?
2. Why advance `next_run_at` before the handler finishes?
3. What does a lease expire mean for exactly-once guarantees?
4. How does `FOR UPDATE SKIP LOCKED` help multiple tickers?
5. Why add jitter to retry backoff?

Write answers in your own words.
