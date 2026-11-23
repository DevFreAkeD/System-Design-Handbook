# API Gateway & Rate Limiting

> **Who is this for?** Beginners learning system design.
>
> **What you will learn:** What an API Gateway is, why systems use it, common gateway responsibilities, what rate limiting is, popular algorithms, where to place limits, and how this appears in real architectures, with easy examples and diagrams.
>
> **Related:** [Scalability & Load Balancing](./01-scalability-and-load-balancing.md) · [Caching](./02-caching.md) · [Availability & Fault Tolerance](./08-availability-and-fault-tolerance.md) · [Redis](../technologies/01-redis.md)

---

## Table of Contents

- [API Gateway \& Rate Limiting](#api-gateway--rate-limiting)
  - [Table of Contents](#table-of-contents)
  - [1. The Big Picture](#1-the-big-picture)
  - [2. What is an API Gateway?](#2-what-is-an-api-gateway)
    - [Real-life analogy](#real-life-analogy)
  - [3. Why Do We Need an API Gateway?](#3-why-do-we-need-an-api-gateway)
    - [Main benefits](#main-benefits)
  - [4. API Gateway vs Load Balancer](#4-api-gateway-vs-load-balancer)
  - [5. What an API Gateway Usually Does](#5-what-an-api-gateway-usually-does)
  - [6. Request Flow Through a Gateway](#6-request-flow-through-a-gateway)
  - [7. Authentication and Authorization at the Edge](#7-authentication-and-authorization-at-the-edge)
    - [Authentication](#authentication)
    - [Authorization](#authorization)
    - [Real-life](#real-life)
    - [Important](#important)
  - [8. Routing and Aggregation](#8-routing-and-aggregation)
    - [Routing](#routing)
    - [Aggregation (BFF-style use)](#aggregation-bff-style-use)
  - [9. What is Rate Limiting?](#9-what-is-rate-limiting)
    - [Real-life analogy](#real-life-analogy-1)
  - [10. Why Rate Limiting Matters](#10-why-rate-limiting-matters)
    - [Examples](#examples)
  - [11. Where to Put Rate Limits](#11-where-to-put-rate-limits)
  - [12. Rate Limiting Algorithms](#12-rate-limiting-algorithms)
    - [12.1 Fixed Window Counter](#121-fixed-window-counter)
    - [12.2 Sliding Window](#122-sliding-window)
    - [12.3 Token Bucket](#123-token-bucket)
    - [12.4 Leaky Bucket](#124-leaky-bucket)
    - [Algorithm cheat sheet](#algorithm-cheat-sheet)
  - [13. What Key Do We Limit On?](#13-what-key-do-we-limit-on)
    - [Important](#important-1)
  - [14. HTTP Responses and Client Experience](#14-http-responses-and-client-experience)
  - [15. Distributed Rate Limiting with Redis](#15-distributed-rate-limiting-with-redis)
    - [Why Redis fits](#why-redis-fits)
  - [16. API Gateway + Rate Limiting Together](#16-api-gateway--rate-limiting-together)
    - [Typical policy examples](#typical-policy-examples)
  - [17. Popular Tools (Quick Map)](#17-popular-tools-quick-map)
  - [18. Putting It All Together](#18-putting-it-all-together)
    - [System design sentence](#system-design-sentence)
  - [19. Common Mistakes Beginners Make](#19-common-mistakes-beginners-make)
  - [20. Quick Recap](#20-quick-recap)
    - [Remember this sentence](#remember-this-sentence)
  - [21. Practice Questions](#21-practice-questions)

---

## 1. The Big Picture

In a small app, clients talk directly to one backend.

In a real system, you may have many services:

- user service
- order service
- payment service
- notification service

If every mobile/web client talks to every service directly, things get messy:

- too many public entry points
- repeated auth logic everywhere
- hard to apply common rules (logging, limits, routing)

An **API Gateway** becomes the main entrance.  
**Rate limiting** becomes the bouncer that stops abuse and overload.

```mermaid
flowchart LR
    Clients[Mobile / Web / Partners] --> GW[API Gateway]
    GW --> U[User Service]
    GW --> O[Order Service]
    GW --> P[Payment Service]
```

---

## 2. What is an API Gateway?

An **API Gateway** is a single entry point in front of your backend services.

In simple words:

> Clients call the gateway. The gateway routes requests to the right internal services and applies shared rules.

### Real-life analogy

Think of a building reception desk:

- visitors do not wander into every office
- receptionist checks ID
- routes people to the correct department
- can refuse entry if rules are broken

That receptionist is your API Gateway.

---

## 3. Why Do We Need an API Gateway?

| Without gateway | With gateway |
|-----------------|--------------|
| Clients know many service URLs | Clients know one entry URL |
| Auth repeated in every service | Auth can be centralized at edge |
| Hard to apply common policies | Rate limit, logging, routing in one place |
| Mobile app tightly coupled to internals | Internals can change behind gateway |

### Main benefits

1. Single entry point
2. Centralized cross-cutting concerns
3. Better security boundary
4. Easier client experience
5. Cleaner service evolution

---

## 4. API Gateway vs Load Balancer

Beginners often mix these up.

| | Load Balancer | API Gateway |
|--|---------------|-------------|
| Main job | Distribute traffic across instances | Entry + routing + policies for APIs |
| Awareness | Often L4/L7 traffic distribution | API-aware (paths, auth, limits, transform) |
| Example | Spread load to 10 order-service pods | `/v1/orders` → order service, check token, rate limit |

```mermaid
flowchart TB
    Client --> GW[API Gateway<br/>auth, route, rate limit]
    GW --> LB[Load Balancer]
    LB --> S1[Service instance 1]
    LB --> S2[Service instance 2]
```

They often work together:
- Gateway handles API concerns
- Load balancer handles instance distribution

---

## 5. What an API Gateway Usually Does

Not every gateway does everything, but common features include:

| Feature | Easy meaning |
|---------|--------------|
| Routing | Send `/users` to user service |
| Authentication | Check JWT/API key/session |
| Authorization (basic) | Is this client allowed here? |
| Rate limiting | Max N requests per minute |
| SSL/TLS termination | Handle HTTPS at edge |
| Request/response transform | Adapt headers/paths/payloads |
| Logging / metrics | Central request telemetry |
| Caching (sometimes) | Cache GETs carefully |
| Circuit breaking / retries | Protect against failing services |
| API composition | Combine multiple service calls for one client request |

```mermaid
flowchart TB
    GW[API Gateway] --> R[Routing]
    GW --> A[Auth]
    GW --> L[Rate Limiting]
    GW --> M[Monitoring]
    GW --> T[Transform / Aggregate]
```

---

## 6. Request Flow Through a Gateway

Example: mobile app creates an order.

```mermaid
sequenceDiagram
    participant App as Mobile App
    participant GW as API Gateway
    participant Auth as Auth check
    participant Order as Order Service

    App->>GW: POST /v1/orders + token
    GW->>Auth: Validate token
    Auth-->>GW: OK (userId=42)
    GW->>GW: Rate limit check
    GW->>Order: Forward create order
    Order-->>GW: 201 Created
    GW-->>App: 201 Created
```

If token is invalid or rate limit exceeded, gateway can reject before hitting internal services.

---

## 7. Authentication and Authorization at the Edge

### Authentication

"Who are you?"

Examples:

- JWT bearer token
- API key for partner integrations
- session cookie for web

### Authorization

"Are you allowed to do this?"

Gateway may do coarse checks (valid token + role), while services still enforce fine-grained business rules.

### Real-life

Reception checks employee badge (authn).  
Finance room still checks if you are allowed inside finance (authz).

### Important

Do not assume gateway auth means services need zero checks. Defense in depth is safer.

---

## 8. Routing and Aggregation

### Routing

```text
/v1/users/**      → user-service
/v1/orders/**     → order-service
/v1/payments/**   → payment-service
```

### Aggregation (BFF-style use)

Sometimes one mobile screen needs many things:

- profile
- notifications count
- latest orders

Gateway (or BFF) can call multiple services and return one response.

```mermaid
flowchart LR
    App --> GW[Gateway / BFF]
    GW --> Profile
    GW --> Notif[Notifications]
    GW --> Orders
    GW --> AppResp[One combined response]
```

Useful for mobile performance, but keep aggregation logic from becoming a giant mess.

---

## 9. What is Rate Limiting?

**Rate limiting** controls how many requests a client can make in a time window.

Example:

```text
100 requests per minute per user
```

If the client exceeds the limit, API returns an error (often `429 Too Many Requests`).

### Real-life analogy

A ticket counter allows one person at a time and may say:

> "Too many requests right now. Please wait."

---

## 10. Why Rate Limiting Matters

| Reason | Why it matters |
|--------|----------------|
| Protect servers | Prevent overload |
| Fair usage | One noisy client should not starve others |
| Stop abuse | Brute force, scraping, spam |
| Control cost | Every request can cost compute/DB/money |
| Improve stability | Keep core APIs healthy under spikes |

### Examples

- login endpoint: limit attempts per IP/user
- OTP send: limit per phone number
- public search API: limit per API key
- partner webhooks/API: tier-based quotas

---

## 11. Where to Put Rate Limits

You can rate limit at multiple layers:

```mermaid
flowchart TB
    C[Client] --> CDN[CDN / WAF]
    CDN --> GW[API Gateway]
    GW --> Svc[Service]
    Svc --> Redis[(Redis counters)]
```

| Layer | Good for |
|-------|----------|
| CDN / WAF | Coarse IP/bot protection |
| API Gateway | Central per-user/per-key API limits |
| Service level | Business-specific limits (OTP, login) |
| Redis-backed shared store | Consistent limits across many instances |

Often production systems use more than one layer.

---

## 12. Rate Limiting Algorithms

### 12.1 Fixed Window Counter

Count requests in a fixed time bucket (example: each minute).

```text
Minute 10:00 → 100 requests allowed
Minute 10:01 → counter resets
```

**Pros:** simple  
**Cons:** burst at window edges (100 at 10:00:59 + 100 at 10:01:00)

```mermaid
flowchart LR
    W1[Window 1 count] --> Reset[Reset] --> W2[Window 2 count]
```

### 12.2 Sliding Window

Smoother than fixed window. Tracks requests over the last N seconds more continuously.

**Pros:** fairer  
**Cons:** a bit more complex/expensive

### 12.3 Token Bucket

A bucket holds tokens. Each request consumes one token. Tokens refill over time.

```mermaid
flowchart TD
    Bucket[Token Bucket] --> Req{Request comes?}
    Req -->|Token available| Allow[Allow and consume token]
    Req -->|No token| Reject[Reject 429]
    Refill[Tokens refill over time] --> Bucket
```

**Pros:** allows short bursts + controlled average rate  
**Cons:** need to tune capacity and refill rate

**Real-life:** A ride pass gives 10 tokens per hour. Use quickly if needed, then wait to refill.

### 12.4 Leaky Bucket

Requests enter a queue/bucket and leave at a steady rate.

**Pros:** smooth outflow  
**Cons:** bursts are delayed/dropped depending on design

### Algorithm cheat sheet

| Algorithm | Beginner use |
|-----------|--------------|
| Fixed window | Easy start |
| Sliding window | Better fairness |
| Token bucket | Most popular practical choice |
| Leaky bucket | Smooth processing rate |

---

## 13. What Key Do We Limit On?

Rate limit "key" decides whose counter is checked.

| Key | Example use |
|-----|-------------|
| IP address | Public anonymous endpoints |
| User ID | Logged-in API usage |
| API key | Partner integrations |
| Device ID | Mobile abuse controls |
| Phone number | OTP send limits |
| Route + user | Special limit for expensive endpoints |

### Important

Different endpoints need different policies.

```text
POST /login     → strict
GET  /feed      → higher limit
POST /otp/send  → very strict
```

---

## 14. HTTP Responses and Client Experience

When limited, APIs commonly return:

```text
HTTP 429 Too Many Requests
```

Helpful headers (common pattern):

| Header idea | Meaning |
|-------------|---------|
| `Retry-After` | Wait time before next try |
| `X-RateLimit-Limit` | Max allowed |
| `X-RateLimit-Remaining` | Left in window |
| `X-RateLimit-Reset` | When reset happens |

Good clients respect these and back off.

---

## 15. Distributed Rate Limiting with Redis

If you have many gateway/app instances, each local counter is not enough.

Use a shared store like **Redis**:

```text
INCR rate:user:42:2026-11-21T09:33
EXPIRE ... 60
```

```mermaid
flowchart LR
    GW1[Gateway 1] --> Redis[(Redis)]
    GW2[Gateway 2] --> Redis
    GW3[Gateway 3] --> Redis
```

All instances see the same count, so user limit stays correct across the cluster.

### Why Redis fits

- very fast counters
- TTL support
- shared across nodes

Details: [Redis](../technologies/01-redis.md)

---

## 16. API Gateway + Rate Limiting Together

In many designs, rate limiting is a gateway plugin/policy.

```mermaid
flowchart TD
    Req[Incoming request] --> GW[API Gateway]
    GW --> Auth{Auth OK?}
    Auth -->|No| E401[401/403]
    Auth -->|Yes| RL{Rate limit OK?}
    RL -->|No| E429[429 Too Many Requests]
    RL -->|Yes| Route[Route to service]
```

### Typical policy examples

| Client type | Limit idea |
|-------------|------------|
| Free tier | 60 req/min |
| Pro tier | 600 req/min |
| Internal service | higher / different rules |
| Login endpoint | 5 attempts / 10 min / user |

---

## 17. Popular Tools (Quick Map)

| Tool / type | Role |
|-------------|------|
| Kong / Nginx / Envoy / Traefik | Gateway / proxy ecosystem |
| AWS API Gateway / GCP API Gateway / Azure APIM | Managed gateways |
| Cloudflare / WAF / CDN edge | Edge protection + limits |
| Redis | Shared rate counter store |
| App middleware | Service-specific limits |

You do not need all of them. Choose by scale and cloud ecosystem.

---

## 18. Putting It All Together

```mermaid
flowchart TB
    Clients[Web / Mobile / Partners] --> DNS
    DNS --> Edge[CDN / WAF]
    Edge --> GW[API Gateway]
    GW --> Auth[Auth policy]
    GW --> RL[Rate limit policy]
    GW --> LB[Service Load Balancers]
    LB --> Usersvc[User Service]
    LB --> Ordersvc[Order Service]
    GW --> Redis[(Redis<br/>rate limit counters)]
```

### System design sentence

> "Clients hit an API Gateway for auth, routing, and rate limiting. Shared Redis counters enforce per-user and per-API-key limits across instances, while services still enforce business rules and stricter limits on sensitive endpoints like OTP and login."

---

## 19. Common Mistakes Beginners Make

| Mistake | Why it hurts | Better thinking |
|---------|--------------|-----------------|
| No rate limiting on public APIs | Easy to abuse/overload | Add gateway + endpoint limits |
| Only IP limits for logged-in APIs | Shared IPs / weak control | Prefer user/API key keys |
| Same limit for all endpoints | OTP and feed are different | Per-route policies |
| Local in-memory limits with many nodes | Inconsistent enforcement | Shared Redis counters |
| Gateway as only security layer | Internal threats bypass | Service-level checks too |
| Turning gateway into a giant monolith | Hard to change/deploy | Keep policies clear and modular |
| Silent 429 with no guidance | Bad client UX | Return Retry-After / clear error |

---

## 20. Quick Recap

| Term | One-line meaning |
|------|------------------|
| API Gateway | Single entry point for APIs |
| Routing | Send request to correct service |
| Auth at edge | Identify client before internals |
| Rate limiting | Cap requests over time |
| 429 | Too many requests |
| Token bucket | Popular burst-friendly limiter |
| Fixed window | Simple counter per time bucket |
| Redis counters | Shared distributed limiting |
| WAF/CDN limits | Coarse edge protection |

### Remember this sentence

> **An API Gateway is the front door for your services. Rate limiting is how that door prevents overload and abuse while keeping usage fair.**

---

## 21. Practice Questions

1. What problem does an API Gateway solve in a microservices system?
2. How is an API Gateway different from a load balancer?
3. Why should login and OTP endpoints have stricter limits than a feed API?
4. Explain token bucket in plain words.
5. Why can fixed window counters burst at the edge of two minutes?
6. Why use Redis for rate limiting with multiple gateway instances?
7. What status code do clients usually get when limited?
8. Give one responsibility that should still stay in the downstream service even if gateway checks auth.

Write answers in your own words.
