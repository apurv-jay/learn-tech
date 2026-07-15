# Phase 1 — Why Caffeine Exists

## The problem, in one breath

Your `fx_service` gets 5,000 rate lookups per second. The upstream FX provider that gives you `GBP→INR = 105.72` takes ~40 ms per call and rate-limits you to ~10 calls/sec. You literally **cannot** serve the traffic by calling upstream every time — the math (5000 needed vs 10 allowed) doesn't close. And you don't need to: a given rate is fine to reuse for ~60 seconds.

So you need to **keep recently/frequently used answers in memory and reuse them**. That's a cache. The whole story of Caffeine is the story of how "keep answers in memory" went from a naive `HashMap` to a near-optimal, highly concurrent library — and why each earlier attempt hurt.

## The world before Caffeine — four escalating attempts

### Attempt 1: a plain `HashMap`
```java
Map<String, BigDecimal> rates = new HashMap<>();
```
Three fatal problems:
1. **Not thread-safe.** Under 5,000 concurrent lookups, a `HashMap` can corrupt its internal structure (classic infinite-loop-on-resize bug pre-Java 8). You get random hangs.
2. **No eviction — it only grows.** Every new currency pair, every typo'd key, every one-off pair stays forever.
3. **No expiry.** The `105.72` you cached at 09:00:00 is still there at 15:00:00, quoting a stale rate to a real customer sending real money.

> **⚠️ Edge case, walked concretely (memory leak → OOM).**
> **Scenario:** an unbounded cache used as if it were bounded.
> **Example:** someone caches by a key that includes the *amount*, e.g. `"GBP:INR:500.00"`, `"GBP:INR:500.01"`, … Every distinct amount is a new key. Over a day the map holds millions of entries.
> **What breaks:** heap fills, GC pauses climb from 5 ms to 800 ms, then `OutOfMemoryError` and the pod is `OOMKilled`. A "cache" with no size bound is just a **memory leak with good intentions**.
> **How it's handled:** a real cache is *bounded* — you set a maximum size (say 200 entries) and it *evicts* to stay under it. Bounding is not a nice-to-have; it's the defining feature that separates a cache from a leak.

### Attempt 2: `Collections.synchronizedMap` / `ConcurrentHashMap`
Now it's thread-safe. But it's *still* unbounded and *still* never expires. You fixed one of three problems. The rate at 15:00 is still stale, and the map still grows forever.

### Attempt 3: `LinkedHashMap` in access-order with `removeEldestEntry`
```java
new LinkedHashMap<>(16, 0.75f, true) {
    protected boolean removeEldestEntry(Map.Entry e) { return size() > 200; }
};
```
Finally, **bounded** (max 200) with **LRU** (Least-Recently-Used) eviction. But:
- **Not thread-safe** — you must wrap every access in a global lock, which under 5,000 req/s becomes a single-threaded bottleneck. All your CPU cores queue behind one lock.
- **Still no time-based expiry.**
- **Plain LRU has mediocre hit rates** on real workloads (more on this below).

So you hand-roll locking + a background expiry thread + stats… and now you've written half a caching library, badly.

### Attempt 4: Guava `Cache` (the de-facto standard, ~2011)
Guava's `Cache` packaged all of this properly, and for years it was *the* answer:
- bounded by size or weight,
- expire-after-write and expire-after-access,
- automatic loading (`CacheLoader` fetches on a miss),
- eviction stats, removal listeners, reference-based eviction.

This was a huge leap. But Guava's cache had two structural weaknesses that mattered more and more as services got bigger:

1. <mark>**Eviction was LRU-ish (recency-only).**</mark> LRU keeps whatever was touched most recently. That sounds fine until a **scan** blows it away: a batch job that reads 10,000 rarely-used pairs once will evict your genuinely hot `GBP→INR` and `USD→EUR` just because they were touched slightly less recently. LRU is **frequency-blind** — it can't tell "touched once, ever" from "touched 4,000 times/minute."

2. **Reads had to do bookkeeping under contention.** To know what's "recently used," the cache must record every read. Guava did this with segmented locks (the pre-Java-8 `ConcurrentHashMap` design). Under heavy concurrent reads, threads contend on those segment locks *just to record that a read happened* — so the very act of measuring recency throttles throughput.

## The forces that pushed for something new

- **Java 8 arrived** with a rewritten, far more scalable `ConcurrentHashMap` and lambdas/`CompletableFuture`. The old segmented design was now the slow one.
- **Services got hotter** — 10k+ req/s per instance, many cores, so *lock contention on the read path* became the dominant cost.
- **Hit rate is money.** A few percentage points of extra hit rate = fewer 40 ms upstream calls = lower latency, lower cost, fewer rate-limit breaches. Plain LRU was leaving hit rate on the table.

Ben Manes — who had contributed to Guava's cache — rewrote it from scratch for Java 8+. That rewrite is **Caffeine**. Guava's own docs now say: on Java 8+, prefer Caffeine.

## Before vs after

```mermaid
flowchart LR
    subgraph Before["Before Caffeine (Guava / hand-rolled)"]
        direction TB
        A1[Reads take segment locks<br/>just to record recency]
        A2[LRU eviction:<br/>a scan evicts hot GBP→INR]
        A3[Contention caps throughput]
    end
    subgraph After["With Caffeine"]
        direction TB
        B1[Reads logged into lock-free<br/>ring buffers, drained async]
        B2[Window TinyLFU eviction:<br/>frequency + recency aware]
        B3[Near-ConcurrentHashMap<br/>read throughput]
    end
    A1 -->|decouple bookkeeping<br/>from the read path| B1
    A2 -->|track frequency, not just recency| B2
    A3 -->|remove the lock| B3
```

**Narration.** Two changes carry the whole win. (1) *Where* the recency/frequency bookkeeping happens: instead of taking a lock on every read to update eviction metadata, Caffeine drops each access into a lock-free **ring buffer** and replays those events on a background thread — so reads run at almost raw `ConcurrentHashMap` speed. (2) *What* the eviction policy considers: instead of pure recency (LRU), Caffeine uses **Window TinyLFU**, which tracks roughly how *frequently* each key is used (via a compact frequency sketch) as well as how recently. That's why a one-off batch scan can't evict your genuinely hot pairs — the scanned keys have frequency ≈ 1 and lose the admission contest against `GBP→INR` with frequency ≈ 4000. (We'll dissect both mechanisms in Phases 3 and 6; here just feel *why* they were needed.)

## The core idea that emerged

So the central idea became: **an in-process, bounded, concurrent cache that achieves near-optimal hit rates (frequency- *and* recency-aware eviction) and near-lock-free read throughput — by decoupling the eviction bookkeeping from the hot read/write path.**

Everything else in Caffeine (async loading, expiry policies, weights, stats, refresh) is comfort and correctness built around that core.

## Check yourself
- In one sentence: what problem does Caffeine solve that a `ConcurrentHashMap` does not?
- Why is an unbounded map a "memory leak with good intentions"?
- Why does LRU do badly when a batch job scans thousands of rarely-used keys, and how does frequency-awareness fix it?

## Coming next
**Phase 2 — Use cases:** the concrete things Caffeine is genuinely great for (and the situations where reaching for it is a mistake, e.g. when you actually need Redis).
