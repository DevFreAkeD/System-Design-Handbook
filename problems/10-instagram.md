# Problem: Instagram (Photo Sharing)

> **Who is this for?** Beginners practicing system design problems.
>
> **What you will design:** A photo and short-video sharing app. Users post media, follow others, browse a home feed and explore page, and view stories that expire after 24 hours.
>
> **Core concepts in this problem:** Media upload pipeline, image/video processing, CDN delivery, news feed (fan-out), stories with TTL, read-heavy caching.
>
> **Related:** [News Feed](05-news-feed.md) · [S3 & Object Storage](../technologies/09-s3-and-object-storage.md) · [CDN](../fundamentals/06-cdn-and-content-delivery.md) · [Caching](../fundamentals/02-caching.md) · [Kafka](../technologies/04-kafka.md) · [Redis](../technologies/01-redis.md)

---

## Table of Contents

- [Problem: Instagram (Photo Sharing)](#problem-instagram-photo-sharing)
  - [Table of Contents](#table-of-contents)
  - [1. Problem Statement](#1-problem-statement)
  - [2. Requirements](#2-requirements)
    - [Functional](#functional)
    - [Non-Functional](#non-functional)
    - [Out of scope for v1](#out-of-scope-for-v1)
  - [3. Capacity Estimation](#3-capacity-estimation)
  - [4. APIs](#4-apis)
    - [Create upload session](#create-upload-session)
    - [Publish post](#publish-post)
    - [Home feed](#home-feed)
    - [Stories tray](#stories-tray)
  - [5. High-Level Design](#5-high-level-design)
  - [6. Core Concept 1: Media Upload Pipeline](#6-core-concept-1-media-upload-pipeline)
  - [7. Core Concept 2: Image and Video Processing](#7-core-concept-2-image-and-video-processing)
  - [8. Core Concept 3: Home Feed](#8-core-concept-3-home-feed)
  - [9. Core Concept 4: Stories (24-Hour TTL)](#9-core-concept-4-stories-24-hour-ttl)
  - [10. Core Concept 5: CDN and Read Path](#10-core-concept-5-cdn-and-read-path)
  - [11. Data Model](#11-data-model)
  - [12. End-to-End Flows](#12-end-to-end-flows)
    - [Publish photo](#publish-photo)
    - [Open home feed](#open-home-feed)
  - [13. Putting It All Together](#13-putting-it-all-together)
    - [System design sentence](#system-design-sentence)
  - [14. Trade-offs](#14-trade-offs)
  - [15. Edge-Cases Checklist](#15-edge-cases-checklist)
    - [Media pipeline](#media-pipeline)
    - [Feed and social graph](#feed-and-social-graph)
    - [Stories](#stories)
    - [Delivery](#delivery)
  - [16. Quick Recap](#16-quick-recap)
    - [Remember this sentence](#remember-this-sentence)
  - [17. Practice Questions](#17-practice-questions)

---

## 1. Problem Statement

Design Instagram-like photo sharing:

- Users upload photos and Reels
- Followers see them in a home feed
- Stories disappear after 24 hours
- Explore shows popular or recommended content

```mermaid
flowchart LR
    Asha[Asha uploads photo] --> Process[Resize + CDN]
    Process --> Feed[Followers' home feeds]
    Process --> Profile[Asha's profile grid]
```

This problem combines **media delivery** (the hard part unique to Instagram) with **feed fan-out** (covered in depth in [News Feed](05-news-feed.md)).

---

## 2. Requirements

### Functional

1. Upload photos and short videos with captions and hashtags
2. Follow / unfollow users
3. Home feed of followed users (ranked)
4. Stories that expire in 24 hours
5. Like, comment, and view counts
6. User profile grid (user's own posts)

### Non-Functional

| Need | Why |
|------|-----|
| Fast media load (under 1 s on good networks) | Scrolling must feel instant |
| Write path for uploads under a few seconds | Users wait for "Posted" |
| Feed freshness within seconds | Social expectation |
| Huge read-to-write ratio | Most users browse more than they post |
| Durability of originals | Do not lose uploaded media |

### Out of scope for v1

- Live streaming, shopping, and full recommendation ML details
- Direct messages (see [Chat / Messaging](06-chat-messaging.md))

---

## 3. Capacity Estimation

Assumptions:

- 500 million DAU
- 50 million new posts per day (photos + Reels)
- Average photo processed into 3 sizes: 200 KB + 500 KB + 1.5 MB ≈ 2.2 MB stored per photo
- Feed opens: 5 per user per day

Math:

```text
Posts:        50M/day ≈ 580 posts/s average, ~2,000/s peak
New storage:  50M x 2.2 MB ≈ 110 TB/day (before replication and video)
Feed reads:   500M x 5 = 2.5B/day ≈ 30,000 reads/s average, ~90,000/s peak
```

Key insight:

> **Almost every byte users see should come from a CDN.** Your app servers return JSON with CDN URLs, not image bytes.

---

## 4. APIs

### Create upload session

```http
POST /v1/media/upload-session
{ "contentType": "image/jpeg", "byteSize": 3145728 }
```

```json
{
  "mediaId": "m_1001",
  "presignedUrl": "https://s3.../uploads/m_1001"
}
```

### Publish post

```http
POST /v1/posts
{
  "mediaId": "m_1001",
  "caption": "Sunset at Marine Drive",
  "hashtags": ["mumbai", "sunset"]
}
```

### Home feed

```http
GET /v1/feed?limit=20&cursor=...
```

### Stories tray

```http
GET /v1/stories/tray
```

---

## 5. High-Level Design

```mermaid
flowchart TB
    User[Mobile App] --> API[API Gateway]
    API --> PostSvc[Post Service]
    API --> FeedSvc[Feed Service]
    API --> StorySvc[Story Service]

    User -->|presigned PUT| S3Upload[(S3 Upload Bucket)]
    S3Upload --> Kafka[(Kafka: media-uploaded)]
    Kafka --> Worker[Media Workers<br/>resize, transcode, thumbnails]
    Worker --> S3CDN[(S3 / Origin for CDN)]
    Worker --> Meta[(Post Metadata DB)]

    PostSvc --> Meta
    PostSvc --> Fanout[Feed Fan-out]
    Fanout --> FeedCache[(Redis feed lists)]
    FeedSvc --> FeedCache
    FeedSvc --> CDN[CDN URLs for media]
    StorySvc --> StoryStore[(Redis / Cassandra stories with TTL)]
```

---

## 6. Core Concept 1: Media Upload Pipeline

Never stream multi-MB photos through app servers.

1. App requests a **presigned URL** and `mediaId`
2. App uploads bytes **directly to S3**
3. App calls `POST /posts` with `mediaId` + caption
4. Post stays `PROCESSING` until workers finish
5. Workers emit `media-ready`; post becomes `PUBLISHED` and fan-out starts

```mermaid
sequenceDiagram
    participant App
    participant API
    participant S3
    participant W as Media Worker
    participant Feed as Fan-out

    App->>API: Create upload session
    API-->>App: mediaId + presigned URL
    App->>S3: PUT original bytes
    App->>API: Publish post (caption)
    API-->>App: 202 Processing
    S3-->>W: ObjectCreated / Kafka event
    W->>W: Resize + strip EXIF
    W->>API: Mark media ready
    API->>Feed: Fan-out post to followers
```

---

## 7. Core Concept 2: Image and Video Processing

| Output | Purpose |
|--------|---------|
| Thumbnail (200 px) | Profile grid, feed placeholders |
| Feed size (1080 px) | Home feed and explore |
| Original or near-original | Full-screen view, download |
| Video ladder (360p, 720p) | Adaptive playback for Reels |

Workers also:

- Strip GPS EXIF for privacy (unless user opts in)
- Generate blurhash / color placeholder for instant paint
- Run basic moderation (async; can hide post if flagged)

Idempotent workers: processing the same `mediaId` twice must not create duplicate derivatives.

---

## 8. Core Concept 3: Home Feed

Use the hybrid model from [News Feed](05-news-feed.md):

- **Normal users:** fan-out on write into Redis feed lists
- **Celebrities:** skip push; pull at read time
- **Ranking:** recency + affinity + engagement on a candidate set
- **Pagination:** cursor-based, not offset

Instagram-specific twist: feed items are mostly **media references**. The feed service returns post IDs + CDN URLs; the app loads images from the CDN in parallel.

---

## 9. Core Concept 4: Stories (24-Hour TTL)

Stories are write-heavy, short-lived, and viewed as a tray of rings.

| Design choice | Why |
|---------------|-----|
| Store in Redis or Cassandra with TTL | Auto-expire after 24 hours |
| Fan-out story pointers to friends' trays | Opening the app shows who has unviewed stories |
| Separate from main feed | Different UX and retention |
| View receipts optional | Privacy and write volume |

```text
stories:{userId}           list of story media for 24h
tray:{viewerId}            set of friendIds with active stories
views:{storyId}            HyperLogLog or approximate counter
```

When a story is posted, push `userId` into each friend's tray (or only into active friends' trays to save writes). After 24 hours, TTL deletes the story; tray cleanup can be lazy (skip expired entries on read).

---

## 10. Core Concept 5: CDN and Read Path

```mermaid
flowchart LR
    App --> API[Feed JSON]
    API --> App
    App --> CDN[CDN Edge]
    CDN -->|hit| App
    CDN -->|miss| Origin[S3 Origin]
```

| Practice | Why |
|----------|-----|
| Versioned object keys (`/m_1001/v1/1080.jpg`) | Cache forever with immutable URLs |
| Long `Cache-Control` on derivatives | Near-100% hit rate after first view |
| Separate upload bucket from public origin | Uploads stay private until processed |
| HTTP/2 or HTTP/3 from CDN | Parallel image downloads while scrolling |

---

## 11. Data Model

```text
users
  user_id, username, is_celebrity, created_at

posts
  post_id, author_id, caption, media_id, status, created_at

media
  media_id, owner_id, type, original_key, derivatives JSON, status

follows
  follower_id, followee_id

stories
  story_id, user_id, media_id, created_at, expires_at

Redis:
  feed:{userId}     sorted set of postIds
  tray:{userId}     friends with active stories
```

---

## 12. End-to-End Flows

### Publish photo

1. Presigned upload of original
2. Worker creates derivatives on CDN origin
3. Post status -> PUBLISHED
4. Fan-out workers push `postId` to follower feeds (skip celebrities' push)
5. Notifications for close friends (async)

### Open home feed

1. `ZREVRANGE feed:{userId}` for candidates
2. Pull recent celebrity posts if needed
3. Rank and paginate
4. Hydrate post metadata + CDN URLs in one batch
5. App fetches images from CDN

---

## 13. Putting It All Together

### System design sentence

> "Clients upload media with presigned URLs to S3. Workers create CDN-ready derivatives, then posts fan out into Redis feeds with a celebrity pull exception. Stories live in a TTL store for 24 hours, and almost all media bytes are served from the CDN."

---

## 14. Trade-offs

| Decision | Benefit | Cost |
|----------|---------|------|
| Presigned direct upload | Scalable uploads | More client logic |
| Async processing before publish | Reliable derivatives | Brief "Processing" state |
| Fan-out on write for normal users | Fast feed reads | Write amplification |
| Stories with TTL | Natural expiry, less storage | Extra tray fan-out path |
| Immutable CDN URLs | Perfect caching | Need new URL when replacing media |

---

## 15. Edge-Cases Checklist

### Media pipeline
- [ ] Upload succeeds but `POST /posts` never called (orphan cleanup job)
- [ ] Worker failure retries without duplicating derivatives
- [ ] Very large videos rejected or processed with longer timeout
- [ ] EXIF GPS stripped by default

### Feed and social graph
- [ ] Celebrity posts do not create write storms
- [ ] Unfollow removes future posts; old posts filtered or left as historical
- [ ] Deleted posts disappear from feeds at hydration time
- [ ] Private accounts only fan out to approved followers

### Stories
- [ ] Expire exactly around 24 hours (TTL + lazy cleanup)
- [ ] Viewer list privacy respected
- [ ] Story delete removes from friends' trays

### Delivery
- [ ] CDN origin is private; only CDN can read
- [ ] Hot images (viral posts) do not hammer S3 (CDN hit)
- [ ] Placeholder / blurhash shown while image loads

---

## 16. Quick Recap

| Concept | One-line takeaway |
|---------|-------------------|
| Presigned upload | Bytes go to S3, not through app servers |
| Media workers | Build thumbnails and CDN derivatives async |
| Hybrid feed | Push for normal users, pull for celebrities |
| Stories TTL | Short-lived content in Redis/Cassandra |
| CDN | Serves nearly all image and video bytes |

### Remember this sentence

> **Instagram is a media pipeline into a CDN, plus a hybrid news feed and TTL-based stories on top.**

---

## 17. Practice Questions

1. Why should the mobile app upload photos directly to S3 instead of `POST`ing bytes to your API?
2. When should a post become visible in followers' feeds: after upload, or after processing finishes?
3. How do Stories differ from regular posts in storage and fan-out?
4. Why use immutable, versioned CDN URLs for images?
5. A celebrity with 80 million followers posts a photo. Which fan-out strategy do you use and why?

Write answers in your own words.
