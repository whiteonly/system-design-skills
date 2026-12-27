# Replication lag and read replicas

> The Shopify case was read from the linked post in December 2026. Product limits, defaults and other company details are recalled; check current docs before relying on a figure.

## Read replica pattern

Writes go to the leader, eligible reads go to followers. It works when reads dominate and most of them tolerate slight staleness. Before adding replicas, check that caching or an index is not cheaper, and that the leader is read-bound.

The pattern's cost is one question asked of every read: *how old may this answer be?* Classify by screen, not by table:

| Read | Tolerance | Where |
|---|---|---|
| Read inside a write transaction, or used to decide a write | None | Leader |
| User looking at what they just changed | Must include own write | Leader or caught-up follower |
| Other people's content, listings | Seconds | Any follower under a lag limit |
| Reports, exports | Minutes | Dedicated follower |

A read-modify-write whose read came from a follower is a lost update waiting to happen, even at 10 ms lag.

## Read-your-writes

What the user sees when it is missing: an order is placed, the next page says it does not exist, and they order again.

| Technique | How | Trade-off |
|---|---|---|
| Return the written row | Response of the write carries new state | Handles most cases free; page reloads not covered |
| Time pin | After a write, that user reads the leader for T seconds (cookie or session) | Simple; wrong when lag > T; T should follow the measured p99 lag |
| Position token | Save the commit position; read a follower only once it passed it | Exact; needs plumbing across services |
| Sync apply | Commit waits for apply on the followers | Exact and transparent; slower writes, stalls on a slow follower |
| Always leader for critical reads | Tag the endpoints | Easy; leader load grows |

Position token in Postgres:
```sql
-- leader, after commit
SELECT pg_current_wal_insert_lsn();                       -- give to client, e.g. 16/B374D848
-- follower, before the read
SELECT pg_last_wal_replay_lsn() >= '16/B374D848'::pg_lsn; -- false: retry briefly, then leader
```
In MySQL, get the GTID with `session_track_gtids = OWN_GTID`, then on the follower:
```sql
SELECT WAIT_FOR_EXECUTED_GTID_SET('3E11FA47-71CA-11E1-9E33-C80AA9429562:23', 0.05); -- 0 = applied, 1 = timeout
```
Bound the wait (50 ms here) and fall back to the leader, but **limit the fallback rate**. If lag spikes and every read falls back, the leader dies next. Shed or serve stale for non-critical screens.

With several devices, a cookie is not enough: store the latest token per user in a shared store.

## Monotonic reads and other guarantees

- **Monotonic reads**: refreshing must not go back in time. It happens when consecutive requests hit followers with different lag. Route a session to the same follower by hashing the session ID; on follower loss, one jump back is possible.
- **Consistent prefix**: seeing an answer before its question. It appears across shards, because each shard replicates independently. Keep causally related rows on one shard.
- **Bounded staleness**: drop followers above a limit from the pool. Keep a minimum pool size so that a write burst that delays all followers does not empty it.

Formal definitions live in `sd-consistency-transactions`.

