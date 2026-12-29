# Replication

> The MySQL 8.0 and SQL Server pages linked here were read in December 2026. Product limits, defaults and company details are otherwise recalled; check current docs before relying on a figure.

Keeping the same data on several nodes. Reasons, which pull in different directions: survive a node loss, serve more reads, sit near users, isolate reports and backups. Lag and stale reads are in [replication-lag.md](replication-lag.md); promotion is in [failover.md](failover.md).

Terms: leader = primary = source (older texts: master); follower = replica = standby (older: slave).

## Choosing a topology

| | Single leader | Multi-leader | Leaderless (Dynamo style) |
|---|---|---|---|
| Who takes writes | One node per shard | Several, usually one per region | Any replica of the key |
| Write conflicts | None | Yes, resolved after commit | Yes, resolved on read or repair |
| Loss of a node | Failover pause | Other leaders continue | No pause while a quorum is up |
| Read scaling | Add followers | Add followers per leader | Add nodes; tune R |
| Typical | Postgres, MySQL, MongoDB sets, Kafka partitions | MySQL/Postgres active-active add-ons, CouchDB, DynamoDB global tables | Cassandra, ScyllaDB, Riak |
| Pick when | Default | Region-local writes must continue while cut off | Very high write rate, key access, simple merges |

Consensus-replicated systems (Spanner, CockroachDB, TiDB, etcd) are single leader per range, with commits agreed by a majority and election built in. They remove most hand-made failover, and cost a majority round trip per commit.

## Leader-follower

### Mechanism
1. The leader writes the change to its log (WAL, binlog, oplog) and commits.
2. A sender streams the log from the position each follower asks for.
3. The follower stores it (receive), flushes it, then applies it (replay). These are three separate positions, and the gaps between them tell you what is slow.
4. A new follower starts from a base backup taken at a known position, then streams from there.

Cascading (followers of followers) reduces leader network load at the cost of extra lag and a wider failure when a middle node dies.

### Capacity: what replicas buy
Each node can do C operations/s. All W writes are replayed everywhere, so a follower has only C − W left for reads. For read load R you need `n = R / (C − W)` followers.

With C = 10,000 and R = 40,000: W = 2,000 needs 5 followers; W = 8,000 needs 20. As W nears C, no number of followers helps: shard. (Row-based replay is usually cheaper than the original statement, so measure your own replay cost.) Add one follower as failover headroom.

