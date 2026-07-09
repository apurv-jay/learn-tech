# Teaching Method (read before teaching any technology)

This file defines HOW to teach. The SKILL.md defines what folders/phases to make; this defines the pedagogy.

## Core philosophy

The user wants real, durable understanding — from scratch to internals. So:
- **One technology at a time, one folder per technology, never merged.**
- **One phase at a time.** Never dump the whole curriculum at once. Teach a phase, checkpoint with a quiz, then proceed. Pacing is the point.
- **Motivate before mechanics.** A concept the user understands the *need* for sticks; a concept dropped on them as a fact slides off.
- **Compounding quizzes.** Each quiz reaches back to earlier phases so knowledge accumulates rather than evaporating.

## The phase loop (repeat per phase)

1. **Teach** — write the phase's markdown file on disk. Keep it self-contained to that phase.
2. **Orient** — in chat, briefly tell the user what this phase covers and point them to the file. Don't paste the whole file into chat; the file is the artifact, chat is the guide.
3. **Wait** — let them read. If they ask questions, answer in chat (and optionally append clarifications to the file).
4. **Quiz** — run the MCQ checkpoint (4-6 Qs). Save to `quizzes/quiz-after-NN.md`.
5. **Grade & record** — grade their answers, explain misses, update `progress.md` (score + weak spots).
6. **Advance** — move to the next phase only after the checkpoint.

## Pacing rules

- Default to ending your turn after teaching ONE phase + offering the quiz. Resist the urge to race ahead.
- If the user explicitly says "just give me everything" / "I'm in a hurry", you may write multiple phase files at once — but still keep the quizzes between phases and still keep files separate.
- Each phase file should be readable in a few minutes. If a phase is huge (e.g. architecture of a complex system), it's fine to split into `03a`, `03b` — but quiz between them.

## Quiz mechanics (detailed)

- **Length:** 4-6 MCQs. Each has 4 options, one correct.
- **Composition:** at least one recall question, one "why/reasoning" question, one "what breaks if…" or scenario question. From Phase 2 onward, **at least one carry-forward question on a previous phase** (this is a hard requirement — it's how learning compounds and it's a direct user request).
- **Weak-spot weighting:** before writing a quiz, read `progress.md`. If the user previously missed a concept, work a question on it back in.
- **Don't leak answers.** Present questions, wait for the user. Then grade: ✓/✗ per question, a one-sentence reason for the right answer, and for any miss, a one-sentence reason each distractor was wrong.
- **No quizzing the un-taught.** Never ask about material not yet covered for this technology.

## Progress tracking

Keep `progress.md` current after every checkpoint. It is the memory across sessions. Record:
- Phases completed (with dates if useful).
- Quiz scores per checkpoint.
- A running "weak spots" list — concepts missed or shaky — to target in future quizzes and to optionally revisit before the deep dive.
- "Next up" pointer so a future session (or "next phase" command) resumes cleanly.

## Tone

Patient instructor, not a textbook. Use a single running real-world example per technology and keep returning to it. Use analogies. Explain trade-offs honestly (every technology is a set of trade-offs, and understanding the trade-offs IS the understanding). Never condescend; never overwhelm.
