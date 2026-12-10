# How to Choose Consistency (Strong vs Eventual, Per Feature)

> **Who is this for?** Anyone preparing for system design interviews who gets asked: *"Does this need strong consistency or eventual consistency? Why?"*
>
> **What you will learn:** A practical way to pick consistency **per feature** (not one label for the whole app), when strong / read-your-writes / causal / eventual consistency fits, how to explain trade-offs, interview templates, anti-patterns, and real examples.
>
> **Related:** [CAP Theorem & Consistency](../fundamentals/04-cap-theorem-and-consistency.md) · [Databases (SQL vs NoSQL)](../fundamentals/03-databases-sql-vs-nosql.md) · [Caching](../fundamentals/02-caching.md) · [Availability & Fault Tolerance](../fundamentals/08-availability-and-fault-tolerance.md)

---

## Table of Contents

1. [The Interview Question Behind Every Consistency Choice](#1-the-interview-question-behind-every-consistency-choice)
2. [Clarify Requirements First](#2-clarify-requirements-first)
3. [The Consistency Spectrum](#3-the-consistency-spectrum)
4. [The Golden Rule: Decide Per Feature, Not Per Company](#4-the-golden-rule-decide-per-feature-not-per-company)
5. [The Decision Checklist](#5-the-decision-checklist)
6. [Decision Flow](#6-decision-flow)
7. [Strong vs Eventual (Deep Comparison)](#7-strong-vs-eventual-deep-comparison)
8. [The Middle Ground: Read-Your-Writes & Causal](#8-the-middle-ground-read-your-writes--causal)
9. [How to Implement Each Level in Practice](#9-how-to-implement-each-level-in-practice)
10. [Interview Answer Template](#10-interview-answer-template)
11. [Example 1: Ecommerce (Amazon / Flipkart Style)](#11-example-1-ecommerce-amazon--flipkart-style)
12. [Example 2: Social Media (Instagram Style)](#12-example-2-social-media-instagram-style)
13. [Example 3: Ticket Booking & Payments](#13-example-3-ticket-booking--payments)
14. [Anti-Patterns Interviewers Catch](#14-anti-patterns-interviewers-catch)
15. [One-Page Cheat Sheet](#15-one-page-cheat-sheet)
16. [Practice Questions](#16-practice-questions)
17. [Quick Recap](#17-quick-recap)

---

## 1. The Interview Question Behind Every Consistency Choice

Interviewers rarely accept "our system is strongly consistent" or "our system is eventually consistent" as a blanket statement. They want to hear:

> Can you judge **what breaks if a user sees 5-second-old data**, and pick the cheapest consistency level that protects the business?

Bad answer:

> "Everything should be strongly consistent so there are no bugs."

Good answer:

> "Checkout payment and inventory deduction need strong consistency so we never double-charge or oversell. Product reviews, view counts, and recommendations can be eventually consistent for lower latency and higher availability. Profile edits should at least give read-your-writes so the user sees their own change right away."

Same interview. Much stronger signal.

```mermaid
flowchart LR
    Q[What consistency?] --> A[Break into features]
    A --> B[Ask: What if data is 5s stale?]
    B --> C[High harm -> Strong]
    B --> D[Low harm -> Eventual]
```

---

## 2. Clarify Requirements First

For each feature in your design, ask:

1. What happens if a user sees **stale data for 5 seconds**?
2. What happens if **two users update the same record** at the same time?
3. What happens if the feature returns an **error during a network issue** vs serving slightly old data?
4. Is this **money, inventory, identity, permissions, or engagement metrics**?
5. Are users in **one region** or **worldwide**? (Cross-region strong consistency adds real latency.)

---

## 3. The Consistency Spectrum

Consistency is not just an on/off switch. Think of four practical levels:

```mermaid
flowchart LR
    S[Strong Consistency<br/>Everyone sees latest write] --> C[Causal Consistency<br/>Cause seen before effect]
    C --> RYW[Read-Your-Writes<br/>You see your own latest write]
    RYW --> E[Eventual Consistency<br/>All copies catch up later]
```

| Level | Plain meaning | Real-life example |
|-------|---------------|-------------------|
| **Strong** | Every read sees the latest committed write | Bank balance after UPI debit |
| **Causal** | If B depends on A, nobody sees B before A | Comment reply never appears before the original comment |
| **Read-Your-Writes** | You immediately see your own update; others may see it a moment later | You edit your profile bio and refresh |
| **Eventual** | Copies may disagree briefly, then converge | Instagram like count or YouTube views |

---

## 4. The Golden Rule: Decide Per Feature, Not Per Company

Real apps are **never** 100% strong or 100% eventual.

One single app mixes them by subsystem:

```mermaid
flowchart TB
    App[One Application] --> F1[Payments / Ledger<br/>Strong]
    App --> F2[Profile Edit<br/>Read-Your-Writes]
    App --> F3[Comments & Replies<br/>Causal]
    App --> F4[Likes / Views / Feed<br/>Eventual]
```

Choosing consistency **per feature** is one of the fastest ways to sound like a senior engineer in an interview.

---

## 5. The Decision Checklist

| Feature / Question | Recommended level | Why |
|--------------------|-------------------|-----|
| Money movement, wallet debit, ledger? | **Strong** | Wrong balance causes financial loss |
| Limited inventory (last seat, flash sale stock, coupon use)? | **Strong** | Two buyers cannot get the same seat |
| Unique usernames, email signup, one-time license key? | **Strong** | Must not allow duplicates |
| Auth password change, ban, revoke access? | **Strong** (or very tight bounds) | Security and privacy risk |
| User edits profile, posts a tweet, adds to cart, then refreshes? | **Read-Your-Writes** | User gets confused if their own change vanishes |
| Comment threads, chat replies? | **Causal** | Seeing an answer before the question breaks UX |
| Likes, views, follower counts, trending lists? | **Eventual** | Off by a little for seconds hurts nobody |
| Home feed, search index, analytics dashboards? | **Eventual** | Speed and uptime beat instant global sync |

---

## 6. Decision Flow

```mermaid
flowchart TD
    Start[Pick one feature] --> Q1{Can stale data cause money loss,<br/>double booking, or security bug?}
    Q1 -->|Yes| Strong[Strong Consistency<br/>Primary DB + transactions]
    Q1 -->|No| Q2{Will the user feel broken if they<br/>do not see their own edit right away?}
    Q2 -->|Yes| RYW[Read-Your-Writes<br/>Route user reads to primary briefly]
    Q2 -->|No| Q3{Does event B depend on event A<br/>being visible first?}
    Q3 -->|Yes| Causal[Causal Consistency]
    Q3 -->|No| Eventual[Eventual Consistency<br/>Replicas + Cache + Async Queues]
```

---

## 7. Strong vs Eventual (Deep Comparison)

| Point | Strong Consistency | Eventual Consistency |
|-------|--------------------|----------------------|
| Freshness | Always latest write | May lag by ms to minutes |
| Latency | Higher (especially across regions) | Lower (serve from local replica/cache) |
| Availability during partition | May reject writes/reads (CP leaning) | Keeps serving (AP leaning) |
| Write throughput | Harder to scale globally | Easier to scale horizontally |
| App code complexity | Simpler to reason about | Must handle stale reads and conflicts |
| Cost | Higher for global scale | Lower per read/write |
| Best for | Money, bookings, uniqueness, security | Feeds, counts, search, recommendations |

### Remember PACELC here

Even when nothing is broken:

- **Strong consistency** often trades away **latency** (waiting for replicas/quorums to agree).
- **Eventual consistency** gives you **low latency**, trading away instant freshness.

---

## 8. The Middle Ground: Read-Your-Writes & Causal

Many beginners only know Strong vs Eventual. Knowing these two fixes real UX bugs cheaply.

### Read-Your-Writes (Session consistency)

**Problem:** User updates their profile photo, refreshes the page, hits a lagging read replica, and sees the old photo. They think the save failed.

**Simple fixes:**

1. Route that user's reads to the **primary DB** for a few seconds after a write.
2. Or store a timestamp/version in the user's session and only read from a replica caught up to that version.
3. Or update the user's cache entry immediately on write.

```mermaid
sequenceDiagram
    participant U as User
    participant API
    participant Primary[(Primary DB)]
    participant Replica[(Read Replica)]

    U->>API: Update bio
    API->>Primary: Write bio
    API-->>U: Saved (mark last_write_ts)
    U->>API: Refresh profile (within 5s)
    API->>Primary: Read from primary (fresh!)
    Primary-->>U: New bio shown
    Note over Primary,Replica: After 5s, normal reads go back to Replica
```

### Causal Consistency

**Problem:** Asha posts "Meeting moved to 4 PM". Ravi replies "Okay!". A third person sees "Okay!" before the meeting message.

**Fix:** Keep related messages in order (example: same Kafka partition key like `threadId`, or ordered sequence IDs per conversation).

---

## 9. How to Implement Each Level in Practice

How your choice maps to real architecture boxes:

| Consistency goal | How you actually build it |
|------------------|---------------------------|
| **Strong** | Read and write on primary SQL DB (or quorum reads/writes `R + W > N`), ACID transactions, locks/unique constraints, bypass cache |
| **Read-Your-Writes** | Primary reads for N seconds after write, or update Redis right after DB commit |
| **Causal** | Partition by entity/thread ID, monotonic sequence numbers |
| **Eventual** | Read replicas, Redis cache with TTL, CDN, async queues (Kafka/RabbitMQ) updating search/analytics |

### Notice the hidden consistency trap

Even if your PostgreSQL database is strongly consistent, adding a **Redis cache** or **read replica** in front turns that read path into **eventually consistent**.

Always check the *entire* read path, not just the database brand.

---

## 10. Interview Answer Template

Use this structure:

1. **Split the system into critical vs non-critical paths**
2. **Assign Strong** to money/inventory/auth/uniqueness and state the cost (primary DB, transactions, higher latency)
3. **Assign Eventual** to feeds/counters/search/analytics and state the gain (replicas, cache, high availability)
4. **Add Read-Your-Writes** for user edits so UX feels solid
5. **Explain conflict/failure handling** (unique constraints, retries, idempotency)

### Template fill-in

> "I will not use one consistency model for everything. **[Critical feature]** needs **strong consistency** because stale reads cause **[business harm]**, so it reads/writes the primary DB with transactions. **[Non-critical feature]** uses **eventual consistency** via read replicas and Redis caching for low latency and availability. For **[user edits]**, we add **read-your-writes** by routing recent writes to the primary."

---

## 11. Example 1: Ecommerce (Amazon / Flipkart Style)

| Feature | Consistency | How |
|---------|-------------|-----|
| Browse product catalog & specs | Eventual | Redis + read replicas |
| Product images | Eventual | CDN |
| Search results & filters | Eventual | Async sync to search index |
| Add/edit review (for the author) | Read-Your-Writes | Author sees own review immediately; others in seconds |
| Deduct inventory + charge payment | Strong | Primary SQL transaction + unique order/idempotency key |
| Order confirmation email | Eventual (async) | Queue worker |

```mermaid
flowchart TB
    Shop[Ecommerce App] --> Browse[Browse / Search<br/>Eventual: CDN + Redis + Search]
    Shop --> Review[Post Review<br/>Read-Your-Writes]
    Shop --> Checkout[Pay + Reserve Stock<br/>Strong: Primary SQL TX]
```

---

## 12. Example 2: Social Media (Instagram Style)

| Feature | Consistency | Why |
|---------|-------------|-----|
| Like count / Reel views | Eventual | Being off by 5 for 2 seconds is fine |
| Home feed ranking | Eventual | Fresh enough beats slow global locks |
| User edits bio / uploads post | Read-Your-Writes | User must see their own post immediately |
| Comment + reply thread | Causal | Reply should not show before parent comment |
| Password change / block user | Strong | Privacy and security cannot lag unpredictably |

---

## 13. Example 3: Ticket Booking & Payments

| Feature | Consistency | Why |
|---------|-------------|-----|
| Browse event details & venue map | Eventual | Cached heavily on CDN/Redis |
| Live seat map view | Eventual (short lag ok) | Slight lag is okay as long as booking verifies |
| Lock seat + take payment | Strong | Two people must never buy Seat A12 |
| Send PDF ticket email | Eventual (async) | Queue with retries |

Notice the clever trick here:

> You can show an **eventually consistent** seat map for high read scale, while enforcing **strong consistency** at the exact moment someone clicks "Reserve Seat".

---

## 14. Anti-Patterns Interviewers Catch

| Anti-pattern | Why it hurts | Better choice |
|--------------|--------------|---------------|
| "Make the whole system strongly consistent" | Kills latency, hurts availability, expensive to scale | Strong only where wrong data causes real harm |
| "Make everything eventually consistent" | Double charges, oversold seats, broken auth | Use strong consistency on critical writes |
| Forgetting that Redis/replicas break strong consistency | Claiming "strong" while reading from a 5-min Redis cache | Trace the full read path end-to-end |
| Ignoring Read-Your-Writes | Users think their save failed when they refresh | Sticky primary read for a few seconds after write |
| No conflict plan for eventual writes | Silent lost updates | Define last-write-wins, versioning, or merge rules |
| Overusing distributed 2PC across many services | Slow and brittle | Keep strong transactions inside one service/DB where possible |

---

## 15. One-Page Cheat Sheet

```text
Money / seats / uniqueness / auth  -> Strong consistency (Primary DB + TX)
User edits their own data          -> Read-Your-Writes
Replies / ordered conversations    -> Causal consistency
Likes / feeds / search / analytics -> Eventual consistency (Cache + Replicas + Queues)
```

```mermaid
flowchart LR
    Harm[High harm if wrong] --> Strong[Strong]
    Self[User edits own item] --> RYW[Read-Your-Writes]
    Order[Cause before effect] --> Causal[Causal]
    Scale[High read/write scale] --> Eventual[Eventual]
```

---

## 16. Practice Questions

1. Why is it a mistake to pick one consistency level for an entire ecommerce app?
2. A user changes their profile name and hits refresh, seeing the old name. Which consistency model fixes this without making the whole app strongly consistent?
3. Your app uses PostgreSQL (strong) + Redis cache (10-minute TTL). Are product reads strongly consistent? Explain.
4. For a concert ticket app, why can browsing seats be slightly stale while reserving a seat must be strongly consistent?
5. Give one example where causal consistency matters in a chat or comment app.
6. What trade-off does PACELC remind you about when choosing strong consistency across continents?
7. If you choose eventual consistency for a feature, what extra failure/edge case must you plan for?

Write answers in your own words.

---

## 17. Quick Recap

| Idea | Takeaway |
|------|----------|
| Per-feature choice | Mix strong and eventual in the same system |
| Strong consistency | Protects money, inventory, uniqueness, security |
| Eventual consistency | Boosts speed, uptime, and global scale |
| Read-Your-Writes | Prevents confusing UX after user edits |
| Full path matters | Caches and replicas weaken consistency even over SQL |

### Remember this sentence

> **Choose strong consistency where stale data breaks the business, eventual consistency where speed and uptime win, and read-your-writes wherever users edit their own data.**