**Case: sticky reads in a proxy.** Shopify ([2021](https://shopify.engineering/read-consistency-database-replicas)) had jobs that build one result from several queries. Spread over followers with different lag, a parent row could appear and its children not. They weighed three options: waiting for every follower (gives up the benefit), GTID tokens (exact, but needs an agent on each follower telling the proxy its position; more than they needed), and one follower per series of reads. They took the last, opt-in, inside their fork of ProxySQL. The application only adds a comment:
```sql
/* consistent_read_id:7b0c... */ SELECT ... ;   -- same UUID for all queries of one job
```
Two details to copy if you build this:
- Index into the list of **configured** servers, then pick again only if that one is down. Indexing into the list of *healthy* servers remaps many series whenever any server drops out.
- Turn off later load-balancing steps for these queries. ProxySQL corrected connection counts after selection and silently moved a small share of reads.

It gives a coherent timeline, not freshness: the user's own write may still be missing. A flapping follower breaks it without any error, so use tokens where that matters.

## Database middleware and routing

| | Routing in application | Proxy / middleware |
|---|---|---|
| Examples | Framework multi-DB support, driver options (`target_session_attrs`, replica read preference) | ProxySQL, MySQL Router, Pgpool-II, RDS Proxy class products, Vitess gateway |
| Knows intent | Yes: code knows if a read is critical | Only from SQL text, comments, transaction state |
| Topology changes | Every service must learn them | One place |
| Languages | A library for each | Any client that speaks the protocol |
| Cost | Drift between services | Extra hop (often 0.2-1 ms), another highly available tier, protocol gaps |

A proxy speaks the database's wire protocol, so clients connect as if to the database. It can split reads and writes, pool connections, route by user, schema or statement, drop lagging followers, queue during failover and block bad queries. Run at least two instances behind a load balancer or as sidecars, otherwise it becomes the single point of failure.

What naive read/write splitting breaks:
- `SELECT ... FOR UPDATE`, functions with side effects, and reads inside a transaction must go to the leader.
- Session state (temporary tables, `SET`, advisory locks, prepared statements) conflicts with transaction pooling.
- `LAST_INSERT_ID()` / `currval` must stay on the same connection.

A safe rollout: default everything to the leader, then opt in query families, starting with the largest tolerant ones. The opposite default produces rare bugs nobody can reproduce.

ProxySQL sketch (hostgroup 10 writer, 20 readers):
```sql
INSERT INTO mysql_query_rules(rule_id,active,match_digest,destination_hostgroup,apply) VALUES
 (1,1,'^SELECT.*FOR UPDATE',10,1),
 (2,1,'^SELECT .* FROM product_listing',20,1);   -- opt-in family only
UPDATE mysql_servers SET max_replication_lag = 2 WHERE hostgroup_id = 20;
LOAD MYSQL QUERY RULES TO RUNTIME; LOAD MYSQL SERVERS TO RUNTIME;
```

## Measuring lag correctly

| Metric | Trap |
|---|---|
| Postgres `now() - pg_last_xact_replay_timestamp()` | Grows forever while the leader is idle |
| MySQL `Seconds_Behind_Source` | Measures the applier against received log; can read 0 when the network thread is behind, NULL when stopped |
| Byte lag (`pg_wal_lsn_diff`) | Honest, but not time |

The reliable measure is a **heartbeat row**: the leader updates a timestamp each second (`pt-heartbeat` does it), followers compare. It covers the whole path, including cascades.

```sql
SELECT application_name, state, sync_state,
       pg_wal_lsn_diff(pg_current_wal_lsn(), sent_lsn)   AS not_sent,
       pg_wal_lsn_diff(sent_lsn, flush_lsn)              AS net_or_disk,
       pg_wal_lsn_diff(flush_lsn, replay_lsn)            AS replay
FROM pg_stat_replication;
```
`not_sent` large: leader CPU or network. `net_or_disk`: link or follower disk. `replay`: single-thread apply, lock conflicts or I/O.

Alert on the p99 and maximum, not the mean, and on lag *rate*: if lag grows 0.2 s per second, a 10-minute burst yields 120 s of lag. After it, catch-up time = lag × ingest / (apply − ingest).

## Causes and fixes

| Cause | Signature | Fix |
|---|---|---|
| Huge transaction (million-row update, big delete) | One step in lag, then recovery | Batches of 1,000-10,000 rows with a pause that watches lag |
| DDL | Lag equals DDL duration | Online schema tools (gh-ost, pt-osc), concurrent index build |
| Serial apply | One hot CPU on the follower | Parallel workers; MySQL writeset-based dependency tracking; fewer, smaller write amplifications |
| Table without a primary key under row format | Follower scans the table per row | Add the key; never ship tables without one |
| Under-sized follower | Disk or memory saturated | Same class as leader; replay needs random reads |
| Long query on follower | Replay paused | See below |
| Many followers on one leader | Leader network saturated | Cascade or fewer followers |

**Prefetching for a serial applier.** YouTube once kept up by reading ahead in the MySQL binary log and loading the affected rows into memory, so that the single apply thread waited for RAM instead of disk ([overview, 2024](https://newsletter.systemdesign.one/p/vitess-mysql)). It bought time and did not remove the limit, and sharding followed. The overview says MySQL replication is single-threaded; parallel apply has existed since 5.6 (per schema) and 5.7 (within a schema), so try workers first.

**Throttle bulk work on lag.** Every backfill and batch job should ask "is lag under 1 s?" before the next chunk. GitHub's article on [mitigating replication lag](https://githubengineering.com/mitigating-replication-lag-and-reducing-read-load) covers this problem; their open-source throttler is `freno`.

**Replay conflicts (Postgres).** A follower query may need rows that replay wants to remove. Choose one:
- `max_standby_streaming_delay` (30 s default): let replay wait, then cancel the query. Low for serving followers, high for a report follower.
- `hot_standby_feedback = on`: the leader keeps the old rows. No cancellations, but a forgotten 6-hour report causes bloat on the leader.

## Incident runbook: lag is climbing

1. Is it one follower or all? One: its hardware or queries. All: the leader's write stream.
2. Find the writer: long transactions, batch jobs, DDL, a deploy. Pause it.
3. Protect the leader: cap fallback traffic, serve cached or stale where allowed.
4. Remove the worst follower from the pool, keeping the minimum pool.
5. If catch-up will take longer than a reseed, reseed: 500 GB at 200 MB/s is about 42 minutes.
6. Do not fail over to a follower that is behind.
