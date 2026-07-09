# Edge Cases & Failure Handling (read before the edge-cases phase)

Understanding a technology's happy path is easy; understanding what happens when things go wrong is what separates someone who *uses* a tool from someone who can be *trusted with it in production*. This file defines how to teach edge cases so they stick.

## When edge cases show up

- **In every phase:** whenever a concept has a lurking failure mode or gotcha, surface it right there, briefly, as a worked example. Don't hide all the messiness until the end.
- **In the dedicated edge-cases phase (`05-edge-cases.md`):** collect them systematically and go deeper, one at a time.

## The fixed structure for each edge case

Teach every edge case with exactly these four beats, in order. Consistency helps the user build a mental checklist they can apply to any technology.

1. **Scenario** — name the situation in one line ("A consumer crashes after reading a message but before committing its offset").
2. **Concrete example** — walk it through the running example with real values. Not "a message is lost" but "order #4471's 'payment-confirmed' event was read by the fulfilment service, which then crashed before acknowledging it — so what now?"
3. **What breaks** — the observable consequence if nothing handled it (duplicate shipment? lost order? stalled queue?). Make the pain concrete.
4. **How it's handled** — the mechanism or pattern that addresses it (idempotency keys, retries with backoff, dead-letter queues, quorum writes, etc.), and any trade-off the handling introduces. Include a mermaid diagram of the failure-and-recovery flow when it clarifies.

## Diagram guidance for edge cases

A failure/recovery flow is almost always clearer as a diagram. Prefer:
- `sequenceDiagram` with a `Note` marking where the failure occurs and arrows showing the recovery path.
- `stateDiagram-v2` when the edge case is about a component getting stuck in or escaping a bad state.

Example shape:
```mermaid
sequenceDiagram
    participant P as Producer
    participant B as Broker
    participant C as Consumer
    P->>B: send order-4471 event
    B->>C: deliver event
    Note over C: crashes before commit
    C--xB: (no offset commit)
    Note over B,C: on restart, C re-reads from last commit
    B->>C: re-deliver order-4471 event
    Note over C: idempotency key prevents double-processing
```

## Which edge cases to cover

Aim for the ones a real engineer actually hits. Good hunting grounds, adapt to the technology:
- **Failure of a node/process** mid-operation (crash, restart, partial write).
- **Network problems** — partitions, timeouts, retries causing duplicates.
- **Concurrency** — two writers, race conditions, lost updates, ordering.
- **Scale/limits** — backpressure, hot partitions, memory/disk exhaustion, throttling.
- **Consistency boundaries** — stale reads, eventual consistency surprises, split brain.
- **Misconfiguration/misuse** — the common footguns specific to this technology.

Don't pad the list — 4 to 7 well-chosen, well-worked edge cases beat twenty shallow ones. Prioritize the ones that are (a) common and (b) surprising.

## Quiz emphasis

Edge-case quizzes lean on "what breaks if…" and "given this failure, what's the right handling?" scenario questions rather than recall. Still carry forward earlier material per the carry-forward rule.