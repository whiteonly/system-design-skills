# ACID, isolation levels and anomalies

Contents: ACID letter by letter · BASE and choosing between them · Transaction lifecycle · Anomaly catalogue · What each engine really does · Preventing lost update and write skew · Retry loop · Performance · Monitoring

## ACID letter by letter

| Letter | Promise | Mechanism | What people get wrong |
|---|---|---|---|
| Atomicity | All writes or none | Undo log, or invisible uncommitted versions | It is about aborts, not concurrency. It does not cover emails or HTTP calls made inside the transaction |
| Consistency | Declared invariants hold at commit | Constraints plus your code | Unrelated to CAP's C. The database enforces only what you declare |
| Isolation | Concurrent runs look serial, to the level chosen | Locks, MVCC, validation | The default is almost never serializable |
| Durability | Committed data survives a crash | WAL fsync, then replication | Depends on settings and on failover |

Durability settings to know:

- PostgreSQL `synchronous_commit`: `off` can lose the last moments of commits but not corrupt; `on` waits for local flush, plus standby flush when `synchronous_standby_names` is set; `remote_apply` also waits for replay. Cancelling a stuck synchronous wait leaves the transaction **committed locally**.
- MySQL: `innodb_flush_log_at_trx_commit=1` and `sync_binlog=1` for full durability.
- Failover to an async replica loses commits that had not been shipped, whatever fsync says.

> **Source correction.** One source describes serializable as running transactions in sequence. It guarantees only that the *result* equals some serial order; engines still run them concurrently. That order need not match real time unless the system is also **strictly** serializable.

## BASE and choosing between them

BASE (basically available, soft state, eventually consistent) is a slogan for the opposite preference rather than a specification: replicas answer when they can, state may change without new input as replication catches up, and copies converge once writes stop. It gives no staleness bound, so ask for the actual guarantee: session, bounded staleness, or none.

Choose by invariant, not by product type:

- Invariant spans rows, and breaking it costs money, trust or safety: ACID transaction in one database.
- Invariant fits one key: single-key atomicity is enough, and most NoSQL stores have it (conditional write, single-document update).
- No invariant, or repair is cheap: BASE is fine and buys latency and availability.

Mixed is normal: orders in PostgreSQL, the product view in a cache. Many "NoSQL" stores now have transactions (DynamoDB `TransactWriteItems`, MongoDB multi-document, FoundationDB), with limits on size and time.

A useful test from Neo4j's [ACID vs BASE](https://neo4j.com/blog/acid-vs-base-consistency-models-explained/) (2023): is this store the system of record, or can it be rebuilt from one? Caches, aggregates and search copies can be loose, because a rebuild repairs any error. The same article names the real cost of ACID at scale: not transactions as such, but coordinating commit when one spans many shards. Keep each transaction on one shard and most of the argument disappears.

