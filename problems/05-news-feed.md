# Problem: News Feed

> **Who is this for?** Beginners practicing system design problems.
>
> **What you will design:** The home feed of a social app (Instagram, Facebook, or X style). Users follow other people, post content, and open a feed of the latest relevant posts from the people they follow.
>
> **Core concepts in this problem:** Fan-out on write vs fan-out on read, the celebrity problem, feed caching, ranking, cursor pagination.
>
> **Related:** [Caching](../fundamentals/02-caching.md) · [Message Queues](../fundamentals/05-message-queues.md) · [Sharding & Partitioning](../fundamentals/07-sharding-and-partitioning.md) · [CAP Theorem & Consistency](../fundamentals/04-cap-theorem-and-consistency.md) · [Redis](../technologies/01-redis.md) · [Kafka](../technologies/04-kafka.md)

---

## Table of Contents

- [Problem: News Feed](#problem-news-feed)
  - [Table of Contents](#table-of-contents)
  - [1. Problem Statement](#1-problem-statement)
  - [2. Requirements](#2-requirements)
    - [Functional](#functional)
    - [Non-Functional](#non-functional)
    - [Out of scope for v1](#out-of-scope-for-v1)
  - [3. Capacity Estimation](#3-capacity-estimation)
  - [4. APIs](#4-apis)
    - [Create post](#create-post)
    - [Follow and unfollow](#follow-and-unfollow)
    - [Get home feed](#get-home-feed)
  - [5. High-Level Design](#5-high-level-design)
  - [6. Core Concept 1: Fan-out on Write (Push)](#6-core-concept-1-fan-out-on-write-push)
  - [7. Core Concept 2: Fan-out on Read (Pull)](#7-core-concept-2-fan-out-on-read-pull)
    - [Push vs pull summary](#push-vs-pull-summary)
  - [8. Core Concept 3: Hybrid Approach (Celebrity Problem)](#8-core-concept-3-hybrid-approach-celebrity-problem)
    - [Why this matters](#why-this-matters)
  - [9. Core Concept 4: Feed Storage in Redis](#9-core-concept-4-feed-storage-in-redis)
    - [Good practices](#good-practices)
  - [10. Core Concept 5: Ranking](#10-core-concept-5-ranking)
    - [Example](#example)
    - [Ranking performance tip](#ranking-performance-tip)
  - [11. Core Concept 6: Pagination](#11-core-concept-6-pagination)
  - [12. Data Model](#12-data-model)
    - [Database tables](#database-tables)
    - [Redis keys](#redis-keys)
  - [13. End-to-End Flows](#13-end-to-end-flows)
    - [Post creation and fan-out](#post-creation-and-fan-out)
    - [Feed read](#feed-read)
  - [14. Putting It All Together](#14-putting-it-all-together)
    - [Design choices summary](#design-choices-summary)
    - [System design sentence](#system-design-sentence)
  - [15. Trade-offs](#15-trade-offs)
  - [16. Edge-Cases Checklist](#16-edge-cases-checklist)
    - [Fan-out and write storms](#fan-out-and-write-storms)
    - [Freshness and visibility](#freshness-and-visibility)
    - [Pagination and ordering](#pagination-and-ordering)
    - [Caching and storage](#caching-and-storage)
    - [Ranking and quality](#ranking-and-quality)
    - [Scale and reliability](#scale-and-reliability)
  - [17. Quick Recap](#17-quick-recap)
    - [Remember this sentence](#remember-this-sentence)
  - [18. Practice Questions](#18-practice-questions)

---

## 1. Problem Statement

Design the **home feed**. When a user opens the app, they should see recent and relevant posts from the people they follow.

```text
Asha posted a photo           (2 min ago)
Ravi shared a Reel            (10 min ago)
Neha posted a status update   (1 hour ago)
```

```mermaid
flowchart LR
    Asha[Asha posts] --> Feed[Home feed of Priya]
    Ravi[Ravi posts] --> Feed
    Neha[Neha posts] --> Feed
    Feed --> Priya[Priya opens the app]
```

The hard part is not showing one feed. It is showing **millions of feeds per second**, where one person may follow 200 accounts and one celebrity may have 50 million followers.

---

## 2. Requirements

### Functional

1. Create a post (text, images, or video reference)
2. Follow and unfollow users
3. Open a home feed with pagination
4. Rank the feed (not only newest first)
5. Show like and comment counts on each post (approximate is fine)

### Non-Functional

| Need | Why |
|------|-----|
| Feed reads are very frequent | Users open the app many times a day |
| Feed loads in under 300 ms (p99 target) | Scrolling must feel instant |
| New posts appear in followers' feeds within seconds | Users expect fresh content |
| High availability | A blank feed hurts engagement |
| Handle celebrities | One post can create millions of downstream updates |

### Out of scope for v1

- Stories, ads, and DMs
- Full personalization models (basic ranking only)

---

## 3. Capacity Estimation

Assumptions:

- 300 million daily active users (DAU)
- Each user opens the feed 3 times per day
- 50 million new posts per day
- Average user follows 200 accounts
- Average post goes to 200 followers, but the distribution is very skewed

Math:

```text
Feed reads:   900M per day / 86,400 s  ≈ 10,400 reads/s average, ~30,000/s at peak (3x)
Post writes:   50M per day / 86,400 s  ≈ 580 posts/s average,   ~2,000/s at peak
Fan-out (push): 50M posts x 200 followers ≈ 10B feed inserts/day ≈ 115,000 inserts/s
Post storage:  50M x 1 KB ≈ 50 GB/day  ≈ 18 TB/year before replication
```

Key insight:

> Reads are far more frequent than writes. But the cost of one write can explode when the author has millions of followers. This is why feed design is mostly about **where to do the work**: at write time or at read time.

---

## 4. APIs

### Create post

```http
POST /v1/posts
Content-Type: application/json

{
  "text": "Sunset at Marine Drive",
  "mediaIds": ["m_1001"]
}
```

```json
{
  "postId": "p_9001",
  "createdAt": "2026-12-09T09:00:00Z"
}
```

### Follow and unfollow

```http
POST   /v1/users/{userId}/follow
DELETE /v1/users/{userId}/follow
```

### Get home feed

```http
GET /v1/feed?limit=20&cursor=eyJzY29yZSI6MTczMDAwMDEwMCwicG9zdElkIjoicF85MDAxIn0
```

```json
{
  "items": [
    {
      "postId": "p_9001",
      "author": { "userId": "u_77", "name": "Ravi" },
      "text": "Sunset at Marine Drive",
      "likeCount": 1200,
      "commentCount": 45
    }
  ],
  "nextCursor": "eyJzY29yZSI6MTczMDAwMDA5MCwicG9zdElkIjoicF85MDAwIn0"
}
```

---

## 5. High-Level Design

```mermaid
flowchart TB
    Author["Author client"] --> GW[API Gateway]
    Viewer["Viewer client"] --> GW
    GW --> PostSvc[Post Service]
    GW --> FeedSvc[Feed Service]

    PostSvc --> PostDB[(Post store<br/>sharded by author)]
    PostSvc --> Kafka[(Kafka post-created topic)]

    Kafka --> Fanout[Fan-out Workers]
    Fanout --> Graph[(Follow graph)]
    Fanout --> FeedCache[(Redis feed lists)]

    FeedSvc --> FeedCache
    FeedSvc --> PostCache[(Redis post cache)]
    PostCache -->|miss| PostDB
    FeedSvc --> Ranker[Ranking Service]
```

There are two main paths:

1. **Write path:** save the post, publish an event, and fan out to follower feed lists.
2. **Read path:** read a precomputed feed list, add celebrity posts, rank, hydrate, and return one page.

The read path should be a few fast cache lookups, not a heavy database query.

---

## 6. Core Concept 1: Fan-out on Write (Push)

When Asha posts, copy the post ID into every follower's feed list **ahead of time**.

```mermaid
flowchart LR
    A[Asha posts p_9001] --> F[Fan-out worker]
    F --> B1[Ravi feed list]
    F --> B2[Neha feed list]
    F --> B3[Karan feed list]
```

| Pros | Cons |
|------|------|
| Feed read is one cache read (very fast) | Expensive for accounts with millions of followers |
| Simple read logic | Wasted work if followers never open the app |
| Easy to paginate a precomputed list | Storage grows with fan-out |

**Real life:** A newspaper delivery boy puts the paper at every house's door before breakfast. Reading is easy, but delivery is costly when the newspaper has millions of readers.

---

## 7. Core Concept 2: Fan-out on Read (Pull)

Store only the post once. When a user opens the feed, fetch recent posts from everyone they follow, merge them, and rank them.

```mermaid
flowchart LR
    User[Viewer opens feed] --> FeedSvc[Feed Service]
    FeedSvc --> Q1[Latest posts of followee 1]
    FeedSvc --> Q2[Latest posts of followee 2]
    FeedSvc --> Qn[Latest posts of followee 200]
    Q1 --> Merge[Merge and rank]
    Q2 --> Merge
    Qn --> Merge
    Merge --> User
```

| Pros | Cons |
|------|------|
| Cheap writes (store one post) | Slow reads: up to 200 lookups per request |
| No wasted fan-out | Heavy load on the post database |
| Always fresh | Hard to hit the 300 ms target at peak |

**Real life:** Every time you want news, you walk to each neighbor's house to check their notice board.

### Push vs pull summary

| Point | Fan-out on write (push) | Fan-out on read (pull) |
|-------|-------------------------|------------------------|
| Write cost | High (depends on follower count) | Low |
| Read cost | Low | High |
| Freshness | Seconds (async fan-out) | Instant |
| Best for | Normal users with moderate followers | Celebrities with huge followers |

---

## 8. Core Concept 3: Hybrid Approach (Celebrity Problem)

Real systems mix both strategies:

- **Normal accounts** (below a threshold, for example 10,000 followers): fan-out on write into follower feed lists.
- **Celebrity accounts** (above the threshold): do **not** push their posts. Pull them at read time and merge them into the feed.

```mermaid
flowchart TB
    Normal[Normal user posts] --> Push[Push into follower feed lists]
    Celeb[Celebrity posts] --> Skip[Stored only, not pushed]

    Viewer[Viewer opens feed] --> Read1[Read precomputed feed list]
    Viewer --> Read2[Pull recent posts from celebrities the viewer follows]
    Read1 --> Merge[Merge + rank]
    Read2 --> Merge
    Merge --> Result[Final page]
```

### Why this matters

If a celebrity with 50 million followers posts once:

```text
Pure push: 50,000,000 feed inserts in one burst (write storm)
Hybrid:    1 post write + a few celebrity reads at feed time
```

A small list per viewer keeps the celebrity pull cheap: `celebs:{userId}` stores only the celebrities that viewer follows.

---

## 9. Core Concept 4: Feed Storage in Redis

Each user's precomputed feed is a **Redis sorted set**:

- key: `feed:{userId}`
- member: `postId`
- score: rank score (usually a timestamp at first)

```text
ZADD feed:42 1730000000 p_9001
ZREMRANGEBYRANK feed:42 0 -801          (keep only the newest 800 entries)
ZREVRANGEBYSCORE feed:42 +inf -inf LIMIT 0 100
```

### Good practices

| Practice | Why |
|----------|-----|
| Trim to about 800 entries | Bounded memory per user |
| Skip fan-out for dormant users (no activity in 30 days) | Saves huge write volume |
| Rebuild a feed on demand when it is missing | Cache miss does not break the app |
| Shard Redis by `userId` | Spreads memory and load |

Dormant user example:

```text
active:42 = last login timestamp
If now - active:42 > 30 days → skip fan-out for user 42
On next login → build feed using the pull path, then store it
```

---

## 10. Core Concept 5: Ranking

Newest-first is simple, but users prefer posts they care about. Many systems use **two stages**:

1. **Candidate generation:** gather about 500 candidate posts from the push list, celebrity pulls, and trending posts.
2. **Ranking:** score each candidate and return the top posts.

A simple scoring formula:

```text
score = 0.5 x recency + 0.3 x affinity + 0.2 x engagement
```

- **Recency:** newer posts score higher (decay over time, for example a half-life of 6 hours)
- **Affinity:** how often the viewer interacts with the author (likes, comments, profile visits)
- **Engagement:** normalized likes, comments, and shares

### Example

| Post | Recency | Affinity | Engagement | Final score |
|------|---------|----------|------------|-------------|
| Ravi's Reel, 2 hours old, close friend | 0.80 | 0.90 | 0.60 | **0.79** |
| Neha's post, 10 minutes old, weak tie | 1.00 | 0.20 | 0.90 | **0.74** |
| Celebrity post, 3 days old, viral | 0.10 | 0.10 | 1.00 | **0.28** |

Result order: Ravi, Neha, celebrity. The viral celebrity post ranks last because recency has the biggest weight. This is a good talking point: ranking is a product decision, not just an engineering one.

### Ranking performance tip

Rank only the top 100 to 500 candidates. Do not score every post a user could ever see.

---

## 11. Core Concept 6: Pagination

Do **not** use offset pagination:

```text
GET /feed?offset=10000
```

Why it breaks:

- New posts push items down, so users see **duplicates** or **miss posts** while scrolling.
- Deep offsets are slow because the database must skip rows.

Use **cursor pagination** instead. The cursor stores the last seen score and a tie-breaker `postId`.

```text
Page 1: GET /v1/feed?limit=20
        returns 20 items + nextCursor = (score 1730000100, postId p_9001)

Page 2: GET /v1/feed?limit=20&cursor=(score 1730000100, postId p_9001)
        returns the next 20 items where (score, postId) is lower than the cursor
```

The `postId` tie-breaker matters when two posts share the same timestamp.

---

## 12. Data Model

### Database tables

```text
posts
  post_id       PK
  author_id     indexed (shard key option)
  text
  media_ids
  created_at
  like_count    approximate, flushed from counters

follows
  follower_id   PK part 1
  followee_id   PK part 2
  created_at
  index on followee_id (needed for fan-out lookups)
```

### Redis keys

```text
feed:{userId}      sorted set   member=postId   score=rank score
celebs:{userId}    set          celebrity accounts this user follows
active:{userId}    string       last active timestamp
likes:{postId}     counter      INCR on like, flushed to DB periodically
```

---

## 13. End-to-End Flows

### Post creation and fan-out

```mermaid
sequenceDiagram
    participant Author
    participant PostSvc as Post Service
    participant DB as Post Store
    participant Kafka
    participant Fan as Fan-out Worker
    participant Redis as Feed Cache

    Author->>PostSvc: POST /v1/posts
    PostSvc->>DB: Insert post
    PostSvc->>Kafka: PostCreated event
    PostSvc-->>Author: 201 Created
    Kafka->>Fan: Deliver event
    Fan->>Fan: Read follower list in pages
    Fan->>Redis: ZADD feed:follower postId score
```

### Feed read

```mermaid
sequenceDiagram
    participant Viewer
    participant FeedSvc as Feed Service
    participant Redis as Feed Cache
    participant Ranker
    participant PostCache as Post Cache

    Viewer->>FeedSvc: GET /v1/feed?limit=20
    FeedSvc->>Redis: ZREVRANGEBYSCORE feed:viewer (top 100)
    FeedSvc->>Redis: SMEMBERS celebs:viewer
    FeedSvc->>FeedSvc: Pull recent celebrity posts
    FeedSvc->>Ranker: Score merged candidates
    Ranker-->>FeedSvc: Top 20 ranked
    FeedSvc->>PostCache: MGET post details (batch)
    PostCache-->>FeedSvc: Post details
    FeedSvc-->>Viewer: Items + nextCursor
```

---

## 14. Putting It All Together

```mermaid
flowchart TB
    Users --> GW[API Gateway + rate limits]
    GW --> PostSvc[Post Service]
    GW --> FeedSvc[Feed Service]
    PostSvc --> DB[(Post store)]
    PostSvc --> K[(Kafka)]
    K --> Fan[Fan-out workers]
    Fan --> Feeds[(Redis feed lists)]
    FeedSvc --> Feeds
    FeedSvc --> Celebs[(Celebrity pull)]
    FeedSvc --> Rank[Ranker]
    FeedSvc --> Cache[(Post cache)]
```

### Design choices summary

| Area | Choice | Why |
|------|--------|-----|
| Fan-out | Push for normal users, pull for celebrities | Avoids write storms |
| Feed storage | Redis sorted set per user, trimmed | Fast, bounded memory |
| Ranking | Two-stage: candidates then score | Relevant feed without scoring everything |
| Pagination | Cursor with tie-breaker | Stable scrolling |
| Freshness | Async fan-out (seconds) | Scales writes |

### System design sentence

> "We use fan-out on write for normal accounts to keep feed reads fast from Redis, switch celebrity accounts to fan-out on read to avoid write storms, rank a small candidate set, and paginate with cursors."

---

## 15. Trade-offs

| Decision | Benefit | Cost |
|----------|---------|------|
| Push for normal users | Very fast feed reads | Write amplification |
| Pull for celebrities | No write storms | Extra work at read time |
| Trim feed to 800 entries | Bounded memory | Very old posts drop out of the feed |
| Cursor pagination | Stable scrolling | Cannot jump straight to page 50 |
| Async fan-out | Scales writes | Feed may lag by seconds |
| Approximate like counts | Cheap updates | Counts can be slightly wrong briefly |

---

## 16. Edge-Cases Checklist

Use this as an interview self-check. Tick each item you explicitly covered.

### Fan-out and write storms
- [ ] Celebrity posts do not trigger millions of synchronous writes
- [ ] Fan-out runs asynchronously through a queue with retries
- [ ] Fan-out is idempotent (ZADD on the same member does not duplicate entries)
- [ ] Fan-out backlog (consumer lag) is monitored with a freshness target
- [ ] Dormant users are skipped during fan-out

### Freshness and visibility
- [ ] Authors see their own new post immediately (read-your-writes)
- [ ] Deleted posts are removed from feeds or filtered at hydration
- [ ] Unfollowed accounts' old posts are filtered at read time
- [ ] Private and blocked accounts' visibility rules are enforced

### Pagination and ordering
- [ ] Cursor pagination is used (no offset)
- [ ] Ties are broken by `postId`
- [ ] New posts arriving while scrolling do not cause duplicates or gaps

### Caching and storage
- [ ] Feed lists are trimmed to a maximum size
- [ ] Cache miss rebuilds the feed (pull path) instead of returning an error
- [ ] Post hydration uses batch reads (MGET), not 20 separate calls
- [ ] Redis feed cache is sharded by `userId`

### Ranking and quality
- [ ] Fallback to chronological order if the ranker is down
- [ ] Spam or abusive posts are filtered before fan-out or at read time
- [ ] New users with no followees see suggested content instead of an empty feed

### Scale and reliability
- [ ] Viral posts' counters do not hammer the database (counters cached, flushed async)
- [ ] Regional outage still allows a read-only feed from replicas
- [ ] Feed service has timeouts so one slow dependency cannot block all requests

---

## 17. Quick Recap

| Concept | One-line takeaway |
|---------|-------------------|
| Fan-out on write | Precompute feeds by pushing post IDs to followers |
| Fan-out on read | Build feeds at read time by pulling followees' posts |
| Hybrid | Push for normal users, pull for celebrities |
| Feed storage | Redis sorted set per user, trimmed to recent entries |
| Ranking | Pick candidates, then score with a simple formula |
| Cursor pagination | Stable scrolling without offset bugs |

### Remember this sentence

> **A news feed is precomputed lists for most users, a small pull for celebrities, and a fast ranking-and-pagination layer on top.**

---

## 18. Practice Questions

1. Why does pure fan-out on write fail for a celebrity with 50 million followers?
2. Why is pure fan-out on read too slow for a user who follows 200 accounts?
3. Why do we trim each user's feed to a fixed number of entries?
4. Why is offset pagination risky for a feed that receives new posts every second?
5. What does the `postId` tie-breaker prevent in cursor pagination?
6. Why should dormant users be skipped during fan-out?
7. What should the feed show a brand-new user who follows nobody?
8. In the scoring example, why does the viral celebrity post rank last? What product trade-off does that show?

Write answers in your own words.
