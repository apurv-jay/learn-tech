# Learning Caffeine — Roadmap

**Caffeine** is a high-performance, near-optimal, in-process caching library for Java 8+. It's the modern successor to Guava's `Cache`, written by Ben Manes. Think: a smarter, faster `ConcurrentHashMap` that also knows how to *evict* and *expire* entries so it never eats all your memory, while keeping a very high hit rate.

## The running example we'll use throughout

**The `fx_service` of a cross-border money-transfer backend.** When a user sends money from the UK to India, the app needs the live exchange rate (e.g. `GBP→INR = 105.72`). That rate:
- is **expensive to fetch** — an upstream FX provider call costs ~40 ms and is rate-limited to ~10 requests/sec,
- **changes slowly** — a given pair's rate is stable for tens of seconds,
- is **read constantly** — 5,000+ lookups/sec across ~200 currency pairs during peak.

That mismatch (cheap-to-reuse data, expensive-to-fetch, read-heavy) is exactly what a cache is for. We'll keep returning to real values: order #4471 quoting `GBP→INR`, a 60-second refresh, a 200-entry cap, etc.

## Phases
1. **Why Caffeine exists** — the problem before it (HashMap → Guava → Caffeine)
2. **Use cases** — where it shines, and where it's the wrong tool
3. **Architecture & HLD** — the components and how they fit together
4. **Where & how it's used** — slotting it into a real Spring/Java stack
5. **Edge cases & failure handling** — stampedes, staleness, eviction surprises
6. **Deep down mode** — Window TinyLFU, ring buffers, the internals end-to-end

## Progress
See `progress.md`. Currently: Phase 1 delivered, awaiting quiz.
