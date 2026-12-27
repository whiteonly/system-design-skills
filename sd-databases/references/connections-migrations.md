# Connections, migrations and operations

Contents: Connection pooling · Proxies · Isolating clients from each other · Timeouts · Schema changes without downtime · Backfills · Moving data between systems · Avro and schema evolution · Version upgrades · Replacing a primary · Backups · Failure modes · Monitoring · Cases

## Connection pooling

Opening a connection costs TCP, TLS, authentication and server state: several round trips, and in Postgres a process with a few MB of its own. Pooling reuses connections, and more importantly **limits concurrency**.

**Size from Little's law**: active connections = throughput × time held. 2,000 transactions/s × 5 ms = 10 busy connections. With 2× headroom for variance, 20 are enough.

**Upper bound**: the server can only run about as many queries as it has cores plus those waiting on I/O. A useful start is `cores × 2 + effective disks`; an 8-core SSD server gets about 16-20 *active*. More adds context switches, lock contention and cache pressure, and lowers throughput.

**Fleet arithmetic** is where it breaks: 50 pods × pool of 20 = 1,000 connections, doubling during a rolling deploy. Set per-instance pool = server budget ÷ maximum instances (including surge), or put a proxy in between.

Hold connections briefly: no remote calls inside a transaction. A 5 ms transaction with a 200 ms HTTP call in it needs 41 times as many connections.

```
# HikariCP-style
maximumPoolSize=10
connectionTimeout=2000    # fail fast rather than queue for 30 s
maxLifetime=1500000       # below any firewall or server cutoff; allows rebalancing
leakDetectionThreshold=20000
```
Use a fixed size: growing pools open connections exactly when the database is struggling.

Serverless functions break in-process pooling, since each instance has its own connection. Use a proxy or an HTTP data API.

## Proxies

| Tool | For | Notes |
|---|---|---|
| PgBouncer | Postgres | Small and dependable. One thread per process: run several with `so_reuseport` |
| PgCat, Odyssey, Supavisor | Postgres | Multi-threaded, some with routing |
| RDS Proxy | RDS/Aurora | Managed; "pins" a session when it sees session state |
| ProxySQL, MaxScale | MySQL/MariaDB | Pooling, read/write split, query rules |
| Vitess, Citus | | Sharding too: sd-data-scaling |

PgBouncer modes: **session** (safe, little multiplexing), **transaction** (the usual choice), **statement** (no multi-statement transactions). Transaction mode breaks anything tied to a session: `SET`, session advisory locks, `LISTEN`, `WITH HOLD` cursors, temp tables across transactions. Use `SET LOCAL` and transaction-level advisory locks. Protocol-level prepared statements work from version 1.21 with `max_prepared_statements` above 0.

Automatic read/write splitting introduces stale reads: a user who just wrote may not see it. Route by explicit intent, or send a session to the primary for a short time after writing.