**Size for the day after a failure.** Take 50,000 reads/s and 1,000 writes/s, the figures of a 2026 [replication lesson](https://algomaster.io/learn/system-design/database-replication), which gives five followers 10,000 reads each. With C = 13,000 each node carries 11,000 operations, or 85%. Lose one follower, or promote one, and the other four carry 12,500 + 1,000 = 13,500, which is 104%. The failover then causes the next outage. With six followers the same loss leaves five at 11,000.

### Log formats

| Format | Sends | Good | Bad |
|---|---|---|---|
| Statement | SQL text | Small for bulk updates | Non-deterministic functions, order-dependent `LIMIT` updates diverge |
| Physical / WAL | Page-level bytes | Exact, cheap, whole cluster | Same major version and architecture; no table filter |
| Logical / row | Row before and after | Cross-version upgrades, subsets, CDC | Large for bulk changes; DDL and sequences often handled separately |
| Trigger based | Whatever you code | Any engine | Overhead inside each write |

Logical replication is the standard route for major version upgrades with seconds of downtime. In Postgres check, for your version, whether DDL and sequences are carried; traditionally neither is.

**MySQL** ([8.0 manual](https://dev.mysql.com/doc/refman/8.0/en/replication.html)): asynchronous by default, with semi-sync and deliberately delayed replicas as options; fully synchronous replication is a property of NDB Cluster, a different engine. Formats are statement, row, or mixed. Followers track either a binlog file and offset or global transaction IDs (GTID). Prefer GTID: there are no file positions to match when a follower is pointed at a new leader. The manual's consistency promise for GTID holds only once every committed transaction has also been applied on the follower, so it says nothing about lag.

**SQL Server** ([types of replication](https://docs.microsoft.com/en-us/sql/relational-databases/replication/types-of-replication)) uses its own names:

| Type | What it does | Use for |
|---|---|---|
| Snapshot | Sends the entire set each time, tracks nothing between | Small or rarely changed data; first copy for the others |
| Transactional | Streams changes in commit order, keeping transaction boundaries | Read copies, reporting |
| Peer-to-peer, bidirectional | Transactional in both directions, between several or exactly two servers | Multi-writer; partition the writes |
| Updatable subscription | A subscriber's change goes to the publisher first, then to the others | Occasional writes at the edge |
| Merge | Triggers track changes on both sides; they exchange the net difference when connected | Devices that work offline; conflicts expected |

## Synchronous, semi-synchronous, asynchronous

| Mode | Commit returns when | Data lost if leader dies | Latency | If a follower dies |
|---|---|---|---|---|
| Async | Local flush | Unshipped tail of the log | Local only | Nothing |
| Semi-sync | At least one follower has *received* it | None if you promote a follower that acknowledged | + 1 round trip | Waits or degrades to async |
| Sync, flushed | Named followers flushed | None on those | + round trip + flush | Writes block |
| Sync, applied | Named followers applied | None, and they read fresh | + replay too | Writes block |
| Quorum / majority | k of n flushed | None while a majority survives | k-th fastest follower | Continues |

Requiring *all* followers synchronously makes availability worse with each one added. Use "any k of n".

**Postgres**, one of two nearby standbys must flush:
```ini
synchronous_standby_names = 'ANY 1 (az_b, az_c)'
synchronous_commit = on          # off | local | remote_write | on | remote_apply
```
`synchronous_commit` can be set per transaction, so payments can use `on` while click counters use `local`. If no named standby is available, commits hang; the row is already committed locally, so a cancelled client may see the data later.

**MySQL 8.0.26+ names**:
```ini
rpl_semi_sync_source_enabled = ON
rpl_semi_sync_source_wait_for_replica_count = 1
rpl_semi_sync_source_wait_point = AFTER_SYNC   # do not expose a row before the ack
rpl_semi_sync_source_timeout = 10000           # ms, then silently ASYNC
```
The timeout is the trap. After 10 s without an ack (the default) the source continues asynchronously. For zero loss raise it very high, accept the stall, and alert on `Rpl_semi_sync_source_status`.

Latency check: same-zone round trip about 0.1-0.5 ms, cross-zone about 0.5-2 ms, US East to Western Europe about 70-80 ms. Sync within a region is normally fine. Sync across oceans caps a contended row at roughly 1000 / 75 ≈ 13 sequential updates/s.

## Multi-leader

Useful for region-local writes, offline clients (each device is a leader) and collaborative editing. Within one region it is rarely worth it.

It does **not** multiply write capacity for fully replicated data: every leader still applies every write. It buys write *availability* and *local latency*.

Conflicts, cheapest strategy first:
1. **Avoid**: route each record to a home leader. Conflicts then appear only during a home move or failover. Do this if you can.
2. **Partition the key space**: separate ID ranges, or MySQL `auto_increment_increment = 2` with offsets 1 and 2. This prevents insert collisions, not update conflicts.
3. **Merge by type**: counters, sets, maps as CRDTs. Correct only if the merge matches the business meaning.
4. **Last writer wins**: simple, loses one of the writes, and depends on clocks. Only for data where the older value has no worth.
5. **Record and ask**: keep both versions, resolve in the app.

Constraints that conflict resolution cannot rescue: uniqueness, non-negative balances, seat allocation. Two leaders can each accept a valid write whose combination is invalid. Keep those tables single-leader or use consensus.

Topology: all-to-all tolerates a node loss but can deliver an update before the insert it depends on; ring and star topologies break at one node. Writes carry origin IDs so they do not loop forever.

## Leaderless

A coordinator sends the write to all N replicas and returns after W acknowledge; reads ask R. With `R + W > N` the sets overlap, so a read meets at least one replica with the latest acknowledged write.

| N=3 | Survives for writes | Survives for reads | Note |
|---|---|---|---|
| W=2, R=2 | 1 down | 1 down | Usual choice (`QUORUM`) |
| W=1, R=1 | 2 down | 2 down | Fast, stale reads expected |
| W=3, R=1 | 0 down | 2 down | Rarely sensible |

Overlap is not linearizability. Concurrent writes, a write that succeeded on fewer than W nodes and was not rolled back, sloppy quorums, and clock-based LWW all allow surprises. For compare-and-set use the consensus path (Cassandra lightweight transactions).

Convergence comes from three mechanisms, and you need all three:
- **Hinted handoff**: a peer holds writes for a down node for a limited window (3 hours by default in Cassandra).
- **Read repair**: a read that sees disagreement fixes it. Cold keys are never read, so never fixed.
- **Anti-entropy repair**: Merkle trees compare ranges and copy differences. In Cassandra finish a full repair within `gc_grace_seconds` (10 days by default), or deleted rows can come back, because a replica that missed the tombstone still has the data after others purged the tombstone.

Multi-DC: `LOCAL_QUORUM` keeps latency local and replicates to other DCs asynchronously. Uber's [Herb](https://eng.uber.com/herb-datacenter-replication/) is a case of a purpose-built cross-datacenter engine for a datastore.

## Replica count and placement

- Two copies: a failure leaves no redundancy during rebuild. Three is the usual floor for durable data.
- Majority systems need odd counts: 3 tolerates 1 failure, 5 tolerates 2, 4 still tolerates only 1.
- Put copies in different failure domains (zones, racks) and tell the database about them.
- Rebuild time matters as much as count: 2 TB at 100 MB/s is 20,000 s, about 5.6 hours of reduced redundancy. Smaller shards rebuild faster.
- Dedicated roles: failover candidate (same size as the leader, no reporting load), read followers, one delayed follower (for example 1 hour) for operator mistakes, one for backup or CDC.

## Failure modes

| Symptom | Cause | Fix |
|---|---|---|
| All commits hang | Sync standby gone, no spare | `ANY k` over more standbys; alert on count of sync candidates |
| Leader disk fills | Replication slot or binlog kept for a dead follower | Cap (`max_slot_wal_keep_size`), alert, drop slot, rebuild |
| Follower cannot resume | Leader recycled the log it needs | Archive the log, longer retention, or reseed |
| Rows differ between nodes with no error | Statement format, writes on a follower, skipped errors | Row format, `super_read_only`, periodic checksums |
| Deleted rows return | Repair not finished within tombstone grace | Schedule repair; rebuild nodes that were down too long |
| Long reports cancelled on follower | Replay conflicts with the query snapshot | See replay conflicts in replication-lag.md |

Verify copies instead of assuming them: chunked checksums (`pt-table-checksum`), or independent comparison from outside. For a copy that always trails, equality checks flag nearly everything; the similarity score Yelp used is explained under Reconciliation in [change-data-capture.md](change-data-capture.md#reconciliation).

## What to monitor

Send, flush and replay positions per follower in bytes and seconds; sync state and number of eligible sync standbys; commit latency split into local flush and wait for ack; slot retained bytes; replay errors; leaderless: hints stored, repair age per range, read-repair rate, unavailable errors.

## Source corrections

- Introductory texts say followers replay on one thread. MySQL has had parallel apply for years, and since 8.0.27 defaults to 4 workers. Booking.com's [series on MySQL parallel replication](https://medium.com/booking-com-infrastructure/evaluating-mysql-parallel-replication-part-4-annex-under-the-hood-eb456cf8b2fb) covers the topic. Postgres physical replay is still essentially one process; check your release notes.
- The MySQL manual lists faster writes among the benefits of read replicas. That is only the relief from moving reads away; the leader's own write ceiling does not rise.
- Asynchronous replication is not usually a scheduled batch. It is a continuous stream that is normally well under a second behind.
- "Failover is simple and automatic" for two leaders holds only if traffic to the lost leader was already conflict free; its unshipped writes surface later as conflicts.
