# Locking and deadlocks inside one system

Contents: Lock types · Engine specifics · Pessimistic vs optimistic · Hot rows and queues · Deadlocks · Blocking vs non-blocking algorithms · Diagnosing

Locks across machines are in `distributed-locks.md`.

## Lock types

| Lock | Purpose | Conflicts with |
|---|---|---|
| Shared (S) | Read and keep others from changing | X |
| Exclusive (X) | Change | S, U, X |
| Update (U) | Read now, probably write later; only one holder, so two readers cannot both try to upgrade | U, X |
| Intention (IS, IX) | Table-level marker that rows below are locked | Table S or X |
| Key-range / gap / next-key | Stop inserts into a scanned range (phantoms) | Inserts in the range |
| Schema (Sch-S, Sch-M) | Keep structure stable; DDL takes the strong form | Sch-M conflicts with everything |
| Bulk update (BU) | Parallel bulk load in SQL Server | Everything except BU and Sch-S |
| Predicate (SIRead) | PostgreSQL SSI bookkeeping | Never blocks |

**Granularity**: row, page, table. Finer locks give concurrency and cost memory. SQL Server escalates to a table lock at around 5,000 locks per statement; PostgreSQL stores row locks in the tuple and never escalates them; InnoDB uses compact bitmaps and does not escalate.

**Two-phase locking (2PL)**: acquire in a growing phase, release in a shrinking phase, which gives serializability if ranges are covered too. *Strict* 2PL holds X locks until commit, avoiding cascading aborts. Do not confuse it with two-phase **commit**.

## Engine specifics

- PostgreSQL row modes, weakest to strongest: `FOR KEY SHARE`, `FOR SHARE`, `FOR NO KEY UPDATE`, `FOR UPDATE`. Foreign key checks take `KEY SHARE`, so prefer `FOR NO KEY UPDATE` on parent rows you do not delete or re-key: child inserts then do not block.
- PostgreSQL DDL queue trap: `ALTER TABLE` waits behind a long read, and every later query waits behind the `ALTER`. Always `SET lock_timeout = '2s'` and retry.
- InnoDB locks **index records**. An `UPDATE` with no usable index at repeatable read locks every row scanned. Adding the index is the fix.
- InnoDB gap locks do not conflict with each other. Two sessions both `SELECT ... FOR UPDATE` on a missing key, both succeed, then both insert and deadlock. Use `INSERT ... ON DUPLICATE KEY UPDATE` or read committed.

## Pessimistic vs optimistic

Pessimistic: take the lock, then work. Optimistic: work, then check a version at write time. Both are correct when done properly; they differ in what contention costs.

> **Source correction.** One source rates pessimistic locking as better for integrity. A version check protects the data equally well. The difference is waiting versus wasted work.

For a row written λ times per second with a read-to-write window of t, the chance an optimistic attempt conflicts is about 1 − e^(−λt):

| λ | t | Conflict chance | Choose |
|---|---|---|---|
| 1/s | 20 ms | 2.0% | Optimistic |
| 50/s | 20 ms | 63% | Pessimistic, or an atomic statement |
| 0.01/s | 5 min (human editing) | 95% | Optimistic anyway, plus merge UI: never hold a DB lock for a person |

Prefer optimistic for HTTP edits (`ETag` / `If-Match`, returning 412), long think time, rare conflicts. Prefer pessimistic when redoing the work is expensive or conflicts are common. Prefer neither when one atomic `UPDATE ... WHERE` does the job.

Never call a remote service while holding a lock: at 200 ms per call that row handles 5 operations per second, and a hung dependency freezes everyone.

## Hot rows and queues

- **Order inside the transaction**: touch the hottest row last, so its lock is held for the shortest time.
- **Split counters** into K rows and sum them on read; throughput rises about K times.
- **Append then aggregate**: insert ledger rows, fold periodically.
- **Reserve instead of lock**: write a hold with an expiry, confirm later. This fits checkout and seats.
- **Job queue in SQL**:

```sql
WITH j AS (SELECT id FROM job WHERE state = 'ready' AND run_at <= now()
           ORDER BY run_at LIMIT 10 FOR UPDATE SKIP LOCKED)
UPDATE job SET state = 'running', lease_until = now() + interval '1 minute',
               attempt = attempt + 1
FROM j WHERE job.id = j.id RETURNING job.*;
```

