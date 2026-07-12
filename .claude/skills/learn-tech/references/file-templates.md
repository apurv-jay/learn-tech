# File Templates (copy these structures)

Use these skeletons when creating files. Replace `<TECH>` and bracketed parts. Keep each phase file scoped to its own phase. Every phase file MUST contain at least one mermaid diagram and anchor concepts to the running example with concrete values.

## 00-overview.md

```markdown
# Learning <TECH> — Roadmap

A running example we'll use throughout: [pick one concrete backend, e.g. "the order-processing service of a food-delivery app"]. Every phase reuses it with real values (real orders, real messages, real numbers).

## Phases
1. Why <TECH> exists — the problem before it
2. Use cases — where it shines (and where it doesn't)
3. Architecture & HLD — the components and how they fit
4. Where & how it's used — slotting it into a real stack
5. Edge cases & failure handling — what goes wrong and how it's handled
6. Deep down mode — end-to-end internals

## Progress
See progress.md. Currently: Phase 1 not started.

## Revision aids
- `glossary.md` — every key term with a one-line definition, at a glance.
- Key terms are **bolded** in each phase file the first time they appear.
```

## 01-why-it-exists.md

```markdown
# Phase 1 — Why <TECH> Exists

## The world before <TECH>
[Describe the painful status quo. What did people do instead? What hurt — scale, latency, cost, developer pain, impossibility?]

## Before vs after
```mermaid
flowchart LR
    subgraph Before["Before <TECH>"]
        A[the painful old approach]
    end
    subgraph After["With <TECH>"]
        B[the new approach]
    end
    A -->|what changed| B
```
[Narrate the diagram: what specifically got better.]

## The forces that pushed for something new
[The specific pressures that made the old way unsustainable.]

## The core idea that emerged
So the central idea became: **[one crisp sentence].**

## Check yourself
- In one sentence, what problem does <TECH> solve?
- What would you go back to using if <TECH> didn't exist, and why is that worse?

## Coming next
Phase 2: the concrete things <TECH> is actually used for.
```

## 02-usecases.md

```markdown
# Phase 2 — Use Cases for <TECH>

## Where it shines
- [Use case 1 — concrete, with a real-world example/company]
- [Use case 2 ...]

## Worked example (our running example)
[Walk ONE use case through the running example with real values — e.g. "when customer places order #4471, <TECH> is used to ..."]

## Where it's the WRONG tool
[Honest boundaries — when NOT to reach for it, with a quick example of misuse.]

## Check yourself
- Name two problems <TECH> is a great fit for and one it isn't.

## Coming next
Phase 3: how <TECH> is built — its architecture.
```

## 03-architecture.md

```markdown
# Phase 3 — Architecture & High-Level Design

## The big picture
```mermaid
flowchart TB
    Client -->|request| ComponentA
    ComponentA --> ComponentB
    ComponentB --> Storage[(Storage)]
```
[Narrate: what each box is and why it exists.]

## The components
- **[Component A]** — its job, why it exists.
- **[Component B]** — ...

## Tracing one request end-to-end
```mermaid
sequenceDiagram
    participant C as Client
    participant A as ComponentA
    participant S as Storage
    C->>A: place order #4471
    A->>S: persist
    S-->>A: ack
    A-->>C: confirmed
```
[Narrate the sequence using the running example's real values.]

## Design decisions worth noticing
[Key HLD choices and what they buy — and what they cost.]

## Check yourself
- Draw the architecture from memory. What does each box do?

## Coming next
Phase 4: how this slots into a real backend stack.
```

## 04-how-to-use.md

```markdown
# Phase 4 — Where & How <TECH> Is Used

## Where it sits in a stack
```mermaid
flowchart LR
    App[App servers] --> Tech[<TECH>]
    Tech --> DB[(Database)]
```
[Narrate its position relative to app servers, DBs, clients.]

## Integration patterns
[Common ways teams wire it in.]

## A minimal hands-on example
[Smallest realistic config/code snippet + what each part does, tied to the running example.]

## Operational realities
[What you actually have to think about in production.]

## Check yourself
- Where would <TECH> sit in our running example, and how would the app talk to it?

## Coming next
Phase 5: the edge cases — what goes wrong and how it's handled.
```

## 05-edge-cases.md

```markdown
# Phase 5 — Edge Cases & Failure Handling

> Each edge case follows: Scenario → concrete example → what breaks → how it's handled.

## Edge case 1: [name the scenario]
**Scenario.** [one line]

**Concrete example.** [walk it through the running example with real values]

**What breaks.** [the observable consequence if unhandled]

**How it's handled.**
```mermaid
sequenceDiagram
    participant P as Producer
    participant B as Broker
    participant C as Consumer
    P->>B: order-4471 event
    B->>C: deliver
    Note over C: crashes before ack
    B->>C: re-deliver on restart
    Note over C: idempotency prevents duplicate
```
[Explain the mechanism and its trade-off.]

## Edge case 2: [name]
[same four beats]

[Cover 4-7 well-chosen edge cases. See references/edge-cases.md.]

## Check yourself
- For edge case 1, what would go wrong without the handling, and what's the cost of the handling?

## Coming next
Phase 6: deep down mode — the internals.
```

## 06-deep-dive.md

```markdown
# Phase 6 — Deep Down Mode: <TECH> Internals

> One subsystem at a time. We trace real operations through the machinery.

## Subsystem: [e.g. the write path]
[Mechanism, data structures, end-to-end trace, failure modes, trade-offs, tuning knobs.]

```mermaid
sequenceDiagram
    participant C as Client
    participant M as Memtable/Buffer
    participant L as Log
    participant D as Disk
    C->>L: append (durability)
    C->>M: write in-memory
    M->>D: flush when threshold hit
```
[Trace one real operation from the running example through this.]

## Why it behaves this way
[Connect mechanism back to observable behavior.]

## Check yourself
- What happens internally when [operation]? What breaks if [failure]?
```

## progress.md

```markdown
# Progress — <TECH>

## Phases
- [ ] 1. Why it exists
- [ ] 2. Use cases
- [ ] 3. Architecture & HLD
- [ ] 4. Where & how used
- [ ] 5. Edge cases & failure handling
- [ ] 6. Deep dive

## Quiz scores
| Checkpoint | Score | Date |
|------------|-------|------|

## Weak spots to revisit
- (none yet)

## Next up
- Phase 1.
```

## glossary.md

```markdown
# Glossary — <TECH>

> Look-at-a-glance: every key term with a one-line definition. Grouped by the phase that introduced it, in learning order. For depth, see the phase files.

## Phase 1 — Why it exists
- **[Term]** — one-line definition.

## Phase 2 — Use cases
- **[Term]** — one-line definition.

## Phase 3 — Architecture & HLD
- **[Term]** — one-line definition.

## Phase 4 — Where & how used
- **[Term]** — one-line definition.

## Phase 5 — Edge cases
- **[Term]** — one-line definition.

## Phase 6 — Deep dive
- **[Term]** — one-line definition.
```

## quizzes/quiz-after-NN.md

```markdown
# Quiz after Phase NN — <TECH>

(From Phase 2 onward, include >=1 carry-forward question on an earlier phase.)

Q1. ...
  A) ...
  B) ...
  C) ...
  D) ...

[4-6 questions total. Do not include answers here until after grading.]

---
## Answer key & grading notes (fill after the user answers)
```