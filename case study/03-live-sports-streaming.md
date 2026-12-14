# System Design Case Study: IPL / World Cup Live Streaming (JioHotstar)

> **Who is this for?** Beginners learning system design who want to see how massive live video streaming works at national scale.
>
> **What you will learn:** How to stream a live cricket match to **50 million concurrent viewers** with low latency, **adaptive bitrate streaming (HLS / DASH)**, **multi-CDN delivery**, **origin shielding**, **thundering herd protection** on last-over spikes, and live scoreboard overlays.
>
> **Disclaimer:** This is a **hypothetical learning case study**. Numbers and architecture are educational assumptions, not real JioHotstar infrastructure.
>
> **Related:** [CDN & Content Delivery](../fundamentals/06-cdn-and-content-delivery.md) · [Caching](../fundamentals/02-caching.md) · [Availability & Fault Tolerance](../fundamentals/08-availability-and-fault-tolerance.md) · [S3 & Object Storage](../technologies/09-s3-and-object-storage.md) · [Nginx & HAProxy](../technologies/08-nginx-and-haproxy.md)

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

It is the final over of an India vs Australia World Cup final. **50 million people** are watching live on Android phones, iPhones, smart TVs, and laptops across networks ranging from 3G trains to 5G fiber.

In the last 5 minutes, **10 million more viewers** open the app at the exact same time (a **thundering herd**).

The two hardest engineering challenges:

1. **Bandwidth is gigantic:** 50 million video streams equal **125 Terabits per second**. No origin server farm can push that directly.
2. **Traffic is wildly spiky:** A wicket or last-over chase causes millions of simultaneous app opens, login checks, and scoreboard polls.

### What is in scope?

- Live broadcast ingest from the stadium
- Live transcoding into multiple bitrates and languages
- Multi-CDN video delivery (HLS / DASH)
- Control plane (playback start, auth, load shedding)
- Live scoreboard and concurrent viewer count

### What is out of scope?

- Full video-on-demand (VOD) recommendation ML engine
- Peer-to-peer (P2P) WebRTC mesh streaming
- Live user-generated commentary streams

---

### 1.1 Functional Requirements

1. **Ingest:** Receive a high-bitrate live broadcast feed from the stadium.
2. **Adaptive Bitrate (ABR):** Transcode into multiple qualities (360p, 480p, 720p, 1080p, 4K) so players automatically adapt to network speed.
3. **Multi-language audio:** Support separate audio tracks (English, Hindi, Tamil, Telugu, etc.) without duplicating video bytes.
4. **Live overlays:** Display real-time scoreboard and concurrent viewer count.
5. **Ad insertion:** Insert ads during over breaks (SSAI or CSAI).

---

### 1.2 Non-Functional Requirements

| Need | Target | Why |
|------|--------|-----|
| Concurrent viewers | 50 million | World Cup / IPL final scale |
| Glass-to-glass latency | 5 to 15 seconds (LL-HLS) | Avoid neighbors cheering 45 seconds before you see the six |
| Video startup time | Under 2 seconds | Users abandon slow-loading streams |
| Rebuffer ratio | Under 0.5% | Smooth playback on mobile networks |
| High availability | 99.99% during match | Multi-CDN + dual ingest failover |

---

### 1.3 Capacity Estimation

#### Assumptions

- 50,000,000 concurrent viewers
- Average bitrate across mobile + smart TV: **2.5 Mbps**
- Segment duration: **2 seconds** (~625 KB per segment at 2.5 Mbps)
- 10,000,000 new viewers opening the app in a 5-minute last-over spike

#### 1) Total egress bandwidth

```text
50,000,000 viewers x 2.5 Mbps = 125,000,000 Mbps = 125 Tbps
```

#### 2) Segment HTTP requests per second (at CDN edge)

```text
50,000,000 viewers / 2 seconds = 25,000,000 HTTP GET requests/s
```

#### 3) Last-over Control Plane spike

```text
10,000,000 app opens / 300 seconds = ~33,333 playback-start requests/s
Burst peak (3x)                    = ~100,000 requests/s
```

#### 4) Origin storage (4-hour match, 5 bitrates)

```text
Total bitrate ladder (360p to 4K) ≈ 30 Mbps = 3.75 MB/s
4 hours (14,400 s) x 3.75 MB/s    ≈ 54 GB per match (tiny!)
```

Key insight:

> **The origin stores only ~54 GB of video, yet delivers 125 Tbps to viewers.** Live streaming at 50M scale is almost entirely a **CDN caching and edge-distribution** problem.

---

## Step 2: Design (Basic -> HLD -> LLD)

### 2.1 Basic Design (Start Simple)

```mermaid
flowchart LR
    Stadium[Stadium Camera Feed] --> Server[Media Server]
    Server --> Viewers[50M Viewers]
```

#### Why this fails at national scale
1. A single media server tops out at ~10 to 40 Gbps; 125 Tbps would need thousands of servers and impossible datacenter uplinks.
2. Every viewer gets the same bitrate, so mobile users on 4G buffer constantly.
3. A single server crash cuts off the entire country.

