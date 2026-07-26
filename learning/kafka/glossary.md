# Glossary — Kafka

> Look-at-a-glance: every key term with a one-line definition. Grouped by the phase that introduced it, in learning order. For depth, see the phase files.

## Phase 1 — Why it exists
- **Point-to-point integration** — every producer of data wired directly to every consumer, giving an N×M tangle of brittle connections.
- **Coupling** — when a change in one service forces changes in another because they're wired directly together.
- **Backpressure** — a fast producer overwhelming a slower consumer that can't keep up.
- **Synchronous call** — caller waits (blocks) for the callee to finish before continuing; failure of the callee fails the caller.
- **Message broker** — a middleman service that accepts messages from producers and holds them for consumers, decoupling the two.
- **Publish/subscribe (pub/sub)** — a pattern where producers publish messages to a named channel and any number of consumers subscribe independently.
- **Event log** — an append-only, ordered, replayable record of events kept on disk; Kafka's core abstraction.
- **Producer** — anything that writes/sends events into Kafka.
- **Consumer** — anything that reads events out of Kafka.
- **Replay** — the ability for a consumer to re-read past events because they're retained on disk, not deleted on delivery.

## Phase 2 — Use cases

## Phase 3 — Architecture & HLD

## Phase 4 — Where & how used

## Phase 5 — Edge cases

## Phase 6 — Deep dive
