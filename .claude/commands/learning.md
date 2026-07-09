---
description: Start or continue a phase-wise, from-scratch-to-internals learning session for a backend technology using the learn-tech skill.
argument-hint: [technology or command, e.g. "kafka", "next phase", "quiz me", "deep down on X"]
---

Use the `learn-tech` skill to handle this learning request: $ARGUMENTS

Follow the learn-tech skill's rules exactly — one technology per folder under
`learning/`, strict phase order (why it exists → use cases → architecture/HLD →
where & how used → deep dive), MCQ checkpoints between phases with carry-forward
questions, and progress tracking in progress.md.

If $ARGUMENTS is empty, ask which technology I want to learn (or whether I want to
continue an existing one from progress.md).