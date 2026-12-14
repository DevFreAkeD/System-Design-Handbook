# System Design Case Study: UPI / Real-Time Payment System

> **Who is this for?** Beginners learning system design who want to understand how real-time bank-to-bank payments work safely at massive scale.
>
> **What you will learn:** How to design a real-time payment switch (UPI style) that handles **15,000+ transactions per second** across hundreds of banks, using **idempotency keys**, **double-entry ledgers**, **saga / compensation flows**, **pending-state reconciliation**, and strict **ACID guarantees**.
>
> **Disclaimer:** This is a **hypothetical learning case study**. Numbers and architecture are educational assumptions, not real NPCI / UPI infrastructure.
>
> **Related:** [Databases (SQL vs NoSQL)](../fundamentals/03-databases-sql-vs-nosql.md) · [CAP Theorem & Consistency](../fundamentals/04-cap-theorem-and-consistency.md) · [Availability & Fault Tolerance](../fundamentals/08-availability-and-fault-tolerance.md) · [PostgreSQL](../technologies/02-postgresql.md) · [Apache Kafka](../technologies/04-kafka.md)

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

Asha scans a QR code at a coffee shop and pays **Rs 250** from her HDFC account to the shop's SBI account using `shop@sbi`.

In under 3 seconds:

1. Her bank verifies her encrypted PIN and debits Rs 250.
2. The shop's bank credits Rs 250.
3. Both apps show "Payment Successful".

The real engineering challenge is **partial failure across independent external banks**:

- What if HDFC debits Rs 250, and then the network times out before SBI replies?
- What if Asha taps "Pay" twice because her 4G signal flickered?
- Money must **never** be created out of thin air, and must **never** vanish silently.

### What is in scope?

- VPA (Virtual Payment Address) resolution (`shop@sbi` -> bank + account)
- Real-time bank-to-bank debit and credit orchestration
- Strict idempotency and append-only ledger
- Pending-state reconciliation and automated reversals

### What is out of scope?

- Core banking systems inside individual banks
- Credit card / loan underwriting

---

### 1.1 Functional Requirements

1. **VPA resolution:** Resolve `shop@sbi` to the payee's bank and verified name before paying.
2. **Real-time transfer:** Debit payer's bank and credit payee's bank in one orchestrated flow.
3. **PIN security:** Forward encrypted UPI PIN directly to the payer's bank (the switch never sees plaintext PINs).
4. **Idempotency:** Retrying the same payment request never double-debits the payer.
5. **Status & reconciliation:** Automatically resolve timed-out (`PENDING`) transactions and reverse failed credits.

---

### 1.2 Non-Functional Requirements

| Need | Target | Why |
|------|--------|-----|
| Strict accuracy | Zero lost or duplicated money | Financial compliance and public trust |
| End-to-end latency | Under 3 seconds (p95) | Users wait at a shop counter |
| Throughput | 15,000+ TPS peak | National-scale daily payments |
| High availability | 99.99% | Payments run 24x7 |
| Auditability | Immutable append-only ledger | Regulatory audits and disputes |

---

### 1.3 Capacity Estimation

#### Assumptions

- 500 million transactions per day
- Average transaction + ledger records: ~2 KB
- Peak-to-average ratio: 3x (evening rush / festivals)

#### 1) Throughput (TPS)

```text
Average TPS: 500,000,000 / 86,400 ≈ 5,800 TPS
Peak TPS (3x):                    ≈ 17,500 TPS
```

#### 2) Storage

```text
Daily storage:  500M x 2 KB = 1 TB/day
Yearly storage: ~365 TB/year (before replication; hot data kept 90 days in DB, older archived to S3)
```

Key insight:

> **The hardest part is not raw storage. It is coordinating two independent external banks safely over unreliable networks without ever double-charging or losing money.**

---

## Step 2: Design (Basic -> HLD -> LLD)

### 2.1 Basic Design (Start Simple)

```mermaid
flowchart LR
    App[Payment App] --> Switch[Payment Switch]
    Switch --> BankA[Payer Bank]
    Switch --> BankB[Payee Bank]
```

#### Why this fails in production
If Bank A debits Rs 250 and Bank B times out, a naive switch either retries blindly (risking double credit) or returns "Failed" while Bank A still holds the user's money.

---

### 2.2 High-Level Design (HLD)

```mermaid
flowchart TB
    App[Payer App<br/>GPay / PhonePe] --> GW[API Gateway + mTLS + Rate Limit]
    GW --> Orch[Payment Orchestrator<br/>State Machine]

    Orch --> VPA[(VPA Directory Cache<br/>Redis)]
    Orch --> Ledger[(Sharded PostgreSQL<br/>Transactions + Ledger)]
    Orch --> Fraud[Real-Time Fraud Engine]

    Orch --> BankGW[Bank Connector Pool<br/>Per-Bank Circuit Breakers]
    BankGW --> BankA[Payer Bank - Debit]
    BankGW --> BankB[Payee Bank - Credit]

    Orch --> Kafka[(Kafka: payment-events)]
    Kafka --> Recon[Reconciliation & Reversal Worker]
    Kafka --> Notif[Notification Service]
    Kafka --> Settle[T+1 Settlement & Audit Store]
```

