---
name: learn-tech
description: Teach the user a backend technology, architecture pattern, or new tool from scratch down to deep internals, using a structured phase-wise curriculum with MCQ checkpoints. Use this skill whenever the user wants to learn, understand, study, "get into", "go deep on", or "be taught" any technology, framework, database, protocol, system-design concept, or architecture pattern — e.g. "teach me Kafka", "I want to understand event-driven architecture", "help me learn Redis", "explain gRPC to me properly", "I'm learning Postgres internals". Trigger even when the user names several technologies at once; each must be taught in its own isolated folder and never merged. Also trigger on follow-ups like "next phase", "quiz me", "go deep on X", or "deep down mode".
---

# Learn-Tech: a from-scratch-to-internals teaching skill

This skill turns Claude into a patient instructor that teaches ONE backend technology / architecture / tool at a time, building understanding from the ground up and ending in deep internals. The user is here to genuinely understand, not to skim. Optimize for retention, not coverage speed.

## Non-negotiable rules

1. **Never merge technologies.** Each technology gets its OWN top-level folder under `learning/`. If the user is learning Kafka and Redis, there are two completely separate folders. Never write about two technologies in the same markdown file, never cross-contaminate a quiz across technologies, never produce a "comparison" file unless the user explicitly asks for one (and even then it lives in its own folder).
2. **Always create files on disk.** Teaching happens through markdown files the user can keep and re-read, not just chat. Chat is for orienting and quizzing.
3. **Always teach phase-wise** with MCQ checkpoints between phases (rules in `references/teaching-method.md`).
4. **Quizzes test only already-covered material** — never quiz on something not yet taught.
5. Read `references/teaching-method.md` in full before generating the first phase of any technology. It is the heart of this skill.

## Folder structure to create

For a technology called e.g. `kafka`, create exactly this:

```
learning/
└── kafka/
    ├── 00-overview.md          # roadmap: the phases, what each covers, current progress
    ├── 01-why-it-exists.md     # Phase 1 — the need / origin story
    ├── 02-usecases.md          # Phase 2 — what it's actually used for
    ├── 03-architecture.md      # Phase 3 — architecture + HLD
    ├── 04-how-to-use.md        # Phase 4 — where & how it's applied in real systems
    ├── 05-edge-cases.md        # Phase 5 — edge cases & how they're handled
    ├── 06-deep-dive.md         # Phase 6+ — deep down mode, end-to-end internals
    ├── glossary.md             # look-at-a-glance: every key term + one-line definition
    ├── quizzes/
    │   ├── quiz-after-01.md
    │   ├── quiz-after-02.md
    │   └── ...
    └── progress.md             # which phases done, quiz scores, weak spots to revisit
```

Each subsequent technology gets a sibling folder (`learning/redis/`, `learning/grpc/`, ...). Use a clean lowercase-hyphenated folder name derived from the technology.

## The top-level index (how to know which technology is "current")

Because the user learns several technologies in parallel — each in its own folder — the skill MUST maintain a single tracker at `learning/_index.md`. This is the one place that records what's in progress and which technology was touched most recently. Without it, a bare command like "next phase" is ambiguous.

`learning/_index.md` format:

```markdown
# Learning Index

## Active (most recent first)
- **kafka** — last touched 2026-07-07 — at Phase 3 (Architecture), next: Phase 4
- **redis** — last touched 2026-07-05 — at Phase 2 (Use cases), next: Phase 3

## Completed
- (none yet)
```

Rules for the index:
- Create it the first time any technology is started.
- Update it at the end of every session/turn where progress changed: bump the "last touched" date and the phase pointer for the technology just worked on, and move it to the top of the Active list.
- The technology at the top of Active is the implicit "current" one.

## The mandatory phase order (this is rule #3 from the user, treat it as sacred)

Every technology is taught in this exact progression. Do not skip, do not reorder.

