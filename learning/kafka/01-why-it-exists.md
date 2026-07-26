# Phase 1 — Why Kafka Exists

> Running example: **Swiggo**, a food-delivery backend. Keep it in mind — we'll trace a real order (#4471) through it in every phase.

## The world before Kafka

Imagine Swiggo in its early days. A customer places order #4471. That single event needs to reach a *lot* of places:

- the **Payment** service (charge the card),
- the **Restaurant** service (print the ticket in the kitchen),
- the **Delivery** service (find a nearby rider),
- the **Notifications** service (send "Order confirmed!" push),
- the **Analytics** / data-warehouse team (dashboards, ML models),
- the **Fraud** service (is this card stolen?).

In the beginning, the Orders service just *called each one directly*. A **synchronous call** — the caller waits for the callee to finish before moving on. So placing an order looked like this:

```
Orders → Payment (wait) → Restaurant (wait) → Delivery (wait) → Notifications (wait) → Analytics (wait) ...
```

This works with 3 services. It becomes a nightmare as you grow. Here's why.

### Pain 1 — The N×M integration tangle
Every service that *produces* data ends up wired directly to every service that *consumes* it. This is **point-to-point integration** — direct producer-to-consumer wiring. With 6 producers and 6 consumers you can head toward ~36 bespoke connections, each with its own retry logic, data format, and failure handling. Add a new consumer (say, a "loyalty points" service) and you must go edit the Orders service, the Payments service, and every other producer to also call it. This is **coupling** — a change in one place forces changes in another.

### Pain 2 — One slow/broken consumer breaks the producer
Because the calls are synchronous, if the Analytics service is slow or down, the customer's order *hangs or fails* — even though analytics has nothing to do with whether the order succeeds. A non-critical consumer can take down the critical path.

### Pain 3 — Backpressure
On a Friday night, orders spike 10×. The Notifications service can't send pushes fast enough. **Backpressure** — a fast producer overwhelming a slower consumer — causes dropped messages, timeouts, and cascading failures. There's no buffer to absorb the burst.

### Pain 4 — No replay, no history
Suppose the Fraud team ships a new model and wants to re-score *last week's* orders. Too bad — those order events were fired off as fleeting function calls and are gone. There's no durable record to re-read. The same problem hits you when a consumer crashes mid-processing: the message that was "in flight" simply vanishes.

People tried patching this with older **message brokers** (a middleman that holds messages for consumers) like RabbitMQ or ActiveMQ. Those helped with decoupling, but classic brokers typically *delete a message once it's delivered* and struggled at the enormous, always-on data volumes companies like LinkedIn were hitting (LinkedIn built Kafka in 2010). What was missing was something that could act like a **durable, replayable log of everything that happened**, at massive scale, that many independent consumers could read at their own pace.

## Before vs after

```mermaid
flowchart LR
    subgraph Before["Before Kafka — point-to-point tangle"]
        O1[Orders] --> P1[Payment]
        O1 --> R1[Restaurant]
        O1 --> D1[Delivery]
        O1 --> N1[Notifications]
        O1 --> A1[Analytics]
        Pay1[Payments] --> A1
        Pay1 --> N1
    end
    subgraph After["With Kafka — a shared log in the middle"]
        O2[Orders] -->|publish| K[(Kafka<br/>orders log)]
        Pay2[Payments] -->|publish| K
        K -->|subscribe| P2[Payment]
        K -->|subscribe| R2[Restaurant]
        K -->|subscribe| D2[Delivery]
        K -->|subscribe| N2[Notifications]
        K -->|subscribe| A2[Analytics]
    end
```

**Narrating the diagram:** On the left, every producer draws its own line to every consumer — the tangle grows quadratically and each line is a thing that can break. On the right, producers just **publish** (write) events into Kafka *once*, and any number of consumers **subscribe** (read) independently. To add a loyalty service you just point it at the log — *no producer changes at all*. Producers no longer know or care who's listening. This is the shift from point-to-point to **publish/subscribe (pub/sub)** — producers write to a named channel, and any number of consumers read it independently.

## What Kafka actually is (the mental model)

Kafka's core trick is deceptively simple: it's a **event log** — an append-only, ordered, durable record of events kept **on disk** and retained even after being read. Think of it as an ever-growing notebook. **Producers** (anything that writes events) append new lines to the end. **Consumers** (anything that reads events) each keep their own bookmark and read forward at their own speed. Nothing is erased when read.

That one design choice — *keep the log on disk and let readers track their own position* — is what buys all four fixes at once:

| Old pain | How the log fixes it |
|---|---|
| N×M tangle | Producers write once to the log; consumers read independently → pub/sub decoupling |
| Slow consumer breaks producer | Producer just appends and moves on; it never waits for consumers |
| Backpressure on spikes | The log *is* the buffer — it absorbs the Friday-night burst on disk |
| No history / lost messages | Events are retained; a consumer can **replay** — re-read past events any time |

> **Edge case, surfaced early — the "who deletes the log?" gotcha.** If nothing is ever removed, won't the disk fill up? **Scenario:** Swiggo writes millions of order events a day. **What breaks (if naive):** infinite disk growth. **How it's handled:** Kafka keeps events for a configured **retention** window (e.g. 7 days) or size cap, then deletes the oldest — independent of whether anyone consumed them. So "durable + replayable" means "for a while", not "forever". We'll go deep on retention in later phases; note it now so the "keep everything on disk" idea doesn't feel magical.

## The forces that pushed for something new

- **Scale:** LinkedIn (and later everyone) needed to move *billions* of events/day between hundreds of services — far beyond what per-pair connections or delete-on-read brokers could sustain.
- **Decoupling:** teams wanted to add/remove consumers without coordinating with producers.
- **Durability + replay:** analytics, ML, and audit needs demanded that the same stream of events be re-readable, not consumed once and gone.
- **One pipe for both real-time and batch:** the same event log could feed a live dashboard *and* the nightly warehouse load, instead of maintaining two separate pipelines.

## The core idea that emerged

So the central idea became: **treat every event as an immutable record appended to a durable, ordered, replayable log that many independent consumers can read at their own pace — decoupling who produces data from who uses it.**

## Check yourself
- In one sentence, what problem does Kafka solve?
- Why does keeping messages *on disk after they're read* matter — what does it enable that a delete-on-delivery broker can't?
- If the Analytics service goes down for an hour, why doesn't that break a customer placing an order in the Kafka world (but did in the old world)?

## Coming next
Phase 2: the concrete things Kafka is actually used for in real companies — and, importantly, where it's the *wrong* tool.
