## Learner Profile (from assessment)

### Strengths
- Spots trade-offs quickly
- Directionally correct on failure cascading
- Does napkin math for storage

### Gaps to Target With This Problem
1. **Latency number sense** — build intuition for ns/μs/ms and how that drives decisions
2. **Precise failure mechanics** — not just "it breaks" but exactly *how* (thread pools, connection exhaustion, etc.)
3. **Simplicity discipline** — start with the simplest thing that works, only add complexity when math demands it

---

## Session Log: URL Shortener

### Misconceptions corrected
- **Thought hashes/XOR could be reversed to "decode" the original URL.** Taught: hashing is one-way; encryption preserves length; information theory forbids lossless 1600-bit→42-bit compression. You MUST store the mapping. (Took two passes to fully land — was reaching for "secret key encoding" idea.)
- **Thought Postgres is single-threaded** (confused with Redis). Corrected: Postgres = multi-process, one backend per connection.
- **Read-modify-write across network is atomic** — proposed GET→compute→SET in app, which is a race condition. Corrected to atomic Redis INCRBY.

### Internalized well (strengths confirmed)
- Picked counter+base62 with sound reasoning; accepted security nuance (sequential enumeration).
- Reached for read replicas + WAL unprompted.
- Reached for Redis cache to cut DB load unprompted.
- **NAILED the slow-vs-dead dependency insight independently** — saw thread-pool blockage starving cache hits, proposed timeout. Strong intuition on failure cascading confirmed.

### Concepts taught this session
- Counter exhaustion math, base62, sequential-ID enumeration security + random-increment mitigation
- Random+collision-check viability (collision = the INSERT itself; birthday math)
- Birthday paradox killing hash+truncate uniqueness
- Redis INCRBY atomicity; ID batching (Flickr ticket-server / Snowflake style) for durability + load reduction; "waste IDs, never reuse" asymmetry; skip-forward-on-recovery
- Zipf distribution → high cache hit ratio (~92%) → DB sizing collapses from 115k to ~9.2k reads/sec
- LFU vs LRU eviction for viral-link hotness; let policy classify hot keys, don't hand-code
- Thread pool exhaustion mechanics; fail-fast; circuit breaker (CLOSED/OPEN/HALF-OPEN) converting slow→dead deliberately; bulkhead isolation

### Still to reinforce / not yet covered
- Timeout-alone-insufficient math (needed 1840 threads) — verify they retain why circuit breaker + bulkhead are needed on top.
- Latency budget breakdown for a redirect (ns/μs/ms number sense) — NOT yet drilled, still a gap.
- Geo-distribution / multi-region, CDN-edge redirects.
- Write path durability + what happens during Redis counter-service outage on the WRITE side.
- 301 vs 302 redirect caching implications (browser/CDN caching the redirect itself).

### Teaching note
Learner does best when made to do the math themselves and when failure is traced step-by-step. Responds well to being called out for skipping questions. Push for *why*, not just *what*.