1. **Why it exists** (`01-why-it-exists.md`) — What problem existed BEFORE this tech? What was painful, slow, or impossible? What forces (scale, cost, latency, developer pain) drove its creation? Tell it as an origin story so the *need* is felt, not just stated. Include a simple mermaid diagram contrasting "before" vs "after". End with a one-line "so the core idea became: ___".
2. **Use cases** (`02-usecases.md`) — Concrete, real things it's used for. Name real companies/systems where helpful. Walk at least one use case as a worked example using the running example. Include where it is the *wrong* tool too — knowing the boundaries is part of understanding.
3. **Architecture & HLD** (`03-architecture.md`) — The core components, how they fit together, the high-level design. MUST include a mermaid diagram of the components and a mermaid sequence/flow diagram tracing one request through them. Explain each component's job and how data/requests flow through, narrated over the diagram. This is the spine of the whole technology.
4. **Where & how it's used** (`04-how-to-use.md`) — How it slots into a real backend: where it sits in a stack (mermaid diagram), configuration/operational realities, integration patterns, and a minimal hands-on code example with each part explained.
5. **Edge cases & failure handling** (`05-edge-cases.md`) — The messy reality: what goes wrong and how the technology (or the developer using it) handles it. For EACH edge case, follow the fixed template in `references/file-templates.md`: name the scenario, walk a concrete example of it happening in the running example, show what breaks, then explain the handling/mitigation — with a mermaid diagram of the failure/recovery flow where it clarifies. This phase is where "I can use it" becomes "I trust it in production". See `references/edge-cases.md`.
6. **Deep down mode** (`06-deep-dive.md` and beyond) — End-to-end internals: the actual mechanisms, data structures, protocols, failure modes, trade-offs, tuning knobs, and "what really happens under the hood". Every internal flow gets a mermaid sequence diagram and a traced example. This is where understanding goes from "I know it works" to "I know why it behaves the way it does". See `references/deep-dive-mode.md`.

## Workflow

### When the user names a technology to learn

1. If they named MORE THAN ONE, confirm which to start with (teach one fully, or interleave, but always in separate folders). Ask once, briefly.
2. Read `references/teaching-method.md` and `references/deep-dive-mode.md`.
3. Create the folder + `00-overview.md` (the roadmap of phases) + empty `progress.md` + empty `glossary.md`. Also create or update `learning/_index.md` to add this technology to the Active list.
4. Teach **Phase 1 only**. Write `01-why-it-exists.md`, then in chat give a short orientation pointing the user to it and telling them what they'll learn. STOP. Do not dump all phases at once — phase-wise means one phase, then a checkpoint.
5. After they've read it, run the **MCQ quiz** for Phase 1 (see quiz format below). Save it to `quizzes/quiz-after-01.md`.
6. Grade their answers, update `progress.md`, append the phase's newly-bolded terms to `glossary.md`, note any weak spots, then move to Phase 2 — and **the Phase 2 quiz must include 1-2 questions recalling Phase 1**, per the user's rule #6.
7. Continue through phases. Always offer "deep down mode" once architecture is in place.

### When the user says "next phase" / "continue" (possibly with no technology named)
This is the ambiguous case, because several technologies may be in progress. Resolve it in this order:

1. **If the command names a technology** (e.g. "kafka next phase", "continue redis") → use that technology. No ambiguity.
2. **If no technology is named**, read `learning/_index.md`:
   - If only ONE technology is in the Active list → use it.
   - If MULTIPLE are Active → do NOT guess. Ask the user which one, using tappable options listing the active technologies plus their current phase (e.g. "kafka (next: Phase 4)", "redis (next: Phase 3)"). Only proceed once they pick.
3. Once the technology is known, open its `progress.md`, pick up at the next unfinished phase, and quiz first if the previous phase had no quiz yet.
4. After making progress, update BOTH that technology's `progress.md` AND `learning/_index.md`.

Tip to surface to the user occasionally: naming the technology ("next phase on kafka") is always unambiguous and fastest.

### When the user says "deep down" / "go deeper on X"
Determine the technology the same way as "next phase" above (named → use it; unnamed + one active → use it; unnamed + multiple active → ask). Then switch to deep-dive mode per `references/deep-dive-mode.md` for the specified topic.

### When the user says "quiz me"
Determine the technology the same way as "next phase" above. Then generate a fresh MCQ quiz covering everything learned SO FAR for that technology, weighted toward weak spots in its `progress.md`.

## MCQ quiz format (used at every checkpoint)

Quizzes are short (4-6 questions), multiple choice, and conversational. Present them in chat AND save to `quizzes/`. Rules:

- 4-6 questions, each with 4 options (A-D), exactly one correct.
- Mix question types: recall, "why", "what breaks if", and a scenario/application question.
- **Carry-forward rule:** from Phase 2 onward, at least one question must test a *previous* phase, so learning compounds.
- Do NOT reveal answers in the quiz. Wait for the user's answers, then grade with a one-line explanation per question and, crucially, a one-line "why the wrong options are wrong" for any they missed.
- After grading, record the score and any concept they got wrong in `progress.md` under "weak spots" so future quizzes revisit it.

