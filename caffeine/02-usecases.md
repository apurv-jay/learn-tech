# Phase 2 — Use Cases for Caffeine

In Phase 1 we established *what* Caffeine is: a bounded, concurrent, high-hit-rate in-process cache. This phase is about *when to reach for it* — the shapes of problem it fits beautifully, and, just as importantly, the ones where reaching for it is a mistake. Knowing the boundary is half the skill.

## The one-sentence fit test

Caffeine is the right tool when your data is **read far more than it changes, expensive to produce, and small enough to fit a hot subset in heap** — and when a *per-instance* copy is acceptable. Hold those three properties in mind; every use case below is a variation of them.

---

## Where it shines

### 1. Shielding a slow or rate-limited downstream (the FX case)
This is our running example. `fx_service` reads `GBP→INR` 5,000×/s; upstream is 40 ms and capped at ~10 calls/s. A cache turns 5,000 upstream calls/s into ~1 call per pair per refresh window. This is the archetypal use: **read-through caching** — a cache that sits in front of a datastore/API and serves hits itself, only calling the source on a miss.

### 2. Reference data / config / feature flags
**Reference data** — slowly-changing lookup data: the list of supported currency pairs, per-country fee tables, feature-flag values, permission sets. It changes maybe once an hour but is read on every request. Perfect: tiny, hot, cheap-to-reuse. Real systems cache these with a short TTL so a config change propagates within, say, 30–60 s.

### 3. Memoizing expensive pure-ish computation
**Memoization** — caching the output of a function keyed by its inputs. If `fx_service` compiles a pricing rule from a template, or derives a cryptographic key, or parses a big regex, doing it once and reusing it is a cache with the *key = inputs, value = result*. No network involved at all — the "source" is CPU time.

### 4. Absorbing read bursts & preventing stampedes
When 5,000 threads all miss on the same cold `GBP→INR` at once, you do **not** want 5,000 upstream calls. Caffeine's `LoadingCache` gives you **request coalescing** (a.k.a. stampede protection) — concurrent misses for the *same key* trigger a **single** load; everyone else waits for that one result. (We'll walk the failure this prevents in Phase 5.)

### 5. Non-blocking / refresh-ahead loading of hot keys
- **AsyncLoadingCache** — loads values asynchronously and hands back a `CompletableFuture`, so the calling thread never blocks on the 40 ms upstream call.
- **Refresh-ahead** (`refreshAfterWrite`) — proactively reloads a hot entry *in the background* as it nears staleness, so readers keep getting an instant (slightly old) value instead of one reader eating the reload latency. Great for keys you *know* stay hot, like your top 10 currency pairs.

### 6. An L1 layer in front of Redis (a "near cache")
This is the most important boundary to understand, so it gets its own section below. In short: **Caffeine as L1** (in-process, nanoseconds) in front of **Redis as L2** (shared, ~1 ms network hop) — the **near cache** / two-tier pattern.

---

## Worked example (our running example)

Customer places **order #4471**, sending £500 UK→India. `fx_service` needs `GBP→INR`.

```java
LoadingCache<String, BigDecimal> rates = Caffeine.newBuilder()
    .maximumSize(200)                     // bounded: top ~200 pairs
    .expireAfterWrite(Duration.ofSeconds(60))   // freshness: never serve >60s-old
    .refreshAfterWrite(Duration.ofSeconds(45))  // refresh-ahead hot keys at 45s
    .recordStats()
    .build(pair -> fxProvider.fetch(pair));      // CacheLoader: called only on a miss
```

- **Hit** (the common case): `rates.get("GBP:INR")` returns `105.72` from heap in ~microseconds. No upstream call.
- **Miss** (cold key or just expired): the loader `fxProvider.fetch("GBP:INR")` runs once (40 ms), the result is stored, and *concurrent* callers for `"GBP:INR"` coalesce onto that single load rather than each firing their own.
- **At 45 s**: the next read of a hot pair triggers a background refresh; readers keep getting `105.72` until the fresh value lands — no reader pays the 40 ms.
- **At 60 s** with no reads: the entry is eligible to expire, so a stale rate is never served past the freshness bound.