---

### 2.2 High-Level Design (HLD)

```mermaid
flowchart TB
    Stadium[Stadium Broadcast<br/>Dual Fiber + Satellite] --> Ingest[Ingest Servers<br/>Active-Active SRT/RTMP]
    Ingest --> Transcode[Live Transcoder Fleet<br/>360p / 480p / 720p / 1080p / 4K]
    Transcode --> Packager[Packager<br/>LL-HLS / DASH Segments]
    Packager --> Origin[(Origin Storage + Origin Shield)]

    Origin --> CDN1[CDN A - Akamai / CloudFront]
    Origin --> CDN2[CDN B - Fastly / ISP Edge Caches]

    CDN1 --> Viewers[50M Viewers]
    CDN2 --> Viewers

    Viewers -->|App open + Auth| Control[Control Plane API<br/>Pre-scaled + Load Shedding]
    Control --> Score[(Redis Scoreboard -> CDN Cached JSON)]
```

#### Component responsibilities

| Component | Job |
|-----------|-----|
| Ingest Servers | Receive raw mezzanine feed from stadium over SRT/RTMP (dual active-active paths) |
| Live Transcoder | Encodes raw feed into 5-6 bitrate renditions + separate audio tracks in real time |
| Packager | Slices video into 2-second `.m4s` segments and updates `.m3u8` / `.mpd` manifests |
| Origin Shield | Middle cache layer that collapses thousands of CDN edge misses into 1 origin fetch |
| Multi-CDN | Delivers 99.99% of video bytes from edge servers inside ISP networks |
| Control Plane | Handles app launch, playback URLs, and auth; pre-scaled before match start |

---

### 2.3 Core Workflows

#### A) Adaptive Bitrate Streaming (HLS / DASH)

Instead of one continuous TCP stream, the packager slices live video into **small 2-second immutable HTTP files** (`.m4s` or `.ts`) and a text playlist (**manifest**, `.m3u8`):

1. Player fetches `master.m3u8` (lists 360p, 480p, 720p, 1080p streams + audio languages).
2. Player picks a quality based on current download speed and fetches the media manifest every 2 seconds.
3. Player downloads the newest 2-second segment over plain HTTP.
4. Because segments are **static immutable files**, CDN cache hit rate exceeds **99.99%**.

```text
#EXTM3U
#EXT-X-VERSION:7
#EXT-X-TARGETDURATION:2
#EXTINF:2.0,
seg_10451.m4s
#EXTINF:2.0,
seg_10452.m4s
#EXTINF:2.0,
seg_10453.m4s
```

#### B) Multi-CDN Traffic Steering & Origin Shielding

- **Origin Shield:** When `seg_10453.m4s` is published, 500 CDN edge PoPs miss at once. The Origin Shield collapses all 500 misses into **1 single read** from the origin.
- **Multi-CDN Steering:** Clients send QoE telemetry (rebuffer %, startup time) every 30 s. If CDN A degrades on Airtel in Mumbai, the steering service routes new manifests (and mid-stream fallbacks) to CDN B.

#### C) Surviving the Last-Over Thundering Herd

When 10 million viewers open the app in 5 minutes:

1. **Pre-scale** the Control Plane to 2x peak 30 minutes before the match (do not wait for reactive auto-scaling).
2. **Load shedding (graceful degradation):** Automatically disable personalized home-page rails, watch history writes, and comments so 100% of CPU goes to playback start.
3. **CDN-cached anonymous playback:** For free/ad-supported matches, cache the playback config at the CDN edge.

---

### 2.4 Low-Level Design (LLD)

#### 2.4.1 Playback Start API

```http
GET /v1/matches/ind-aus-final/playback
Authorization: Bearer <token>
```

```json
{
  "matchId": "ind-aus-final",
  "primaryManifestUrl": "https://cdn-a.stream.example/live/ind-aus/master.m3u8?sig=...",
  "fallbackManifestUrl": "https://cdn-b.stream.example/live/ind-aus/master.m3u8?sig=...",
  "scoreboardUrl": "https://cdn-a.stream.example/live/ind-aus/score.json",
  "telemetryIntervalSec": 30
}
```

#### 2.4.2 Live Scoreboard & Viewer Count (Zero DB Hits)

- A single Scorer Service writes the latest ball-by-ball JSON to Redis/S3.
- Clients poll `https://cdn-a.stream.example/live/ind-aus/score.json` with `Cache-Control: public, max-age=2`.
- Result: 50 million viewers polling every 2 seconds = **1 request every 2 seconds** reaching the origin!
- Concurrent viewer count is computed asynchronously from sampled player heartbeats (every 30 s) aggregated in Kafka/Flink and written to the same CDN-cached JSON.

#### 2.4.3 Caching Strategy

