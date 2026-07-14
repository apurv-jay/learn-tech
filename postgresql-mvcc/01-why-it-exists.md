# Phase 1 — Why MVCC Exists

## The world before MVCC: locks everywhere

Early databases had one job to get right: if two users touch the same data at the same
time, the result must still be correct. The oldest, most obvious way to guarantee that is
**locking** — a scheme called **two-phase locking (2PL)**.

The rules of pure lock-based concurrency are simple and brutal:

- To **read** a row, you take a **shared (read) lock** on it.
- To **write** a row, you take an **exclusive (write) lock** on it.
- A shared lock and an exclusive lock on the same row are **incompatible**.

The consequence follows directly from those rules:

> **Readers block writers, and writers block readers.**

If someone is reading a row, nobody can change it until they're done. If someone is
changing a row, nobody can even *look* at it until the change commits.

### Feeling the pain in our running example

It's month-end at the remittance app. Finance kicks off a report:

```sql
-- Long-running read: scans all 8 million accounts to total the money held
SELECT SUM(balance) FROM accounts;   -- takes ~40 seconds
```

Under pure 2PL, that `SELECT` grabs read locks as it scans. For those 40 seconds:

- Alice (#4471) tries to **send ₹2,000** to her mother. Her transfer needs a **write lock**
  on her account row. But the report holds a read lock on it → **her transfer blocks and
  spins**. The app shows a spinner. She thinks the money is stuck.
- Thousands of other users hit the same wall. Throughput collapses to nearly zero for 40
  seconds every month-end.

Now flip it. Suppose instead a slow batch job is **updating** interest on every account
(a long write). It holds exclusive locks. Now finance's report — and every user just trying
to *see* their balance — **blocks on a pure read**. People can't even view their own money.

That's the core disease: **reads and writes fight each other**, even though a read that
just wants a *consistent view* shouldn't have to stop a write, and vice versa.

## The key realization

Ask: *why* does a reader need to block a writer? Only because if the writer overwrites the
row **in place**, the reader might see a half-changed, inconsistent value. The conflict is
caused by **overwriting in place** — destroying the old value to make room for the new one.

So what if we **didn't overwrite in place**? What if an update *created a new version* of the
row and left the old version sitting there? Then:

- A reader who started earlier keeps reading the **old version** — a stable, consistent snapshot.
- A writer freely creates the **new version** without waiting.
- Neither has to lock the other out. Each transaction reads the world *as it looked when the
  transaction began*.

This is **Multiversion Concurrency Control**: keep **multiple versions** of each row, and
give every transaction a **consistent snapshot** to read from.

## Before vs after

```mermaid
flowchart LR
    subgraph Before["Before MVCC (lock-based / 2PL)"]
        direction TB
        R1[Reader: report SUM] -->|holds read lock| Row1[(account #4471)]
        W1[Writer: Alice's transfer] -.->|WANTS write lock<br/>BLOCKED, waits| Row1
    end
    subgraph After["With MVCC"]
        direction TB
        R2[Reader: report SUM] -->|reads OLD version| V1[account #4471 = 10,000]
        W2[Writer: Alice's transfer] -->|creates NEW version| V2[account #4471 = 8,000]
    end
    Before -->|the fix: stop overwriting in place| After
```

**Reading the diagram.** On the left (before), the reader and the writer are fighting over
the *same physical row* through incompatible locks — the writer just waits. On the right
(with MVCC), the same row now exists as **two versions**: the report reads the old `10,000`
version and finishes cleanly, while Alice's transfer writes a new `8,000` version at the
same instant. Nobody blocks. That single change — *versions instead of overwrites* — is the
whole idea.

## The forces that pushed for something new

- **The web happened.** OLTP systems went from dozens of concurrent users to millions.
  Blocking everyone behind one slow query was no longer survivable.
- **Mixed workloads.** Real apps run short writes (transfers) *and* long reads (reports,
  analytics, backups) on the same database at once. Pure locking makes these two workloads
  poison each other.
- **Consistent snapshots for free.** Reports and backups need a stable, point-in-time view
  of the data. Under locking that means freezing writes; teams desperately wanted a
  consistent read *without* stopping the world.
- **Throughput = money.** Every blocked transaction is a user waiting. Concurrency directly
  drives how many customers a system can serve per second.

## A first taste of the trade-off (the catch)

MVCC is not free lunch — and understanding the cost now will make later phases click.

**Scenario.** Every update creates a *new* row version and leaves the *old* one behind.

**Concrete example.** Alice's balance changes 5 times today: `10,000 → 8,000 → 8,500 →
6,000 → 6,200 → 9,000`. That's **6 physical versions** of her single account row now sitting
in the table, even though only the last one (`9,000`) is "live".

**What breaks if unhandled.** Those dead old versions pile up forever. The table bloats,
disk fills, and scans get slower because they wade through corpses of old rows.

**How it's handled (preview).** PostgreSQL runs a background cleaner called <mark>**VACUUM**</mark> that
reclaims space from old versions once no transaction could possibly still need them. We'll
go deep on this in Phases 5 and 6 — for now, just hold onto the idea: *the price of "readers
never block writers" is that PostgreSQL must garbage-collect old row versions.*

## The core idea that emerged

So the central idea became: **never overwrite a row in place — write a new version, keep the
old one around, and let each transaction read the consistent snapshot it's entitled to, so
readers never block writers and writers never block readers.**

## Check yourself
- In one sentence: what problem does MVCC solve that lock-based databases suffered from?
- Under pure locking, why does a long-running report freeze everyone's transfers?
- What is the *cost* PostgreSQL pays for never overwriting rows in place?

## Coming next
**Phase 2 — Use cases:** the concrete situations where MVCC is a huge win (and the few where
it actually hurts you).
