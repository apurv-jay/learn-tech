# Quiz — after Phase 1 (Why Caffeine exists)

Running example: the `fx_service` (GBP→INR rate lookups, ~5,000 req/s, upstream is slow + rate-limited).

---

**Q1. (recall)** What is the single defining feature that separates a *cache* from a plain map used as a cache?
- A) It is thread-safe
- B) It is bounded and evicts entries to stay under a limit
- C) It stores data on disk
- D) It supports generics

**Q2. (why)** In Guava's cache, why did heavy concurrent *reads* throttle throughput?
- A) Reads had to acquire segment locks just to record recency (eviction bookkeeping)
- B) Reads always fell through to the slow upstream FX provider
- C) Reads serialized every value to JSON before returning it
- D) Java 8 made reads slower than Java 7

**Q3. (what breaks)** You cache FX quotes with a key that includes the amount: `"GBP:INR:500.00"`, `"GBP:INR:500.01"`, … With no size bound, what happens over a day?
- A) Nothing — the map silently overwrites old keys
- B) The map stays small because duplicate pairs collapse
- C) Heap fills, GC pauses climb, eventually `OutOfMemoryError` / OOMKilled
- D) Caffeine automatically switches the key to just the pair

**Q4. (scenario)** A nightly batch job reads 10,000 rarely-used currency pairs exactly once. Under plain **LRU**, what happens to your hot `GBP→INR` entry, and why?
- A) It survives, because LRU protects frequently-used keys
- B) It may get evicted, because LRU is frequency-blind and only sees "recently touched"
- C) It survives, because batch reads don't count as accesses
- D) It gets refreshed automatically before eviction

**Q5. (mechanism)** Caffeine's two core wins over Guava are best summarized as:
- A) Bigger default size + disk spillover
- B) Encryption at rest + compression
- C) Lock-free ring buffers for read bookkeeping + Window TinyLFU (frequency + recency) eviction
- D) A background thread that calls upstream in parallel + retries

**Q6. (why)** Why is it acceptable — even correct — for `fx_service` to serve a cached rate that's up to ~60 seconds old?
- A) Because the upstream provider is always down
- B) Because a given pair's rate is stable for tens of seconds, so reuse within that window is still accurate enough
- C) Because customers can't tell the difference legally
- D) Because Caffeine cannot expire entries faster than 60s

---
*(Answer with your letters, e.g. `1B 2A 3C ...`. I'll grade and then start Phase 2.)*
