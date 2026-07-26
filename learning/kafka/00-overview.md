# Learning Kafka — Roadmap

A running example we'll use throughout: **the order-processing backend of a food-delivery app** we'll call **"Swiggo"**. Whenever a customer taps "Place order", an order event flows through the system: payment, restaurant notification, delivery-partner assignment, analytics, notifications. Every phase reuses Swiggo with real values (real orders like order #4471, real messages, real numbers).

## Phases
1. Why Kafka exists — the problem before it
2. Use cases — where it shines (and where it doesn't)
3. Architecture & HLD — the components and how they fit
4. Where & how it's used — slotting it into a real stack
5. Edge cases & failure handling — what goes wrong and how it's handled
6. Deep down mode — end-to-end internals

## Progress
See progress.md. Currently: Phase 1 written, awaiting quiz-after-01.

## Revision aids
- `glossary.md` — every key term with a one-line definition, at a glance.
- Key terms are **bolded** in each phase file the first time they appear.
