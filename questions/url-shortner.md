# Next System Design Session — URL Shortener

## Problem Statement

Design a URL shortener that handles:
- **100 million new URLs created per day** (~1,150 writes/sec avg, bursts higher)
- **10 billion redirects per day** (~115,000 reads/sec avg)
- Redirect latency must be **fast** (users clicking short links expect near-instant)

### Requirements to Think About
- How do you generate short URL keys? (uniqueness, length, collisions)
- Where and how do you store the mappings?
- How do you serve redirects with low latency?
- What happens when your storage layer gets slow or unavailable?
- When (if ever) do you need to shard?
- What's your caching strategy?

---


### Key Teaching Moments to Hit
- Why a single well-tuned DB + read replicas might be enough before sharding
- A slow dependency is worse than a dead one (fail-fast principle)
- Cache hit ratios and how Zipf distribution helps URL shorteners
- Back-of-envelope: latency budget breakdown for a redirect


## Approach
Learner proposes first, then gets critiqued. Build incrementally — start simple, layer in scale and failure handling.

---

## Session Lessons (Revision Notes)

### 1. You CANNOT Reverse a Hash or Compress a URL Into a Short Key Without Storage

**The misconception:** Use a hash/XOR/encryption with a secret key to encode the long URL into a short one, then reverse it on redirect — no database needed.

**Why it's wrong:**
- Hash functions (MD5, SHA-256) are **one-way by design**. There is no "decode" function.
- Encryption (XOR with a key) preserves length — a 200-char URL encrypted is still ~200 chars. It does not compress.
- **Information theory (pigeonhole principle):** A 7-char base62 short key holds ~42 bits. A 200-char URL holds ~1600 bits. You cannot losslessly map 1600 bits into 42 bits and reverse it. Ever.
- You **must** store the mapping (short key → original URL) in persistent storage. This is not a design choice — it is a mathematical constraint.

---

### 2. Short Key Generation: Three Approaches and Their Real Trade-offs

#### Option A: Counter + Base62 Encoding ✅ (Best default)
- Auto-increment a global counter. Encode the integer in base62 (a-z, A-Z, 0-9).
- **7 chars of base62 = 3.5 trillion possible keys.** At 1,150 writes/sec: exhausted in ~96,000 years.
- Guaranteed unique. Simple. Fast. No collision checks.
- **Security risk:** Sequential IDs are enumerable. `abc.co/4c93` tells you `abc.co/4c92` and `abc.co/4c94` exist. Anyone can scrape your entire database.
- **Mitigation:** Don't increment by 1. Use `INCRBY` with a random step (e.g., 1–100). Preserves uniqueness, defeats enumeration.

#### Option B: Random Generation + Collision Check ✅ (Viable, underrated)
- Generate a random 7-char base62 string. Attempt to INSERT. Let the unique constraint catch collisions.
- **Collision check IS the insert** — no extra round trip:
  ```sql
  INSERT INTO urls (short_key, original_url) VALUES ('xK9mQ2p', '...')
  ON CONFLICT (short_key) DO NOTHING;
  -- if 0 rows affected → retry with new random key
  ```
- **Birthday math:** After 100M URLs stored, collision probability per insert ≈ 1 in 35,000. At 1,150 writes/sec, a collision happens roughly once every 30 seconds. Retry costs microseconds.
- After 1 year (~36B URLs): ~1% collision rate. Still fast.
- **Advantage over counter:** No single coordination point. Every app server generates keys independently.

#### Option C: Hash + Truncate ❌ (Weakest for this use case)
- Hash the original URL, take first N base62 chars.
- **Birthday paradox kills uniqueness fast:**
  ```
  50% collision probability at ≈ √3.5T ≈ 1.87 million URLs
  → That's within your first day of operation.
  ```
- Requires the same collision-check-and-retry logic as Option B but with none of the benefits.
- **Only real advantage:** Same URL always produces the same short key (deduplication). Most shorteners don't need this.

---

### 3. Redis Counter: Atomicity Is Everything

**The bug:** Doing GET → compute → SET in your app code across the network is NOT atomic.

```
Server A: GET counter → 1000
Server B: GET counter → 1000   ← same value read!
Server A: computes 1005, SET counter 1005
Server B: computes 1008, SET counter 1008  ← overwrites A silently
```

**Result:** Two different URLs get the same short key. One overwrites the other in the DB. Silent data corruption — no error, no exception. A user clicks a link and lands on someone else's page.

**The fix:** The atomic operation must live INSIDE Redis:
```
REDIS INCRBY counter 5   ← read + add + write as ONE atomic operation
                            Redis is single-threaded; no two callers get the same value
```

