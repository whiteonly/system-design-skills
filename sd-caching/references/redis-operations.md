# Redis: persistence, replication, Sentinel, Cluster

Contents: [Choosing a deployment](#choosing-a-deployment) · [Evolution](#how-the-architecture-evolved) · [Persistence](#persistence-rdb-aof-and-both) · [Big keys and persistence](#big-keys-and-persistence) · [Replication](#replication) · [Sentinel](#sentinel) · [Cluster](#cluster) · [Production config](#production-configuration) · [Monitoring](#monitoring) · [Rolling a fleet](#rolling-a-fleet) · [Incidents](#incident-table) · [Deeper](#deeper)

Defaults below were checked against `redis.conf` and redis.io in December 2026. Valkey differences are marked.

## Choosing a deployment

| Need | Choose |
|---|---|
| Disposable cache, origin survives a cold start | Single node, no persistence |
| Cache whose loss hurts | Primary + replica across zones + Sentinel, or managed equivalent |
| Data or throughput beyond one node | Cluster |
| Cannot lose acknowledged writes | Not open-source Redis alone. Use a consensus-backed store or a managed variant with a durable log. AWS MemoryDB is one; [ElastiCache](https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/WhatIs.html) node-based Valkey clusters can now also enable a Multi-AZ transaction log. Check whether writes wait for that log |
| No capacity planning wanted | A serverless offering. ElastiCache Serverless scales memory, compute and network itself; a node-based cluster gives control over node type, zones and patch timing. Compare price at your steady load |

Stay unsharded while you can: Cluster limits multi-key operations, transactions and scripts to one slot. Move when memory approaches ~25 GB per node, when the primary's core stays above ~60%, or when the NIC fills. **Reads** alone can be scaled with replicas and local caching first.

## How the architecture evolved

| Release | What it brought |
|---|---|
| 2009-2010, 1.x | Single server, RDB snapshots, basic replication, AOF from 1.1 |
| 2.6 (2012) | Lua scripting |
| 2.8 (2013) | Partial resync (`PSYNC`), the stable second version of Sentinel |
| 3.0 (2015) | Cluster with 16,384 slots |
| 4.0 (2017) | Modules, `UNLINK`/lazy free, LFU, mixed RDB+AOF format, `PSYNC2` |
| 5.0 (2018) | Streams |
| 6.0 (2020) | I/O threads, ACLs, TLS, RESP3, client-side caching |
| 7.0 (2022) | Functions, multi-part AOF, sharded Pub/Sub, listpack everywhere |
| 7.4 (2024) | Hash-field expiry; licence change; Valkey forks from 7.2.4 |
| 8.0 (2025) | Search, JSON, time series and probabilistic types in the main distribution; AGPLv3 option |
| 8.4 | Atomic slot migration, `SET ... IFEQ` |
| 8.6 (2026) | `HOTKEYS`, LRM eviction |
| 8.10, 8.12 (2026) | Compact hashes, `BACKUP`; `BLESS`, Roaring bitmaps, set-member expiry |

Each step answered a limit of the one before: restart loses data (persistence), one node dies (replication), a human must fail over (Sentinel), one node is too small (Cluster), the network is the bottleneck (I/O threads).

> Source correction: one source dates persistence and replication to 2.8 in 2013 and Redis 5.0 to 2017. Snapshots, AOF and replication existed years before 2.8, which added *partial* resync. Redis 5.0 became stable in October 2018. A beta Sentinel also predates 2.8.

## Persistence: RDB, AOF and both

**RDB.** A compact point-in-time file. `BGSAVE` forks; the child writes the snapshot while the parent keeps serving. Memory is shared copy-on-write: when the parent changes a page, the kernel copies that page (4 KB), and the child still sees the old one. Default save points: after 3600 s with 1 change, 300 s with 100, 60 s with 10,000. You lose everything since the last snapshot.

**AOF.** Appends each write command *after* executing it. A write-after log cannot contain invalid commands and does not delay execution, but a crash between execution and log loses that write. Rewriting compacts it: 100 increments become one `SET`. Since 7.0 it is multi-part: one base file plus incremental files and a manifest, which removed the old in-memory rewrite buffer.

| `appendfsync` | Loses on power failure | Cost |
|---|---|---|
| `always` | Nothing acknowledged (fsync before reply, grouped per event-loop pass) | Bounded by disk fsync latency |
| `everysec` (default) | About 1 s, up to ~2 s if fsync is stalled | Small |
| `no` | Whatever the OS had not flushed, often up to ~30 s | None from fsync |

A mere process crash loses nothing already passed to `write()`; the kernel still has it.

**Both (recommended when data matters).** `aof-use-rdb-preamble yes` (default) writes the base file in RDB format, so restart is fast and the tail is precise. If AOF is on, Redis loads AOF at startup, not `dump.rdb`.

**Trap:** enabling AOF by editing the config and restarting starts from an *empty* AOF and appears to wipe the data. Enable it live with `CONFIG SET appendonly yes`, wait for the rewrite, then persist the config.

**Trap:** a primary with persistence **off** and automatic restart comes back empty, and its replicas dutifully copy the emptiness. For a primary with replicas, enable persistence or disable auto-restart.

> Source correction: "persistence is off the critical path and does not block writes" is only mostly true. `fork()` stalls the main thread while page tables are copied, on the order of 10-20 ms per GB on typical virtual machines (measure `latest_fork_usec`). Copy-on-write adds latency and memory. And see the next section for `everysec`.

**Fork memory.** Worst case, every page changes during the save and memory doubles. Realistic: 20 GB dataset, 25% of pages touched, 5 GB extra. Set `vm.overcommit_memory = 1` or the fork can fail with "Can't save in background". With `stop-writes-on-bgsave-error yes` (default) a failed snapshot then **blocks all writes**: right for a database, surprising for a cache.

Valkey 9.2 introduced forkless save and full sync ([announcement](https://valkey.io/blog/forkless-save-and-full-sync/)). Evaluate it before depending on it.

**For a pure cache:** `save ""` and `appendonly no`. Consider keeping RDB if a cold start would overload the origin.

**Backups.** Copy the RDB off the host, restore it regularly, and compare key counts. Redis 8.10 adds the `BACKUP` command family.

## Big keys and persistence

| Mode | Effect of writing a large value |
|---|---|
| `always` | The main thread waits for the fsync of all those bytes. 5 MB at 200 MB/s is 25 ms, during which nobody is served |
| `everysec` | fsync runs in a background thread, **but** the main thread's `write()` can block when an fsync on the same file is in progress. Redis postpones the write for up to 2 s, then blocks. Watch `aof_delayed_fsync` |
| `no` | No fsync by Redis; `write()` can still stall when the kernel throttles dirty pages |

> Source correction: the claim that big keys never affect the main thread under `everysec` and `no` ignores that `write()` contention, and the rest of the cost: AOF growth triggers more rewrites, a rewrite forks, large page tables lengthen the fork, and rewriting a large value touches many pages for copy-on-write.

Also affected: replication backlog overrun (a 5 MB value replaces 5 MB of history), replica output buffers, slot migration, and load time. Fixes: keep values small (`failure-modes.md`), use fast disks, place persistence on a replica, and set `no-appendfsync-on-rewrite yes` if you accept a wider loss window during rewrites.

## Replication

Asynchronous. A replica connects with `PSYNC`; if the primary's **backlog** still covers the gap, only the difference is sent, otherwise a full RDB copy.

- **Size the backlog.** Default is 1 MB, which is far too small. `size = write bytes/s x outage to tolerate`: 20 MB/s x 60 s = 1.2 GB. Too small gives the *full-sync loop*: the sync takes longer than the buffer covers, so it restarts for ever.
- Replica output buffer default is `256mb 64mb 60`. Raise it for large datasets, or the link is cut in mid-sync.
- `repl-diskless-sync yes` (default in current versions) streams the RDB straight to sockets.
- Replicas serve **stale** reads. Monitor the offset difference in `INFO replication`.
- Replicas do not evict or expire on their own; they apply the primary's deletions. They do hide logically expired keys from reads.
- `WAIT 1 100` waits for one replica to acknowledge. It narrows the loss window but is not consensus: a failover may still choose a replica without the write. `WAITAOF` (7.2+) does the same for fsync.
- Limit split-brain loss: `min-replicas-to-write 1` and `min-replicas-max-lag 10` make an isolated primary refuse writes after about 10 s.

## Sentinel

For **unsharded** deployments. At least three Sentinel processes in separate failure zones do four jobs: monitor, notify, fail over, and tell clients the current primary.

```conf
sentinel monitor cache 10.0.0.11 6379 2        # quorum of 2
sentinel down-after-milliseconds cache 5000
sentinel failover-timeout cache 60000
sentinel parallel-syncs cache 1
```

Sequence: a Sentinel marks the primary *subjectively down* after 5 s without a valid reply; when the **quorum** agrees it is *objectively down*; a leader Sentinel is elected by a **majority of all Sentinels**; it picks a replica by priority, then replication offset, then run ID; others are repointed.

- Quorum only detects. A majority must still authorise, so 2 of 5 can agree that it is down and still be unable to act.
- Two Sentinels are pointless: losing one leaves no majority.
- Clients must ask Sentinel for the address (`SENTINEL get-master-addr-by-name`) and re-check on reconnect. A client with a hard-coded IP keeps writing to the old primary.
- Expect about 10-30 s of write unavailability with typical settings. Setting `down-after` too low causes false failovers, because a long fork or slow command looks like a dead node.
- Containers and NAT: set `sentinel announce-ip` and `announce-port`, or use hostnames.

## Cluster

**Sharding.** `slot = CRC16(key) mod 16384`. Each primary owns slot ranges. Nodes gossip on a second port (data port + 10000 by default); open it in the firewall. The specification targets up to about 1,000 nodes.

**Routing.** No proxy. A client keeps a slot map. `MOVED 3999 10.0.0.12:6379` means the slot lives there permanently: update the map. `ASK` means only this request goes there while the slot is migrating: send `ASKING` first and do not update the map.

**Hash tags.** Only the text inside the first `{...}` is hashed: `{user:42}:cart` and `{user:42}:prefs` share a slot, so `MGET`, `MULTI` and Lua work across them. Otherwise you get `CROSSSLOT`. Tagging by tenant puts a large tenant on one shard.

**Failover.** A node is suspected (`PFAIL`) after `cluster-node-timeout` (15,000 ms in the shipped file) and marked `FAIL` when a majority of primaries agree. Replicas wait `500 ms + random(0..500) ms + rank x 1000 ms`, where rank 0 has the freshest offset, then ask the primaries for votes. Expect a bit over the timeout, 15-20 s at defaults. Many teams set 5,000 ms.

**Loses writes in two ways:** the primary acknowledges, then dies before replicating; or a minority-side primary accepts writes until the timeout passes and discards them when it rejoins.

**Layout.** At least 3 primaries on separate hosts or zones, each with a replica elsewhere. If two of three primaries share a zone and it fails, no majority remains and there is no failover at all.

```bash
redis-cli --cluster create 10.0.1.1:6379 10.0.2.1:6379 10.0.3.1:6379 \
  10.0.2.2:6379 10.0.3.2:6379 10.0.1.2:6379 --cluster-replicas 1
redis-cli --cluster check 10.0.1.1:6379
redis-cli --cluster rebalance 10.0.1.1:6379 --cluster-use-empty-masters
```

**`cluster-require-full-coverage yes`** (default) stops the *entire* cluster when any slot is unowned. For a cache set it to `no`, so one lost shard costs one shard.

**Resharding.** Classic migration moves keys one at a time with `MIGRATE`: big keys block both sides, multi-key commands fail with `TRYAGAIN` meanwhile. Atomic slot migration (`CLUSTER MIGRATION` in Redis 8.4+, `CLUSTER MIGRATESLOTS` in [Valkey 9.0+](https://valkey.io/blog/atomic-slot-migration/)) moves whole slots. Reshard before memory is above ~70%.

**Database numbers.** Redis Cluster has only DB 0. Valkey 9.0 allows several through `cluster-databases`.

Alternatives: client-side sharding (simple, no online resharding), or a proxy such as Envoy or twemproxy (fewer connections, one more hop; why Twitter preferred this is in `distributed-multitier.md`). Whatever the routing, a retry after a network error can apply `INCR`, `LPUSH` or `APPEND` twice, and a list with one duplicate or missing element looks perfectly healthy. Retry only idempotent commands automatically. An outside overview: [Redis Cluster architecture](https://medium.com/opstree-technology/redis-cluster-architecture-replication-sharding-and-failover-86871e783ac0).

## Production configuration

Cache profile, 32 GB host:
```conf
maxmemory 22gb
maxmemory-policy allkeys-lfu
maxmemory-samples 10
save ""
appendonly no
lazyfree-lazy-eviction yes        # Redis defaults these to no; Valkey 8+ defaults to yes
lazyfree-lazy-expire yes
lazyfree-lazy-server-del yes
lazyfree-lazy-user-del yes
replica-lazy-flush yes
repl-backlog-size 1gb
maxmemory-clients 5%
timeout 300
tcp-keepalive 60
slowlog-log-slower-than 1000
latency-monitor-threshold 50
cluster-require-full-coverage no  # cluster only
```
Durable profile changes: `maxmemory-policy noeviction`, `appendonly yes`, `appendfsync everysec`, `save 3600 1 300 100`, `min-replicas-to-write 1`, a lower `maxmemory` for fork headroom.

Host: `vm.overcommit_memory=1`, transparent huge pages off, swap minimal, `somaxconn` at least equal to `tcp-backlog` (511), file descriptors above `maxclients` (10,000).

Security: never expose the port to the internet. Private network, TLS, ACL users per service with key patterns (`~cart:* +@read +@write -@dangerous`). `protected-mode` is a safety net, not a control.

Client: pooled or multiplexed connections, connect timeout ~1 s, command timeout 20-100 ms for a cache, retry with jittered backoff, periodic topology refresh for Cluster.

## Monitoring

| Signal | Source | Act when |
|---|---|---|
| Main-thread CPU | Per-core host metric, not the average | > 60-70% sustained |
| Memory | `used_memory / maxmemory`, `used_memory_rss` | > 85% where eviction is not expected |
| Fragmentation | `mem_fragmentation_ratio` | > 1.5, or < 1 (swapping) |
| Evictions, expirations | `evicted_keys`, `expired_keys` deltas | Change from baseline |
| Hit rate | `keyspace_hits`, `keyspace_misses` deltas | Falling against baseline |
| Fork | `latest_fork_usec` | > 100,000 |
| Snapshot | `rdb_last_bgsave_status`, `aof_last_write_status` | Not `ok` |
| fsync | `aof_delayed_fsync` | Rising |
| Replication | offset lag, `master_link_status`, `sync_full` | Link down; `sync_full` repeating |
| Clients | `connected_clients`, `blocked_clients`, `rejected_connections` | Near the limit; any rejection |
| Cluster | `cluster_state`, `cluster_slots_ok` | Not `ok`, below 16384 |

## Rolling a fleet

Heroku replaced every customer Redis for an embargoed vulnerability (CVE-2018-11218) within five weeks of being notified, a week before disclosure ([2018](https://blog.heroku.com/rolling-redis-fleet)). The order is reusable for any patch or resize:

1. Build and test a new image. Never patch a running server by hand.
2. Replace all **standbys** with the new image. Nobody notices, and it exposes most problems.
3. Primary, one instance at a time inside its maintenance window: confirm the standby is in sync, break the replication link, point the application at it, retire the old primary, create a new standby.
4. Do the unreplicated instances last, gradually.

Automation picks a safe concurrency, and replacements run only in the on-call engineer's working hours, because a fleet roll finds edge cases nobody has automated yet.

Two gaps to close yourself. Replication is asynchronous, so writes arriving between the sync check and the switch are lost unless you pause them: `CLIENT PAUSE <ms> WRITE`, or `FAILOVER` (Redis 6.2+, recalled), which pauses writes and waits for offsets to match. And clients that still hold the old address keep writing there, so shut the old primary down promptly.

## Incident table

| Symptom | Check | Likely cause |
|---|---|---|
| Periodic latency spikes, same interval | `LATENCY HISTORY fork`, save schedule | Fork, THP, AOF rewrite |
| Random spikes | `SLOWLOG GET`, `INFO commandstats` | O(N) command, big key |
| Spikes with a quiet slow log | `--intrinsic-latency`, CPU steal, swap | Host noise, network |
| `MISCONF Redis is configured to save RDB snapshots` | Disk space, overcommit | Failed `BGSAVE` blocks writes |
| Replicas resync endlessly | `sync_full`, buffer settings | Small backlog or output buffer |
| `CLUSTERDOWN` | `CLUSTER INFO`, slot coverage | Lost shard with full coverage required |
| `LOADING` | Logs | Restart reading a large file |
| Writes vanished after failover | Offsets at promotion | Asynchronous replication |
| OOM killer | RSS against RAM | No fork headroom, client buffers |

## Deeper

- [Cluster specification](https://redis.io/docs/latest/operate/oss_and_stack/reference/cluster-spec/) and [persistence docs](https://redis.io/docs/latest/operate/oss_and_stack/management/persistence/).
- Jepsen's Redis analyses, including the Redis-Raft report, for how failover loses data.
- Source: `rdb.c`, `aof.c`, `replication.c`, `sentinel.c`, and `cluster_legacy.c` in recent versions ([repository](https://github.com/redis/redis)).
- Operating Redis: [Trivago](http://tech.trivago.com/2017/01/25/learn-redis-the-hard-way-in-production/) (listed, not opened).
