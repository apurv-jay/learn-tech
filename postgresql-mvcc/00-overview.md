# Learning PostgreSQL MVCC — Roadmap

**Multiversion Concurrency Control (MVCC)** is how PostgreSQL lets many transactions
read and write the same data at the same time without them tripping over each other —
by keeping *multiple versions* of every row instead of overwriting in place.

## A running example we'll use throughout
**The `accounts` table of a money-transfer / remittance app.**
Alice is user **#4471** with a wallet balance of **₹10,000**. Throughout every phase we'll
watch what happens when:
- a **transfer** debits her account (a write),
- Alice **refreshes her balance** in the app (a read),
- and finance runs a **month-end report** summing every account (a long read),

…all at the same time. Real rows, real balances, real transaction IDs.

## Phases
1. **Why MVCC exists** — the pain of lock-based databases before it (`01-why-it-exists.md`)
2. **Use cases** — where MVCC shines and where it's the wrong tool (`02-usecases.md`)
3. **Architecture & HLD** — row versions, xmin/xmax, snapshots, the visibility check (`03-architecture.md`)
4. **Where & how it's used** — isolation levels, everyday SQL behavior, VACUUM in ops (`04-how-to-use.md`)
5. **Edge cases & failure handling** — bloat, wraparound, long transactions, write conflicts (`05-edge-cases.md`)
6. **Deep down mode** — the heap tuple header, HOT updates, snapshots, clog, vacuum internals (`06-deep-dive.md`)

## Progress
See `progress.md`. Currently: **Phase 1 written — awaiting your read + quiz.**
