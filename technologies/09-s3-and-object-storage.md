# Amazon S3 and Object Storage (Complete Guide)

> **Who is this for?** Beginners who need to store files such as images, videos, backups, and logs, and want to understand how object storage works and why it differs from a database or a disk.
>
> **Related fundamentals:** [CDN & Content Delivery](../fundamentals/06-cdn-and-content-delivery.md) · [Message Queues](../fundamentals/05-message-queues.md) · [Availability & Fault Tolerance](../fundamentals/08-availability-and-fault-tolerance.md)
>
> **Related decision guide:** [How to Choose a Database](../decision-guides/01-how-to-choose-a-database.md)
>
> **What you will learn:** What object storage is, buckets and keys, uploads and presigned URLs, storage classes, lifecycle rules, security, consistency, request limits, event-driven processing, cost (especially egress), S3-compatible services, and when to use it, with easy examples and diagrams.

---

## Table of Contents

- [Amazon S3 and Object Storage (Complete Guide)](#amazon-s3-and-object-storage-complete-guide)
  - [Table of Contents](#table-of-contents)
  - [1. What is Object Storage?](#1-what-is-object-storage)
    - [One line to remember](#one-line-to-remember)
  - [2. Why It Exists](#2-why-it-exists)
  - [3. Core Vocabulary (Bucket, Object, Key, Version)](#3-core-vocabulary-bucket-object-key-version)
  - [4. Keys Are Not Folders](#4-keys-are-not-folders)
  - [5. Upload and Download Basics](#5-upload-and-download-basics)
    - [Simple upload](#simple-upload)
    - [Multipart upload](#multipart-upload)
    - [Download](#download)
  - [6. Presigned URLs and Direct Uploads](#6-presigned-urls-and-direct-uploads)
  - [7. Storage Classes and Cost Tiers](#7-storage-classes-and-cost-tiers)
  - [8. Lifecycle Rules](#8-lifecycle-rules)
  - [9. Security and Access Control](#9-security-and-access-control)
    - [Default is private](#default-is-private)
    - [Who can access an object](#who-can-access-an-object)
    - [Serving private files to the public](#serving-private-files-to-the-public)
    - [Encryption and audit](#encryption-and-audit)
    - [The classic "uploaded but not visible" problem](#the-classic-uploaded-but-not-visible-problem)
  - [10. Consistency](#10-consistency)
  - [11. Performance and Request Rates](#11-performance-and-request-rates)
    - [Speed tips](#speed-tips)
  - [12. Events: Reacting to Uploads](#12-events-reacting-to-uploads)
  - [13. Object Storage vs File System vs Block Storage](#13-object-storage-vs-file-system-vs-block-storage)
  - [14. S3 and Its Look-Alikes (S3-compatible)](#14-s3-and-its-look-alikes-s3-compatible)
  - [15. Cost Model (Watch Egress)](#15-cost-model-watch-egress)
    - [How to control egress](#how-to-control-egress)
  - [16. Common Use Cases](#16-common-use-cases)
  - [17. Pros and Cons](#17-pros-and-cons)
    - [Pros](#pros)
    - [Cons](#cons)
  - [18. When to Use (and When Not To)](#18-when-to-use-and-when-not-to)
    - [Use it when](#use-it-when)
    - [Avoid it when](#avoid-it-when)
  - [19. Common Mistakes](#19-common-mistakes)
  - [20. Putting It All Together](#20-putting-it-all-together)
    - [System design sentence](#system-design-sentence)
  - [21. Quick Recap](#21-quick-recap)
    - [Remember this sentence](#remember-this-sentence)
  - [22. Practice Questions](#22-practice-questions)

---

## 1. What is Object Storage?

**Object storage** keeps files as **objects**. Each object has:

- A **key** (its name, such as `photos/2026/12/sunset.jpg`)
- The **data** (the file bytes)
- **Metadata** (content type, size, custom tags)

You store and fetch objects over HTTP, not by mounting a disk. **Amazon S3** (Simple Storage Service) is the best-known example.

```mermaid
flowchart LR
    App[Your app] -->|PUT photo.jpg| S3[(S3 bucket)]
    S3 -->|GET photo.jpg| App
    Browser[Browser] -->|GET via URL| S3
```

### One line to remember

**Object storage = a huge, durable place to put whole files under a name and fetch them over HTTP.**

---

## 2. Why It Exists

Systems generate huge amounts of files:

- User photos and videos
- Invoices and PDFs
- Backups and database snapshots
- Logs and analytics exports
- Machine learning datasets

Storing these inside a database makes it slow and expensive. Storing them on one server's disk makes it a single point of failure. Object storage solves both:

| Goal | How object storage delivers it |
|------|--------------------------------|
| Durability | Data is copied across multiple facilities automatically |
| Scale | No need to plan disk sizes; capacity grows with use |
| Cost | Cheap per GB, with cheaper tiers for old data |
| Access | HTTP API that any app, browser, or device can use |

S3 advertises **11 nines of durability** (99.999999999%) for standard storage, meaning the chance of losing an object in a given year is extremely small. Durability is not the same as availability, which is typically quoted separately (for example 99.99% for S3 Standard).

---

## 3. Core Vocabulary (Bucket, Object, Key, Version)

| Term | Meaning |
|------|---------|
| Bucket | A container for objects. Its name is unique across the whole cloud provider |
| Object | One stored file plus metadata |
| Key | The object's full name inside the bucket |
| Version | An older copy of the object, if versioning is on |
| Metadata | Information about the object (type, size, cache rules, custom tags) |
| ETag | A fingerprint, usually an MD5 for simple uploads, used to check changes |

Object size limits: a single object can be up to **5 TB**. A single PUT request is limited to 5 GB, so bigger files use multipart upload.

---

## 4. Keys Are Not Folders

The console shows folders, but S3 has a **flat namespace**. The key `photos/2026/12/sunset.jpg` is just one long string. The slashes are part of the name.

```text
Keys in one bucket:
  photos/2026/12/sunset.jpg
  photos/2026/12/beach.jpg
  invoices/2026/000123.pdf
```

Listing with the prefix `photos/2026/12/` returns the matching keys. "Folders" are only prefixes that the console displays nicely.

**Why this matters:** Renaming a "folder" means copying and deleting every object under that prefix. There is no true rename.

---

## 5. Upload and Download Basics

### Simple upload

One PUT request sends the whole object. Good for small files.

### Multipart upload

Large files are split into parts, uploaded in parallel, and then assembled.

| Rule | Value |
|------|-------|
| Part size | 5 MB to 5 GB per part (the last part may be smaller) |
| Maximum parts | 10,000 |
| Recommended | Use multipart for objects over about 100 MB |
| Benefit | Parallel speed, and a failed part can be retried alone |

### Download

- `GET` the whole object
- Use **byte-range** requests (`Range: bytes=0-1048575`) to download in pieces, resume after a dropped connection, or stream video

---

## 6. Presigned URLs and Direct Uploads

The naive approach routes every file through your app servers:

```text
Client -> App server -> S3
```

This wastes bandwidth and server time. The better approach is a **presigned URL**: your server signs a temporary permission, and the client uploads straight to S3.

```mermaid
sequenceDiagram
    participant U as User app
    participant API as Your API
    participant S3 as S3 bucket
    participant DB as Database

    U->>API: I want to upload photo.jpg
    API->>API: Create presigned PUT URL (expires in 5 minutes)
    API-->>U: Presigned URL
    U->>S3: PUT file directly
    S3-->>U: 200 OK
    U->>API: Upload finished, key = photos/u77/abc.jpg
    API->>DB: Save metadata and owner
```

Key points:

- The URL expires quickly (minutes for uploads, up to 7 days at most with SigV4)
- It allows only one operation (PUT to this key)
- The app never receives the file bytes, so it scales easily
- The app still records metadata in its database, because S3 does not know which user owns what

---

## 7. Storage Classes and Cost Tiers

Not all data is accessed equally. S3 offers classes with different price and retrieval trade-offs:

| Class | Typical use | Retrieval | Notes |
|-------|-------------|-----------|-------|
| Standard | Active data, frequent reads | Instant | Highest storage price, no retrieval fee |
| Standard-IA | Backups, older files read rarely | Instant | Lower storage price, retrieval fee, 30-day minimum |
| One Zone-IA | Re-creatable data | Instant | Stored in one availability zone, so it is lost if that zone fails |
| Glacier Instant Retrieval | Archives needed in milliseconds, rarely | Instant | Cheaper storage, higher retrieval fee |
| Glacier Flexible Retrieval | Archives | Minutes to hours | Much cheaper storage, 90-day minimum |
| Glacier Deep Archive | Long-term compliance archives | Hours (up to about 48) | Cheapest storage, 180-day minimum |
| Intelligent-Tiering | Unknown or changing access | Instant (for frequent tiers) | Moves objects automatically, small monitoring fee |

**Rule of thumb:** Pay for speed only where you read the data. Everything else belongs in a cheaper class.

---

## 8. Lifecycle Rules

Lifecycle rules move or delete objects automatically based on age.

```text
Rule: "logs/"
  after 30 days   -> move to Standard-IA
  after 90 days   -> move to Glacier Flexible Retrieval
  after 365 days  -> delete
```

Benefits:

- Lower cost without writing cleanup code
- Predictable retention for compliance
- Cleanup of incomplete multipart uploads (these cost money while they sit unfinished)

**Common surprise:** Aborted multipart uploads keep their parts and bill you until you add a rule to abort them.

---

## 9. Security and Access Control

### Default is private

New buckets block public access by default. An object is not public just because it exists.

### Who can access an object

| Mechanism | Use it for |
|-----------|------------|
| IAM policies | Give users, roles, and services permissions |
| Bucket policies | Rules attached to the bucket, such as allowing a CDN or a specific account |
| Presigned URLs | Temporary access for one user and one action |
| Object ACLs | Legacy. New buckets disable ACLs by default |
| Public access | Only for truly public content, such as a static website |

### Serving private files to the public

The usual pattern is a CDN in front of a private bucket:

```mermaid
flowchart LR
    Viewer[Viewer] --> CDN[CDN]
    CDN -->|authorized origin access| S3[(Private S3 bucket)]
```

The CDN gets permission to read the bucket, and viewers never do. Other options are presigned download URLs or a bucket policy for a public prefix only.

### Encryption and audit

- Encryption at rest is on by default for new objects
- Encryption in transit with HTTPS
- Access logs and CloudTrail records show who did what
- **Object Lock** prevents deletion for a set time (write once, read many), useful for compliance

### The classic "uploaded but not visible" problem

An object uploaded with private permissions returns **403 AccessDenied** when a browser requests its public URL. The fix is not to make the whole bucket public. Use a presigned download URL, a CDN with origin access, or a narrowly scoped bucket policy.

---

## 10. Consistency

Modern S3 provides **strong read-after-write consistency**: after a successful PUT or DELETE, a later GET or LIST sees the new state.

Older systems were eventually consistent, and some designs still assume that. Knowing S3 is strongly consistent for objects simplifies many workflows, but it does not remove the need to coordinate with your database.

**Important:** S3 and your database are two separate systems. A failure between "file uploaded" and "row saved" leaves an **orphan object** or a **dangling row**. Handle it with:

- Write the metadata row as "pending", then mark it "ready" after the upload is confirmed
- A cleanup job that deletes orphan objects with no matching row
- Idempotent confirmation calls (the same confirm twice does nothing)

---

## 11. Performance and Request Rates

S3 scales automatically, and AWS documents request rates **per key prefix**:

- Roughly 3,500 PUT, COPY, POST, or DELETE requests per second per prefix
- Roughly 5,500 GET or HEAD requests per second per prefix

Most apps never hit these limits. If you do, spread keys across more prefixes, for example by adding a hash or a date-based prefix.

### Speed tips

| Tip | Why |
|-----|-----|
| Use multipart upload for big files | Parallel parts are faster |
| Use byte-range GET for large downloads | Parallel and resumable |
| Put a CDN in front for read-heavy public content | Edge caches serve repeats |
| Choose a region near your users | Lower latency |
| Avoid millions of tiny objects if possible | Each request has overhead and cost |

---

## 12. Events: Reacting to Uploads

S3 can notify other services when something happens, such as an object being created:

```mermaid
flowchart LR
    Up[User uploads photo] --> S3[(S3 bucket)]
    S3 -->|ObjectCreated event| Q[(SQS queue)]
    Q --> W[Thumbnail worker]
    W --> S3
    W --> DB[(Database: thumbnail ready)]
```

Event targets include SQS, SNS, Lambda, and EventBridge. Using a queue in the middle (see [Message Queues](../fundamentals/05-message-queues.md)) lets workers process at their own pace, retry on failure, and scale independently.

**Real life:** A photo lab where a drop box rings a bell whenever a new roll arrives, and workers take rolls from a tray at their own speed.

---

## 13. Object Storage vs File System vs Block Storage

| Point | Object storage (S3) | File system (NFS, SMB) | Block storage (EBS, disks) |
|-------|---------------------|------------------------|----------------------------|
| Unit | Whole object | File inside folders | Fixed-size blocks |
| Access | HTTP API | Mounted, POSIX-style | Attached to one machine |
| Edits | Replace whole object | Edit in place | Edit in place |
| Scale | Practically unlimited | Limited by the server | Limited per volume |
| Best for | Media, backups, static assets, data lakes | Shared working files | Databases, operating systems |
| Latency | Milliseconds, higher than disk | Lower | Lowest |

**Rule of thumb:** If you would upload it, download it, and never edit it in place, it is probably an object.

---

## 14. S3 and Its Look-Alikes (S3-compatible)

Many providers implement the same S3 API, so tools and SDKs work with them by changing the endpoint:

| Service | Notes |
|---------|-------|
| Amazon S3 | The original, deepest feature set |
| DigitalOcean Spaces | S3-compatible, simple pricing |
| Cloudflare R2 | S3-compatible, no egress fees for most reads |
| Google Cloud Storage | Similar concepts, different API details |
| Azure Blob Storage | Similar concepts, different API |
| MinIO | Open-source S3-compatible storage you run yourself |
| Backblaze B2, Wasabi | S3-compatible, low-cost archive storage |

Check compatibility for the features you need (versioning, Object Lock, event notifications, lifecycle rules), since not every clone supports everything.

---

## 15. Cost Model (Watch Egress)

S3 charges for four main things:

| Charge | Notes |
|--------|-------|
| Storage | Per GB per month, varies by class |
| Requests | Per thousand GET, PUT, and other calls; small individually, large at scale |
| Data transfer out (egress) | Often the biggest surprise. Data leaving to the internet costs money |
| Retrieval and minimum duration | Archive classes charge to retrieve and to delete early |

Ingress (uploading into S3) is generally free. Egress is not.

### How to control egress

- Put a CDN in front, so repeated downloads come from the edge (CDN egress is priced differently)
- Compress files before storing when they are text-heavy
- Serve thumbnails instead of full images in lists
- Avoid pulling large data out of the cloud to process it elsewhere

---

## 16. Common Use Cases

| Use case | How object storage helps |
|----------|--------------------------|
| User uploads (photos, videos, documents) | Presigned uploads, CDN for delivery |
| Static websites and frontend builds | Host HTML, JS, CSS with a CDN |
| Backups and snapshots | Cheap, durable, with lifecycle to archive |
| Log archives | Store raw logs, query later with analytics tools |
| Data lakes and analytics | Parquet and CSV files queried by engines |
| Video streaming source | Store masters and HLS segments, serve via CDN |
| Machine learning datasets | Large, read-mostly files |
| Crawled web pages | Raw HTML in cheap storage (see [Web Crawler](../problems/08-web-crawler.md)) |

---

## 17. Pros and Cons

### Pros

- Extremely durable and effectively unlimited in size
- Pay for what you use, with cheaper tiers for old data
- Simple HTTP API that every language supports
- Works well with CDNs, queues, and serverless functions
- Strong consistency for reads after writes
- Many compatible providers, which reduces lock-in

### Cons

- Not a file system: no in-place edits, no true rename
- Latency is higher than local disks
- Egress and request costs can surprise you
- Access control has many layers, so misconfiguration is easy
- Small-object workloads can be expensive and slow
- Metadata must live in your database, which needs care to stay in sync

---

## 18. When to Use (and When Not To)

### Use it when

- Files are written once and read many times
- You need durability without managing disks
- Traffic is served through a CDN or presigned URLs
- You want cheap long-term retention
- You need event-driven processing for new files

### Avoid it when

- You need frequent small updates inside a file (use a database or a file system)
- You need file locking and shared editing (use a file system or a document service)
- Latency must be sub-millisecond (use local disks or memory)
- You store millions of tiny records that belong in a database

---

## 19. Common Mistakes

| Mistake | Why it hurts | Better approach |
|---------|--------------|-----------------|
| Making a whole bucket public | Any object, including private ones, becomes readable | Keep private, use presigned URLs or a CDN with origin access |
| Storing files as blobs in the database | Database bloats and slows | Store files in S3, store the key in the database |
| Uploading through the app server | Wastes bandwidth and server time | Presigned direct uploads |
| No lifecycle rules | Old data costs full price forever | Transition and expire rules per prefix |
| Forgetting aborted multipart uploads | Hidden storage charges | Lifecycle rule to abort incomplete uploads |
| No versioning or backups on critical buckets | Accidental overwrite or delete is permanent | Versioning, Object Lock, replication |
| Ignoring egress cost | Surprising bills | CDN, compression, fewer large downloads |
| Missing `Content-Type` and `Cache-Control` | Browsers download instead of display, caching is weak | Set metadata at upload time |
| Millions of tiny objects | High request cost and slow listings | Batch small files into larger objects |
| Orphan objects after failed confirmations | Storage waste and confusing data | Pending state plus cleanup job |

---

## 20. Putting It All Together

```mermaid
flowchart TB
    User[User app] --> API[API server]
    API -->|presigned PUT URL| User
    User -->|upload directly| S3[(S3 original photos)]
    S3 -->|ObjectCreated| Q[(SQS queue)]
    Q --> Worker[Thumbnail worker]
    Worker --> S3T[(S3 thumbnails)]
    Worker --> DB[(Database: photo metadata)]
    Viewer[Viewer] --> CDN[CDN]
    CDN --> S3T
    CDN --> S3[(Private originals via signed access)]
```

### System design sentence

> "Users upload photos straight to a private S3 bucket using presigned URLs. An ObjectCreated event enters a queue, a worker creates thumbnails, and the database stores ownership and metadata. Viewers receive files through a CDN, lifecycle rules archive old originals, and the bucket stays private."

---

## 21. Quick Recap

| Concept | One-line takeaway |
|---------|-------------------|
| Object | A file plus metadata, addressed by a key |
| Bucket | A container with a globally unique name |
| Keys vs folders | Slashes are part of the name, not real folders |
| Multipart upload | Split big files into parallel parts |
| Presigned URL | Temporary permission to upload or download directly |
| Storage class | Match price to how often you read the data |
| Lifecycle rule | Move or delete data automatically by age |
| Egress | Data leaving the cloud is the main hidden cost |
| Private by default | Expose through a CDN or signed URLs, not public buckets |

### Remember this sentence

> **Object storage holds your files durably and cheaply; your database holds who owns them, and presigned URLs and CDNs move the bytes without making your servers the bottleneck.**

---

## 22. Practice Questions

1. Why is `photos/2026/12/sunset.jpg` not stored inside a real folder in S3?
2. A user uploads a 2 GB video. Why use multipart upload, and what happens if one part fails?
3. Why is a presigned PUT URL better than sending the file through your API server?
4. Which storage class would you pick for backups read once a year, and what trade-off does it accept?
5. A user uploads a file and then sees 403 AccessDenied when opening its URL. List three correct fixes and one wrong fix.
6. Why can the database row and the S3 object get out of sync, and how do you design around it?
7. Your monthly bill jumps even though storage did not grow. Which charge is the likely cause, and what would you change first?

Write answers in your own words.