Commit straight away and use `lease_until` for crash recovery. When completing, check `attempt` as a fencing token. `SKIP LOCKED` works in PostgreSQL, MySQL 8+ and Oracle.

## Deadlocks

All four Coffman conditions must hold: mutual exclusion, hold and wait, no preemption, circular wait. Break any one:

| Condition | Break it by |
|---|---|
| Circular wait | Lock in one global order, e.g. `ORDER BY id FOR UPDATE`; transfers lock the lower account id first |
| Hold and wait | Take all locks in one statement, or `NOWAIT` and start over |
| No preemption | Let the database kill a victim, or use `lock_timeout` |
| Mutual exclusion | Use versions, or lock-free structures |

Three strategies:

- **Detection**: databases walk a waits-for graph and abort a victim. PostgreSQL checks after `deadlock_timeout` (1 s default) and raises 40P01. InnoDB checks at once and prefers the transaction that changed fewest rows, error 1213. SQL Server uses error 1205 and honours `DEADLOCK_PRIORITY`.
- **Prevention by age** in distributed databases: *wait-die* (older waits, younger aborts) or *wound-wait* (older aborts younger; Spanner). The aborted transaction keeps its original timestamp so it cannot starve.
- **Avoidance**: the banker's algorithm admits a request only if some order still lets everyone finish. It needs maximum demands known in advance, so it is mostly a teaching tool.

Timeouts are recovery, not prevention, and also hit slow transactions that were never deadlocked.

Common hidden causes: batch updates in random id order; missing index on a foreign key; two code paths touching parent/child in opposite orders; triggers. A deadlock *across* two databases or services is invisible to both detectors, and only timeouts resolve it.

Deadlocks occur in correct applications too: retry with jitter, and investigate when the rate exceeds roughly 1 in 10,000 transactions.

## Blocking vs non-blocking algorithms

This is about threads in one process. A lock-based algorithm stalls everyone if the holder is descheduled. Progress guarantees for non-blocking ones:

| Guarantee | Meaning |
|---|---|
| Obstruction-free | A thread finishes if it runs alone long enough |
| Lock-free | In any long enough run, *some* thread finishes; an individual may starve |
| Wait-free | *Every* thread finishes in a bounded number of its own steps |

> **Source correction.** One source defines non-blocking as rejecting the second thread. A failed attempt normally loops and retries. What matters is that a suspended thread cannot stop system-wide progress. Rejection describes a *try* operation (`offer`, `tryLock`).

The Michael–Scott queue enqueues with two CAS operations on a linked list: CAS `tail.next` from null to the new node, then CAS `tail` forward. If a thread stops between them, any other thread completes the second step. That helping is what makes it lock-free.

```java
void enqueue(T v) {
  Node<T> n = new Node<>(v);
  while (true) {
    Node<T> t = tail.get(), nx = t.next.get();
    if (t != tail.get()) continue;
    if (nx != null) { tail.compareAndSet(t, nx); continue; }      // help
    if (t.next.compareAndSet(null, n)) { tail.compareAndSet(t, n); return; }
  }
}
```

- **ABA**: a CAS succeeds because the pointer returned to its old value after the node was reused. Fix with tagged pointers, hazard pointers, epochs or garbage collection.
- Contended CAS wastes CPU through cache-line bouncing. A single-producer ring buffer (LMAX Disruptor style), sharded queues or batching beat a clever shared queue.
- Choose a **bounded blocking queue** for producer/consumer work: blocking *is* the backpressure. Choose lock-free for signal handlers, real-time threads or very short critical sections. An unbounded lock-free queue only moves the failure to memory.

## Diagnosing

```sql
-- PostgreSQL: who blocks whom
SELECT a.pid, pg_blocking_pids(a.pid) AS blockers, a.wait_event, left(a.query, 80) AS q
FROM pg_stat_activity a WHERE cardinality(pg_blocking_pids(a.pid)) > 0;
-- MySQL 8
SELECT * FROM sys.innodb_lock_waits\G
SHOW ENGINE INNODB STATUS\G          -- last deadlock; set innodb_print_all_deadlocks=ON
```

Set `log_lock_waits = on` in PostgreSQL (default since version 19). Monitor lock wait time p99, deadlocks/s, sessions waiting, longest blocker. A rising active-session count with flat CPU is the classic signature of lock contention.

Deeper: Gray & Reuter, *Transaction Processing*; Herlihy & Shavit, *The Art of Multiprocessor Programming*; PostgreSQL `src/backend/storage/lmgr/README`.
