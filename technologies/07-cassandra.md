# Apache Cassandra and ScyllaDB (Complete Guide)

> **Who is this for?** Beginners who know the basics of SQL and NoSQL and want to understand how a wide-column database handles huge write volumes.
>
> **Related fundamental:** [Databases (SQL vs NoSQL)](../fundamentals/03-databases-sql-vs-nosql.md)
>
> **Related decision guide:** [How to Choose a Database](../decision-guides/01-how-to-choose-a-database.md)
>
> **What you will learn:** What Cassandra is, query-first data modeling, partitions and the token ring, replication, tunable consistency, how writes and reads work, tombstones, operations, ScyllaDB, and when to use it, with easy examples and diagrams.

---

## Table of Contents

- [Apache Cassandra and ScyllaDB (Complete Guide)](#apache-cassandra-and-scylladb-complete-guide)
  - [Table of Contents](#table-of-contents)
  - [1. What is Apache Cassandra?](#1-what-is-apache-cassandra)
    - [One line to remember](#one-line-to-remember)
  - [2. Why Cassandra Exists](#2-why-cassandra-exists)
  - [3. The Big Idea: Design Tables Around Queries](#3-the-big-idea-design-tables-around-queries)
  - [4. Data Model: Keyspaces, Tables, and Keys](#4-data-model-keyspaces-tables-and-keys)
    - [Example: chat messages](#example-chat-messages)
  - [5. Partitioning: The Token Ring](#5-partitioning-the-token-ring)
  - [6. Replication and Replication Factor](#6-replication-and-replication-factor)
  - [7. Tunable Consistency](#7-tunable-consistency)
    - [The overlap rule](#the-overlap-rule)
  - [8. How Writes Work](#8-how-writes-work)
  - [9. How Reads Work](#9-how-reads-work)
    - [Read repair and anti-entropy](#read-repair-and-anti-entropy)
  - [10. Deletes and Tombstones](#10-deletes-and-tombstones)
    - [Better patterns](#better-patterns)
  - [11. Partition Size and Hot Partitions](#11-partition-size-and-hot-partitions)
    - [Rules of thumb](#rules-of-thumb)
    - [Hot partition example](#hot-partition-example)
  - [12. Time-Series and Bucketing](#12-time-series-and-bucketing)
  - [13. Lightweight Transactions (Compare and Set)](#13-lightweight-transactions-compare-and-set)
  - [14. Things Cassandra Does Not Do Well](#14-things-cassandra-does-not-do-well)
  - [15. Operations Basics](#15-operations-basics)
    - [Adding and removing nodes](#adding-and-removing-nodes)
    - [Repair](#repair)
    - [Compaction strategies](#compaction-strategies)
    - [Monitoring](#monitoring)
  - [16. Cassandra vs DynamoDB vs MongoDB vs PostgreSQL](#16-cassandra-vs-dynamodb-vs-mongodb-vs-postgresql)
  - [17. ScyllaDB in Brief](#17-scylladb-in-brief)
  - [18. Common Use Cases](#18-common-use-cases)
  - [19. Pros and Cons](#19-pros-and-cons)
    - [Pros](#pros)
    - [Cons](#cons)
  - [20. When to Use Cassandra](#20-when-to-use-cassandra)
    - [Use it when](#use-it-when)
    - [Avoid it when](#avoid-it-when)
  - [21. Common Mistakes](#21-common-mistakes)
  - [22. Putting It All Together](#22-putting-it-all-together)
    - [System design sentence](#system-design-sentence)
  - [23. Quick Recap](#23-quick-recap)
    - [Remember this sentence](#remember-this-sentence)
  - [24. Practice Questions](#24-practice-questions)

---

## 1. What is Apache Cassandra?

**Apache Cassandra** is a distributed **wide-column** NoSQL database. It is designed to store very large amounts of data across many servers, with no single master, and to keep accepting writes even when some machines fail.

> Cassandra is a city of identical post offices. Every office can accept a letter, and copies of each letter are sent to a few nearby offices, so one closed office does not lose mail.

```mermaid
flowchart LR
    App[Application] --> N1[Node A]
    App --> N2[Node B]
    App --> N3[Node C]
    N1 <--> N2
    N2 <--> N3
    N3 <--> N1
```

Every node is equal. There is no leader to fail over from.

### One line to remember

**Cassandra = a masterless, write-friendly database that spreads data by key and answers queries you designed for in advance.**

---

## 2. Why Cassandra Exists

Cassandra was built at Facebook (for inbox search) and later open-sourced, inspired by Amazon's Dynamo and Google's Bigtable. The problems it targets:

- Billions of writes per day, often append-only
- Data too big for one machine
- Servers fail all the time, and the system must stay up
- Users in several regions need low latency

A traditional primary-replica database sends writes through one primary. When the primary is slow or down, writes stop. Cassandra avoids that single point.

---

## 3. The Big Idea: Design Tables Around Queries

In SQL you normalize data first, then query it with joins. In Cassandra you do it the other way around:

1. List the **queries** the app must answer
2. Create **one table per query**
3. Duplicate data across tables when needed

Example: "show the last 50 messages in a conversation" and "show all conversations for a user" need two tables:

```text
messages_by_conversation   -> query: messages in conversation X, newest first
conversations_by_user      -> query: conversations that user Y belongs to
```

Writing the same message to both tables is normal. Storage is cheap, and each read stays fast.

**Real life:** A library that keeps separate card catalogs for "by author" and "by subject" instead of one catalog and a search engine on the side.

---

## 4. Data Model: Keyspaces, Tables, and Keys

| Term | Meaning |
|------|---------|
| Keyspace | Like a database; holds tables and replication settings |
| Table | Holds rows, called partitions |
| Partition key | Decides which node stores the row |
| Clustering key | Orders rows inside one partition |
| Column | A value stored in a row |

### Example: chat messages

```sql
CREATE TABLE messages_by_conversation (
  conversation_id text,
  month_bucket    text,        -- for example '2026-12'
  seq             bigint,
  message_id      uuid,
  sender_id       text,
  body            text,
  created_at      timestamp,
  PRIMARY KEY ((conversation_id, month_bucket), seq)
) WITH CLUSTERING ORDER BY (seq DESC);
```

Read the primary key carefully:

- `(conversation_id, month_bucket)` is the **partition key**. All rows with the same pair live together on the same replicas.
- `seq` is the **clustering key**. Inside that partition, rows are stored sorted by `seq`, newest first here.

Query:

```sql
SELECT seq, sender_id, body, created_at
FROM messages_by_conversation
WHERE conversation_id = 'conv_12' AND month_bucket = '2026-12'
LIMIT 50;
```

This is one partition read, already sorted. That is why Cassandra is fast for this query.

---

## 5. Partitioning: The Token Ring

Cassandra hashes the partition key into a number called a **token**. Each node owns a range of tokens on a ring.

```mermaid
flowchart LR
    NA((Node A<br/>tokens 0 to 25)) --> NB((Node B<br/>tokens 26 to 50))
    NB --> NC((Node C<br/>tokens 51 to 75))
    NC --> ND((Node D<br/>tokens 76 to 100))
    ND --> NA
```

- Hash `conversation_id + month_bucket` to a token, for example 42
- Node B owns token 42, so it is the first replica
- With replication factor 3, the next nodes around the ring also get a copy

Adding a node takes over a slice of tokens from its neighbors, and only that slice moves. This is **consistent hashing**, the same idea covered in [Sharding & Partitioning](../fundamentals/07-sharding-and-partitioning.md).

Cassandra uses **virtual nodes (vnodes)**: each physical machine owns many small token ranges, so data spreads evenly and new nodes join smoothly.

---

## 6. Replication and Replication Factor

**Replication factor (RF)** is the number of copies of each partition. RF = 3 is common.

```text
Key hashed to token 42
  Replica 1: Node B
  Replica 2: Node C
  Replica 3: Node D
```

Real deployments also make sure replicas land on different racks and datacenters (`NetworkTopologyStrategy`), so one rack failure does not lose all copies.

---

## 7. Tunable Consistency

Each query chooses a **consistency level**: how many replicas must respond before the operation is considered done.

With RF = 3:

| Level | Replicas that must answer | Trade-off |
|-------|---------------------------|-----------|
| ONE | 1 | Fastest, may read stale data |
| QUORUM | 2 of 3 (majority) | Balanced, common default for important data |
| LOCAL_QUORUM | Majority in the local datacenter | Multi-datacenter apps, avoids cross-region waits |
| ALL | 3 of 3 | Strongest, slowest, fails if any replica is down |

### The overlap rule

If writes use QUORUM (W = 2) and reads use QUORUM (R = 2), then R + W = 4 is greater than RF = 3. At least one replica in every read has the latest write, so reads see fresh data.

```mermaid
flowchart LR
    W[Write QUORUM<br/>2 of 3 replicas] --> Overlap[At least one replica overlaps]
    R[Read QUORUM<br/>2 of 3 replicas] --> Overlap
    Overlap --> Fresh[Read sees the latest write]
```

**Real life:** A group decision where at least one person in the room must have heard the news for everyone to be informed.

---

## 8. How Writes Work

```mermaid
sequenceDiagram
    participant C as Client
    participant Co as Coordinator
    participant R1 as Replica 1
    participant R2 as Replica 2
    participant R3 as Replica 3

    C->>Co: INSERT (consistency QUORUM)
    Co->>R1: Write
    Co->>R2: Write
    Co->>R3: Write
    R1-->>Co: Ack
    R2-->>Co: Ack
    Note over Co: 2 of 3 acks reached
    Co-->>C: Success
```

Inside each replica:

1. Append the write to the **commit log** on disk (durability)
2. Put it in the **memtable** (in-memory sorted structure)
3. Later, flush the memtable to an immutable **SSTable** on disk

Writes never update files in place. They are always appends, which is why Cassandra handles heavy writes well.

**Hinted handoff:** If a replica is down, the coordinator stores a hint and replays the write when the replica returns.

---

## 9. How Reads Work

A read may need to check several places:

1. The memtable (recent writes)
2. Several SSTables on disk
3. **Bloom filters** to skip SSTables that cannot contain the key

Later SSTables and memtable entries win by timestamp. Compaction merges SSTables over time to keep reads efficient.

### Read repair and anti-entropy

- **Read repair:** when a read sees replicas disagree, the coordinator fixes the stale ones
- **Anti-entropy repair (`nodetool repair`):** a scheduled job that compares replicas and fixes differences

Repair must run regularly. Skipping it lets replicas drift apart.

---

## 10. Deletes and Tombstones

Cassandra does not delete data immediately. A delete writes a **tombstone**, a marker that says "this value was deleted".

```text
DELETE body FROM messages WHERE ...   -> writes a tombstone
Tombstone stays for gc_grace_seconds  -> default 10 days
After that, compaction can remove it  -> data is gone
```

Why this matters:

- Reads must scan past tombstones, which costs time
- A partition full of tombstones can make a query slow or fail
- Repairs must run within `gc_grace_seconds`, or deleted data can come back (zombie data)

### Better patterns

| Instead of | Try |
|------------|-----|
| Deleting one row at a time from a huge partition | Expire the whole time bucket |
| Frequent updates to set values to null | Write only the columns you need |
| Long-lived rows with TTL-less deletes | Use `TTL` on the data that expires |

---

## 11. Partition Size and Hot Partitions

A partition lives on a few nodes. If one partition grows huge, that part of the cluster becomes slow.

### Rules of thumb

- Keep partitions to tens of megabytes, not gigabytes
- Avoid one partition that receives most of the traffic (a **hot partition**)
- Add a time bucket or a shard suffix when one key grows without limit

### Hot partition example

A global "system announcements" feed that writes everything to partition key `'all'` sends every write to the same three replicas. Fix it by splitting the key, for example `('all', hour_bucket)`, or by fanning out to per-region keys.

---

## 12. Time-Series and Bucketing

Cassandra is a natural fit for time-ordered data: sensor readings, logs, clicks, and chat history.

Pattern:

```text
PRIMARY KEY ((device_id, day), timestamp)
```

- Partition key: device and day, so each partition stays bounded
- Clustering key: timestamp, so reads of a time range are sequential

For old data, use **TWCS** (Time Window Compaction Strategy), which groups files by time window and makes expiring old data cheap.

---

## 13. Lightweight Transactions (Compare and Set)

Sometimes you need "insert only if it does not exist", for example claiming a username.

```sql
INSERT INTO usernames (username, user_id)
VALUES ('ravi', 'u_77')
IF NOT EXISTS;
```

This uses **Paxos** under the hood, which takes several round trips. It is correct but slow. Use it rarely and only for the few operations that truly need it.

Cassandra does not offer multi-row ACID transactions in the way PostgreSQL does. Design data so most operations touch one partition.

---

## 14. Things Cassandra Does Not Do Well

| Limitation | Why | Alternative |
|------------|-----|-------------|
| Joins | Data is spread across nodes by key | Denormalize, one table per query |
| Ad-hoc queries | Queries must match the primary key design | Add a separate analytics store |
| `ALLOW FILTERING` | Scans many partitions, very slow | Create the right table instead |
| Secondary indexes at scale | Can touch many nodes | Materialized views or a second table |
| Frequent deletes | Tombstones pile up | TTL, time buckets |
| Multi-row transactions | Not like SQL | Keep related writes in one partition, or use a database with ACID |
| Small datasets | Operational cost is high | PostgreSQL or MongoDB |

---

## 15. Operations Basics

### Adding and removing nodes

Cassandra streams data to new nodes automatically. Plan capacity ahead, and add nodes in small steps during quiet hours.

### Repair

Run `nodetool repair` regularly (for example weekly, or with a tool that schedules it). Make sure it finishes within `gc_grace_seconds`.

### Compaction strategies

| Strategy | Good for |
|----------|----------|
| STCS (SizeTiered) | Write-heavy workloads, default |
| LCS (Leveled) | Read-heavy workloads with frequent updates |
| TWCS (TimeWindow) | Time-series data with TTL |

### Monitoring

Track read and write latency percentiles, pending compactions, tombstones scanned per read, partition sizes, dropped mutations, and hints stored.

---

## 16. Cassandra vs DynamoDB vs MongoDB vs PostgreSQL

| Point | Cassandra | DynamoDB | MongoDB | PostgreSQL |
|-------|-----------|----------|---------|------------|
| Model | Wide-column | Key-value and document | Document | Relational |
| Hosting | Self-managed or managed | Fully managed (AWS) | Self-managed or Atlas | Self-managed or managed |
| Leaderless | Yes | Managed, hidden | No (primary per shard) | No |
| Joins | No | No | Limited (`$lookup`) | Yes |
| Transactions | Limited (LWT) | Limited, with transactions option | Multi-document | Full ACID |
| Best at | Huge write volumes, time-series | Serverless key access at any scale | Flexible documents | Complex relations and reporting |

---

## 17. ScyllaDB in Brief

**ScyllaDB** is a database that speaks the same CQL language and works with most Cassandra drivers. Its main differences:

- Written in C++ instead of Java
- **Shard-per-core** design: each CPU core owns its own data, which reduces locking and context switching
- Often lower latency and higher throughput on the same hardware
- Feature parity with Cassandra is high but not complete; check the features you need

Discord has publicly written about storing messages in Cassandra and later moving that workload to ScyllaDB. Choose based on your team, license, support, and benchmarks on your own data.

---

## 18. Common Use Cases

| Use case | Why Cassandra fits |
|----------|--------------------|
| Chat and message history | Partition by conversation, cluster by time or sequence |
| IoT and sensor data | Massive writes, time-ordered reads, TTL expiry |
| Activity and clickstream logs | Append-only, high volume |
| User timelines and feeds | Precomputed rows per user (see [News Feed](../problems/05-news-feed.md)) |
| Notifications history | Per-user partitions, newest first |
| Metrics storage | Time buckets with compaction tuned for time windows |

---

## 19. Pros and Cons

### Pros

- No single point of failure (masterless)
- Very high write throughput
- Linear scale by adding nodes
- Multi-datacenter replication built in
- Tunable consistency per query
- Efficient for time-ordered data with TTL

### Cons

- Data model must be designed around queries up front
- No joins and limited transactions
- Deletes create tombstones that need care
- Eventual consistency unless you choose stronger levels
- Operational work: repair, compaction, and capacity planning
- Hard to change query patterns later

---

## 20. When to Use Cassandra

### Use it when

- Writes are massive and mostly append-only
- Access patterns are known and stable
- Data is partitioned naturally (by user, device, conversation, or time)
- You need high availability across regions
- Eventual or tunable consistency is acceptable

### Avoid it when

- You need ad-hoc queries or complex joins
- Data is small enough for PostgreSQL or MongoDB
- You need many multi-row transactions
- The team cannot run repair and capacity planning
- Requirements change often and query patterns are unknown

For a broader comparison, read [How to Choose a Database](../decision-guides/01-how-to-choose-a-database.md).

---

## 21. Common Mistakes

| Mistake | Why it hurts | Better approach |
|---------|--------------|-----------------|
| Designing tables like SQL with joins in mind | Queries cannot be answered efficiently | One table per query |
| Using `ALLOW FILTERING` in production | Scans the whole cluster | Model a table for that query |
| Unbounded partitions (one key forever) | Slow reads, repair pain | Time buckets or shard suffix |
| Hot partition from one popular key | One replica set overloaded | Spread the key |
| Heavy deletes without TTL planning | Tombstone storms | TTL, time-based expiry |
| Skipping repair | Replicas drift, deleted data can return | Scheduled repairs |
| Using large logged batches across many partitions | Slower, more load on the coordinator | Small batches, or separate async writes |
| Using `ONE` for critical reads and writes | Stale or lost data during failures | QUORUM for important data |
| Secondary indexes everywhere | Expensive queries across nodes | Denormalized tables |

---

## 22. Putting It All Together

```mermaid
flowchart TB
    Chat[Chat Service] --> Q1{Write message}
    Q1 --> M[(messages_by_conversation<br/>partition: conversation + month<br/>cluster: seq DESC)]
    Chat --> Q2{Read latest 50}
    Q2 --> M
    Chat --> Inbox[(conversations_by_user<br/>partition: user)]
```

### System design sentence

> "Messages go to a Cassandra table partitioned by conversation and month, clustered by sequence in descending order, so the newest messages come from one partition read. We write with QUORUM for durability, read with QUORUM for freshness, and expire old buckets with TTL instead of deleting row by row."

---

## 23. Quick Recap

| Concept | One-line takeaway |
|---------|-------------------|
| Query-first modeling | One table per query, duplicate data on purpose |
| Partition key | Decides where data lives |
| Clustering key | Orders rows inside a partition |
| Token ring | Consistent hashing across equal peers |
| Replication factor | Copies per partition, usually 3 |
| QUORUM overlap | R + W greater than RF gives fresh reads |
| Tombstones | Deletes are markers that need cleanup |
| Bounded partitions | Use time buckets to avoid giant partitions |

### Remember this sentence

> **Cassandra scales writes by spreading partitions across equal peers, and it stays fast only when every query asks for one well-sized partition.**

---

## 24. Practice Questions

1. Why does Cassandra recommend one table per query instead of one normalized table?
2. In `PRIMARY KEY ((conversation_id, month_bucket), seq)`, what is the partition key and what is the clustering key?
3. With RF = 3, which consistency levels for reads and writes guarantee that a read sees the latest write?
4. Why is a delete in Cassandra not instant, and what is `gc_grace_seconds` for?
5. A single chat room with one million messages stored under one partition key becomes slow. Propose two fixes.
6. Why is `ALLOW FILTERING` a warning sign in a design review?
7. Compare Cassandra and PostgreSQL for a bank ledger and for a sensor data store. Which fits each, and why?

Write answers in your own words.
