# Quiz — after Phase 1 (Why MVCC exists)

Phase 1 only. One correct answer each. Answers are graded separately (not revealed here).

---

**Q1.** Under pure lock-based concurrency (2PL), what is the core problem MVCC was invented to solve?

- A) Writes are too slow because they must be flushed to disk immediately
- B) Readers block writers and writers block readers, so reads and writes fight each other
- C) The database can only serve one connection at a time
- D) Locks consume too much memory to track

---

**Q2.** In our remittance running example, finance runs `SELECT SUM(balance) FROM accounts;` which takes ~40 seconds. Under **pure 2PL**, why does Alice's ₹2,000 transfer stall for those 40 seconds?

- A) The transfer needs a write lock on her row, but the report holds a read lock on it
- B) The transfer runs out of connection slots
- C) The database is single-threaded and busy summing rows
- D) The transfer is waiting for the network, not for a lock

---

**Q3.** What is the single key realization that MVCC is built on?

- A) Reads should always be given priority over writes
- B) Locks should be held for a shorter time
- C) The conflict is caused by *overwriting a row in place*; if updates create a new version instead, the old version stays readable
- D) Data should be cached in memory so reads never touch disk

---

**Q4.** With MVCC, when Alice's transfer changes her balance from ₹10,000 to ₹8,000 while the report is running, what does the long-running report read?

- A) It errors out because the row changed mid-scan
- B) The new ₹8,000 version, because reports always want the latest data
- C) The old ₹10,000 version — the consistent snapshot from when it started
- D) A locked, half-written value and must retry

---

**Q5.** MVCC never overwrites rows in place, so old versions accumulate. What is the *cost* PostgreSQL therefore pays, and how does it handle it?

- A) No real cost; disk is cheap so nothing is needed
- B) Dead old versions pile up and bloat the table; a background process called VACUUM reclaims them once no transaction needs them
- C) Every read must merge all versions together, so reads get slower forever
- D) It compresses old versions inline during each write

---

**Q6.** Which of these workloads is MVCC *most* designed to help — the situation that made lock-based DBs "no longer survivable"?

- A) A single batch job running alone overnight
- B) Millions of concurrent OLTP users mixing short writes with long reads on the same data
- C) A read-only reporting database with no writes at all
- D) A key-value cache with no transactions
