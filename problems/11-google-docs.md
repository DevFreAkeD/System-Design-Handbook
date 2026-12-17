# Problem: Google Docs (Collaborative Editing)

> **Who is this for?** Beginners practicing system design problems.
>
> **What you will design:** A real-time collaborative document editor. Multiple people type in the same document at once, see each other's cursors, and never permanently lose characters to conflicts.
>
> **Core concepts in this problem:** Operational Transformation (OT) vs CRDTs, WebSockets, presence, document snapshots + operation log, conflict-free concurrent edits.
>
> **Related:** [Chat / Messaging](06-chat-messaging.md) · [CAP Theorem & Consistency](../fundamentals/04-cap-theorem-and-consistency.md) · [WebSockets in Nginx](../technologies/08-nginx-and-haproxy.md) · [Redis](../technologies/01-redis.md)

---

## Table of Contents

- [Problem: Google Docs (Collaborative Editing)](#problem-google-docs-collaborative-editing)
  - [Table of Contents](#table-of-contents)
  - [1. Problem Statement](#1-problem-statement)
  - [2. Requirements](#2-requirements)
    - [Functional](#functional)
    - [Non-Functional](#non-functional)
    - [Out of scope for v1](#out-of-scope-for-v1)
  - [3. Capacity Estimation](#3-capacity-estimation)
  - [4. APIs and Protocol](#4-apis-and-protocol)
    - [REST](#rest)
    - [WebSocket (editing session)](#websocket-editing-session)
  - [5. High-Level Design](#5-high-level-design)
  - [6. Core Concept 1: Why Last-Write-Wins Fails](#6-core-concept-1-why-last-write-wins-fails)
  - [7. Core Concept 2: Operational Transformation (OT)](#7-core-concept-2-operational-transformation-ot)
    - [Server role in OT](#server-role-in-ot)
  - [8. Core Concept 3: CRDTs (Alternative)](#8-core-concept-3-crdts-alternative)
  - [9. Core Concept 4: Session Server and Presence](#9-core-concept-4-session-server-and-presence)
    - [Sticky session per doc](#sticky-session-per-doc)
    - [Presence](#presence)
  - [10. Core Concept 5: Storage (Snapshots + Op Log)](#10-core-concept-5-storage-snapshots--op-log)
  - [11. Data Model](#11-data-model)
  - [12. End-to-End Flows](#12-end-to-end-flows)
    - [Join and type](#join-and-type)
    - [Offline edit](#offline-edit)
  - [13. Putting It All Together](#13-putting-it-all-together)
    - [System design sentence](#system-design-sentence)
  - [14. Trade-offs](#14-trade-offs)
  - [15. Edge-Cases Checklist](#15-edge-cases-checklist)
    - [Correctness](#correctness)
    - [Sessions](#sessions)
    - [Security](#security)
    - [Storage](#storage)
  - [16. Quick Recap](#16-quick-recap)
    - [Remember this sentence](#remember-this-sentence)
  - [17. Practice Questions](#17-practice-questions)

---

## 1. Problem Statement

Design Google Docs style editing:

- Asha and Ravi open the same doc
- Both type at once
- Each sees the other's cursor and text appear live
- The final document contains both of their edits correctly

```mermaid
flowchart LR
    Asha[Asha types 'Hello'] --> Doc[Shared Document]
    Ravi[Ravi types 'World'] --> Doc
    Doc --> Both[Both see 'Hello World' correctly merged]
```

This is harder than file sync ([Dropbox](09-dropbox-file-storage.md)). Here we merge **character-level** concurrent edits, not whole-file conflict copies.

---

## 2. Requirements

### Functional

1. Create and edit rich-text documents
2. Multiple users edit the same doc in real time
3. Show live cursors and selections (presence)
4. Offline editing with sync when back online
5. Version history / restore a previous snapshot
6. Sharing with view / comment / edit roles

### Non-Functional

| Need | Why |
|------|-----|
| Low typing latency (under 100 ms local echo) | Typing must feel instant |
| Correct merge of concurrent edits | No silent character loss |
| Support dozens of editors per doc | Meeting notes, classrooms |
| Durable history | Accidental deletes must be recoverable |
| Scalable to millions of docs | Most docs are idle |

### Out of scope for v1

- Full Excel-like formulas and pivot tables
- Video calls inside the doc

---

## 3. Capacity Estimation

Assumptions:

- 100 million documents, 10 million active weekly
- Peak: 1 million documents being edited concurrently
- Average 3 editors per active doc
- Typing: ~2 operations/second/editor during active typing

Math:

```text
Active editor connections: 1M docs x 3 ≈ 3M WebSockets (many idle)
Op rate if 10% actively typing: 300k editors x 2 ops/s = 600,000 ops/s
Average doc size: 100 KB; hot docs cached in memory on session servers
```

Key insight:

> **Most documents are idle.** Scale by assigning an active doc to a sticky session server, not by putting every doc's ops through one global queue.

---

## 4. APIs and Protocol

### REST

```http
POST /v1/docs
GET  /v1/docs/{docId}                 (latest snapshot + revision)
GET  /v1/docs/{docId}/history
POST /v1/docs/{docId}/share
```

### WebSocket (editing session)

Client -> Server:

```json
{ "type": "OP", "rev": 1042, "op": { "type": "insert", "index": 5, "text": "Hello" } }
{ "type": "CURSOR", "index": 10 }
```

Server -> Client:

```json
{ "type": "ACK", "rev": 1043 }
{ "type": "REMOTE_OP", "rev": 1043, "op": { "...": "..." }, "userId": "u_9" }
{ "type": "PRESENCE", "users": [{ "userId": "u_9", "cursor": 10 }] }
```

---

## 5. High-Level Design

```mermaid
flowchart TB
    A[Asha browser] -->|WebSocket| SS[Doc Session Server]
    R[Ravi browser] -->|WebSocket| SS

    SS --> OT[OT / CRDT Engine]
    SS --> Redis[(Redis: presence + active doc lock)]
    SS --> OpLog[(Op log: Cassandra / Kafka)]
    SS --> Snap[(Snapshot store: S3 or Postgres)]

    API[Doc API] --> Snap
    API --> Meta[(Metadata + ACLs)]
```

One **Doc Session Server** owns an active document (sticky). All editors of that doc connect to the same server so ordering and transformation stay simple.

---

## 6. Core Concept 1: Why Last-Write-Wins Fails

Document state: `"Hi"`

- Asha inserts `"!"` at index 2 -> wants `"Hi!"`
- Ravi inserts `"ya"` at index 2 -> wants `"Hiya"`

If both send updates based on `"Hi"` and the server applies last-write-wins, one edit disappears.

**Real life:** Two people writing on the same whiteboard. You cannot just keep the last photo of the board; you must merge strokes by position.

---

## 7. Core Concept 2: Operational Transformation (OT)

**OT** is what classic Google Docs used.

Idea:

1. Every change is an **operation** (`insert`, `delete`, `retain`) against a revision number
2. When two ops are concurrent, the server **transforms** one against the other so both can apply safely
3. Clients transform incoming remote ops against any unacked local ops

Example:

```text
Base: "Hi" (rev 10)
Asha: insert "!" at 2     -> "Hi!"
Ravi: insert "ya" at 2    -> "Hiya"

Server receives Asha first -> rev 11 = "Hi!"
Ravi's op transforms: index 2 insert "ya" becomes index 2 still,
or adjusts based on transform rules so final = "Hi!ya" or "Hiya!"
depending on tie-break order (server defines deterministic order)
```

### Server role in OT

- Total order of operations per document
- Transform incoming client ops against ops they have not seen
- Broadcast the transformed op to everyone else

Clients do **optimistic local echo**: show your keystroke immediately, then reconcile when the server ACKs.

---

## 8. Core Concept 3: CRDTs (Alternative)

**CRDTs** (Conflict-free Replicated Data Types) assign each character a unique ID (for example, a position between neighbors, like fractional indexing). Concurrent inserts commute; merges are deterministic without a central transform function.

| Point | OT | CRDT |
|-------|----|------|
| Coordination | Usually needs a central server order | Can merge peer-to-peer |
| Implementation complexity | Transform functions are subtle | Metadata per character can be heavy |
| Industry | Google Docs (classic) | Figma, many modern editors (Yjs, Automerge) |

In interviews, say:

> "I would use OT with a sticky session server for v1, or a CRDT library if we need stronger offline peer merge. Both solve concurrent edits; they differ in where complexity lives."

---

## 9. Core Concept 4: Session Server and Presence

### Sticky session per doc

```text
doc_session:{docId} -> session-server-7
```

- First editor opens the doc -> assign a session server, load snapshot + recent ops into memory
- Other editors are routed to the same server (gateway looks up Redis)
- After idle timeout (for example 30 minutes), flush snapshot and release the server

### Presence

- Cursor positions and "user is viewing" heartbeats go through the same WebSocket
- Broadcast to other editors in the room only (not globally)
- Presence is ephemeral; store in memory / Redis with TTL, not in the durable op log

---

## 10. Core Concept 5: Storage (Snapshots + Op Log)

Do not rewrite a full document blob on every keystroke.

| Layer | What it stores | Frequency |
|-------|----------------|-----------|
| Op log | Every operation with revision number | Every keystroke batch |
| Snapshot | Full document text/HTML at revision N | Every 100 ops or 30 seconds |
| Metadata | Title, owners, ACLs | On share/rename |

Recovery:

```text
Load snapshot at rev 1000
Replay ops 1001..1042
Current state ready
```

Compact old ops after a snapshot to bound storage.

---

## 11. Data Model

```text
documents
  doc_id, title, owner_id, latest_rev, created_at

acls
  doc_id, user_id, role   -- view | comment | edit

snapshots
  doc_id, rev, storage_key, created_at

ops
  doc_id, rev, user_id, op_payload, created_at
  PRIMARY KEY (doc_id, rev)

Redis
  doc_session:{docId} = serverId
  presence:{docId} = hash of userId -> cursor JSON
```

---

## 12. End-to-End Flows

### Join and type

```mermaid
sequenceDiagram
    participant A as Asha
    participant GW as Gateway
    participant SS as Session Server
    participant Store as Snapshot + OpLog

    A->>GW: Open doc_42
    GW->>SS: Route to sticky server
    SS->>Store: Load snapshot + ops
    SS-->>A: Snapshot rev 1042 + presence
    A->>SS: OP insert "H" (based on 1042)
    SS->>SS: Transform if needed, assign rev 1043
    SS-->>A: ACK 1043
    SS-->>Ravi: REMOTE_OP 1043
    SS->>Store: Append op 1043 (async batch ok)
```

### Offline edit

1. Client queues local ops while offline
2. On reconnect, send ops with the base revision it had
3. Server transforms against ops that happened while away
4. Client applies missing remote ops

---

## 13. Putting It All Together

### System design sentence

> "Each active document sticks to one session server that runs OT (or a CRDT). Clients connect over WebSockets for ops and presence. Durable storage is an append-only operation log plus periodic snapshots, so we can rebuild any revision without writing the full doc on every keystroke."

---

## 14. Trade-offs

| Decision | Benefit | Cost |
|----------|---------|------|
| Sticky session server per doc | Simple OT ordering | Must reassign on server crash |
| Optimistic local echo | Feels instant | Occasional cursor jumps on transform |
| OT | Compact ops, mature for text | Hard to get transforms right |
| CRDT | Easier offline merge | Larger metadata, more memory |
| Snapshot every N ops | Fast load | Extra storage and compaction jobs |

---

## 15. Edge-Cases Checklist

### Correctness
- [ ] Concurrent inserts at the same index are deterministic
- [ ] Delete vs insert conflicts do not resurrect or lose wrong characters
- [ ] Undo/redo works with remote ops (optional advanced)
- [ ] Offline queue eventually merges without duplicate chars

### Sessions
- [ ] Session server crash: clients reconnect, another server loads snapshot+ops
- [ ] Idle docs release memory
- [ ] Max editors per doc enforced (or degrade gracefully)

### Security
- [ ] ACL checked on join and on every write
- [ ] View-only users cannot submit ops
- [ ] Share link tokens can be revoked

### Storage
- [ ] Op log append is durable before ACK (or clearly async with risk stated)
- [ ] Snapshot + replay rebuilds identical state
- [ ] Very large docs (100+ MB) have size limits or chunked structure

---

## 16. Quick Recap

| Concept | One-line takeaway |
|---------|-------------------|
| Last-write-wins | Bad for character-level edits |
| OT | Transform concurrent ops against a server order |
| CRDT | Mergeable structure with unique IDs per character |
| Sticky session | One server owns an active doc |
| Snapshot + op log | Efficient durability and history |

### Remember this sentence

> **Google Docs keeps typing instant with local echo, merges concurrent edits with OT or CRDTs on a sticky session server, and stores snapshots plus an operation log.**

---

## 17. Practice Questions

1. Why is a Dropbox-style conflict copy a bad UX for every keystroke collision?
2. Explain OT in one example with two inserts at the same index.
3. Why pin all editors of one doc to the same session server?
4. How do you rebuild a document at revision 5000 efficiently?
5. When would you choose a CRDT over OT?

Write answers in your own words.
