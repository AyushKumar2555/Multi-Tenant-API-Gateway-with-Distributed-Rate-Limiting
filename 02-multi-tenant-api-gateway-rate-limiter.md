# Project 2: Multi-Tenant API Gateway with Distributed Rate Limiting

## 1. Project Overview
A high-concurrency reverse proxy and API Gateway built with **Node.js** and **Redis (atomic Lua scripts)** that sits in front of downstream microservices (**Python FastAPI**), enforcing per-tenant rate limits, JWT/API-key authentication, response caching, and real-time Prometheus metrics.

### Why This Project Stands Out on Your Resume
- Covers top backend interview topics: **Token Bucket vs. Sliding Window rate limiting, race-condition prevention with Redis Lua scripts, cache invalidation, and reverse proxying**.
- Shows you understand how to protect production backend infrastructure from DDoS, noisy neighbors, and traffic spikes.

---

## 2. System Architecture & Data Flow

```
[Client Requests] ──▶ Header: X-API-Key or Authorization: Bearer <JWT>
      │
      ▼
[Node.js API Gateway (Port 8080)]
      │  1. Authenticate Tenant & Load Plan Tier (Free: 60 req/m | Pro: 600 req/m)
      │  2. Execute Atomic Redis Lua Script (Sliding Window / Token Bucket)
      │     ├──▶ [Limit Exceeded] ──▶ Return HTTP 429 Too Many Requests + Retry-After
      │     └──▶ [Allowed] ─────────▶ Attach X-RateLimit-Remaining Headers
      │  3. Check Redis Response Cache (for idempotent GET routes)
      │     ├──▶ [Cache HIT]  ──▶ Return Cached JSON (< 2ms) + X-Cache: HIT
      │     └──▶ [Cache MISS] ──▶ Proxy Request to Downstream Service
      ▼
[Downstream Microservices (Python FastAPI)]
      │  Execute business logic & return response
      ▼
[Prometheus /metrics Endpoint] ──▶ Track Request Count, Latency Histograms, 429 Rates
```

---

## 3. Recommended Folder Structure

```text
distributed-api-gateway/
├── docker-compose.yml
├── README.md
├── gateway/                        # Node.js Reverse Proxy & Middleware
│   ├── Dockerfile
│   ├── package.json
│   └── src/
│       ├── server.js               # Fastify/Express server + http-proxy
│       ├── middleware/
│       │   ├── auth.js             # API Key & JWT verification
│       │   ├── rateLimiter.js      # Redis Lua script executor
│       │   └── cache.js            # Redis GET caching & TTL invalidation
│       ├── lua/
│       │   ├── sliding_window.lua  # Atomic sorted-set sliding window script
│       │   └── token_bucket.lua    # Atomic burst-capable token bucket script
│       └── metrics/
│           └── prometheus.js       # prom-client histograms & counters
├── downstream-service/             # Sample Python FastAPI Backend
│   ├── Dockerfile
│   ├── requirements.txt
│   └── app/
│       └── main.py                 # Simulated heavy DB/analytics endpoints
└── benchmarks/
    └── autocannon-test.js          # Concurrency & rate-limit accuracy test
```

---

## 4. Step-by-Step Build Roadmap

### Phase 1: Core Reverse Proxy & Tenant Auth
1. Build the Node.js gateway using **Fastify** (with `@fastify/http-proxy`) or Express (`http-proxy-middleware`).
2. Store tenant configurations in Redis/PostgreSQL (`tenant_id`, `api_key_hash`, `tier`, `rate_limit_per_min`, `burst_capacity`).
3. Inject `X-Tenant-ID` and `X-Request-ID` (UUID) headers into all proxied requests for end-to-end distributed tracing.

### Phase 2: Atomic Redis Lua Rate Limiter
1. Why Lua? Standard `GET` followed by `INCR` in Redis creates race conditions under high concurrency. A **Lua script** executes atomically on a single Redis thread.
2. Implement **Sliding Window Log/Counter** in `sliding_window.lua`:
   - Remove timestamps older than `now - window_size`.
   - Count active requests in the window; if `< limit`, add current timestamp and allow; else reject with `429`.
3. Return standard headers on every response: `X-RateLimit-Limit`, `X-RateLimit-Remaining`, and `Retry-After`.

### Phase 3: Smart Response Caching & Cache Stampede Protection
1. Cache `GET` responses in Redis keyed by `cache:<tenant_id>:<route>:<query_hash>` with configurable TTLs.
2. Implement **single-flight locking** (`SET lock_key 1 NX EX 5`) on cache misses so 100 simultaneous identical requests don't overwhelm the downstream FastAPI service.
3. Automatically invalidate tenant cache keys when `POST`, `PUT`, or `DELETE` requests hit the same resource path.

### Phase 4: Observability & Health Checks
1. Expose `GET /metrics` using `prom-client` to track:
   - `gateway_http_requests_total` (labeled by `tenant`, `status_code`, `cache_status`)
   - `gateway_request_duration_seconds` (histogram)
2. Add active health-check polling to mark unhealthy downstream instances out of rotation.

### Phase 5: Concurrency Benchmarking
1. Use **autocannon** or **k6** with 200 concurrent connections to prove zero race conditions (e.g., exactly 100 requests succeed out of 500 sent within 1 second for a 100 req/s tier).

---

## 5. Sample Atomic Sliding Window Lua Script (`sliding_window.lua`)

```lua
local key = KEYS[1]
local now = tonumber(ARGV[1])
local window = tonumber(ARGV[2])
local limit = tonumber(ARGV[3])
local clearBefore = now - window

redis.call('ZREMRANGEBYSCORE', key, 0, clearBefore)
local currentCount = redis.call('ZCARD', key)

if currentCount < limit then
    redis.call('ZADD', key, now, now .. '-' .. math.random())
    redis.call('PEXPIRE', key, window)
    return {1, limit - currentCount - 1}
else
    return {0, 0}
end
```

---

## 6. Resume Bullet Points (Ready to Copy After Building)

**Multi-Tenant API Gateway & Distributed Rate Limiter** | *Node.js, Redis (Lua Scripts), Python, FastAPI, Prometheus, Docker*
- Architected a multi-tenant reverse proxy and API gateway in **Node.js** enforcing atomic **Sliding Window** and **Token Bucket** rate limiting via custom **Redis Lua scripts**, eliminating race conditions under **[X]+ concurrent req/sec**.
- Reduced downstream **FastAPI** service load by **[X]%** and cut p95 read latency from **[X]ms to <[X]ms** by implementing tenant-isolated Redis response caching with automatic write-invalidation and stampede protection.
