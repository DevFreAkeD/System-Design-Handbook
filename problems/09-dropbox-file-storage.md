# Problem: Dropbox / Google Drive (File Storage & Sync)

> **Who is this for?** Beginners practicing system design problems.
>
> **What you will design:** A cloud file storage and sync service (Dropbox or Google Drive style). Users upload files, sync them across devices, share folders, and keep versions of changes.
>
> **Core concepts in this problem:** Chunking and content hashing, metadata vs blob storage, sync protocol, conflict resolution, deduplication, CDN and object storage.
>
> **Related:** [S3 & Object Storage](../technologies/09-s3-and-object-storage.md) · [Caching](../fundamentals/02-caching.md) · [Message Queues](../fundamentals/05-message-queues.md) · [CDN](../fundamentals/06-cdn-and-content-delivery.md) · [Unique ID Generator](07-unique-id-generator.md)

---

## Table of Contents

- [Problem: Dropbox / Google Drive (File Storage \& Sync)](#problem-dropbox--google-drive-file-storage--sync)
  - [Table of Contents](#table-of-contents)
  - [1. Problem Statement](#1-problem-statement)
  - [2. Requirements](#2-requirements)
    - [Functional](#functional)
    - [Non-Functional](#non-functional)
    - [Out of scope for v1](#out-of-scope-for-v1)
  - [3. Capacity Estimation](#3-capacity-estimation)
  - [4. APIs](#4-apis)
    - [Start upload (get upload plan)](#start-upload-get-upload-plan)
    - [Commit file](#commit-file)
    - [List folder / sync changes](#list-folder--sync-changes)
  - [5. High-Level Design](#5-high-level-design)
  - [6. Core Concept 1: Chunking and Content Hashing](#6-core-concept-1-chunking-and-content-hashing)
    - [Fixed vs content-defined chunking](#fixed-vs-content-defined-chunking)
  - [7. Core Concept 2: Metadata vs Blob Storage](#7-core-concept-2-metadata-vs-blob-storage)
  - [8. Core Concept 3: Sync Protocol](#8-core-concept-3-sync-protocol)
  - [9. Core Concept 4: Conflict Resolution](#9-core-concept-4-conflict-resolution)
  - [10. Core Concept 5: Deduplication and Sharing](#10-core-concept-5-deduplication-and-sharing)
    - [Deduplication](#deduplication)
    - [Sharing](#sharing)
  - [11. Data Model](#11-data-model)
  - [12. End-to-End Flows](#12-end-to-end-flows)
    - [Upload a new file](#upload-a-new-file)
    - [Sync to a second device](#sync-to-a-second-device)
  - [13. Putting It All Together](#13-putting-it-all-together)
    - [System design sentence](#system-design-sentence)
  - [14. Trade-offs](#14-trade-offs)
  - [15. Edge-Cases Checklist](#15-edge-cases-checklist)
    - [Upload and integrity](#upload-and-integrity)
    - [Sync and conflicts](#sync-and-conflicts)
    - [Sharing and security](#sharing-and-security)
    - [Reliability](#reliability)
  - [16. Quick Recap](#16-quick-recap)
    - [Remember this sentence](#remember-this-sentence)
  - [17. Practice Questions](#17-practice-questions)

---

## 1. Problem Statement

Design a file sync service where:

- Asha saves `report.pdf` on her laptop
- Within seconds it appears on her phone and desktop
- She shares the folder with Ravi
- If both edit offline and sync later, the system must not silently lose either person's work

```mermaid
flowchart LR
    Laptop[Laptop] --> Cloud[Cloud Sync]
    Phone[Phone] --> Cloud
    Desktop[Desktop] --> Cloud
    Cloud --> Ravi[Shared with Ravi]
```

The hard parts are **efficient uploads of huge files**, **keeping metadata consistent**, and **resolving conflicts** when two devices change the same file.

---

## 2. Requirements

### Functional

1. Upload, download, rename, move, and delete files and folders
2. Sync changes across devices automatically
3. Share files and folders with view or edit permission
4. Keep file version history (for example last 30 days)
5. Support large files (up to several GB)

### Non-Functional

| Need | Why |
|------|-----|
| Durability of file bytes | Losing a user's only copy is unacceptable |
| Efficient sync (upload only changed chunks) | Re-uploading a 2 GB file for a 1 KB edit is wasteful |
| Low latency for listing folders | Browsing must feel local |
| Consistency of metadata | Two devices must agree on "what is the latest file" |
| High availability | Sync should work even during region issues |

### Out of scope for v1

- Real-time collaborative editing inside a document (that is Google Docs)
- Full-text search across every file's content

---

## 3. Capacity Estimation

Assumptions:

- 100 million users, 10 million DAU
- Average storage per user: 20 GB
- Average file size: 1 MB, with a long tail of large files
- Sync events: 5 file changes per active user per day

Math:

```text
Total storage: 100M x 20 GB = 2 EB (exabytes) of blob data
Metadata:      100M users x 20,000 files x 500 bytes ≈ 1 PB of metadata
Daily changes: 10M DAU x 5 = 50M sync operations/day ≈ 580/s average, ~2,000/s peak
```

Key insight:

> **Blob storage is huge and cheap. Metadata is smaller but hotter.** Separate them: S3 for bytes, a database for names, versions, and permissions.

---

## 4. APIs

### Start upload (get upload plan)

```http
POST /v1/files/upload-plan
{
  "path": "/Work/report.pdf",
  "size": 5242880,
  "chunkHashes": ["sha256:aaa...", "sha256:bbb...", "sha256:ccc..."]
}
```

```json
{
  "fileId": "f_9001",
  "uploadChunks": [
    { "index": 0, "hash": "sha256:aaa...", "presignedUrl": "https://s3.../..." },
    { "index": 2, "hash": "sha256:ccc...", "presignedUrl": "https://s3.../..." }
  ],
  "alreadyKnownChunks": [1]
}
```

Chunk 1 already exists (dedupe). Only 0 and 2 need uploading.

### Commit file

```http
POST /v1/files/commit
{
  "fileId": "f_9001",
  "path": "/Work/report.pdf",
  "parentVersion": 12,
  "chunkHashes": ["sha256:aaa...", "sha256:bbb...", "sha256:ccc..."]
}
```

### List folder / sync changes

```http
GET /v1/sync?cursor=eyJ0cyI6MTczMDAwMDAwMH0&folderId=fld_12
```

---

## 5. High-Level Design

```mermaid
flowchart TB
    Client[Desktop / Mobile Client] --> API[Sync API]
    API --> Meta[(Metadata DB<br/>files, folders, versions, ACLs)]
    API --> Block[(Block Index<br/>hash -> chunk location)]
    API --> S3[(Object Storage<br/>chunks)]
    Client -->|presigned PUT| S3
    API --> Kafka[(Kafka: file-events)]
    Kafka --> Notif[Notify other devices]
    Kafka --> Indexer[Optional search indexer]
```

Clients upload **chunks** directly to object storage with presigned URLs. The API only manages metadata and decides which chunks are new.

---

## 6. Core Concept 1: Chunking and Content Hashing

Split every file into chunks (for example 4 MB each). Hash each chunk with SHA-256.

| Benefit | Why |
|---------|-----|
| Resume uploads | Failed chunk retries alone |
| Deduplication | Same chunk across users stored once |
| Delta sync | Edit one page of a PDF, upload only changed chunks |
| Parallel upload | Multiple chunks upload at once |

**Real life:** Moving house by packing boxes. If only one box changed, you move that box, not the whole house.

### Fixed vs content-defined chunking

| Method | Idea | Trade-off |
|--------|------|-----------|
| Fixed size (4 MB) | Simple offsets | Inserting 1 byte at the start shifts every later chunk |
| Content-defined (CDC) | Boundaries based on content fingerprint | Better for edits in the middle, more CPU |

For interviews, fixed-size chunking is enough. Mention CDC as an optimization.

---

## 7. Core Concept 2: Metadata vs Blob Storage

| Store | Holds | Needs |
|-------|-------|-------|
| Object storage (S3) | Chunk bytes | Huge capacity, durability, cheap |
| Metadata DB | Path, owner, version, chunk list, ACLs | Strong consistency, fast queries by folder |

Never put multi-GB files in PostgreSQL. Store `chunk_hashes[]` in the DB and bytes in S3.

```text
File "report.pdf" version 13
  chunk[0] = sha256:aaa  -> s3://blocks/aa/a/...
  chunk[1] = sha256:bbb  -> s3://blocks/bb/b/...
  chunk[2] = sha256:ccc  -> s3://blocks/cc/c/...
```

---

## 8. Core Concept 3: Sync Protocol

Each device keeps a **local cursor** (last sync timestamp or change ID).

1. Client asks: `GET /sync?cursor=C12`
2. Server returns all metadata changes since C12 (creates, renames, deletes, permission changes)
3. Client applies changes, downloads any missing chunks, updates cursor to C13

```mermaid
sequenceDiagram
    participant C as Client
    participant API as Sync API
    participant S3 as Object Storage

    C->>API: GET /sync?cursor=C12
    API-->>C: Changes (file f_9001 updated, need chunks 0 and 2)
    C->>S3: Download chunks 0 and 2
    C->>C: Reassemble file locally
    C->>API: Ack cursor C13
```

For uploads, the client:

1. Hashes local chunks
2. Asks the server which hashes are new
3. Uploads only new chunks via presigned URLs
4. Commits the new file version

---

## 9. Core Concept 4: Conflict Resolution

If two devices edit the same file offline:

| Strategy | Behavior | UX |
|----------|----------|-----|
| Last-write-wins | Newer timestamp wins | Simple, can lose work |
| Create conflict copy | Keep both: `report.pdf` and `report (Asha's conflicted copy).pdf` | Dropbox-style, safe |
| Manual merge | Ask the user | Good for text, bad for binaries |

**Recommended default:** create a conflict copy, never silently drop edits. Collaborative editing of text is a different problem ([Google Docs](11-google-docs.md)).

Use `parentVersion` on commit. If the server's latest version is not the client's parent, reject with `409 Conflict` and let the client create a conflict copy or rebase.

---

## 10. Core Concept 5: Deduplication and Sharing

### Deduplication

A global block index maps `chunk_hash -> storage_location, ref_count`.

- Upload of an already-known hash increments `ref_count` and skips blob upload
- Delete decrements `ref_count`; garbage-collect when it hits 0

Privacy note: dedupe across users can leak existence of a file (someone else's hash matched). Many products dedupe only within an account or organization.

### Sharing

Store ACLs on the metadata row (`viewer`, `editor`). Shared links get a capability token with expiry. When Ravi opens a shared folder, he reads the same chunk hashes; no second copy of the bytes is needed until he edits.

---

## 11. Data Model

```text
files
  file_id, folder_id, name, owner_id, is_folder
  latest_version, updated_at

file_versions
  file_id, version, chunk_hashes[], size, created_by, created_at

blocks
  chunk_hash PK, s3_key, size, ref_count

shares
  resource_id, grantee_id, permission, expires_at

devices
  device_id, user_id, last_cursor
```

---

## 12. End-to-End Flows

### Upload a new file

```mermaid
sequenceDiagram
    participant C as Client
    participant API as Sync API
    participant Meta as Metadata DB
    participant S3 as Object Storage

    C->>API: upload-plan (path, chunk hashes)
    API->>Meta: Which hashes are new?
    API-->>C: Presigned URLs for new chunks only
    C->>S3: PUT chunks
    C->>API: commit (parentVersion, chunk hashes)
    API->>Meta: Insert new file version
    API-->>C: OK version 1
```

### Sync to a second device

1. Phone wakes, calls `/sync` with its cursor
2. Sees new `report.pdf` version 1
3. Downloads missing chunks from S3 (or CDN)
4. Writes the file into the local Dropbox folder

---

## 13. Putting It All Together

```mermaid
flowchart TB
    Devices --> API[Sync API]
    API --> Meta[(Metadata DB)]
    API --> Blocks[(Block Index)]
    Devices -->|chunks| S3[(Object Storage)]
    API --> Events[(Kafka)]
    Events --> Push[Push notify other devices]
```

### System design sentence

> "Files are split into hashed chunks stored in object storage. Metadata and version history live in a strongly consistent database. Clients sync via a cursor, upload only unknown chunks with presigned URLs, and resolve edit conflicts by creating conflict copies."

---

## 14. Trade-offs

| Decision | Benefit | Cost |
|----------|---------|------|
| Chunked uploads | Resume, dedupe, delta sync | More metadata and API round trips |
| Conflict copies | Never silently lose edits | Users must clean up duplicates |
| Cross-user dedupe | Huge storage savings | Privacy and security complexity |
| Strong metadata consistency | Clear "latest version" | Harder multi-region active-active |
| Presigned direct upload | API servers stay light | Need careful auth and size limits |

---

## 15. Edge-Cases Checklist

### Upload and integrity
- [ ] Chunk hash verified after upload (corrupt bytes rejected)
- [ ] Multipart / large file resume works after network drop
- [ ] Commit is rejected if any listed chunk hash is missing in storage
- [ ] Max file size and max chunks per file are enforced

### Sync and conflicts
- [ ] Offline edits on two devices create a conflict copy, not silent overwrite
- [ ] `parentVersion` mismatch returns 409
- [ ] Deletes sync as tombstones so other devices remove the file
- [ ] Renames do not re-upload file bytes

### Sharing and security
- [ ] Revoking share immediately blocks new downloads
- [ ] Shared link tokens expire and can be rotated
- [ ] Path traversal and unauthorized folder listing are blocked
- [ ] Cross-user dedupe policy is explicit (on or off)

### Reliability
- [ ] Orphan chunks (uploaded but never committed) are garbage-collected
- [ ] Metadata DB backup and point-in-time recovery exist
- [ ] Object storage versioning or cross-region replication for durability

---

## 16. Quick Recap

| Concept | One-line takeaway |
|---------|-------------------|
| Chunking | Split files so only changed pieces upload |
| Content hash | Identity of a chunk; enables dedupe |
| Metadata vs blobs | DB for names/versions, S3 for bytes |
| Sync cursor | Devices ask "what changed since C12?" |
| Conflict copy | Safe default when two offline edits collide |

### Remember this sentence

> **Dropbox is chunked blobs in object storage plus consistent metadata and a sync cursor, with conflict copies when two devices edit offline.**

---

## 17. Practice Questions

1. Why not store entire files as single objects and re-upload on every edit?
2. What does the upload-plan response return when some chunk hashes already exist?
3. Why keep metadata in a database instead of only in S3 object keys?
4. Asha and Ravi both edit `notes.txt` on a plane. What should sync do when they land?
5. Why can cross-user deduplication be a privacy risk?

Write answers in your own words.