Named examples: [PayPal's Hera](https://medium.com/paypal-engineering/scaling-database-access-for-100s-of-billions-of-queries-per-day-paypal-introducing-hera-e192adacda54), a data access gateway, and [MaxScale at Airbnb](https://medium.com/airbnb-engineering/unlocking-horizontal-scalability-in-our-web-serving-tier-d907449cdbcf). Both address the same thing: application fleets grow faster than a database's tolerance for connections. (Neither was opened; read before quoting.)

## Isolating clients from each other

On a shared cluster, the usual outage is one client's bug starving the rest. [Twitch](https://blog.twitch.tv/en/2016/10/11/how-twitch-uses-postgresql-c34aa9e56f58) (2016, a Postgres cluster averaging over 300,000 transactions/s in aggregate) describes a set of defences that still apply:

- **A pool per client.** Give each service its own PgBouncer database alias with its own `pool_size`. A leak then exhausts that service's connections only.
  ```ini
  [databases]
  web_main = host=127.0.0.1 dbname=main pool_size=70
  sso_main = host=127.0.0.1 dbname=main pool_size=8
  ```
- **A statement timeout per login role**, one second in their case. Role settings are *not* inherited through group membership the way grants are, so set it on each login role.
- **Credential rotation without downtime.** One `NOLOGIN` group role owns the grants; two login roles are members, and only one may log in. To rotate: enable the second, ship it to all clients, disable the first.
- **A replica for ad hoc queries**, outside the serving set, with `hot_standby_feedback = off` and a long `max_standby_streaming_delay` (they used 6 h). Reports are not cancelled and the primary does not bloat; the data may be hours old. Serving replicas use the opposite: feedback on, short timeouts.
- **The pooler close to the database.** A protocol-aware pooler in another region performed badly, since every protocol exchange crosses the distance. They forwarded plain TCP between regions to a pooler beside the primary.
- **A pooler is single-threaded.** Theirs reached 100% of a core and stalled connections. They ran two processes per host behind a local HAProxy; today use `so_reuseport`.

Fixed pool sizes per client waste capacity when loads vary. Cloudflare instead adapts each tenant's limit to measured latency and reorders waiting queries by past cost; the case is under "Noisy tenant" in sd-data-scaling, `partitioning.md`.

Raising `max_connections` on a replicated cluster takes planning: a standby must allow at least as many as its primary, and each change needs a restart. Raise the standbys first, then the primary; lower in the reverse order.

## Timeouts

Set every one, shortest at the outside:

| Setting (Postgres) | Typical OLTP value |
|---|---|
| Pool acquire | 1-2 s |
| `statement_timeout` | 5-30 s, longer for a reporting role |
| `lock_timeout` | 1-5 s; always for DDL |
| `idle_in_transaction_session_timeout` | 30-60 s |
| `transaction_timeout` (17+) | A few minutes |

Set them per role (`ALTER ROLE app SET ...`) so migrations and reports can differ. Client timeouts alone do not stop the server from continuing the query; make sure the driver sends a cancel.

## Schema changes without downtime

Two independent dangers: **locks** and **code/schema mismatch** while old and new versions run together.

**Lock queue.** `ALTER TABLE` needs an exclusive lock. If a 10-minute report holds a read lock, the ALTER waits, and every later query queues *behind the ALTER*. A 5 ms change becomes a 10-minute outage. Therefore:

```sql
SET lock_timeout = '2s';      -- fail, sleep with jitter, retry
ALTER TABLE orders ADD COLUMN channel text;
```

**Expand and contract** handles the mismatch:
1. *Expand*: add the new structure, nullable or defaulted. Old code ignores it.
2. Deploy code writing both old and new.
3. Backfill old rows.
4. Verify, then switch reads.
5. Stop writing the old.
6. *Contract*: drop the old in a later release.

Each step is deployable and reversible on its own. A rename is always this sequence, never `RENAME`.

| Change (Postgres) | Unsafe | Safe |
|---|---|---|
| Add column with default | Before 11, or volatile default: rewrite | 11+: constant default is metadata only |
| Add index | `CREATE INDEX` blocks writes | `CREATE INDEX CONCURRENTLY` |
| Add `NOT NULL` | Full scan under exclusive lock | `CHECK (c IS NOT NULL) NOT VALID`, `VALIDATE`, then `SET NOT NULL` (12+ skips the scan), drop the check |
| Add foreign key | Scan holding locks on both tables | `NOT VALID`, then `VALIDATE CONSTRAINT` |
| Add unique constraint | Builds under lock | Unique index concurrently, then `ADD CONSTRAINT ... USING INDEX` |
| Change type | Most rewrite the table | New column + expand/contract. Widening `varchar` is free |
| Drop column | Old code using `SELECT *` or an ORM column list breaks | Remove from code first, then drop |

**MySQL**: state the algorithm so it errors rather than silently copying: `ALTER TABLE t ADD COLUMN c INT, ALGORITHM=INSTANT;` (8.0.12+; any position from 8.0.29). `INPLACE` allows writes on the primary, yet a long one stalls replicas that replay it serially. For copies use **gh-ost** (reads the binlog, no triggers, pausable, throttles on lag, no foreign keys) or **pt-online-schema-change** (triggers).

Process: migrations versioned in the repository, run by one job and not at app startup by every pod, linted in CI (squawk, strong_migrations), rehearsed on production-size data, and forward-only: fix with a new migration.

## Backfills

```sql
-- repeat, moving :last forward, until no rows
UPDATE orders SET channel = 'web'
WHERE id > :last AND id <= :last + 5000 AND channel IS NULL;
```
Batch by primary key range, commit each batch, make it idempotent and resumable, and throttle on replication lag and p99 latency. Dual writes must be live *before* the backfill starts, or rows slip between.

Time estimate: 500 M rows ÷ 5,000 = 100,000 batches. At 50 ms work plus 50 ms pause: 10,000 s, 2.8 hours. In Postgres the backfill creates 500 M dead rows, so expect table growth and plan vacuum. An index on the new column goes on afterwards.

## Moving data between systems

1. **Dual-run foundation**: target schema, type mapping, per-table ownership.
2. **Snapshot** at a known log position (`REPEATABLE READ` plus slot, or GTID).
3. **Stream changes** from that position by CDC (Debezium, DMS, native logical replication).
4. **Verify**: row counts, then checksums by key range, then shadow reads comparing answers.
5. **Cut over**: stop writes, wait for zero lag, advance sequences, switch, resume. Usually seconds to minutes.
6. **Reverse stream** new → old, so rollback loses nothing.

Snapshot time: 2 TB at 100 MB/s is 20,000 s, 5.6 hours, and the source must keep its log that long. Common data bugs: time zones, character sets and collation, zero dates, empty string vs NULL (Oracle), numeric precision, and case sensitivity.

Cross-engine moves are app rewrites as well as data moves. See Addepar's [Mongo data migration](https://medium.com/build-addepar/migrating-mountains-of-mongo-data-63e530539952).

## Avro and schema evolution

Avro is a compact binary format whose container files embed the writer's schema in the header, so a file remains readable years later without separate definitions. The reader supplies its own schema, and Avro **resolves** the two by field name: missing fields take the reader's default, unknown ones are skipped. An exporter can derive the schema from the source table's columns, so a changed table simply produces files with a new schema.

| Change | Backward (new reader, old data) | Forward (old reader, new data) |
|---|---|---|
| Add field with default | Yes | Yes |
| Add field without default | No | Yes |
| Remove field that had a default | Yes | Yes |
| Rename | Only with an alias | No |
| int → long | Yes | No |

In Kafka, messages carry a schema ID and a registry stores the schemas and enforces compatibility. For bulk transfer to analytics, Parquet is generally preferable because it is columnar; Avro is better for row-by-row streams.

> Source correction: Protobuf and Thrift schemas evolve safely too, through numbered field tags. Avro's difference is that the schema travels with the data and generated code is optional, not that the others cannot change.

## Version upgrades

| Method | Downtime | Rollback |
|---|---|---|
| In-place (`pg_upgrade --link`, MySQL in-place) | Minutes | Restore, or a standby kept aside |
| Logical replication to a new cluster (blue/green) | Seconds | Reverse replication |
| Rolling replicas, then promote (MySQL) | Seconds | Limited: new-to-old replication is unsupported |

Before: replay production queries on the new version and compare plans and errors; check extensions, removed features, changed defaults (MySQL 8.0 authentication and collation), and collation library versions. After: run `ANALYZE`, as Postgres before 18 does not carry over planner statistics. Logical replication does not copy DDL, and sequence values must be advanced by hand at cutover (check your version).

**Effort versus downtime.** Twitch (2016, same article as above) moved a Postgres major version by building a parallel cluster fed by logical replication (Slony then, built in now). Writes stopped for about a minute, the copy took about a day, and preparation took weeks. Budget for the preparation.

**What a version jump breaks.** [Facebook's MySQL 5.6 to 8.0 migration](https://engineering.fb.com/2021/07/22/data-infrastructure/mysql/) (2021, several years in and unfinished when written) moved each replica set through five steps: add 8.0 replicas without traffic, give them reads, allow one to be promoted, take reads off 5.6, remove 5.6. Each step could be reversed for one replica set through a config change. What they hit is a good test list:

| Found | Detect it by |
|---|---|
| Column names that became reserved words (`groups`, `rank`), unquoted in queries | Replaying captured production queries on the new version |
| New default collation, so tables created by replayed DDL differ between versions | Naming character set and collation in every `CREATE TABLE`; comparing schemas |
| More deadlocks from `INSERT ... ON DUPLICATE KEY UPDATE` under repeatable read | Only production showed it; rollback mattered. Lowering the isolation level fixed it, which requires row-based replication |
| Scripts that parse logs, `SHOW` output or dump files | Running all automation against both versions |
| Higher memory use, lock contention when many clients connect at once | Load tests at real connection counts |

Two decisions made it harder. Skipping 5.7 ruled out in-place upgrades, so each server was rebuilt from a logical dump, which takes days on large ones, and it removed the release that would have issued deprecation warnings. Private patches took a couple of years: over 2,300 evaluated and 1,500 ported. Once a new-version primary is promoted, retire the old replicas quickly, because the first use of a new feature breaks replication to them.

[Adyen updating a 50 TB PostgreSQL database](https://medium.com/adyen/updating-a-50-terabyte-postgresql-database-f64384b799e7) covers the large-Postgres side (not opened).

## Replacing a primary

Every upgrade, host failure and failover drill ends in the same operation, so make it routine. Election theory and replication modes are in sd-data-scaling; this is the part applications notice.

**Proxy pattern: [Yelp](https://engineeringblog.yelp.com/2020/11/minimizing-read-write-mysql-downtime.html)** (2020, MySQL, hundreds of thousands of queries/s). Orchestrator instances agree by Raft that the primary is dead, set it read-only, choose a replica, repoint the others and make it writable. A hook updates service discovery, and ProxySQL, watching that record, reroutes. Writes fail for seconds, but no client reconnects, because applications stay attached to the proxy and the proxy already holds connections to the new primary. Details worth copying:
- If discovery ever lists two primaries, the proxy config script changes nothing and pages someone. An outage is easier to repair than divergent data.
- The same script refuses to remove most servers at once, so an empty answer from a broken registry cannot empty the pool.
- Automatic promotion never crosses data centres.
- A replica counts as healthy only when restored, caught up *and* warmed with another server's buffer pool.

**Consensus inside the server: [Meta's MySQL Raft](https://engineering.fb.com/2023/05/16/data-infrastructure/mysql-raft-meta/)** (2023). External scripts used to coordinate promotion, and their corner cases kept multiplying. Moving leadership and membership into the replicated log cut failover from 20-40 s to about 2 s (a heartbeat every 500 ms, election after three misses) and planned promotion to about 300 ms, at equal write latency. Commits need 2 of 3 copies in the leader's own region: one MySQL and two log-only members. The cost is availability: two unhealthy members in that region stop writes. So prompt member replacement became the main operational work, and a manual tool exists to recover a lost quorum.

For most teams the first pattern, or a managed service with a proxy, is enough. The second is reasonable to *use* (Group Replication, or a distributed SQL product), not to build.

**Client side, whichever you choose**: retry writes that fail with a read-only or connection error, with backoff and an idempotency key; cap connection lifetime and DNS caching; rehearse a planned switch every month.

## Backups

Physical base backup plus continuous log archive gives point-in-time recovery (pgBackRest, WAL-G, XtraBackup, or managed). Logical dumps suit small databases and single tables. Keep copies in another account or region with deletion protection. A backup counts only after a timed restore: schedule restores and record the duration, which *is* your recovery time. Recovery planning is in sd-reliability.

## Failure modes

| Symptom | Cause | Fix |
|---|---|---|
| "too many clients" after a deploy | Old and new pods both hold pools | Smaller pools; proxy; lower surge |
| Pool timeouts while DB CPU is idle | Connections held during external calls, or leaked | Shorten transactions; leak detection |
| Database slow, connections pinned at maximum | Slow query multiplied by retries | Kill the query, shed load, fix it, back off with jitter |
| Total stall within seconds of an ALTER | Lock queue | Cancel the ALTER; add `lock_timeout` |
| Odd errors only through the proxy | Session state in transaction mode | `SET LOCAL`; dedicated session pool |
| Uneven load after failover | Long-lived connections stay put | `maxLifetime`; short DNS TTL |
| Writes fail on a promoted node | Sequence behind, or read-only flag | Cutover checklist |

## Monitoring

Pool: in use, waiting, acquire time p99, timeouts. Server: active vs idle vs idle-in-transaction, wait events, longest transaction, blocked sessions, replication lag, slot size, transaction ID age, free disk with days to full. Migrations: batch rate, lag, invalid indexes, unvalidated constraints.

## Cases

Read, and used above: Twitch (client isolation, upgrade), Facebook (MySQL 8.0), Yelp and Meta (replacing a primary).

Not opened, listed by title: [MySQL at Uber](https://www.uber.com/en-SG/blog/mysql-at-uber/) on fleet automation, [Airbnb's financial reporting](https://medium.com/airbnb-engineering/tracking-the-money-scaling-financial-reporting-at-airbnb-6d742b80f040) and [TransferWise's analytics database](http://tech.transferwise.com/scaling-our-analytics-database/) on reporting loads.