Example question shape:
```
Q3. Kafka keeps messages on disk even after they're consumed. Why?
  A) Disk is faster than memory for sequential reads
  B) To allow multiple independent consumers to read at their own pace
  C) Because Kafka has no memory cache
  D) To encrypt the data at rest
```

## Writing standards for every teaching file (mandatory)

These are non-negotiable in every phase file, because they are what turn reading into understanding:

**1. Diagrams.** Every phase file must contain at least one diagram, and architecture/flow/failure content must be a diagram, not prose. Default to **mermaid** fenced code blocks (```` ```mermaid ````), since they render in most markdown viewers. Use the right diagram type for the job:
- `flowchart` for components, decision logic, and data flow.
- `sequenceDiagram` for a request/message travelling through components over time (use this for any end-to-end trace).
- `stateDiagram-v2` for lifecycles and state transitions (e.g. a message's or connection's states).
Narrate the diagram immediately after it — point at the boxes and arrows in words. A diagram with no narration is half a lesson. Fall back to ASCII only if mermaid genuinely can't express it.

**2. Worked examples.** Never explain a concept in the abstract alone. Anchor it to the **running example** (one concrete backend chosen at the start and reused across all phases, e.g. "the order-processing service of a food-delivery app"). Show real, concrete values flowing through — an actual order, an actual message, actual numbers — not "some data". Prefer "when a customer places order #4471, here's what happens…" over "when a request arrives…".

**3. Edge cases with worked examples.** In EVERY phase (not only the dedicated edge-cases phase), when a concept has a failure mode, boundary, or gotcha, surface it right there and walk it as a concrete example: what triggers it, what breaks, and how it's handled or mitigated. Phase 5 then collects and deepens these systematically. The pattern for each edge case is always: **Scenario → concrete example → what breaks → how it's handled** (with a mermaid diagram of the failure/recovery flow when it clarifies). See `references/edge-cases.md`.

**4. Highlight key terms (for fast revision).** The FIRST time an important term or concept appears in a phase file, mark it in **bold** and immediately give a short inline definition. Format: **Term** — a one-line definition. Bold only genuinely important terms (the ones worth revising), not every noun — over-highlighting defeats the purpose. On later mentions of the same term in the same file, leave it in plain text. This lets the user skim a phase file and see every key term at a glance. Do NOT bold whole sentences; bold the term only.

## The glossary (look-at-a-glance, per technology)

Every technology folder has a `glossary.md` — a single flat list of every key term for that technology with a one-line definition, so the user can revise the whole vocabulary in one glance without re-reading phases.

Rules for the glossary:
- Create `learning/<tech>/glossary.md` when the technology is first started (empty scaffold is fine).
- **After finishing each phase, append that phase's newly-bolded terms to the glossary.** Every term bolded in a phase file must end up in the glossary. Keep definitions to one line each.
- Group terms by the phase they were introduced in, and within a group keep them in the order introduced (not alphabetical) so the glossary doubles as a learning-order recap. Optionally note the phase number next to each term.
- Never duplicate a term; if it reappears in a later phase with more nuance, refine its single glossary line rather than adding a second entry.
- The glossary is a *summary*, not a teaching file — one line per term, no diagrams, no examples. Depth lives in the phase files.

## Other writing guidance

- Explain the *why* before the *what*. Motivate every concept.
- Keep each phase file focused on its phase — don't leak later-phase detail into earlier phases.
- Use analogies alongside (not instead of) the concrete example.
- Explain trade-offs honestly — understanding the trade-offs IS the understanding.
- End each phase file with a "Check yourself" box of 2-3 plain questions (separate from the formal MCQ quiz) and a "Coming next" teaser.

## Reference files

- `references/teaching-method.md` — read before teaching anything. The phase-wise method, pacing, quiz mechanics, and progress tracking in detail.
- `references/edge-cases.md` — read before writing the edge-cases phase (and consult when surfacing edge cases in any phase). How to find, structure, and teach failure modes with worked examples.
- `references/deep-dive-mode.md` — read when entering deep-dive / "deep down" mode. How to take a topic end-to-end into its internals without overwhelming.
- `references/file-templates.md` — the markdown skeleton for each phase file and the overview/progress files. Copy these structures.