#### Component responsibilities

| Component | Job |
|-----------|-----|
| API Gateway | Mutual TLS (mTLS) with payment apps, rate limiting, signature verification |
| Payment Orchestrator | Drives each payment through a strict state machine (`INITIATED -> DEBITED -> COMPLETED`) |
| VPA Directory Cache | Fast Redis lookup of `shop@sbi` -> bank routing details |
| Sharded PostgreSQL | Stores `transactions` (unique `txn_id`) and append-only `ledger_entries` |
| Bank Connector Pool | Isolated connection pools + circuit breakers per bank so one slow bank cannot stall others |
| Reconciliation Worker | Resolves `PENDING` transactions via bank status APIs and executes reversals |

---

### 2.3 Core Workflows

#### A) Happy Path (Debit -> Credit -> Confirm)

```mermaid
sequenceDiagram
    participant U as Payer App
    participant O as Orchestrator
    participant L as Ledger DB
    participant A as Payer Bank (HDFC)
    participant B as Payee Bank (SBI)

    U->>O: POST /v1/pay {txn_id: T100, amount: 25000, encryptedPin}
    O->>L: INSERT txn T100 (status = INITIATED, PK = T100)
    O->>A: ReqDebit (T100, Rs 250, encryptedPin)
    A-->>O: Debit SUCCESS
    O->>L: UPDATE T100 -> DEBITED + INSERT DEBIT ledger row
    O->>B: ReqCredit (T100, Rs 250)
    B-->>O: Credit SUCCESS
    O->>L: UPDATE T100 -> COMPLETED + INSERT CREDIT ledger row
    O-->>U: 200 Payment Successful
```

#### B) Partial Failure Handling (Saga + Reversal)

Because HDFC and SBI are separate institutions, you **cannot** use a single SQL transaction (2PC does not work across external banks). Instead, use a **Saga**:

1. **Bank B explicitly rejects credit** (for example, payee account closed):
   - Orchestrator transitions `T100` to `REVERSAL_PENDING`.
   - Sends `ReqReversal(T100)` to Bank A to refund Rs 250.
   - On confirmation, marks `T100` as `REVERSED`.
2. **Bank B times out (unknown state!):**
   - **Never** immediately reverse! Bank B might have credited the shop 100 ms after the timeout.
   - Mark `T100` as `PENDING` and tell the user "Payment Pending".
   - The **Reconciliation Worker** calls `CheckStatus(T100)` on Bank B with exponential backoff until Bank B returns a definitive `SUCCESS` or `FAILED`. Only on definitive `FAILED` does it trigger a reversal at Bank A.

---

### 2.4 Low-Level Design (LLD)

#### 2.4.1 Data Models (Append-Only Double-Entry Ledger)

```sql
CREATE TABLE transactions (
  txn_id           UUID PRIMARY KEY,           -- idempotency key!
  payer_vpa        VARCHAR(100) NOT NULL,
  payee_vpa        VARCHAR(100) NOT NULL,
  amount_paise     BIGINT NOT NULL CHECK (amount_paise > 0),
  status           VARCHAR(25) NOT NULL,       -- INITIATED, DEBITED, COMPLETED, PENDING, REVERSAL_PENDING, REVERSED, FAILED
  created_at       TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at       TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE ledger_entries (
  entry_id         BIGSERIAL PRIMARY KEY,
  txn_id           UUID NOT NULL REFERENCES transactions(txn_id),
  account_id       VARCHAR(64) NOT NULL,
  direction        VARCHAR(6) NOT NULL,        -- DEBIT or CREDIT
  amount_paise     BIGINT NOT NULL,
  created_at       TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

- **Integer paise (`BIGINT`):** Never use `FLOAT` for money (floating-point rounding bugs lose cents).
- **Idempotency:** Retrying `txn_id = T100` hits the `PRIMARY KEY` constraint and returns the existing transaction's status instead of debiting again.

#### 2.4.2 Representative API

```http
POST /v1/payments/transfer
Content-Type: application/json

