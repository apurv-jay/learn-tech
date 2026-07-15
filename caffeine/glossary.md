# Glossary — Caffeine

> Look-at-a-glance: every key term with a one-line definition. Grouped by the phase that introduced it, in learning order. For depth, see the phase files.

## Phase 1 — Why it exists
- **Cache** — keep recently/frequently used answers in memory and reuse them, to avoid an expensive recompute or fetch.
- **Bounded cache** — a cache with a maximum size (or weight) that evicts to stay under it; the feature that separates a cache from a memory leak.
- **Eviction** — removing entries to stay within the size/weight bound (a capacity concern).
- **Expiry** — removing entries because they've grown stale, based on time (a freshness concern), independent of size.
- **LRU (Least-Recently-Used)** — eviction policy that discards whatever was touched least recently; frequency-blind, so a scan can evict hot keys.
- **Guava Cache** — the de-facto pre-Java-8 caching library; recency-based, and reads took segment locks just to record recency.
- **Window TinyLFU** — Caffeine's eviction policy that is aware of both frequency and recency, via a compact frequency sketch.
- **Ring buffer** — lock-free buffer where reads are logged and drained asynchronously, decoupling eviction bookkeeping from the hot read path.
- **Frequency sketch** — compact, probabilistic counter of how often each key is accessed (powers TinyLFU's admission decisions).
- **Hit rate** — fraction of lookups served from cache; a few points higher = fewer slow upstream calls = lower latency and cost.