| Asset | Cache-Control | Where |
|-------|---------------|-------|
| Video segments (`seg_10453.m4s`) | `public, max-age=86400, immutable` | CDN Edge + Origin Shield |
| Live media manifest (`720p.m3u8`) | `public, max-age=1` | CDN Edge |
| Live scoreboard (`score.json`) | `public, max-age=2` | CDN Edge |

---

### 2.5 Technology Selection

| Component | Choice | Why |
|-----------|--------|-----|
| Ingest | SRT / RTMP | Resilient live transport from stadium |
| Streaming format | LL-HLS / DASH | Universal device support, HTTP-cacheable |
| Delivery | Multi-CDN + ISP edge caches | Handles 125 Tbps and prevents vendor lock-in/outages |
| Scoreboard / Config | Redis + CDN edge cache | Survives 50M concurrent polls |

---

## Step 3: Edge Cases, Trade-offs, Bottlenecks

### Critical Scenarios

1. **Stadium fiber cut mid-match:**
   Dual active-active ingest (primary fiber + backup satellite) lets the packager switch seamlessly with <2 seconds of glitch.
2. **One CDN has regional packet loss:**
   Player detects 2 consecutive segment timeouts on CDN A and switches automatically to `fallbackManifestUrl` (CDN B) mid-stream.
3. **Ad server collapses during an over break:**
   All 50M viewers hit an ad break at the exact same second (a **synchronized ad spike**). Pre-fetch ad manifests 30 seconds early with jitter, and fall back to a cached promo slate if the ad server times out.

### 3.1 Failure Handling & Disaster Recovery

| Failure | Impact | Mitigation |
|---------|--------|------------|
| Primary transcoder crashes | Stream stalls | Active-Active redundant transcoding pipeline in a second AZ |
| CDN A regional outage | High buffering in one city | Client-side + DNS multi-CDN failover to CDN B |
| Control plane overloaded | Users cannot open home page | Load shedding: serve static "Watch Live" landing page |
| Ad server timeout | Blank screen during break | Fallback to local/CDN cached promo video |

### 3.2 Monitoring & Observability

- **QoE metrics (per ISP, per CDN, per device):** Video Start Failure (VSF %), startup time (p95), rebuffer ratio, average bitrate
- **CDN health:** Edge cache hit ratio (target >99.9%), origin shield hit ratio, origin 5xx
- **Control plane:** playback API p99 latency, active load-shedding level

### 3.3 Cost Estimation (Rough)

- **CDN egress** is 90%+ of the cost: 125 Tbps for 4 hours ≈ **225 Petabytes** of data transfer! Even at deeply discounted ISP/CDN peering rates, a single mega-match costs hundreds of thousands of dollars in bandwidth.
- **Transcoding & Control Plane:** ~$5,000 to $15,000 for the match window (tiny compared to egress).

### 3.4 Architecture Trade-offs

| Decision | Benefit | Cost |
|----------|---------|------|
| Shorter segments (2 s vs 6 s) | Lower latency (closer to TV) | More HTTP requests, slightly lower compression |
| Multi-CDN | High availability + ISP optimization | Complex steering logic and contracts |
| Server-side ad insertion (SSAI) | Harder to ad-block, smooth playback | Personalized manifests are harder to cache |
| Aggressive load shedding | Video stays up during 10M spikes | Secondary features temporarily hidden |

### 3.5 Edge-Cases Checklist

- [ ] Dual active-active ingest from the stadium (fiber + satellite)
- [ ] Origin shield collapses simultaneous CDN edge misses into 1 origin fetch
- [ ] Multi-CDN mid-stream failover works without restarting the app
- [ ] Scoreboard and viewer count are CDN-cached (zero DB hits)
- [ ] Synchronized ad-break spikes use jittered pre-fetching + fallback slate
- [ ] Control plane is pre-scaled before match start with automatic load shedding

---

## Quick Recap

| Concept | One-line takeaway |
|---------|-------------------|
| HLS / DASH | Splits live video into tiny HTTP-cacheable files |
| Adaptive bitrate | Player switches quality based on network speed |
| Origin shield | Collapses CDN misses so origin stays tiny |
| Multi-CDN | Protects against regional ISP or CDN outages |
| Load shedding | Sacrifices minor features to keep video playing |

### Remember this sentence

> **Live streaming at 50 million scale is a caching problem: turn video into tiny immutable HTTP files, serve 99.99% from multiple CDNs, and shed non-essential features during spikes.**

---

## Practice Questions

1. Why is live video sent as 2-second HTTP files (HLS/DASH) instead of one continuous TCP stream from your server?
2. What happens to your origin if 500 CDN edge servers all request `seg_10453.m4s` at the exact same millisecond, and how does an origin shield fix it?
3. Why is a 2-second segment better for live cricket than a 10-second segment, and what is the trade-off?
4. How can 50 million viewers see a live scoreboard updated every 2 seconds without crashing the database?
5. Why do ad breaks in live cricket cause a massive traffic spike, and how do you handle it?