{
  "txnId": "550e8400-e29b-41d4-a716-446655440000",
  "payerVpa": "asha@hdfcbank",
  "payeeVpa": "shop@sbi",
  "amountPaise": 25000,
  "encryptedPinBlock": "base64_hsm_encrypted_blob"
}
```

```json
{
  "txnId": "550e8400-e29b-41d4-a716-446655440000",
  "status": "COMPLETED",
  "rrn": "634512987654",
  "completedAt": "2026-12-10T10:15:02Z"
}
```

#### 2.4.3 Scaling & Sharding Strategy

- Shard PostgreSQL by `txn_id` (consistent hashing) so 17,500 TPS spreads evenly across 16+ database shards.
- Every bank connector has its own bounded thread/connection pool and circuit breaker (bulkhead pattern).

---

### 2.5 Technology Selection

| Component | Choice | Why |
|-----------|--------|-----|
| Transaction & Ledger DB | Sharded PostgreSQL | ACID transactions, strict uniqueness on `txn_id` |
| VPA directory cache | Redis | Sub-millisecond VPA-to-bank resolution |
| Async reconciliation & settlement | Apache Kafka | Durable event stream for reversals and T+1 settlement |
| Bank transport | mTLS + Circuit Breakers | Encrypted bank-grade transport + fault isolation |

---

## Step 3: Edge Cases, Trade-offs, Bottlenecks

### Critical Scenarios

1. **User taps "Pay" twice on flaky 4G:**
   The app reuses the same `txnId` for retries. The switch sees `txnId` already exists and returns its current status with zero double-debit.
2. **One bank (Bank X) goes down:**
   The per-bank circuit breaker for Bank X opens after 50% timeouts, returning fast "Bank X temporarily unavailable" errors without blocking HDFC or SBI traffic.
3. **End-of-day bank mismatch:**
   A T+1 Settlement Batch compares the switch's `ledger_entries` against each bank's settlement file to catch and auto-adjust any rare edge cases.

### 3.1 Failure Handling & Disaster Recovery

| Failure | Impact | Mitigation |
|---------|--------|------------|
| Switch node crashes mid-payment | Txn stuck in `DEBITED` | Reconciliation worker scans stale `DEBITED`/`PENDING` rows and resolves via bank status APIs |
| Primary DB region outage | Payments pause | Active-Active multi-region switch with synchronous cross-AZ replication |
| Fraud spike | Stolen accounts drained | Real-time velocity rules (max amount/day, suspicious device checks) before `ReqDebit` |

### 3.2 Monitoring & Observability

- **Per-bank dashboard:** success %, p95 latency, timeout %, circuit-breaker state
- **Money safety alerts (P0):** transactions stuck in `PENDING` > 5 min, unreversed `DEBITED` txns, ledger sum imbalance (must always be 0!)

### 3.3 Cost Estimation (Rough)

- **Sharded PostgreSQL (Multi-AZ):** ~$15,000 to $30,000/month at 17,500 TPS
- **Kafka + Redis + Orchestrator fleet:** ~$10,000/month
- **HSM (Hardware Security Modules) & private bank leased lines:** Major compliance cost in real deployments

### 3.4 Architecture Trade-offs

| Decision | Benefit | Cost |
|----------|---------|------|
| Saga + reversals instead of 2PC | Works across independent banks, high TPS | Brief `PENDING` state on timeouts |
| Integer paise + append-only ledger | Exact math, full audit trail | More storage than overwriting a balance column |
| Per-bank circuit breakers | Isolates slow banks | Fast-fails that bank during brief blips |
| Client-generated `txnId` | 100% safe mobile retries | App must persist `txnId` across retries |

### 3.5 Edge-Cases Checklist

- [ ] Duplicate client retry with same `txnId` never double-debits
- [ ] Money is stored in integer paise/cents (`BIGINT`), never floating point
- [ ] Payee bank timeout moves txn to `PENDING` (never reverses blindly before checking status)
- [ ] Payee bank explicit failure triggers idempotent reversal at payer bank
- [ ] Per-bank circuit breaker stops one slow bank from exhausting switch threads
- [ ] Append-only ledger supports T+1 bank settlement and audits

---

## Quick Recap

| Concept | One-line takeaway |
|---------|-------------------|
| Idempotency key (`txnId`) | Makes mobile retries 100% safe |
| Saga + reversal | Coordinates two external banks without 2PC |
| `PENDING` state | Prevents reversing a payment that actually succeeded |
| Append-only ledger | Guarantees auditability and exact accounting |
| Per-bank circuit breaker | Isolates a struggling bank from the rest of the network |

### Remember this sentence

> **In real-time payments, use strict idempotency keys, an append-only ledger in integer cents, and a state machine that checks status before reversing on timeouts.**

---

## Practice Questions

1. Why can you not use a single SQL transaction (2PC) across HDFC and SBI?
2. Suppose HDFC debits Rs 250 and the call to SBI times out. Why is it dangerous to immediately refund HDFC without checking SBI's status first?
3. Why should money always be stored as integer paise/cents (`BIGINT`) instead of `FLOAT` or `DOUBLE`?
4. How does a per-bank circuit breaker protect the entire payment switch when one bank's servers slow down?
5. What happens if a user's phone loses signal right after tapping "Pay" and retries the exact same request 3 seconds later?
