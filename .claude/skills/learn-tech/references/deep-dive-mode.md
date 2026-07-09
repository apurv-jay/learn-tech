# Deep Down Mode (read when the user wants to go deep)

Deep-dive mode is what takes the user from "I can use this" to "I understand why it behaves the way it does, end to end." Enter it after the architecture phase exists, or whenever the user says "deep down", "go deeper", or "explain the internals of X".

## Goal

End-to-end internal understanding of a chosen topic: the actual mechanisms, not the surface API. After deep mode, the user should be able to reason about behavior they've never directly observed (failure modes, performance cliffs, edge cases).

## What "deep" means — cover these lenses

For the chosen topic, work through as many of these as apply:
- **Mechanism:** what literally happens step by step internally (the algorithm, the data structures, the protocol on the wire).
- **Data structures:** what it stores, how, and why that structure was chosen over alternatives.
- **The full path:** trace one operation end-to-end — from the moment a request/message enters to the moment it's durably done — naming each component it touches.
- **Failure modes:** what happens when a node dies, a network partitions, disk fills, a consumer lags, etc. How does the system detect, recover, or degrade?
- **Trade-offs:** the CAP/consistency/latency/throughput/cost choices baked in. What did the designers sacrifice and why?
- **Tuning knobs:** the real config that changes behavior, and what each one trades against.
- **Comparisons (only within the same tech's space):** how its internal approach differs from an alternative mechanism — to sharpen understanding, not to start teaching the other tech.

## How to deliver deep mode without overwhelming

- Go **one subsystem at a time.** Don't dump all internals at once. E.g. for a database: storage engine → write path → read path → replication → recovery. Quiz between the heavy ones.
- Trace a **concrete operation** through the internals using the running example from earlier phases.
- Use a **sequence diagram** for any multi-step internal flow.
- Always connect a mechanism back to a *why*: "it does X this way because otherwise Y would happen."
- Write deep content into `06-deep-dive.md` (and `07-...`, `08-...` for additional deep subsystems). Keep the deep files separate from the foundational phase files so the user can see the progression.

## Deep-mode quizzes

Deep-mode quizzes lean harder on "what breaks if…" and "predict the behavior" questions rather than recall. Still carry forward earlier material. Still 4-6 MCQs.

## Exit / mastery check

After the deep subsystems are covered, offer a final cumulative quiz (8-10 MCQs spanning all phases) and update `progress.md` to mark the technology as "deep understanding achieved", noting any remaining weak spots the user might want to revisit.