> **Source correction.** That article sorts products into ACID and BASE lists. The lists do not hold: Bigtable gives atomic, strongly consistent single-row operations, DynamoDB offers strong reads and transactions (both recalled), and the relational engines it lists as ACID do not run transactions as if sequential at their default level. ACID also does not promise up-to-date reads from a replica. Background: [what ACID means](https://github.com/ByteByteGoHq/system-design-101/blob/main/data/guides/what-does-acid-mean.md).

## Transaction lifecycle

Active → partially committed (last statement done, commit record not yet durable) → committed. On an error: failed → aborted (changes undone) → retried or given up. Either end state is "terminated".

The state that hurts in practice is the one the diagram omits: the client sent `COMMIT` and lost the connection. The outcome is **unknown**. Retrying blindly may apply it twice. Write a client-generated operation id under a unique constraint in the same transaction, and look it up after reconnecting.

In PostgreSQL an error poisons the transaction until `ROLLBACK` (or to a savepoint). In MySQL a duplicate-key error undoes only that statement and the transaction continues, so code that ignores the error commits half its work.

## Anomaly catalogue

| Anomaly | Example | First level that stops it |
|---|---|---|
| Dirty write (P0) | T1 and T2 interleave writes to two rows; the result mixes both | All real levels |
| Dirty read (P1) | Reads a value later rolled back | Read committed |
| Non-repeatable read (P2) | Same row, two values in one transaction | Repeatable read |
| Phantom (P3) | Same predicate returns new rows | Serializable in the standard; often snapshot |
| Read skew (A5A) | Reads account A before a transfer and B after; the total is wrong | Snapshot |
| Lost update (P4) | Both read 10, both write 11 | Snapshot *if* first-committer-wins; not InnoDB RR |
| Write skew (A5B) | Two doctors each see two on call, both sign off | Serializable |
| Read-only anomaly | A report sees a state no serial order allows | Serializable |

The ANSI definitions cover only P1–P3 and are ambiguous. Berenson et al. (1995) showed this and named snapshot isolation, which sits beside repeatable read rather than on the same ladder.

## What each engine really does

Verified against PostgreSQL 19, MySQL 8.4 and MariaDB docs in December 2026; treat the other rows as recall and check your version.

| Engine | Default | "Repeatable read" means | "Serializable" means |
|---|---|---|---|
| PostgreSQL | Read committed | Snapshot isolation; concurrent update fails with 40001 | SSI: optimistic, predicate tracking, aborts with 40001 |
| MySQL InnoDB | Repeatable read | Snapshot for plain reads; locking reads and writes see the latest row; next-key locks | Plain selects become `FOR SHARE` when autocommit is off |
| MariaDB InnoDB | Repeatable read | As InnoDB, but `innodb_snapshot_isolation` (ON since 11.6.2) raises an error on write conflict | As InnoDB |
| SQL Server | Read committed, locking (row versioning if RCSI is on) | Holds S locks; phantoms possible | Key-range locks. `SNAPSHOT` is a separate level, error 3960 on conflict |
| Oracle | Read committed | Not offered | Snapshot isolation, ORA-08177; write skew possible |
| CockroachDB | Serializable | – | True serializable; read committed also offered; retry on 40001 |
| Spanner | Serializable, externally consistent | Check current docs | Locks plus TrueTime |
| SQLite | Serializable | – | One writer at a time |

Behaviours that cause bugs:

- **PostgreSQL read committed** takes a new snapshot per statement. A blocked `UPDATE` re-evaluates its `WHERE` on the newest version of that row while the rest of the statement keeps the old snapshot. `READ UNCOMMITTED` behaves as read committed.
- **InnoDB repeatable read** does not detect lost updates. After `SELECT stock` returns 10, someone else commits 9, and then `UPDATE ... SET stock = stock - 1` works on 9, while your application still believes 10. The manual itself warns against mixing plain and locking reads at this level.
- **Snapshot start**: in both engines the snapshot is taken at the first real statement, not at `BEGIN`. InnoDB can take it early with `START TRANSACTION WITH CONSISTENT SNAPSHOT`.
- **InnoDB read committed** drops most gap locks, so there are fewer deadlocks and phantoms are possible.
- PostgreSQL sequences are not transactional: ids have gaps and become visible out of commit order.

## Preventing lost update and write skew

Lost update, cheapest first:

```sql
-- 1. Atomic statement. The check and the write are one step.
UPDATE stock SET qty = qty - 1 WHERE sku = 'A1' AND qty >= 1;  -- 0 rows = sold out
-- 2. Version check, when a human or service edits between read and write.
UPDATE doc SET body = :b, version = version + 1 WHERE id = :id AND version = :seen;
-- 3. Lock first, when the decision needs application code.
SELECT qty FROM stock WHERE sku = 'A1' FOR UPDATE;
```

Write skew needs one of:

```sql
-- a. SERIALIZABLE for EVERY transaction touching the invariant, with retries.
-- b. Lock what you read, so the conflict becomes visible.
SELECT id FROM shift WHERE day = :d AND on_call FOR UPDATE;
-- c. Materialise the conflict: lock one parent row that stands for the invariant.
SELECT 1 FROM shift_day WHERE day = :d FOR UPDATE;
-- d. A constraint. Double booking, PostgreSQL:
CREATE EXTENSION btree_gist;
ALTER TABLE booking ADD EXCLUDE USING gist (room_id WITH =, during WITH &&);
```

`FOR UPDATE` cannot lock rows that do not exist yet, so "no booking exists, so insert one" needs (a), (c) or (d). PostgreSQL SSI protects only among serializable transactions: one read-committed writer breaks the guarantee.

## Retry loop

At snapshot or serializable, aborts are normal operation. Retry the **whole** transaction, including reads and decisions:

```python
RETRY = {"40001", "40P01"}            # serialization failure, deadlock
def run(pool, fn, attempts=5):
    for i in range(attempts):
        with pool.connection() as c:
            try:
                with c.transaction():
                    return fn(c)      # no external side effects in here
            except DbError as e:
                if e.sqlstate not in RETRY or i == attempts - 1: raise
        sleep(random() * min(1.0, 0.01 * 2 ** i))   # after returning the connection
```

MySQL equivalents: 1213 (deadlock; the whole transaction was rolled back) and 1205 (lock wait timeout; by default only the *statement* was rolled back, so issue `ROLLBACK` yourself). Under PostgreSQL SSI, do not act on data read until the commit succeeds.

## Performance

- SSI costs memory for predicate locks and aborts; a sequential scan takes a relation-level predicate lock and raises false aborts. Use indexes, short transactions, `READ ONLY` where true, and a bounded pool.
- Long reports: `BEGIN ISOLATION LEVEL SERIALIZABLE READ ONLY DEFERRABLE` waits for a safe snapshot, then runs without abort risk.
- Lower isolation is not automatically faster. The usual limits are hot rows and long transactions, which need redesign.
- **Snapshot reads slow down with write traffic.** A scan that meets a row newer than its snapshot must rebuild the old version. More updates make the query longer, a longer query meets more updates, and so on. The [2011 article](http://highscalability.com/blog/2011/2/10/database-isolation-levels-and-their-effects-on-performance-a.html) that describes this for InnoDB and Oracle gives it as the reason a 10 s query on a quiet test system can take 10 minutes in production (an illustration, not a measurement). So load-test reports *with* concurrent writes, and run long scans on a replica or in key-range chunks. Changing between read committed and repeatable read does not help a single long statement: both read one snapshot for its duration.

> **Source correction.** The same article calls serializable "similar to repeatable read" and says a repeatable-read snapshot dates from the start of the transaction. Serializable also stops write skew, which snapshots allow, and the snapshot is taken at the first read, as the MySQL sentence it quotes says. Its four-way comparison describes multi-version engines only; a locking engine would make one of the two users wait.

Recommended default: read committed plus atomic statements and constraints; move the few flows with multi-row invariants to serializable with retries.

## Monitoring

Rate of 40001 and 40P01 per endpoint (over a few percent means a hot spot), retries exhausted, longest transaction age, idle-in-transaction sessions, lock wait time, and a scheduled query that checks each invariant (sum of ledger = 0, no negative stock). The invariant check catches what every other metric misses.

Deeper: Berenson 1995; Adya's thesis (1999); Fekete 2005 on making snapshot isolation serializable; Ports & Grittner 2012 (SSI in PostgreSQL); `src/backend/storage/lmgr/README-SSI` in the PostgreSQL tree; the Hermitage test suite for real engine behaviour.