Concrete payoff: at 5,000 req/s across 200 pairs, upstream calls drop from ~5,000/s to roughly **200 pairs ÷ 45 s ≈ 4–5 calls/s** — comfortably under the 10/s cap, with p99 latency dominated by the microsecond hits, not the 40 ms fetch.

---

## Where it's the WRONG tool

A cache is a set of trade-offs; using Caffeine outside its fit is a classic source of production bugs.

### ✗ You need the cache *shared* across instances
Caffeine is **in-process / local** — it lives in one JVM's heap, no network hop, and each instance has its **own independent copy**. Run 20 pods and you have 20 separate caches: 20× the memory, 20 independent miss storms after a deploy, and no coordination. If you need *one* shared cache, that's a **distributed cache** — Redis or Memcached, reached over the network.

> **⚠️ Edge case, walked concretely (cross-instance staleness).**
> **Scenario:** a value changes, and other instances keep serving the old one from their local copies.
> **Example:** compliance freezes `GBP→INR` at 14:00. Pod A writes the freeze to its Caffeine and to the DB. Pods B–T still hold `105.72` in *their* Caffeine with a 60 s TTL. For up to 60 s, orders routed to B–T quote the un-frozen rate.
> **What breaks:** real money moves at a rate that was supposed to be frozen — a correctness/compliance incident, not just a stale read.
> **How it's handled:** shorten the TTL (bounds the staleness window), or add cross-instance **invalidation** via a Redis pub/sub "evict GBP:INR" broadcast, or make the freeze path bypass cache. The deeper lesson: *a local cache trades global consistency for speed* — you must design the staleness window on purpose. (Phase 5 goes deeper.)

### ✗ The data must survive restarts / be durable
Caffeine is memory-only. A deploy, crash, or `OOMKilled` wipes it instantly. It is a cache, never a **source of truth** — the authoritative datastore. Never store the only copy of anything in it.

### ✗ The dataset is far bigger than heap
A cache holds a *hot subset*. If you try to cache 50 M rows in an 8 GB heap, you'll evict constantly (thrash) or OOM. When the working set genuinely exceeds RAM, you want an external/off-heap store, not Caffeine.

### ✗ You need it as a datastore or coordinator
Distributed locks, counters, queues, leader election — that's Redis/ZooKeeper/etcd territory. Caffeine caches values; it doesn't coordinate processes.

---

## Local vs distributed — the decision at a glance

```mermaid
flowchart TD
    Start{Need to cache something} --> Q1{Must every instance<br/>see the same value<br/>instantly?}
    Q1 -->|Yes| Redis[Distributed cache<br/>Redis / Memcached]
    Q1 -->|No, per-instance is fine| Q2{Fits a hot subset<br/>in heap?}
    Q2 -->|No, dataset >> RAM| Ext[External / off-heap store]
    Q2 -->|Yes| Q3{Want the lowest<br/>possible read latency?}
    Q3 -->|Yes| Caffeine[Caffeine local cache]
    Q3 -->|Also need sharing| Near[Near cache:<br/>Caffeine L1 + Redis L2]
    Redis --> Near
```

**Narration.** The first fork is the decisive one: *do all instances need the same value at the same instant?* If yes, you fundamentally need a **distributed cache** — a local cache physically cannot guarantee that. If per-instance copies are acceptable, and the hot set fits in heap, Caffeine wins on raw speed (nanoseconds, no network). The bottom-right box, **near cache**, is the pragmatic middle: Caffeine as a nanosecond **L1** catching the vast majority of reads, backed by Redis as a shared **L2** so a miss is a ~1 ms network hop instead of a 40 ms upstream call — and Redis can broadcast invalidations to shrink the staleness window from the wrong-tool section.

---

## Check yourself
- Name two problem shapes Caffeine fits well, and one where you'd reach for Redis instead.
- In the near-cache pattern, what is Caffeine's job and what is Redis's job?
- Why does running 20 pods with local Caffeine create a staleness window that a single-node deployment doesn't?

## Coming next
**Phase 3 — Architecture & HLD:** crack the box open. The `ConcurrentHashMap` core, the read/write ring buffers, the eviction policy (Window TinyLFU) and the maintenance thread — the components and how a single `get` flows through all of them.
