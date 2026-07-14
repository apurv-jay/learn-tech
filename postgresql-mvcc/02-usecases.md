# Phase 2 — Use Cases for MVCC

Phase 1 gave us the *idea*: never overwrite in place, keep versions, hand each transaction
a consistent snapshot. This phase is about **when that idea pays off** — the concrete
situations where MVCC is a huge win — and, just as important, **where it quietly hurts you**.
Knowing the boundaries is part of understanding the tool.

We keep using the same running example: **the `accounts` table of a remittance app**, with
Alice (**#4471**, balance **₹10,000**), transfers debiting accounts, balance refreshes, and a
month-end `SUM(balance)` report.

---

## Where MVCC shines

### 1. Mixed workloads: short writes + long reads on the same data
This is the headline use case — the exact pain from Phase 1.

- **Concrete:** finance's 40-second `SELECT SUM(balance)` runs *while* thousands of transfers
  commit. Under MVCC the report reads its snapshot; the transfers write new versions. Nobody
  blocks. Analytics-on-live-OLTP becomes possible without a read replica.
- Real systems: any PostgreSQL-backed app doing reporting/dashboards directly on the primary.

### 2. Consistent point-in-time reads (a "snapshot" for free)
A transaction that needs a **stable view** across many statements gets it automatically.

- **Repeatable Read** — a PostgreSQL isolation level where every statement in the transaction
  sees the *same* snapshot taken at the transaction's start, so re-reading a row gives the
  same answer even if others committed changes in between.
- **Concrete:** the month-end report reads `accounts`, then reads `transactions`, then reads
  `accounts` again to cross-check. All three see the database as it looked at report start —
  the totals reconcile even though money moved during the run.

### 3. High-concurrency OLTP (many users, mostly non-conflicting rows)
When thousands of users each touch *their own* rows, MVCC lets them all proceed in parallel.

- **Concrete:** Alice edits #4471, Bob edits #4472, Carol edits #4473 — different rows, zero
  contention, all commit simultaneously. Reads of any account never wait on these writes.

### 4. Non-blocking backups and online schema reads
Logical backups (`pg_dump`) run inside a single snapshot, capturing a consistent copy of the
whole database **without freezing writes**.

- **Concrete:** you `pg_dump` the remittance DB at 2 AM while night-shift transfers keep
  committing. The dump is internally consistent as of its start; users never notice.

### 5. Optimistic workflows / read-heavy apps
Because readers never take row locks, read-dominated workloads scale beautifully — the
common "read your dashboard 100× for every 1 write" pattern.

---

## Worked example: one use case end-to-end

**Use case: analytics-on-live-data (mixed workload).**

Timeline at 23:59 on month-end. Real values, real ordering:

```mermaid
sequenceDiagram
    participant Rep as Report txn (long read)
    participant DB as accounts table
    participant Tx as Transfer txn (short write)

    Rep->>DB: BEGIN — snapshot taken here
    Note over Rep,DB: sees #4471 = ₹10,000
    Tx->>DB: BEGIN; UPDATE #4471 SET balance = 8,000
    Note over DB: new version ₹8,000 created<br/>old ₹10,000 version kept
    Tx->>DB: COMMIT
    Rep->>DB: reads #4471 during scan
    Note over Rep,DB: STILL sees ₹10,000<br/>(its snapshot predates the commit)
    Rep->>DB: SUM finishes — total is consistent as of BEGIN
    Rep->>DB: COMMIT
```

**Narration.** The report's snapshot was frozen at its `BEGIN`. Alice's transfer commits
`₹8,000` *during* the scan, creating a new version while the old `₹10,000` version lingers.
When the report reaches row #4471, MVCC's visibility rules say "the version you're allowed to
see is the ₹10,000 one" — so the sum reflects a single coherent instant, not a smeared mix of
before-and-after. The transfer, meanwhile, never waited for the report. **Both win.** That is
the payoff of Phase 1's idea, made concrete.

> **Edge case surfaced here — write conflict.** MVCC makes *reads* free, but two transactions
> writing the *same* row still can't both win. If Alice's transfer and a fee-deduction both
> try to update #4471 at once, the second `UPDATE` **blocks** until the first commits, then
> proceeds against the new version. Under Repeatable Read it can even abort with a
> **serialization failure** (`could not serialize access due to concurrent update`) — forcing
> the app to retry. **What breaks if ignored:** the app treats it as a crash instead of
> retrying, and the fee silently fails. **How it's handled:** wrap write transactions in
> retry logic. We go deep on this in Phase 5.

---

## Where MVCC is the WRONG tool (or just costs you)

MVCC is not free. These are the situations where it bites:

### 1. Update-heavy / churn-heavy tables → bloat
Every `UPDATE` writes a **new row version** and leaves a **dead tuple** — a dead row version,
i.e. an old version no live transaction can see anymore. A table updated furiously accumulates
dead tuples faster than VACUUM reclaims them.

- **Concrete (misuse):** a `counters` table with one row `global_hit_count` that you `UPDATE`
  10,000×/sec. That single logical row spawns millions of dead versions per minute → the
  table and its indexes **bloat** — grow far larger on disk than the live data — and scans
  crawl. This is a classic MVCC anti-pattern; the fix is a different design (e.g. append rows
  and aggregate, or use a specialized counter), not fighting MVCC.

### 2. Long-running transactions block cleanup
VACUUM can only remove a dead version if **no** transaction could still need it. One
transaction left open for hours pins the cutoff, so dead tuples pile up database-wide.

- **Concrete:** a developer opens `BEGIN`, runs a query, and goes to lunch. For two hours,
  *nothing* can be vacuumed — the remittance DB bloats even though most transfers are tiny.

### 3. Workloads that never read stale-tolerantly and only ever contend on the same row
If your entire workload is many writers fighting over *one* hot row, MVCC's "readers don't
block" advantage never engages — you're purely in write-conflict territory and pay the
versioning overhead for little benefit.

### 4. When you truly need "last write wins, no history, minimal write amplification"
A pure in-memory cache or a log-structured KV store may fit better than a versioned relational
row. MVCC's copy-on-write means extra I/O per update — wasteful if you never need snapshots or
concurrency guarantees.

---

## The trade-off, stated honestly
MVCC trades **space and background cleanup work** for **concurrency without read/write
blocking**. For the overwhelmingly common case — many users, mixed reads and writes on
mostly-different rows — that's a fantastic deal. For narrow-hotspot, ultra-high-churn, or
history-free workloads, the versioning tax can outweigh the benefit.

---

## Check yourself
- Name two workloads where MVCC is a great fit and one where it's actively a bad fit.
- Why does a single row updated 10,000×/sec cause trouble under MVCC?
- Why does one forgotten open transaction hurt the *whole* database, not just its own rows?

## Coming next
**Phase 3 — Architecture & HLD:** the actual machinery — `xmin`/`xmax` on every row,
transaction IDs, snapshots, and the visibility check that decides which version *you* get to
see. This is the spine of MVCC.