**Rule:** Read-modify-write across a network boundary is never atomic. Always use an atomic primitive (`INCRBY`, `INCR`, `CAS`) instead of splitting into steps.

---

### 4. Redis Counter Durability: Batching > Relying on Persistence Alone

**The problem:** Redis is in-memory. If it crashes, the counter could reset → already-used IDs get re-issued → catastrophic silent corruption.

**Persistence alone is insufficient:**
- RDB snapshots every 1s: on crash, lose up to ~1,150 IDs → counter resets back → reuse.
- AOF with `appendfsync always`: safe but adds latency to every write.

**The production solution: ID batching**
```
Each app server calls INCRBY counter 1000  → gets back e.g. 5,001,000
That server now OWNS IDs 5,000,001 → 5,001,000 in its local memory.
It hands these out with ZERO Redis calls until exhausted, then grabs the next batch.
```

**Two wins:**
1. Redis gets ~1000x fewer calls (one call per 1,000 URLs instead of one per URL).
2. On Redis crash/restart, you skip forward (not backward). Skip wasted IDs — never reuse.

**Recovery rule:** On Redis restart, always jump the counter FORWARD by a safe margin (e.g., `INCRBY counter 1000000`). Wasting a million IDs costs nothing. Reusing IDs causes corruption. **Waste is free; reuse is catastrophic.** That asymmetry drives every decision here.

**Used in production by:** Flickr ticket servers, Twitter Snowflake-inspired ID generation.

---

### 5. Postgres Is NOT Single-Threaded

**Misconception:** Postgres is single-threaded (like Redis).

**Reality:** Postgres uses a **multi-process architecture** — one backend process per connection. It handles concurrent reads and writes in parallel across multiple CPU cores.

**Redis** is the one that is single-threaded for command execution (which is why its atomic operations are safe without locks).

**Postgres throughput reality for this problem:**
- Single well-tuned instance: ~30,000–50,000 simple point-key lookups/sec.
- Writes at 1,150/sec: trivially handled.
- Reads at 115,000/sec: needs help (read replicas + caching).

---

### 6. Caching: Zipf Distribution Is Why URL Shorteners Love Redis

**Zipf (power law) distribution:** A tiny fraction of URLs get the overwhelming majority of clicks.
- Someone shares a link on Twitter → millions of hits in hours.
- 95% of your URLs are clicked fewer than 10 times ever.
- Top 20% of URLs often account for 80%+ of traffic. Top 1% might account for 50%.

**What this means for cache hit ratio:**
- A Redis cache holding your hottest few million URLs achieves ~90–95% hit ratio.
- At 92% hit ratio: `115,000 reads/sec × 0.08 = ~9,200 reads/sec` actually reach Postgres.
- That's a single Postgres instance + one replica territory. **Caching collapses your DB sizing dramatically.**

**Cache eviction: LFU beats LRU for URL shorteners**

| Policy | Evicts | Failure mode for shorteners |
|--------|--------|-----------------------------|
| LRU (Least Recently Used) | Keys not accessed recently | A viral link quiet for 10 min gets evicted → traffic resumes → miss storm |
| LFU (Least Frequently Used) | Keys with lowest access count | A link with 1M hits survives a brief lull ✓ |

- Use `maxmemory-policy allkeys-lfu` in Redis.
- Set a reasonable TTL (e.g., 24h) to prevent dead links lingering forever.
- **Don't hand-code hot/cold classification.** Set a memory limit and let LFU self-sort. The Zipf distribution does the work for you.

---

### 7. Thread Pool Exhaustion: How a Slow Dependency Kills Unrelated Traffic

**Setup:** App server has 200 threads. Postgres goes slow (2s/query). Cache-miss traffic = 9,200/sec.

**The cascade:**
```
t=0.000s  Cache-miss request → thread grabs DB connection → blocks for 2s
t=0.001s  More cache-miss requests → more threads blocked
t=0.022s  All 200 threads are blocked on slow Postgres
          Thread pool EXHAUSTED.
```

**The poison:** A thread blocked on Postgres cannot serve a cache hit. A cache hit takes 1ms and never touches Postgres — but there's no thread free to run it. The 92% of traffic that should work perfectly **also fails**, because all threads are held hostage by the slow 8%.

**Slow dependency is WORSE than a dead one:**
```
DEAD Postgres:  TCP RST returned instantly (<1ms). Thread fails fast, moves on.
                Cache hits keep flowing. Only the 8% miss-traffic is affected.

SLOW Postgres:  Thread blocks for 2 full seconds. Pool exhausts in ~0.022s.
                100% of traffic dies — including cache hits that don't need DB.
```

