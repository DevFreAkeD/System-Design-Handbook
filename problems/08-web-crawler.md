# Problem: Web Crawler

> **Who is this for?** Beginners practicing system design problems.
>
> **What you will design:** A crawler that starts from seed URLs, downloads web pages politely, extracts links, avoids duplicates, and keeps a store fresh enough for a search index (similar to how search engines discover the web).
>
> **Core concepts in this problem:** URL frontier, politeness and robots.txt, deduplication (URL and content), recrawl scheduling, crawler traps, DNS and fetch efficiency.
>
> **Related:** [Message Queues](../fundamentals/05-message-queues.md) · [API Gateway & Rate Limiting](../fundamentals/09-api-gateway-and-rate-limiting.md) · [Sharding & Partitioning](../fundamentals/07-sharding-and-partitioning.md) · [Availability & Fault Tolerance](../fundamentals/08-availability-and-fault-tolerance.md) · [Rate Limiter](02-rate-limiter.md) · [Kafka](../technologies/04-kafka.md)

---

## Table of Contents

- [Problem: Web Crawler](#problem-web-crawler)
  - [Table of Contents](#table-of-contents)
  - [1. Problem Statement](#1-problem-statement)
  - [2. Requirements](#2-requirements)
    - [Functional](#functional)
    - [Non-Functional](#non-functional)
  - [3. Capacity Estimation](#3-capacity-estimation)
  - [4. Internal APIs](#4-internal-apis)
  - [5. High-Level Design](#5-high-level-design)
    - [Main parts](#main-parts)
  - [6. Core Concept 1: URL Frontier](#6-core-concept-1-url-frontier)
    - [Starvation prevention](#starvation-prevention)
  - [7. Core Concept 2: Politeness and robots.txt](#7-core-concept-2-politeness-and-robotstxt)
    - [robots.txt](#robotstxt)
    - [Per-host rate limiting](#per-host-rate-limiting)
    - [Identify yourself](#identify-yourself)
  - [8. Core Concept 3: Deduplication](#8-core-concept-3-deduplication)
    - [8.1 Duplicate URLs](#81-duplicate-urls)
    - [How to check "seen"](#how-to-check-seen)
    - [8.2 Duplicate content](#82-duplicate-content)
  - [9. Core Concept 4: Freshness and Recrawl](#9-core-concept-4-freshness-and-recrawl)
    - [Adaptive recrawl](#adaptive-recrawl)
  - [10. Core Concept 5: Traps and Limits](#10-core-concept-5-traps-and-limits)
    - [Global limits](#global-limits)
  - [11. Core Concept 6: Fetch Efficiency](#11-core-concept-6-fetch-efficiency)
  - [12. Data Model](#12-data-model)
  - [13. End-to-End Flow](#13-end-to-end-flow)
    - [Crawl one URL](#crawl-one-url)
    - [Scheduled recrawl](#scheduled-recrawl)
  - [14. Putting It All Together](#14-putting-it-all-together)
    - [System design sentence](#system-design-sentence)
  - [15. Trade-offs](#15-trade-offs)
  - [16. Edge-Cases Checklist](#16-edge-cases-checklist)
    - [Politeness and legal](#politeness-and-legal)
    - [Frontier and scheduling](#frontier-and-scheduling)
    - [Deduplication](#deduplication)
    - [Traps and failures](#traps-and-failures)
    - [Scale and efficiency](#scale-and-efficiency)
  - [17. Quick Recap](#17-quick-recap)
    - [Remember this sentence](#remember-this-sentence)
  - [18. Practice Questions](#18-practice-questions)

---

## 1. Problem Statement

Starting from a few seed URLs, the crawler should keep discovering and downloading pages:

```text
Seed: https://news.example.com
  -> download the homepage
  -> extract links: /world, /tech, /sports
  -> add new links to the queue
  -> download them, extract more links, repeat
```

```mermaid
flowchart LR
    Seed[Seed URL] --> Fetch[Download page]
    Fetch --> Extract[Extract links]
    Extract --> New[New URLs]
    New --> Fetch
```

The goal is coverage and freshness, without overloading any website and without downloading the same page over and over.

---

## 2. Requirements

### Functional

1. Download pages from seed URLs
2. Extract links and add new URLs to the frontier
3. Store raw page content for downstream indexing
4. Respect robots.txt and per-site rules
5. Avoid duplicate URLs and duplicate content
6. Recrawl pages on a schedule based on how often they change

### Non-Functional

| Need | Why |
|------|-----|
| Polite to websites | Overloading a site is harmful and often illegal |
| High throughput | The web is huge |
| Fault tolerant | Crawls run for weeks and must resume after crashes |
| Scalable storage | Raw pages add up fast |
| Robust to bad pages | Malformed HTML and traps are common |

---

## 3. Capacity Estimation

Assumptions:

- 1 billion pages crawled per month
- Average page size: 100 KB (raw HTML)
- Average page has 50 outgoing links
- Bloom filter target: 10 billion known URLs with a 1% false positive rate

Math:

```text
Pages:        1B / (30 days x 86,400 s) ≈ 386 pages/s average, ~1,000/s at peak
Raw storage:  1B x 100 KB = 100 TB per month
Candidates:   1B pages x 50 links = 50B candidate URLs per month (most are duplicates)

Bloom filter: about 9.6 bits per URL for a 1% false positive rate
              10B URLs x 9.6 bits ≈ 96 Gbit ≈ 12 GB of memory
```

Key insight:

> Most extracted links are already seen. Dedupe is not an optimization. It is the main cost control.

---

## 4. Internal APIs

The crawler is mostly internal workers, but the interfaces help the design:

```http
POST /internal/frontier/enqueue
{
  "urls": ["https://news.example.com/tech", "https://news.example.com/sports"],
  "priority": 5,
  "discoveredFrom": "https://news.example.com"
}
```

```http
GET /internal/frontier/next?workerId=fetch-17
```

```json
{
  "url": "https://news.example.com/tech",
  "host": "news.example.com",
  "leaseUntil": "2026-12-09T10:05:00Z"
}
```

The `leaseUntil` field lets a worker "own" a URL temporarily. If the worker dies, the lease expires and another worker can take the URL.

---

## 5. High-Level Design

```mermaid
flowchart TB
    Seeds[Seed URLs] --> Frontier[URL Frontier<br/>priority + per-host queues]
    Frontier --> Sched[Politeness Scheduler]
    Sched --> Fetch[Fetcher Pool]
    Fetch --> Robots[(robots.txt cache)]
    Fetch --> DNS[(DNS cache)]
    Fetch --> Parse[Parser]
    Parse --> Store[(Object storage<br/>raw pages)]
    Parse --> ContentDedupe[Content dedupe<br/>hash or SimHash]
    Parse --> Links[Link extractor]
    Links --> Norm[URL normalizer]
    Norm --> Seen[Seen check<br/>Bloom filter + store]
    Seen -->|new URL| Frontier
    Seen -->|already seen| Drop[Drop]
    Parse --> State[(crawl_state table)]
```

### Main parts

| Part | Job |
|------|-----|
| Frontier | Holds URLs waiting to be crawled, ordered by priority and host |
| Scheduler | Decides which URL can be fetched now, respecting politeness |
| Fetcher | Downloads pages with timeouts and retries |
| Parser | Extracts text and links |
| Seen check | Stops the crawler from re-adding URLs it already knows |
| Crawl state | Records when each URL was last crawled and when it is due again |

---

## 6. Core Concept 1: URL Frontier

The frontier is not a simple queue. It has two levels:

1. **Priority queues:** important URLs (homepages, high-authority sites, fresh news) go first.
2. **Per-host queues:** each website has its own queue, so one site cannot take all the workers.

```mermaid
flowchart LR
    subgraph Priority[Priority queues]
        P1[High priority]
        P2[Medium priority]
        P3[Low priority]
    end

    subgraph Hosts[Per-host queues]
        H1[news.example.com]
        H2[blog.example.org]
        H3[shop.example.net]
    end

    P1 --> Router[Route URL to host queue]
    P2 --> Router
    P3 --> Router
    Router --> H1
    Router --> H2
    Router --> H3
    H1 --> Fetchers[Fetchers take at most one URL per host at a time]
    H2 --> Fetchers
    H3 --> Fetchers
```

**Real life:** A hospital triage desk sorts patients by urgency (priority), and each doctor sees one patient at a time (politeness).

### Starvation prevention

If high-priority URLs keep arriving, low-priority URLs may never run. Use **aging**: a URL's priority rises the longer it waits.

---

## 7. Core Concept 2: Politeness and robots.txt

### robots.txt

Most sites publish rules at `/robots.txt`:

```text
User-agent: *
Disallow: /private/
Crawl-delay: 2
```

Meaning:

- Do not fetch anything under `/private/`
- Wait at least 2 seconds between requests to this host

Cache robots.txt per host (for example for 24 hours) so every fetch does not re-download it.

### Per-host rate limiting

Each host gets a rate limit, enforced across **all** fetcher machines.

| Control | Example |
|---------|---------|
| Minimum delay between requests | 1 second per host by default, or the Crawl-delay value |
| Maximum concurrent connections | 2 per host |
| Backoff on errors | Back off on 429 and 503 responses |

This is the same idea as the [Rate Limiter](02-rate-limiter.md) problem, applied to outgoing traffic. Shared state (for example Redis) is needed so that 100 fetchers do not each send 1 request per second to the same site.

### Identify yourself

Use a clear User-Agent such as `MyCrawler/1.0 (+https://example.com/bot)`. Site owners can then contact you or block you.

---

## 8. Core Concept 3: Deduplication

There are two kinds of duplicates.

### 8.1 Duplicate URLs

The same page can appear under many URLs. Normalize every URL before checking it.

```text
Input:  HTTP://News.Example.com:80/Tech/?utm_source=x&id=5#top
Output: http://news.example.com/Tech/?id=5
```

Normalization rules:

| Rule | Example |
|------|---------|
| Lowercase scheme and host | `HTTP://News.Example.com` becomes `http://news.example.com` |
| Remove default ports | `:80` for http, `:443` for https |
| Remove the fragment | `#top` is dropped |
| Strip tracking parameters | `utm_*` removed |
| Sort remaining query parameters | `b=2&a=1` becomes `a=1&b=2` |

Be careful with path case. Many servers treat `/Tech` and `/tech` differently, so keep the path as is unless you know the site is case-insensitive.

### How to check "seen"

| Method | Speed | Memory | Error type |
|--------|-------|--------|------------|
| Hash set in a database or Redis | Slower | Large (every URL stored) | None |
| Bloom filter | Very fast | Small (about 1.2 bytes per URL) | False positives only |

A Bloom filter can say "probably seen" when the URL is actually new. The crawler then skips a page it should have crawled, which is an acceptable loss. It never says "new" for a URL it has seen, so it never creates loops.

Combine both: Bloom filter for the fast check, exact store for important URLs.

### 8.2 Duplicate content

The same article can live at `www.example.com/a` and `example.com/a`, or be copied to another domain.

| Technique | Finds |
|-----------|-------|
| Content hash (for example SHA-256 of the body) | Exact duplicates |
| SimHash | Near-duplicates (small changes like dates or ads) |

Near-duplicate check: SimHash fingerprints differ by only a few bits (small Hamming distance) when content is almost the same.

---

## 9. Core Concept 4: Freshness and Recrawl

Not every page changes at the same speed:

| Page type | Typical change rate | Recrawl interval |
|-----------|--------------------|------------------|
| News homepage | Every few minutes | 5 to 15 minutes |
| Product listing | Hourly | 1 to 6 hours |
| Blog post | Rarely after publish | 1 to 4 weeks |
| Old documentation | Almost never | 1 to 3 months |

### Adaptive recrawl

- If a page changed in the last 3 crawls, halve its recrawl interval (crawl more often).
- If it did not change, double the interval (up to a cap, for example 30 days).

```text
crawl_state:
  url_hash       PK
  last_crawled   timestamp
  next_crawl_at  timestamp
  interval_sec   current recrawl interval
  content_hash   last seen content fingerprint
```

A scheduler picks URLs where `next_crawl_at <= now` and sends them to the frontier.

---

## 10. Core Concept 5: Traps and Limits

The web contains traps that can keep a crawler busy forever:

| Trap | Example | Defense |
|------|---------|---------|
| Infinite calendars | `/2026/12/31/next` keeps generating new pages | Max depth from seed |
| Session IDs in URLs | `?sid=abc123` makes every visit a new URL | Strip session parameters |
| Endless query parameters | `?page=1&page=2&...` | Cap query parameter count |
| Redirect loops | A -> B -> A -> B | Max 5 redirects |
| Huge files | 2 GB video served as a page | Cap bytes downloaded per page |
| Login walls | Every page redirects to login | Detect and skip |

### Global limits

- Maximum pages per domain per day
- Maximum crawl depth from a seed
- Maximum URL length (for example 2,000 characters)

---

## 11. Core Concept 6: Fetch Efficiency

At 1,000 pages/s, small inefficiencies add up.

| Technique | Why it helps |
|-----------|--------------|
| DNS cache with TTL | DNS lookups become a bottleneck when repeated for every request |
| Keep-alive connections per host | Avoids a new TCP and TLS handshake for each page |
| Async I/O | One worker handles thousands of concurrent connections |
| Timeouts (connect 5 s, read 10 s) | Slow servers do not block workers |
| Compression (gzip, brotli) | Less bandwidth per page |
| Size cap | Prevents one huge response from consuming memory |

**Real life:** Instead of walking to the post office for every letter, you keep a bundle ready and send many letters on one trip.

---

## 12. Data Model

```text
crawl_state (Postgres or Cassandra)
  url_hash        PK
  url             normalized URL
  host
  last_crawled
  next_crawl_at
  interval_sec
  status          OK, REDIRECT, ERROR, BLOCKED
  content_hash

pages (object storage)
  path = /{host}/{yyyy}/{mm}/{dd}/{url_hash}.html.gz

frontier (Redis or Kafka)
  per-host queue            list of URLs for that host
  host schedule             sorted set: host -> next_allowed_time

robots_cache (Redis)
  robots:{host}             rules, TTL 24 hours

bloom_filter (shared service or Redis module)
  seen URL set, about 12 GB for 10B URLs
```

---

## 13. End-to-End Flow

### Crawl one URL

```mermaid
sequenceDiagram
    participant F as Frontier
    participant S as Scheduler
    participant W as Fetcher
    participant R as robots cache
    participant P as Parser
    participant O as Object storage
    participant Q as Seen check

    F->>S: Next URL for news.example.com
    S->>S: Check host next_allowed_time
    S->>W: Fetch URL (lease)
    W->>R: Is /tech allowed?
    R-->>W: Yes, crawl-delay 2 s
    W->>W: Download page with timeouts
    W->>P: Page body
    P->>O: Store raw page
    P->>P: Extract and normalize links
    P->>Q: Check each link
    Q-->>F: Add new URLs
    S->>S: Set next_allowed_time = now + 2 s
```

### Scheduled recrawl

```mermaid
flowchart LR
    Timer[Scheduler every minute] --> Due[Find URLs with next_crawl_at <= now]
    Due --> Front[Enqueue with priority]
    Front --> Crawl[Normal crawl flow]
    Crawl --> Update[Update interval based on change]
```

---

## 14. Putting It All Together

```mermaid
flowchart TB
    Seeds --> Frontier[Frontier]
    Frontier --> Sched[Scheduler with politeness]
    Sched --> Fetch[Fetchers]
    Fetch --> Parse[Parser]
    Parse --> Store[(Object storage)]
    Parse --> Dedupe[Content dedupe]
    Parse --> Links[Link extraction]
    Links --> Seen[URL seen check]
    Seen --> Frontier
    Timer[Recrawl scheduler] --> Frontier
```

### System design sentence

> "The crawler keeps a prioritized frontier with per-host queues so no site is overloaded. Fetchers respect cached robots.txt and shared per-host rate limits. Every link is normalized and checked against a Bloom filter, pages are deduplicated by content hash, and recrawl intervals adapt to how often each page changes."

---

## 15. Trade-offs

| Decision | Benefit | Cost |
|----------|---------|------|
| Strict politeness | Sites stay healthy, fewer blocks | Slower crawl |
| Bloom filter | Tiny memory, very fast checks | Some new pages skipped (false positives) |
| Adaptive recrawl | Fresh pages get more attention | More scheduling complexity |
| Depth and page caps | Traps cannot consume the crawl | Some valid deep pages missed |
| Raw pages in object storage | Cheap, scalable storage | Extra step before indexing |
| Content dedupe | Less storage and fewer duplicate results | Extra hashing work per page |

---

## 16. Edge-Cases Checklist

Use this as an interview self-check. Tick each item you explicitly covered.

### Politeness and legal
- [ ] robots.txt is respected and cached
- [ ] Per-host rate limit is enforced across all fetcher machines
- [ ] Crawl-delay is honored
- [ ] User-Agent identifies the crawler and gives a contact
- [ ] Site opt-outs (noindex, removal requests) are honored by the index pipeline

### Frontier and scheduling
- [ ] Priority starvation is prevented (aging)
- [ ] Frontier survives crashes (durable queue or database)
- [ ] Duplicate enqueue is safe (seen check before adding)
- [ ] Recrawl interval is adaptive and capped
- [ ] Worker crash releases its URL lease so another worker can take it

### Deduplication
- [ ] URL normalization rules are defined and tested
- [ ] Bloom filter false positives are accepted and measured
- [ ] Same content under different URLs is detected (content hash or SimHash)
- [ ] Session IDs and tracking parameters are stripped

### Traps and failures
- [ ] Maximum depth and pages per domain are enforced
- [ ] Redirect loops are capped
- [ ] Very large responses are cut off at a size limit
- [ ] Timeouts and retries with backoff are configured
- [ ] Malformed HTML and non-UTF-8 encodings are handled
- [ ] Soft 404 pages and login walls are detected

### Scale and efficiency
- [ ] DNS results are cached
- [ ] HTTP keep-alive is used per host
- [ ] Raw pages are tiered (object storage) separately from the search index
- [ ] Metrics track crawl rate, error rate, and frontier size per host

---

## 17. Quick Recap

| Concept | One-line takeaway |
|---------|-------------------|
| URL frontier | Priority queues feeding per-host queues |
| Politeness | robots.txt plus shared per-host rate limits |
| URL normalization | Makes the same page map to one URL |
| Bloom filter | Fast "seen" check with rare false positives |
| Content dedupe | Hash or SimHash finds the same page under many URLs |
| Adaptive recrawl | Crawl changing pages more often |
| Traps | Depth, size, and redirect limits keep crawls finite |

### Remember this sentence

> **A good crawler is a polite, prioritized frontier with cheap deduplication and an adaptive recrawl schedule, so it covers the web without overloading any single site.**

---

## 18. Practice Questions

1. Why are per-host queues needed in addition to priority queues?
2. Why must the per-host rate limit be shared across all fetcher machines?
3. Normalize `HTTP://Shop.Example.com:80/Items/?utm_medium=mail&color=red#reviews`.
4. What is the one kind of mistake a Bloom filter can make, and why is it acceptable here?
5. Why is a content hash not enough to catch near-duplicate articles?
6. A news homepage changes every 5 minutes, but a documentation page changes twice a year. How should the recrawl intervals differ?
7. How does an infinite calendar trap happen, and what limit stops it?
8. A fetcher crashes while holding 500 URLs. How does the system avoid losing them?

Write answers in your own words.
