# Problem: Chat / Messaging

> **Who is this for?** Beginners practicing system design problems.
>
> **What you will design:** A real-time chat system (WhatsApp, Slack, or Messenger style) with one-to-one chats, group chats, delivery and read receipts, online presence, and message history.
>
> **Core concepts in this problem:** WebSockets, connection routing, message ordering, idempotent sends, delivery receipts, presence, offline sync, group fan-out.
>
> **Related:** [Message Queues](../fundamentals/05-message-queues.md) · [CAP Theorem & Consistency](../fundamentals/04-cap-theorem-and-consistency.md) · [Availability & Fault Tolerance](../fundamentals/08-availability-and-fault-tolerance.md) · [Kafka](../technologies/04-kafka.md) · [Redis](../technologies/01-redis.md) · [News Feed](05-news-feed.md)

---

## Table of Contents

- [Problem: Chat / Messaging](#problem-chat--messaging)
  - [Table of Contents](#table-of-contents)
  - [1. Problem Statement](#1-problem-statement)
  - [2. Requirements](#2-requirements)
    - [Functional](#functional)
    - [Non-Functional](#non-functional)
  - [3. Capacity Estimation](#3-capacity-estimation)
  - [4. Protocol and APIs](#4-protocol-and-apis)
    - [Why WebSockets?](#why-websockets)
    - [WebSocket events](#websocket-events)
    - [REST endpoints (history and admin)](#rest-endpoints-history-and-admin)
  - [5. High-Level Design](#5-high-level-design)
    - [What each part does](#what-each-part-does)
  - [6. Core Concept 1: Connections and Routing](#6-core-concept-1-connections-and-routing)
    - [Keeping the registry honest](#keeping-the-registry-honest)
  - [7. Core Concept 2: Ordering](#7-core-concept-2-ordering)
    - [The rule](#the-rule)
    - [How the sequence works](#how-the-sequence-works)
    - [Gaps](#gaps)
  - [8. Core Concept 3: Delivery and Read Receipts](#8-core-concept-3-delivery-and-read-receipts)
    - [Efficient receipts in groups](#efficient-receipts-in-groups)
    - [Delivery guarantees](#delivery-guarantees)
  - [9. Core Concept 4: Presence](#9-core-concept-4-presence)
    - [How it works](#how-it-works)
    - [The fan-out trap](#the-fan-out-trap)
  - [10. Core Concept 5: Message Storage](#10-core-concept-5-message-storage)
    - [Why not one relational table for everything?](#why-not-one-relational-table-for-everything)
    - [Avoid huge partitions](#avoid-huge-partitions)
    - [Relational data](#relational-data)
    - [Media](#media)
  - [11. Core Concept 6: Groups and Offline Sync](#11-core-concept-6-groups-and-offline-sync)
    - [Small groups vs large channels](#small-groups-vs-large-channels)
    - [Offline sync](#offline-sync)
    - [Push notifications for offline users](#push-notifications-for-offline-users)
  - [12. Data Model](#12-data-model)
  - [13. End-to-End Flows](#13-end-to-end-flows)
    - [Send to an online user](#send-to-an-online-user)
    - [Send to an offline user](#send-to-an-offline-user)
  - [14. Putting It All Together](#14-putting-it-all-together)
    - [System design sentence](#system-design-sentence)
  - [15. Trade-offs](#15-trade-offs)
  - [16. Edge-Cases Checklist](#16-edge-cases-checklist)
    - [Delivery guarantees](#delivery-guarantees-1)
    - [Connections and reconnects](#connections-and-reconnects)
    - [Groups](#groups)
    - [Presence and receipts](#presence-and-receipts)
    - [Storage and history](#storage-and-history)
    - [Security and abuse](#security-and-abuse)
  - [17. Quick Recap](#17-quick-recap)
    - [Remember this sentence](#remember-this-sentence)
  - [18. Practice Questions](#18-practice-questions)

---

## 1. Problem Statement

Design a chat system where:

- Asha sends "Are we meeting at 6?" to Ravi
- Ravi sees it instantly if he is online
- Asha sees the message move from **sent**, to **delivered**, to **read**
- If Ravi is offline, he gets it when he opens the app (and gets a push notification)

```mermaid
flowchart LR
    Asha[Asha sends message] --> Chat[Chat system]
    Chat --> Ravi[Ravi receives in real time]
    Chat --> Receipt[Asha sees sent / delivered / read]
```

---

## 2. Requirements

### Functional

1. Send and receive messages in one-to-one and group chats
2. Delivery receipts: sent, delivered, read
3. Online status and last seen
4. Message history, synced across devices
5. Push notifications when the recipient is offline
6. Edit and delete messages (basic support)

### Non-Functional

| Need | Why |
|------|-----|
| Low latency (under 200 ms when both users are online) | Chat must feel live |
| No lost messages | A missing message breaks trust |
| No duplicate messages shown | Retries must not create copies |
| Correct order inside one conversation | Replies must make sense |
| High availability | Chat is used all day |
| Scale to hundreds of millions of users | Global product |

Chat favors **availability and per-conversation ordering** over global strict consistency.

---

## 3. Capacity Estimation

Assumptions:

- 500 million DAU
- 40 messages sent per user per day
- Average message body and metadata: 200 bytes
- Peak traffic is about 3x average
- 10% of users are connected at peak (50 million concurrent WebSockets)
- Each client sends a presence heartbeat every 30 seconds

Math:

```text
Messages:   500M x 40 = 20B messages/day ≈ 230,000 msg/s average, ~700,000 msg/s peak
Storage:    20B x 200 bytes = 4 TB/day ≈ 1.5 PB/year before replication
Sockets:    50M concurrent / 50,000 per gateway server ≈ 1,000 gateway servers
Heartbeats: 50M / 30 s ≈ 1.7M heartbeat writes/s
```

Key insight:

> Connections are the hidden cost. Holding 50 million open sockets is a big part of the design, not just message storage.

---

## 4. Protocol and APIs

### Why WebSockets?

| Option | How it works | Fit for chat |
|--------|--------------|--------------|
| Short polling | Client asks "anything new?" every few seconds | Wasteful, high latency |
| Long polling | Server holds request until data arrives | Better, but clunky at scale |
| **WebSocket** | One persistent two-way connection | Best for real-time |

### WebSocket events

Client sends a message:

```json
{
  "type": "SEND_MESSAGE",
  "clientMsgId": "c_7f2",
  "conversationId": "conv_12",
  "text": "Are we meeting at 6?"
}
```

Server acknowledges it:

```json
{
  "type": "MESSAGE_ACK",
  "clientMsgId": "c_7f2",
  "serverMsgId": "m_88",
  "seq": 4431
}
```

Receipt update:

```json
{
  "type": "RECEIPT",
  "conversationId": "conv_12",
  "upToSeq": 4431,
  "status": "READ"
}
```

### REST endpoints (history and admin)

```http
GET  /v1/conversations/{conversationId}/messages?beforeSeq=4500&limit=50
POST /v1/conversations                  (create group)
GET  /v1/sync?since=conv_12:4420,conv_19:88   (offline catch-up)
```

---

## 5. High-Level Design

```mermaid
flowchart TB
    A["Client A"] -->|WebSocket| GW1[WS Gateway 1]
    B["Client B"] -->|WebSocket| GW2[WS Gateway 2]

    GW1 --> Chat[Chat Service]
    Chat --> Seq[Per-conversation sequence counter]
    Chat --> MsgDB[(Message store<br/>Cassandra, partition by conversation)]
    Chat --> ConvDB[(Conversations and members<br/>PostgreSQL)]
    Chat --> Kafka[(Kafka, partitioned by conversationId)]

    Kafka --> Router[Delivery Router]
    Router --> Registry[(Redis session registry)]
    Router --> GW2
    Router --> Push[Push Service]
    Push --> APNs["APNs / FCM"]

    GW1 --> Presence[Presence Service]
    Presence --> PresenceStore[(Redis presence keys with TTL)]
```

### What each part does

| Component | Job |
|-----------|-----|
| WS Gateway | Holds open sockets for users |
| Chat Service | Validates, assigns sequence, stores, publishes |
| Sequence counter | Gives each message an ordered number inside its conversation |
| Message store | Durable history, fast reads by conversation |
| Kafka | Decouples storage from delivery; keeps conversation order |
| Delivery Router | Finds where each recipient is connected and forwards |
| Session registry | Maps user to the gateway holding their socket |
| Push Service | Notifies offline users |
| Presence Service | Tracks online and last seen |

---

## 6. Core Concept 1: Connections and Routing

Each online user keeps one WebSocket to one gateway server.

To deliver a message to Ravi:

1. Look up `session:ravi` in Redis, which says "connected to gateway GW2, connection c_19"
2. Send the message to GW2
3. GW2 writes it to Ravi's socket

If there is no session entry, Ravi is offline. Store the message and send a push notification.

```mermaid
sequenceDiagram
    participant Router as Delivery Router
    participant Reg as Redis registry
    participant GW2 as WS Gateway 2
    participant Ravi as Ravi device

    Router->>Reg: GET session:ravi
    Reg-->>Router: gateway GW2, connection c_19
    Router->>GW2: Deliver message for Ravi
    GW2->>Ravi: Push over WebSocket
```

**Real life:** Every person has a dedicated phone line to one switchboard operator. A directory tells callers which operator is handling a given person.

### Keeping the registry honest

- Session entries have a TTL refreshed by heartbeats
- A gateway crash leaves stale entries that expire automatically
- On reconnect, the client re-registers on its new gateway

---

## 7. Core Concept 2: Ordering

### The rule

- **Global order across all chats** is too expensive and unnecessary.
- **Order inside one conversation** is essential. Replies must not appear before the question.

### How the sequence works

The chat service assigns a per-conversation sequence number `seq`:

```text
on send(conversationId, clientMsgId, body):
  if dedupe[conversationId, clientMsgId] exists:
      return the stored message          (retry of a message we already saved)
  seq = INCR seq:{conversationId}        (atomic per-conversation counter)
  store message (conversationId, seq, body)
  dedupe[conversationId, clientMsgId] = seq
  publish event to Kafka partition for conversationId
  return ack(seq)
```

Points to notice:

- Kafka partition key is `conversationId`, so all events for one conversation stay in order.
- The client sorts by `seq`. If it receives 4431 before 4430, it fetches 4430 before showing 4431.
- `clientMsgId` makes retries safe. Sending the same message twice shows one message.

### Gaps

If the service crashes after `INCR` but before storing, sequence 4430 never exists. Handle it by:

- Writing a tombstone for a timed-out sequence, or
- Letting the client skip a gap after a timeout and fetch from the server to confirm

---

## 8. Core Concept 3: Delivery and Read Receipts

Message states:

| State | Meaning | Set by |
|-------|---------|--------|
| SENT | Server stored the message | Chat service (ack to sender) |
| DELIVERED | Recipient device received it | Recipient client |
| READ | Recipient opened the chat | Recipient client |

```mermaid
sequenceDiagram
    participant A as Asha
    participant S as Chat service
    participant B as Ravi device

    A->>S: SEND_MESSAGE c_7f2
    S-->>A: ACK SENT (seq 4431)
    S->>B: Deliver seq 4431
    B-->>S: DELIVERED up to 4431
    S-->>A: Show double tick
    B-->>S: READ up to 4431 (user opened chat)
    S-->>A: Show read tick
```

### Efficient receipts in groups

Do not write one receipt row per message per member. Store **one row per (conversation, user)**:

```text
receipts(conversation_id, user_id, last_read_seq, last_delivered_seq)
```

Reading `upToSeq` marks all earlier messages as read. This is much cheaper.

### Delivery guarantees

Delivery is **at-least-once**. The client may get the same message twice after a reconnect, so it must dedupe by `serverMsgId` or `seq`.

---

## 9. Core Concept 4: Presence

Presence answers: "Is Ravi online?" and "When was he last seen?"

### How it works

- The client sends a heartbeat every 20 to 30 seconds.
- The presence service sets `presence:{userId}` in Redis with a TTL of about 60 seconds.
- Online means the key exists.
- Last seen is recorded when the key expires or the client disconnects cleanly.

```text
SET presence:ravi "online" EX 60        (refreshed by each heartbeat)
```

### The fan-out trap

If every status change is broadcast to all contacts, a single user with 500 contacts creates huge traffic. Solutions:

| Approach | Why |
|----------|-----|
| Only push presence to users who have the chat open | Small, targeted fan-out |
| Batch heartbeats (many users per request) | Cuts 1.7M/s down |
| Pull presence on demand when opening a chat | No background broadcast |

**Real life:** A "still here" roll call every 30 seconds, but only the people who need to know are told.

---

## 10. Core Concept 5: Message Storage

### Why not one relational table for everything?

Chat history is written constantly and read by conversation, newest first. Wide-column stores like Cassandra or ScyllaDB fit this well.

```text
messages
  partition key: (conversation_id, month_bucket)
  clustering key: seq DESC
  columns: message_id, sender_id, body, created_at, status
```

Reading "the last 50 messages" becomes a single partition read, already sorted by `seq`.

### Avoid huge partitions

A very busy group could grow one partition forever. Adding a `month_bucket` to the partition key keeps each partition bounded.

### Relational data

Conversations, members, and admin roles change less often and need joins and constraints. Store them in PostgreSQL.

### Media

Images and videos go to object storage. The message stores only the media reference.

---

## 11. Core Concept 6: Groups and Offline Sync

### Small groups vs large channels

| Group type | Delivery strategy |
|------------|-------------------|
| Small group (up to about 256 members) | Push to each member's session as messages arrive |
| Large channel (thousands of members) | Store once; online subscribers get batched pushes; others pull when they open it |

### Offline sync

Each client remembers the last `seq` it has for each conversation.

```text
Client reconnects with: conv_12 -> 4420, conv_19 -> 88
Server returns:         conv_12 messages 4421..4431, conv_19 messages 89..95
```

Cap each page (for example 200 messages) and let the client ask for more.

### Push notifications for offline users

- Send a notification with minimal content if privacy requires it.
- Do not send the full message body through the push provider if end-to-end privacy is a goal.
- Deduplicate notifications so one message does not produce many alerts.

---

## 12. Data Model

```text
conversations
  conversation_id   PK
  type              DIRECT or GROUP
  created_at

conversation_members
  conversation_id   PK part 1
  user_id           PK part 2
  role              MEMBER or ADMIN
  joined_at

messages (Cassandra)
  conversation_id + month_bucket   partition key
  seq                              clustering key (DESC)
  message_id, sender_id, body, created_at

receipts (Cassandra or Postgres)
  conversation_id, user_id, last_delivered_seq, last_read_seq

Redis
  session:{userId}     gatewayId + connectionId, TTL refreshed by heartbeat
  presence:{userId}    online marker, TTL 60 seconds
  seq:{conversationId} atomic counter
  dedupe:{conversationId}:{clientMsgId}   seq, TTL 24 hours
```

---

## 13. End-to-End Flows

### Send to an online user

```mermaid
sequenceDiagram
    participant A as Asha client
    participant GW1 as Gateway 1
    participant Chat as Chat Service
    participant Store as Message store
    participant Kafka
    participant Router as Delivery Router
    participant GW2 as Gateway 2
    participant B as Ravi client

    A->>GW1: SEND_MESSAGE
    GW1->>Chat: Forward
    Chat->>Chat: Assign seq, dedupe check
    Chat->>Store: Store message
    Chat->>Kafka: Publish event
    Chat-->>GW1: ACK seq 4431
    GW1-->>A: MESSAGE_ACK SENT
    Kafka->>Router: Event
    Router->>GW2: Deliver to Ravi session
    GW2->>B: Push message
    B-->>GW2: DELIVERED
```

### Send to an offline user

```mermaid
flowchart LR
    Chat[Chat Service stores message] --> Kafka[Kafka event]
    Kafka --> Router[Delivery Router]
    Router -->|no session found| Push[Push notification]
    Router -->|stored only| Store[(Message store)]
    Later[Ravi opens app later] --> Sync[GET /sync from last seq]
    Sync --> Store
```

---

## 14. Putting It All Together

```mermaid
flowchart TB
    Users --> WS[WebSocket Gateways]
    WS --> Chat[Chat Service]
    Chat --> Seq[(Sequence counters)]
    Chat --> Msg[(Message store)]
    Chat --> K[(Kafka by conversation)]
    K --> Router[Delivery Router]
    Router --> Reg[(Session registry)]
    Router --> WS
    Router --> Push[Push Service]
    WS --> Pres[(Presence with TTL)]
```

### System design sentence

> "Clients keep WebSocket connections to gateways. The chat service assigns a per-conversation sequence, stores the message before acking, and publishes to Kafka keyed by conversation. A delivery router finds the recipient's gateway through a Redis session registry, and offline users get a push plus a sync on reconnect."

---

## 15. Trade-offs

| Decision | Benefit | Cost |
|----------|---------|------|
| Per-conversation ordering only | Scales without global locks | No global order across chats |
| Store before ack | No lost acknowledged messages | Slightly higher send latency |
| Stateful WebSocket gateways | Real-time delivery | Reconnect storms after deploys |
| Presence with TTL heartbeats | Simple, self-healing | Presence can be a few seconds stale |
| Receipts per conversation | Cheap for large groups | Less detail per message |
| Eventual delivery to offline users | Works across networks | Notifications may arrive late |

---

## 16. Edge-Cases Checklist

Use this as an interview self-check. Tick each item you explicitly covered.

### Delivery guarantees
- [ ] Message is stored before the server acknowledges the sender
- [ ] Client retries reuse `clientMsgId`, so one message is shown
- [ ] Out-of-order arrival is fixed by sorting on `seq`
- [ ] Missing `seq` (gap) triggers a fetch or a timeout-based skip
- [ ] At-least-once delivery is handled by client dedupe

### Connections and reconnects
- [ ] Gateway crash: clients reconnect to another gateway and sync
- [ ] Stale session entries expire after abrupt disconnects (TTL)
- [ ] Reconnect storms after deploys are smoothed with jittered backoff
- [ ] Network switches (Wi-Fi to mobile data) recover cleanly
- [ ] WebSocket auth is checked at handshake, with token refresh

### Groups
- [ ] Removing a member stops future deliveries immediately
- [ ] Permissions checked before accepting group messages
- [ ] Very large channels do not create huge Cassandra partitions
- [ ] Fan-out strategy changes by group size

### Presence and receipts
- [ ] Presence is not broadcast to every contact
- [ ] Presence heartbeats are batched
- [ ] Read-receipt privacy settings are respected
- [ ] Receipts are stored per conversation, not per message per member

### Storage and history
- [ ] Pagination uses `seq`, not offset
- [ ] Edits and deletes are stored as events (history preserved for sync)
- [ ] Media is in object storage; messages hold references only
- [ ] Retention and deletion policies are defined

### Security and abuse
- [ ] Blocked users cannot send or see presence
- [ ] Rate limits on sends prevent spam
- [ ] Message size limit enforced
- [ ] PII (phone numbers, message content) is not written to logs

---

## 17. Quick Recap

| Concept | One-line takeaway |
|---------|-------------------|
| WebSocket | Persistent two-way connection for real-time delivery |
| Session registry | Tells the router which gateway holds a user |
| Sequence number | Orders messages inside one conversation |
| Idempotent send | `clientMsgId` prevents duplicate messages |
| Receipts | Sent, delivered, read; stored per conversation |
| Presence | Heartbeat with TTL, not broadcast to everyone |
| Offline sync | Client asks for everything after its last `seq` |

### Remember this sentence

> **Chat is persistent connections plus per-conversation ordering: store first, route by session, and sync by sequence number.**

---

## 18. Practice Questions

1. Why is a global order across all chats unnecessary?
2. Why must the server store a message before acknowledging it?
3. Asha's retry sends the same message twice. How does the system show it once?
4. Why does broadcasting every status change to all contacts cause trouble?
5. What does a sequence gap mean, and how can the client handle it?
6. Why store one receipt row per conversation instead of per message for a 500-member group?
7. A gateway server crashes with 50,000 open sockets. What happens next, step by step?

Write answers in your own words.
