# Query execution and tuning

Contents: Performance levers in order · SQL sub-languages and learning path · Life of a statement · Logical order of a query · Joins: meaning · Joins: algorithms · Finding the query · Reading EXPLAIN · Statistics · Rewrites that pay · N+1 · Pagination · Configuration · Benchmarking · Failure modes · Monitoring

## Performance levers in order

Cheapest and most reversible first:

1. **Measure**: top statements by total time, waits, plans.
2. **Query shape**: fewer rows, columns and round trips.
3. **Indexes**: [indexing.md](indexing.md).
4. **Statistics and settings**.
5. **Connection pooling**: [connections-migrations.md](connections-migrations.md#connection-pooling).
6. **Schema**: denormalize or summarise one path; partition large tables.
7. **Hardware**: RAM to hold the working set first, then low-latency storage, then CPU.
8. **Caching**: sd-caching. It hides slow queries until the cache is cold.
9. **Replication, then sharding**: sd-data-scaling. Replicas add read capacity only. Sharding is last because it is hardest to undo.

Table partitioning (same server) helps when queries prune to a few partitions and when old data is dropped as whole partitions. It does not speed up a well-indexed point lookup, and queries without the partition key get slower.

## SQL sub-languages and learning path

DDL (`CREATE`, `ALTER`) defines structure, DML (`INSERT`, `UPDATE`, `DELETE`, `MERGE`) changes data, DQL (`SELECT`) reads, DCL (`GRANT`) controls access, TCL (`COMMIT`, `SAVEPOINT`) bounds transactions.

An order of study that pays off: filtering and aggregation; joins; NULL logic; CTEs and window functions; plans and indexes; transactions and isolation; then DDL on live systems. Analysts need the first four in depth. Backend engineers need all of them, and most production trouble comes from the last three. The standard is not a tutorial (the current edition is SQL:2023, later than the 2016 one named in the source); learn one engine's dialect from its documentation, with real plans on millions of rows.

## Life of a statement

1. **Connection**: protocol, authentication, session state. Postgres assigns a process, MySQL a thread.
2. **Parse and analyse**: syntax tree, then name and type resolution. Prepared statements skip repeats of this.
3. **Rewrite**: views and row-security rules expanded.
4. **Optimise**: relational algebra (select, project, join) is transformed by equivalences, such as pushing filters below joins. Candidate access paths and join orders are costed from statistics. Join orders grow factorially, so engines search exhaustively for small joins and use heuristics beyond a limit (Postgres: genetic search from 12 tables; `join_collapse_limit` 8).
5. **Execute**: usually the iterator model, each operator pulling rows from its child. Analytic engines process column batches or compile code instead.
6. **Access methods**: heap, index and other scans request pages.
7. **Buffer manager**: serves pages from memory or reads them; writes dirty them. This applies to reads and writes alike.
8. **Transaction and lock managers, log**: writes take row locks, append WAL records, and on commit flush the log. See [storage-engines.md](storage-engines.md).

> Source correction: the source's diagram sends only read-only queries through the buffer manager and says data is locked during transactions. Writes use the buffer pool too, and with MVCC ordinary reads take no row locks and do not block writers.

## Logical order of a query

`FROM/JOIN → WHERE → GROUP BY → HAVING → window functions → SELECT → DISTINCT → ORDER BY → LIMIT`

This is why `WHERE` cannot see a `SELECT` alias or a window result, and why `HAVING` on a plain column wastes work that `WHERE` would avoid. It is the *meaning*; the physical plan may differ.

## Joins: meaning

| Join | Keeps |
|---|---|
| `INNER` | Matching pairs only |
| `LEFT` / `RIGHT` | All rows of that side; NULLs where no match |
| `FULL OUTER` | All rows of both (MySQL lacks it: `LEFT JOIN` union anti-joined `RIGHT JOIN`) |
| `CROSS` | Every combination |
| Semi (`EXISTS`, `IN`) | Left rows with at least one match, never duplicated |
| Anti (`NOT EXISTS`) | Left rows with none |
| `LATERAL` / `CROSS APPLY` | Right side computed per left row, e.g. latest 3 per customer |

Traps:
- A `WHERE` filter on the right table turns a `LEFT JOIN` into an inner join. Put it in `ON`.
- A join multiplies rows. Joining an order to 3 items and 2 payments gives 6 rows and wrong sums. Aggregate each side first.
- Adding `DISTINCT` to remove duplicates usually means a semi-join was wanted.

## Joins: algorithms

With outer size N and inner size M:

| Algorithm | Cost shape | Best when | Goes wrong when |
|---|---|---|---|
| Nested loop | N × lookup | N small, inner indexed; `LIMIT` queries | N underestimated: 10 expected, 1,000,000 actual probes |
| Hash | N + M | Large equality joins; smaller side fits memory | Build side spills to disk; skewed key |
| Merge | Sorted N + M | Both already ordered by key | Needs large sorts |

MySQL has hash joins from 8.0.18; earlier it had only nested-loop variants, the origin of the "avoid joins in MySQL" advice.

## Finding the query

```sql
-- Postgres, extension pg_stat_statements
SELECT queryid, calls, round(total_exec_time) AS total_ms,
       round(mean_exec_time::numeric, 2) AS mean_ms, rows/calls AS rows_per_call,
       shared_blks_read, temp_blks_written, left(query, 80)
FROM pg_stat_statements ORDER BY total_exec_time DESC LIMIT 20;
```

Rank by **total** time, not mean. A 2 ms query run 5,000 times a second uses 10 cores' worth of time; a 30 s nightly report uses almost none.

MySQL: the slow log, off by default and with a 10 s threshold that hides nearly everything, summarised by `pt-query-digest` or the bundled `mysqldumpslow`; or `sys.statement_analysis`. For a sampling window:

```ini
slow_query_log = ON
long_query_time = 0.1            # seconds, microsecond resolution; 0 logs all
log_slow_extra = ON              # adds handler, sort and temp-table counters (file output only)
log_queries_not_using_indexes = ON
log_throttle_queries_not_using_indexes = 10   # per minute; default 0 = no limit
log_slow_admin_statements = ON   # ALTER, ANALYZE, CREATE INDEX are skipped otherwise
```
Blind spots, from the [manual](https://dev.mysql.com/doc/refman/5.7/en/slow-query-log.html) (that link now serves 9.7):
- Time spent acquiring the initial locks does not count towards the threshold, so a statement that mostly waited may be missing. Compare `Lock_time` with `Query_time` in the entries you do have.
- Entries are written on completion, so order differs from start order and a query still running is absent.
- A replica never logs replicated changes that arrive in row format, whatever the settings.
- `min_examined_row_limit` above 0 silently drops queries that examined fewer rows.

The useful ratio is `Rows_examined` to `Rows_sent`: 500,000 to 20 means a missing index.

For "slow right now", inspect waits: `pg_stat_activity.wait_event`, `performance_schema`. A query waiting on a lock needs no index.

Capture plans in production with `auto_explain` (threshold and sampling), because the plan on your laptop is a different plan.

## Reading EXPLAIN

`EXPLAIN (ANALYZE, BUFFERS)` runs the statement; wrap writes in a transaction and roll back. MySQL 8.0.18+: `EXPLAIN ANALYZE`.

```
Nested Loop  (cost=0.99..512 rows=12) (actual time=0.05..8400 rows=410233 loops=1)
  -> Index Scan on orders o (rows=12) (actual rows=410233 loops=1)
       Filter: (note ~~ '%gift%')   Rows Removed by Filter: 2100450
  -> Index Scan on customers c (actual time=0.02..0.02 rows=1 loops=410233)
Buffers: shared hit=1240110 read=402991
```

Read it in this sequence:
1. **Estimate vs actual rows.** 12 against 410,233 is the root cause; the nested loop is only its consequence.
2. **Multiply by loops.** 0.02 ms × 410,233 = 8.2 s. Per-loop figures mislead.
3. **Rows removed by filter**: work an index could avoid.
4. **Buffers**: 402,991 pages × 8 KB = 3.1 GiB read. Page counts are more stable than timings.
5. **Spills**: `Sort Method: external merge`, `Batches: 16`, `temp written`.
6. **Heap Fetches** for index-only scans.

## Statistics

The planner knows each column's null fraction, distinct count, most common values and histogram (Postgres default target 100). It assumes columns are independent.

- **Correlated columns**: `city = 'Paris' AND country = 'FR'` at 1% and 5% is estimated at 0.05% when the truth is 1%. Use `CREATE STATISTICS s (dependencies, ndistinct, mcv) ON city, country FROM addr; ANALYZE addr;`
- **Skew**: raise the column's statistics target.
- **Fresh data**: after a bulk load, run `ANALYZE` yourself. For "newest rows" queries the histogram's end lags behind.
- **Prepared statements**: Postgres may switch to a generic plan after five executions, which ignores the actual value. For skewed columns set `plan_cache_mode = force_custom_plan`.

Errors multiply through joins, which is why eight-table queries are the ones that explode. Splitting such a query with a temp table plus `ANALYZE` gives the planner real counts midway.

## Rewrites that pay

- Compare the bare column: `ts >= '2026-01-01' AND ts < '2026-01-02'`, not `date(ts) = ...`.
- Select named columns: enables covering indexes and avoids fetching out-of-line values.
- `EXISTS` rather than `COUNT(*) > 0`.
- Batch writes: multi-row `INSERT` or `COPY`. 10,000 single inserts at 1 ms round trip plus commit is over 10 s; a few batches take well under one.
- Top-N per group: `LATERAL` with an index on `(group, ts DESC)` instead of ranking everything.
- Exact counts are a scan. Offer an estimate, a capped count (`SELECT count(*) FROM (... LIMIT 1001)`), or a maintained counter.
- CTEs are inlined from Postgres 12 when referenced once and side-effect free; `MATERIALIZED` forces the old fence.
- Aggregate before joining.

## N+1

One query fetches N parents, then code issues one query per parent. Latency is dominated by round trips: 100 orders × 0.8 ms = 80 ms even though each query is "fast", so it never appears in a slow query log. Look for very high `calls` with a tiny mean.

Fixes: a join; two queries with `WHERE order_id = ANY($1)` (better than a join when parents are wide, since it avoids repeating them); ORM eager loading (`selectinload` in SQLAlchemy, `prefetch_related` in Django, `includes` in Rails); or a per-request DataLoader in GraphQL that gathers keys in one tick and issues one batch. Assert query counts in tests to prevent a return.

## Pagination

`OFFSET 100000 LIMIT 20` reads and discards 100,000 rows, and shifts when rows are inserted. Keyset pagination seeks:

```sql
SELECT id, created_at, title FROM post
WHERE (created_at, id) < ($1, $2)          -- last row of the previous page
ORDER BY created_at DESC, id DESC LIMIT 20; -- index (created_at, id)
```
The unique tiebreaker is required. MySQL does not use row comparisons like this for range access efficiently; write `created_at <= ? AND (created_at < ? OR id < ?)`. The limitation is no jump to page 500. For exports use a server-side cursor or walk the PK.

## Configuration

Defaults are for tiny machines. Starting points for a dedicated server, to be measured:

| Setting | Start | Reason |
|---|---|---|
| Postgres `shared_buffers` | 25% RAM (default 128 MB) | OS cache does the rest |
| `effective_cache_size` | 50-75% RAM | Planner hint only |
| `work_mem` | 16-64 MB; higher per session for reports | Per sort or hash **node**, per worker. 200 queries × 3 nodes × 64 MB = 37.5 GiB |
| `random_page_cost` | 1.1 on SSD | Default 4 assumes disks |
| InnoDB `innodb_buffer_pool_size` | 50-75% RAM; no larger than the data | Main cache. Use `innodb_flush_method = O_DIRECT`, or the OS caches the same pages again |
| `innodb_redo_log_capacity` (8.0.30+; `innodb_log_file_size` before) | Around an hour of writes | Avoids checkpoint storms |
| `innodb_io_capacity`, `_max` | Leave alone unless dirty pages keep climbing under steady writes | Background flushing rate; affects writes only |

The method behind such numbers matters more than the numbers. [Percona's MySQL 5.7 guide](https://www.percona.com/blog/2016/10/12/mysql-5-7-performance-tuning-immediately-after-installation/) (2016) names just four settings to change at install (buffer pool, log size, flush at commit, flush method) and leaves the rest until graphs show a need. Its log example: 2.26 GB written per hour against 2 GB of log files, so enlarge them. Its flushing example for one SSD sets the maximum to 6,000 and the normal rate to half that, after benchmarking what the disk can sustain; too high a value steals I/O from queries. It also shows how fast such guides age: the log-size variable has since been replaced, and interleaved auto-increment locking, which it recommends, became the default in 8.0.

The MySQL **query cache** is gone: disabled by default and then deprecated in 5.7, removed in 8.0, because any write to a table invalidated all its cached results under a global lock. If a guide tells you to tune it, the guide is out of date. Use the buffer pool and an application cache.

## Benchmarking

Use production-like volume, skew and concurrency, with data larger than RAM. Tools: `pgbench` with custom scripts, `sysbench`, HammerDB, YCSB for key-value; `k6` or `ab` drive the HTTP layer above. Drive a fixed arrival rate (open loop): closed-loop tools slow down with the server and hide queueing.

[`ab`](http://httpd.apache.org/docs/2.2/programs/ab.html) is fine for a smoke test and easy to misread (the linked page documents the unmaintained httpd 2.2):
- It is closed loop: `-c 50` means 50 clients that each wait for a reply. It cannot show what happens when requests keep arriving.
- With no `-n` it sends one request. Keep-alive is off unless you pass `-k`, so you may be measuring connection setup.
- It prints two "time per request" figures. The first (concurrency × elapsed ÷ requests) is what a client waits; the second (elapsed ÷ requests) is only the inverse of throughput.
- A response whose length differs from the first one counts as failed, so dynamic pages report false failures.
- Its own parsing can become the limit. If the client machine is at full CPU, you measured `ab`.

Whatever the tool, report p95 and p99, warm the cache, run past a checkpoint and autovacuum, and change one thing at a time.

## Failure modes

| Symptom | Likely cause | Check, then fix |
|---|---|---|
| Fast query turns slow overnight, no deploy | Plan flip as statistics crossed a threshold | Compare plans; `ANALYZE`; better index or extended statistics |
| Fast by hand, slow from the app | Generic plan, different parameter types, or cursor settings | `auto_explain` |
| Everything slow at once | Lock queue, I/O saturation, connection storm | Wait events before queries |
| Periodic stalls | Checkpoints, vacuum, cron | Correlate; spread checkpoints |
| Temp disk full | Hash or sort spill from a bad estimate | Fix the estimate; `temp_file_limit` |
| Replica query cancelled | Conflict with replay | `hot_standby_feedback` (bloats primary) or a longer delay |

## Monitoring

Per statement: calls, mean, p95, rows examined vs returned, blocks read, temp blocks. Per server: active sessions vs cores, wait events, cache hit ratio (trend rather than absolute), oldest transaction age, deadlocks, replication lag, disk latency.