**Core rule:** A dead dependency fails fast and frees the thread. A slow dependency holds the thread hostage and exhausts the pool. **Slow > Dead is backwards in distributed systems.** Good systems deliberately convert slow into dead.

---

### 8. Timeout Alone Is Not Enough — You Also Need Circuit Breaker + Bulkhead

**Timeout (necessary but insufficient):**
```
Set aggressive timeout: 200ms (normal query = 1–5ms, so 200ms is generous).
Cache-miss → DB query → times out at 200ms → thread freed.

But: 9,200 misses/sec × 0.2s = 1,840 threads needed. You have 200. Still exhausted.
```

**Circuit Breaker (converts slow → dead on purpose):**
```
CLOSED   → Normal. Requests flow to DB.
OPEN     → DB is sick (e.g., 50% of queries timed out in last 10s).
           FAIL INSTANTLY without even attempting DB call (microseconds).
           Thread freed immediately. Cache hits sail through.
HALF-OPEN→ After 30s, let ONE test request through.
           Recovered? → CLOSE. Still sick? → Re-OPEN.
```
An open circuit breaker makes a slow dependency behave like a dead one — and dead is safer.

**Bulkhead (contain the blast radius):**
```
Dedicate a separate, fixed thread budget to DB-bound work.
Example: only 50 of 200 threads may ever block on Postgres.

Even if Postgres is catatonic:
  - Max 50 threads held hostage.
  - 150 threads ALWAYS free to serve cache hits.
  - Blast radius is contained to the DB-dependent slice.
```
Named after ship hull compartments — one floods, ship still floats.

**What users/on-call see with all three protections in place:**
- Cache hit (92%): works perfectly, 1ms redirects, unaffected.
- Cache miss (8%): instant failure with clear error message (breaker open).
- On-call: dashboard shows "Postgres p99 latency spiked + circuit breaker OPEN" — crystal-clear root cause. Service is degraded, not down.

---

### 9. 301 vs 302: Never Cache "Permanent" When Mutability Is Your Core Feature

**301 Moved Permanently:**
- Browser and CDN cache the redirect indefinitely.
- Subsequent clicks never reach your server → blazing fast, near-zero infra cost.
- **You are blind:** click happens in browser cache, your analytics counter never increments.
- **Catastrophic failure mode:** You update a short link's destination. Your Postgres and Redis are updated. But millions of browsers and CDN nodes cached the OLD destination with a 301 — permanently. They will **never ask your server again.** If the old destination is now a malware site, every previously cached browser keeps sending users there. You have zero ability to invalidate caches you don't control.

**302 Found (Temporary):**
- Browser comes back to your server on every click.
- You see every click → analytics work perfectly.
- You can change or delete any link → next click reflects it instantly. Full control.
- You pay for every redirect (Redis hit + compute + bandwidth).

**The production answer:** Use **302**. Recover speed through your own server-side Redis cache (sub-millisecond), not browser/CDN caching. You keep analytics + instant mutability + control.

**If you must cut costs:** Use a short TTL like `Cache-Control: max-age=60` — bounded staleness (60 seconds), not unbounded "permanent." You trade a *known, acceptable* staleness window for cost savings while keeping the ability to change links within 1 minute.

**The rule:** Never push caching to a layer you don't control (browser/CDN) when the cached data is mutable and correctness matters. Invalidation power disappears the moment you do. Always ask: *"Can I undo this if I'm wrong?"*

---

### Summary: The Mental Checklist for This Problem

| Decision | Right Answer | Why |
|----------|-------------|-----|
| Key generation | Counter + Base62 (`INCRBY` in Redis) | Guaranteed unique, atomic, fast, simple |
| Counter atomicity | `INCRBY` inside Redis, never GET→compute→SET in app | Read-modify-write across network is not atomic |
| Counter durability | Batching (grab 1000 IDs at a time) + skip-forward on recovery | Waste IDs freely, never reuse them |
| Primary storage | Postgres | Battle-tested, multi-process, handles 1,150 writes/sec trivially |
| Read scaling | Redis cache (LFU, `allkeys-lfu`) + read replicas | 92% hit ratio collapses DB load to ~9,200 reads/sec |
| Slow DB protection | Timeout + Circuit Breaker + Bulkhead | Timeout alone insufficient; breaker converts slow→dead; bulkhead limits blast radius |
| Redirect HTTP code | 302 | Keeps analytics, keeps mutability, keeps control over invalidation |

---

### The Meta-Lesson

> **Always ask: "What's the blast radius when this is wrong, and can I undo it?"**
>
> The most common mistake: optimizing the happy path (speed, cost) while skipping the failure/mutability question. 301 is faster and cheaper — until you need to change a link. Counter in app is simpler — until two servers race. Each optimization that removes control is a trade-off, not a free lunch.
