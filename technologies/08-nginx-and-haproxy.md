# Nginx and HAProxy (Complete Guide)

> **Who is this for?** Beginners who understand what a load balancer is (see [Scalability & Load Balancing](../fundamentals/01-scalability-and-load-balancing.md)) and want to know how the tools that run them actually work.
>
> **Related fundamentals:** [Scalability & Load Balancing](../fundamentals/01-scalability-and-load-balancing.md) · [API Gateway & Rate Limiting](../fundamentals/09-api-gateway-and-rate-limiting.md) · [Availability & Fault Tolerance](../fundamentals/08-availability-and-fault-tolerance.md)
>
> **What you will learn:** Reverse proxies, load balancing methods, health checks, Layer 4 vs Layer 7, routing, TLS termination, proxy caching, rate limiting, timeouts, sticky sessions, WebSockets, HAProxy, high availability for the load balancer itself, and when to use each, with easy examples and diagrams.

---

## Table of Contents

- [Nginx and HAProxy (Complete Guide)](#nginx-and-haproxy-complete-guide)
  - [Table of Contents](#table-of-contents)
  - [1. What is a Reverse Proxy and Load Balancer?](#1-what-is-a-reverse-proxy-and-load-balancer)
  - [2. Nginx and HAProxy at a Glance](#2-nginx-and-haproxy-at-a-glance)
  - [3. Why Almost Every Real System Has One](#3-why-almost-every-real-system-has-one)
  - [4. How Nginx Works Inside (Master, Workers, Events)](#4-how-nginx-works-inside-master-workers-events)
    - [Config structure](#config-structure)
  - [5. A Minimal Nginx Load Balancer](#5-a-minimal-nginx-load-balancer)
  - [6. Load Balancing Methods](#6-load-balancing-methods)
    - [Caveat for `ip_hash`](#caveat-for-ip_hash)
  - [7. Health Checks and Failover](#7-health-checks-and-failover)
    - [Passive health checks (open-source Nginx)](#passive-health-checks-open-source-nginx)
    - [Active health checks](#active-health-checks)
    - [Good health endpoint](#good-health-endpoint)
  - [8. Layer 4 vs Layer 7 (Stream vs HTTP)](#8-layer-4-vs-layer-7-stream-vs-http)
  - [9. Routing with Location Blocks](#9-routing-with-location-blocks)
    - [Redirects: 301 vs 302](#redirects-301-vs-302)
  - [10. TLS Termination](#10-tls-termination)
    - [Benefits](#benefits)
    - [Trade-offs](#trade-offs)
  - [11. Caching at the Proxy](#11-caching-at-the-proxy)
  - [12. Rate Limiting and Connection Limits](#12-rate-limiting-and-connection-limits)
  - [13. Timeouts, Buffers, and Body Size](#13-timeouts-buffers-and-body-size)
  - [14. Sticky Sessions and WebSockets](#14-sticky-sessions-and-websockets)
    - [Sticky sessions](#sticky-sessions)
    - [WebSockets](#websockets)
  - [15. HAProxy in Brief](#15-haproxy-in-brief)
  - [16. Nginx vs HAProxy vs Cloud Load Balancers](#16-nginx-vs-haproxy-vs-cloud-load-balancers)
  - [17. Avoiding a Single Load Balancer (High Availability)](#17-avoiding-a-single-load-balancer-high-availability)
    - [Options](#options)
  - [18. Observability](#18-observability)
  - [19. Pros and Cons](#19-pros-and-cons)
    - [Pros](#pros)
    - [Cons](#cons)
  - [20. When to Use (and When Not To)](#20-when-to-use-and-when-not-to)
    - [Use Nginx or HAProxy when](#use-nginx-or-haproxy-when)
    - [Consider a managed cloud load balancer when](#consider-a-managed-cloud-load-balancer-when)
    - [Probably skip it when](#probably-skip-it-when)
  - [21. Common Mistakes](#21-common-mistakes)
  - [22. Putting It All Together](#22-putting-it-all-together)
    - [System design sentence](#system-design-sentence)
  - [23. Quick Recap](#23-quick-recap)
    - [Remember this sentence](#remember-this-sentence)
  - [24. Practice Questions](#24-practice-questions)

---

## 1. What is a Reverse Proxy and Load Balancer?

A **proxy** is a middleman that forwards requests.

- **Forward proxy:** sits in front of **clients** (for example, a company proxy that filters employee web access)
- **Reverse proxy:** sits in front of **servers** (clients talk to it, and it forwards to the real application servers)

A **load balancer** is a reverse proxy whose main job is to spread requests across several servers.

```mermaid
flowchart LR
    Users[Users] --> RP[Reverse proxy<br/>load balancer]
    RP --> A1[App server 1]
    RP --> A2[App server 2]
    RP --> A3[App server 3]
```

Users only know one address. Behind it, servers can be added, removed, or replaced without anyone noticing.

**Real life:** A hotel front desk. Guests go to one desk, and the desk sends them to whichever room is free, without the guest knowing the hotel has fifty rooms.

---

## 2. Nginx and HAProxy at a Glance

| Tool | Main role | Known for |
|------|-----------|-----------|
| **Nginx** | Web server, reverse proxy, load balancer, cache | Serving static files, reverse proxy, TLS, very high connection counts |
| **HAProxy** | Load balancer and proxy | Advanced load balancing, health checks, TCP and HTTP performance |

Both are open-source, widely deployed, and easy to put in front of almost any web app.

---

## 3. Why Almost Every Real System Has One

| Job | What the proxy does |
|-----|---------------------|
| Load balancing | Spreads traffic across app servers |
| Health checks | Stops sending traffic to broken servers |
| TLS termination | Handles HTTPS once, so app servers speak plain HTTP inside the network |
| Routing | Sends `/api` to one service and `/static` to files |
| Caching | Serves repeated responses without asking the app |
| Compression | Gzips responses to save bandwidth |
| Rate limiting | Blocks abusive clients early |
| Single entry point | One place for logs, metrics, and security rules |

---

## 4. How Nginx Works Inside (Master, Workers, Events)

Nginx runs as:

- **One master process:** reads configuration, opens ports, starts and restarts workers
- **Several worker processes:** usually one per CPU core, each handles thousands of connections

Each worker is **event-driven**. It does not create a thread per connection. It waits for events (data arrived, socket ready) and handles many connections in one loop.

```mermaid
flowchart TB
    Master[Master process] --> W1[Worker 1<br/>thousands of connections]
    Master --> W2[Worker 2<br/>thousands of connections]
    Master --> W3[Worker 3<br/>thousands of connections]
```

**Why this matters:** Many slow clients (for example, phones on weak networks) can stay connected without exhausting memory or threads. This is the classic "C10K" problem that Nginx was designed to solve.

### Config structure

```text
main          global settings (worker processes)
  events      connection handling
  http        HTTP settings
    upstream  groups of backend servers
    server    one virtual host (domain and port)
      location  rules for URL paths
```

---

## 5. A Minimal Nginx Load Balancer

```nginx
upstream app_servers {
    least_conn;
    server 10.0.0.11:8080 max_fails=3 fail_timeout=30s;
    server 10.0.0.12:8080 max_fails=3 fail_timeout=30s;
    keepalive 32;
}

server {
    listen 80;
    server_name example.com;

    location / {
        proxy_pass http://app_servers;
        proxy_http_version 1.1;
        proxy_set_header Connection "";
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

What each part does:

| Line | Purpose |
|------|---------|
| `upstream app_servers` | Named pool of backend servers |
| `least_conn` | Choose the server with the fewest active connections |
| `max_fails` and `fail_timeout` | Mark a server down after 3 failures, retry after 30 seconds |
| `keepalive 32` | Keep connections to backends open and reuse them |
| `proxy_http_version 1.1` and `Connection ""` | Required for upstream keepalive to work |
| `X-Forwarded-For` | Tells the app the real client IP |
| `X-Forwarded-Proto` | Tells the app whether the original request was HTTPS |

---

## 6. Load Balancing Methods

| Method | How it chooses | Good for |
|--------|----------------|----------|
| Round robin (default) | Takes turns | Similar servers, similar requests |
| `least_conn` | Fewest active connections | Long or uneven requests |
| `ip_hash` | Hash of client IP | Simple stickiness (see caveats) |
| `hash $variable` | Hash of any key, for example a user ID cookie | Consistent routing by key |
| `random two least_conn` | Picks two at random, takes the less busy | Large pools, low overhead |
| `weight=N` (on a server) | Gives a server N times the share | Mixed server sizes |
| `backup` (on a server) | Used only when the others are down | Standby capacity |

```nginx
upstream app_servers {
    server 10.0.0.11:8080 weight=3;   # bigger machine
    server 10.0.0.12:8080 weight=1;
    server 10.0.0.13:8080 backup;     # only if the others fail
}
```

### Caveat for `ip_hash`

Many users behind one corporate NAT share one IP. They all go to the same server, which can overload it. Use a cookie or user ID hash instead when you can.

---

## 7. Health Checks and Failover

A load balancer that keeps sending traffic to a dead server causes errors for real users.

### Passive health checks (open-source Nginx)

Nginx watches real traffic:

- `max_fails=3`: after 3 failed attempts...
- `fail_timeout=30s`: ...the server is skipped for 30 seconds, then tried again

### Active health checks

Active checks send their own probe (for example `GET /health`) every few seconds. They detect failures even when no real user is hitting the server.

- Active health checks are built into **HAProxy** and into **Nginx Plus** (the commercial version)
- With open-source Nginx, you can approximate them with external tools or with passive checks

### Good health endpoint

```text
GET /health
200 OK   -> database reachable, app ready to take traffic
503      -> dependency down, take this server out of rotation
```

Keep the check cheap. A health endpoint that runs a heavy query will overload the very servers it watches.

---

## 8. Layer 4 vs Layer 7 (Stream vs HTTP)

| Layer | Works with | Decisions based on | Speed |
|-------|------------|--------------------|-------|
| Layer 4 (transport) | TCP and UDP packets | IP address and port | Very fast, simple |
| Layer 7 (application) | HTTP requests | URL, headers, cookies, host name | Slightly slower, smarter |

```mermaid
flowchart LR
    subgraph L4["Layer 4: sends the connection"]
        C1[Client] --> LB4[Balancer by IP and port] --> S4[Server]
    end
    subgraph L7["Layer 7: reads the request"]
        C2[Client] --> LB7[Balancer reads URL and headers] --> S7A[API servers]
        LB7 --> S7B[Static servers]
    end
```

- **Nginx** supports both: the `http` block for Layer 7 and the `stream` block for Layer 4 (TCP and UDP)
- **HAProxy** is strong at both
- Use Layer 4 for databases, message brokers, or non-HTTP protocols
- Use Layer 7 for web apps that route by path or host

**Real life:** Layer 4 is a gate guard who only checks which gate you came through. Layer 7 is a receptionist who reads your name badge and sends you to the right floor.

---

## 9. Routing with Location Blocks

One domain can serve many services:

```nginx
server {
    listen 80;
    server_name example.com;

    location /api/ {
        proxy_pass http://api_servers;
    }

    location /static/ {
        root /var/www/example;
        expires 7d;
    }

    location / {
        proxy_pass http://web_servers;
    }
}
```

Nginx picks the most specific match. Exact matches (`location = /health`) win over prefix matches, and regex matches have their own rules.

### Redirects: 301 vs 302

| Code | Meaning | Caution |
|------|---------|---------|
| 301 | Moved permanently | Browsers cache it strongly, hard to undo |
| 302 | Moved temporarily | Safer while you are still testing |

Test redirects with 302 first, and switch to 301 when the move is final.

---

## 10. TLS Termination

**TLS termination** means the load balancer handles HTTPS, decrypts the request, and forwards it to app servers over plain HTTP inside the private network.

```nginx
server {
    listen 443 ssl;
    server_name example.com;

    ssl_certificate     /etc/ssl/example.crt;
    ssl_certificate_key /etc/ssl/example.key;
    ssl_protocols       TLSv1.2 TLSv1.3;

    location / {
        proxy_pass http://app_servers;
        proxy_set_header X-Forwarded-Proto https;
    }
}
```

### Benefits

- Certificates managed in one place
- App servers do not spend CPU on TLS
- Easier to rotate certificates

### Trade-offs

- Traffic between the balancer and app servers is not encrypted unless you add TLS there too (often fine inside a private network, sometimes required by policy)
- Apps must trust `X-Forwarded-Proto`, or they may redirect HTTPS users in a loop

---

## 11. Caching at the Proxy

Nginx can cache upstream responses so the app is not hit for every request.

```nginx
proxy_cache_path /var/cache/nginx levels=1:2 keys_zone=api_cache:10m max_size=1g inactive=60m;

server {
    location /api/products/ {
        proxy_pass http://app_servers;
        proxy_cache api_cache;
        proxy_cache_valid 200 5m;
        proxy_cache_use_stale error timeout updating;
        proxy_cache_lock on;
        add_header X-Cache-Status $upstream_cache_status;
    }
}
```

| Directive | Meaning |
|-----------|---------|
| `proxy_cache_path` | Where and how big the cache is |
| `proxy_cache_valid 200 5m` | Cache successful responses for 5 minutes |
| `proxy_cache_use_stale` | Serve old copies if the app is down or slow |
| `proxy_cache_lock` | Only one request fills a missing entry (prevents a stampede) |
| `X-Cache-Status` | Shows HIT, MISS, EXPIRED, and so on, useful for debugging |

Only cache responses that are the same for many users. Never cache responses that contain private data unless the cache key includes the user.

---

## 12. Rate Limiting and Connection Limits

```nginx
limit_req_zone $binary_remote_addr zone=api_limit:10m rate=10r/s;
limit_conn_zone $binary_remote_addr zone=conn_limit:10m;

server {
    location /api/ {
        limit_req zone=api_limit burst=20 nodelay;
        limit_conn conn_limit 20;
        limit_req_status 429;
        proxy_pass http://app_servers;
    }
}
```

- `limit_req` allows 10 requests per second per client IP, with a burst of 20 extra (a leaky-bucket style limit)
- `limit_conn` caps simultaneous connections per client IP
- `limit_req_status 429` returns the standard "Too Many Requests" code

This is a good first line of defense, but per-user or per-API-key limits usually need the application or a gateway. See [API Gateway & Rate Limiting](../fundamentals/09-api-gateway-and-rate-limiting.md) and the [Rate Limiter](../problems/02-rate-limiter.md) problem.

---

## 13. Timeouts, Buffers, and Body Size

These settings prevent slow clients and slow servers from tying up the proxy.

| Setting | Default idea | Why it matters |
|---------|--------------|----------------|
| `proxy_connect_timeout` | Time to open a connection to the backend | Fails fast when a server is unreachable |
| `proxy_read_timeout` | Time to wait for the backend to respond | Stops hung requests (raise it for long jobs) |
| `proxy_send_timeout` | Time to send the request to the backend | Protects against stuck uploads |
| `client_max_body_size` | 1 MB by default | Uploads larger than this return **413 Request Entity Too Large** |
| `proxy_buffering` | On by default | Buffers backend responses so slow clients do not hold backend connections |

```nginx
location /upload/ {
    client_max_body_size 50m;
    proxy_read_timeout 120s;
    proxy_pass http://app_servers;
}
```

**Common surprise:** A file upload fails with 413 even though the app accepts it. The proxy blocked it first.

---

## 14. Sticky Sessions and WebSockets

### Sticky sessions

Sometimes a user's session lives in one server's memory. Sticky routing sends the same user to the same server.

| Option | How |
|--------|-----|
| `ip_hash` | Same client IP goes to the same server (simple, but NAT caveat) |
| `hash $cookie_session_id consistent` | Route by a cookie value, consistent when servers change |
| Shared session store | Store sessions in Redis so any server works (preferred) |

Prefer a shared session store. Stickiness is a workaround, and it makes scaling and failover harder.

### WebSockets

WebSockets start as HTTP and then upgrade to a long-lived connection. The proxy must forward the upgrade headers:

```nginx
location /ws/ {
    proxy_pass http://chat_servers;
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "upgrade";
    proxy_read_timeout 3600s;
}
```

Without the `Upgrade` headers, the WebSocket handshake fails. Without a long `proxy_read_timeout`, idle chat connections are dropped. See [Chat / Messaging](../problems/06-chat-messaging.md).

---

## 15. HAProxy in Brief

HAProxy is designed for load balancing first. Its config uses **frontends** (where traffic enters) and **backends** (pools of servers).

```text
frontend web
    bind *:80
    default_backend app_servers

backend app_servers
    balance roundrobin
    option httpchk GET /health
    server app1 10.0.0.11:8080 check
    server app2 10.0.0.12:8080 check
```

Highlights:

- **Active health checks** are built in (`option httpchk` and `check`)
- Balancing options include `roundrobin`, `leastconn`, `source` (IP hash), and `uri`
- **Stick tables** provide flexible sticky sessions
- A built-in **stats page** shows live server state and traffic
- Strong at both Layer 4 (TCP) and Layer 7 (HTTP), and widely used for high-throughput front doors

---

## 16. Nginx vs HAProxy vs Cloud Load Balancers

| Point | Nginx | HAProxy | Cloud LB (AWS ALB, NLB, GCP LB) |
|-------|-------|---------|----------------------------------|
| Runs on | Your servers or containers | Your servers or containers | Managed by the cloud provider |
| Serves static files | Yes | No | No |
| Caching | Yes (proxy_cache) | Limited | Limited, depends on product |
| Active health checks | Nginx Plus (or external) | Built in | Built in |
| Operations | You manage it | You manage it | Provider manages it |
| Scaling | You plan and add nodes | You plan and add nodes | Scales automatically |
| Best for | Web front door, static plus app | High-performance load balancing | Teams that want no servers to manage |

Many teams use a managed cloud load balancer at the edge, and Nginx inside the cluster for routing and caching.

---

## 17. Avoiding a Single Load Balancer (High Availability)

A single Nginx or HAProxy node is a **single point of failure**. If it dies, the whole site goes down, even if every app server is healthy.

### Options

| Approach | How it works |
|----------|--------------|
| Two balancers with a floating IP | Tools like keepalived use VRRP so one IP moves to the healthy node |
| DNS with multiple IPs | Clients try another IP if one fails (slower failover, cached DNS) |
| Managed cloud load balancer | Provider runs redundant nodes for you |
| Anycast or global load balancing | Route users to the nearest healthy region |

```mermaid
flowchart TB
    VIP[Floating IP 203.0.113.10] --> Active[LB node 1 active]
    VIP -.->|takes over on failure| Standby[LB node 2 standby]
    Active --> App1[App servers]
    Standby --> App1
```

Redundancy belongs at every layer, not only at the app servers.

---

## 18. Observability

Useful signals from the proxy:

| Signal | Where it comes from | What it tells you |
|--------|---------------------|-------------------|
| Access log with status codes | Nginx `access_log` | Error rate by route |
| `$upstream_response_time` | Nginx log format | Slow backends |
| `$upstream_status` | Nginx log format | Which backend returned errors |
| Active connections | `stub_status` (Nginx) or stats page (HAProxy) | Load and saturation |
| Server up or down state | Health check results | Which servers are in rotation |

Example log format field list:

```text
$remote_addr $request $status $body_bytes_sent $upstream_addr $upstream_response_time $request_time
```

---

## 19. Pros and Cons

### Pros

- Mature, fast, and widely understood
- Handles huge numbers of concurrent connections with few resources
- Flexible routing, TLS, caching, compression, and rate limits in one place
- Hides server topology from clients
- Makes deployments and rolling upgrades easier

### Cons

- Another component to run, monitor, and secure
- Config mistakes can break many sites at once
- A single node is a single point of failure unless made redundant
- Some advanced features (active health checks, sticky cookies) need paid versions of Nginx
- Stateful features like sticky sessions limit how freely you can scale

---

## 20. When to Use (and When Not To)

### Use Nginx or HAProxy when

- You have more than one app server
- You need TLS in one place
- You want routing by path or host
- You want caching or rate limits close to the edge
- You need zero-downtime deployments with rolling server pools

### Consider a managed cloud load balancer when

- You want no balancer servers to maintain
- You need automatic scaling of the balancer itself
- Your cloud already provides the features you need

### Probably skip it when

- You run one small app on one server (a direct connection is simpler)
- A platform (for example a PaaS) already provides a managed front door

---

## 21. Common Mistakes

| Mistake | Why it hurts | Better approach |
|---------|--------------|-----------------|
| No `X-Forwarded-For` or real IP handling | Every request looks like it comes from the proxy | Set forwarding headers and trust only your proxies |
| `ip_hash` behind a big NAT | One server gets most of the traffic | Hash on a cookie or user ID |
| No timeouts | Hung backends consume all connections | Set connect, read, and send timeouts |
| Forgetting `client_max_body_size` | Uploads fail with 413 | Set the limit per route |
| Missing `X-Forwarded-Proto` behind TLS termination | Redirect loops (HTTP to HTTPS forever) | Forward the scheme and configure the app |
| No health checks | Users hit dead servers | Passive at minimum, active where possible |
| Upstream keepalive without HTTP/1.1 and cleared `Connection` header | Keepalive silently does not work | Use the config from section 5 |
| One pool for static files and slow APIs | Slow API calls starve static asset delivery | Separate routes or a CDN for static |
| Single balancer node | One failure takes everything down | Redundant pair or managed LB |
| Editing config on production without testing | Downtime from a typo | Run `nginx -t` before reload, use staged rollouts |

---

## 22. Putting It All Together

```mermaid
flowchart TB
    Users[Users] --> CDN[CDN for static assets]
    Users --> LB[Nginx or cloud load balancer<br/>TLS, routing, limits]
    LB -->|/api| API[API server pool]
    LB -->|/ws| WS[WebSocket server pool]
    LB -->|/| Web[Web server pool]
    API --> Redis[(Redis sessions)]
    WS --> Redis
    API --> DB[(Database)]
```

### System design sentence

> "Clients reach a redundant pair of Nginx load balancers through a floating IP. TLS terminates there, routes go by path to API, WebSocket, and web pools, and least-connection balancing spreads load. Active health checks remove failing servers, sessions live in Redis so any server can answer, and static files come from a CDN."

---

## 23. Quick Recap

| Concept | One-line takeaway |
|---------|-------------------|
| Reverse proxy | Sits in front of servers and forwards client requests |
| Worker processes | Event-driven, many connections per worker |
| Load balancing methods | Round robin, least connections, hashing, weights |
| Health checks | Remove broken servers from rotation |
| Layer 4 vs Layer 7 | Connection-level vs request-aware routing |
| TLS termination | HTTPS handled once at the edge |
| Proxy caching | Serve repeated responses without the app |
| Timeouts and body size | Stop hung requests and oversized uploads |
| High availability | The balancer itself needs redundancy |

### Remember this sentence

> **Nginx and HAProxy are the front door of your system: they spread traffic, check health, terminate TLS, route by path, and must themselves be redundant.**

---

## 24. Practice Questions

1. What is the difference between a forward proxy and a reverse proxy?
2. Why does `least_conn` often work better than round robin for long-running requests?
3. A server fails three times. What do `max_fails=3` and `fail_timeout=30s` mean in practice?
4. Why does upstream keepalive need `proxy_http_version 1.1` and a cleared `Connection` header?
5. A user uploads a 5 MB photo and gets a 413 error. Which setting is the likely cause?
6. Why do WebSocket connections need `Upgrade` headers and a long read timeout?
7. Your site is down, but all app servers are healthy. Which component might be the single point of failure, and how would you fix it?

Write answers in your own words.
