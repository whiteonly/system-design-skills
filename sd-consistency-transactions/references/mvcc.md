# MVCC internals

Contents: The idea · PostgreSQL · InnoDB · Comparison · Long transactions, the main failure · Transaction id wraparound · Monitoring

MVCC stands for multi-version concurrency control. A write creates a version instead of overwriting in place, so readers do not block writers and writers do not block readers. Writers still block writers on the same row. The price is old versions, which must be found, skipped and cleaned up.

> **Source correction.** One source expands the C as "consistency" and starts the read view when the transaction starts. In InnoDB the view is created by the first consistent read under repeatable read (each read under read committed), and a transaction gets a real write id only when it first writes.

## PostgreSQL

Every row version (tuple) sits in the table heap with `xmin` (creating transaction) and `xmax` (deleting or locking transaction). A snapshot is `(xmin, xmax, in-progress list)`. Simplified visibility:

```
visible if  creator committed and is in my snapshot (or is me)
        and (no deleter, or deleter aborted, or deleter is not in my snapshot)
```

- An `UPDATE` writes a complete new tuple and marks the old one. If no indexed column changed and the page has room, it is a **HOT** update and touches no index. A `fillfactor` of 80–90 on update-heavy tables keeps room.
- Aborts are cheap: nothing is undone; the versions stay invisible.
- **VACUUM** reclaims tuples dead to every snapshot. It returns space for reuse, rarely to the OS.
- Hint bits cache commit status, so the first read after a bulk load may write pages.

## InnoDB

The clustered index holds only the newest version, with hidden `DB_TRX_ID` and `DB_ROLL_PTR`. The pointer leads to an undo record that rebuilds the previous version, and so on down the chain.

Example with an account at 100, last written by transaction 200:

1. B runs its first select. Its read view records which transactions are active; A (201) is one of them.
2. A sets the balance to 200: the row now carries 201, and the undo record holds 100 from 200.
3. B reads again: 201 is not visible in its view, so it follows the pointer and gets 100.
4. A commits. Under repeatable read B keeps its view and still sees 100. Under read committed B builds a new view and sees 200.

- Secondary indexes carry no per-row version, only a page-level max transaction id, so reads of recently changed entries may need a clustered index lookup.
- Rollback applies undo, so aborting a huge transaction takes long, and crash recovery must do it too.
- **Purge** threads drop undo once no view needs it. The backlog is the *history list length*.

## Comparison

| | PostgreSQL | InnoDB | SQL Server (versioning on) |
|---|---|---|---|
| Old versions | In the heap | Undo log | tempdb version store (or in-database with ADR) |
| Update cost | New tuple, plus index entries unless HOT | In place plus undo | In place plus version copy |
| Reading old data | Direct, but bloat slows scans | Walk the undo chain | Walk the version chain |
| Abort | Immediate | Proportional to work done | Proportional; near instant with ADR |
| Symptom of neglect | Table and index bloat | Slow snapshot reads, undo growth | tempdb fills |

## Long transactions, the main failure

One forgotten session (a debugger, a report, an "idle in transaction" pool connection) pins the cleanup horizon for the whole database, not just its own tables. Example: a table with 1,000 updates/s and one snapshot open for 2 hours keeps 1,000 × 7,200 = 7.2 million dead versions. At 200 bytes that is 1.44 GB of bloat, and every scan reads it.

Things that hold the horizon in PostgreSQL: long transactions, `idle in transaction`, abandoned **prepared transactions** (2PC), replication slots, and standbys with `hot_standby_feedback = on`.

Controls:

```
idle_in_transaction_session_timeout = '60s'
transaction_timeout = '5min'            # PostgreSQL 17+
statement_timeout = '30s'               # per role, not global
```

Run analytics on a replica or an export. Batch large updates into chunks of a few thousand rows, committing each.

## Transaction id wraparound

PostgreSQL xids are 32-bit and compared circularly, so about 2.1 billion can lie in the past. Vacuum must *freeze* old tuples before then. `autovacuum_freeze_max_age` defaults to 200 million, which triggers a vacuum even with autovacuum off. If freezing cannot advance, warnings start (100 million remaining in version 19, 40 million earlier) and the server finally refuses new write transactions. The cause is nearly always a pinned horizon: find it first, end it, then vacuum. At 5,000 write transactions/s, 200 million xids last 40,000 s, about 11 hours.

## Monitoring

```sql
-- PostgreSQL: who holds the horizon?
SELECT pid, state, age(backend_xmin) AS xmin_age, now() - xact_start AS open_for
FROM pg_stat_activity WHERE backend_xmin IS NOT NULL ORDER BY 3 DESC LIMIT 5;
SELECT gid, prepared FROM pg_prepared_xacts;
SELECT slot_name, active, age(xmin), age(catalog_xmin) FROM pg_replication_slots;
SELECT datname, age(datfrozenxid) FROM pg_database ORDER BY 2 DESC;
-- MySQL: history length and oldest transaction
SELECT count FROM information_schema.innodb_metrics WHERE name = 'trx_rseg_history_len';
SELECT trx_id, trx_started FROM information_schema.innodb_trx ORDER BY trx_started LIMIT 5;
```

Alert on: oldest transaction over 10 minutes, dead-tuple ratio over 20% on large tables, xid age over 500 million, history list growing for an hour.

Deeper: Wu et al. 2017, "An Empirical Evaluation of In-Memory MVCC"; PostgreSQL `heapam_visibility.c` and `procarray.c`; InnoDB `read0read.cc`.
