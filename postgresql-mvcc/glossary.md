# Glossary — PostgreSQL MVCC

> Look-at-a-glance: every key term with a one-line definition. Grouped by the phase that
> introduced it, in learning order. For depth, see the phase files.

## Phase 1 — Why it exists
- **Multiversion Concurrency Control (MVCC)** — keep multiple versions of each row and give every transaction a consistent snapshot, so readers never block writers and writers never block readers.
- **Two-phase locking (2PL)** — the classic lock-based concurrency scheme: readers take shared locks, writers take exclusive locks.
- **Shared (read) lock** — a lock allowing concurrent reads but blocking writes on the same row.
- **Exclusive (write) lock** — a lock for writing that blocks all other access to the same row.
- **Overwriting in place** — destroying the old row value to store the new one; the root cause of read/write conflicts that MVCC avoids.
- **Consistent snapshot** — the point-in-time view of the data a transaction is entitled to read.
- **VACUUM** — PostgreSQL's background process that reclaims space from old row versions once no transaction could still need them.

## Phase 2 — Use cases
- **Mixed workload** — short writes and long reads hitting the same data concurrently; MVCC's headline win.
- **Repeatable Read** — isolation level where every statement in a transaction sees the same snapshot taken at transaction start.
- **Point-in-time / snapshot read** — reading the database as it looked at a fixed instant, without freezing writes.
- **Write conflict** — two transactions updating the same row; the second blocks or aborts with a serialization failure.
- **Serialization failure** — an error (`could not serialize access due to concurrent update`) forcing the app to retry a transaction.
- **Dead tuple** — an old row version no live transaction can see anymore; must be reclaimed by VACUUM.
- **Bloat** — a table/index growing far larger on disk than its live data because dead tuples accumulate.
- **Long-running transaction** — an open transaction that pins the cleanup cutoff, blocking VACUUM database-wide.
