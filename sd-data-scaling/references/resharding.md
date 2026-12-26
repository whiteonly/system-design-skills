# Resharding without downtime

> Notion, Figma and Twilio were read from the linked posts in December 2026. Product limits, tool flags and other company details are recalled; check current docs before relying on a figure.

Covers both the first split of a live monolith and later growth of a sharded system. The shape is always: copy, follow, verify, switch reads, switch writes, keep a way back, clean up.

## Choose the kind of move

| Move | When | Cost |
|---|---|---|
| **Relocate logical shards** to new servers | You already have buckets | Low: no row changes bucket |
| **Split a range** in two | Range or hash-range systems | Low to medium |
| **Double by replica promotion** | Buckets per server, followers present | Low: a follower keeps half the buckets, then both sides drop what they do not own |
| **First sharding** | Monolith | High: app changes dominate |
| **Change the shard key** | Wrong key | Highest: every row is rewritten and every query reviewed |

For 960 buckets going from 20 to 24 servers, the average falls from 48 to 40 each. The 20 old servers give 8 each, 160 buckets move, 16.7% of the data. Nothing else changes.

## Preparation for the first split

These steps take longer than the data movement, and can ship weeks ahead:

1. Add the shard key to every table; backfill it; make it `NOT NULL`; include it in keys and indexes.
2. Make every query carry it. Log violations in production until zero.
3. Remove cross-key transactions and joins, or move them behind an explicit path.
4. Replace auto-increment with globally unique IDs ([unique-ids.md](unique-ids.md)).
5. Put routing in place with **one** physical shard, and create logical shards as schemas or databases on it. From then on, going physical is only relocation.
   If the data cannot be rearranged yet, define each logical shard as a **view** over the existing table (`WHERE hash(key) >= lo AND hash(key) < hi`) and send all reads and writes through the views. Figma did this ([2024](https://www.figma.com/blog/how-figmas-databases-team-lived-to-tell-the-scale/)): the application behaves as sharded while the rows have not moved, rollout is by percentage, and going back is a config change that takes seconds. The views cost under 10% in the worst query measured. Test yours, since a view can change the plan.
6. Split by function first if that buys a year ([federation.md](federation.md)). Airbnb's [main database partitioning](https://medium.com/airbnb-engineering/how-we-partitioned-airbnb-s-main-database-in-two-weeks-55f7e006ff21) is that kind of move.

## The online procedure

| Phase | Action | Exit test | Way back |
|---|---|---|---|
| 1 Provision | Targets with schema, followers, backups, monitoring | Failover tested on targets | Delete them |
| 2 Follow | Record a log position P, start capturing changes | Stream healthy | Stop |
| 3 Backfill | Copy a snapshot at P in key-ordered chunks, throttled | All chunks done | Truncate |
| 4 Catch up | Apply changes since P | Lag under 1 s, steady | Restart from P |
| 5 Verify | Compare counts, checksums, dark reads | Zero unexplained differences for days | Fix, re-verify |
| 6 Switch reads | 1% → 100% by key range or tenant | Error and latency equal | Flip flag |
| 7 Switch writes | Short pause per shard, below | Writes on targets | Reverse stream |
| 8 Hold | Targets stream **back** to the source | A full business cycle | Switch back with no loss |
| 9 Clean up | Stop reverse stream, revoke access, archive, drop | Backup kept | None: this is the one-way door |

### Write cutover in detail
1. Block writes for the moving range at the router (queue or reject retryably). Revoke write permission on the source, so that forgotten cron jobs fail loudly.
2. Wait until the targets applied the source's final position.
3. Advance sequences on the targets past the source.
4. Start the reverse stream from this position.
5. Publish the new map version; open writes.

**Why reads move before writes.** Routers do not change their map at the same instant. If both flip together, one process writes to the new shard while another still reads the old one, and the row seems lost. Move reads first (the target is still following, so it has everything up to its lag), confirm that no read uses the old route, then move writes.

It usually lasts seconds. Set an abort limit (for example 10 s): if not caught up, reopen the source and try again later. Do it for one small shard first.

## Following changes: CDC or dual writes

**Prefer log-based CDC.** Order comes from the source, no application path is missed, and a failure leaves one system behind rather than two in disagreement.

Dual writes in the app look simpler, and fail like this:
- The first write succeeds, the second times out. The state is unknown.
- Two requests reach the two stores in opposite orders, so final values differ permanently.
- A migration script, admin tool or trigger bypasses the code.
- Backfill reads an old row, a live update lands on the target, then backfill overwrites it with the old value.

If you must dual write, one store stays the authority, the second write is best effort with a repair queue, and all target writes are guarded by a version:
```sql
INSERT INTO orders (id, tenant_id, body, version) VALUES ($1,$2,$3,$4)
ON CONFLICT (id) DO UPDATE SET body = EXCLUDED.body, version = EXCLUDED.version
WHERE orders.version < EXCLUDED.version;
```
Deletes need tombstones, or backfill resurrects them.

**Third way: an audit table.** Each write also records what changed in a log table of the *same* database, in the same transaction, and a script replays it to the targets. It is the outbox idea applied to migration: more load on the source than reading its WAL, but you may transform rows on the way, for example to fill in a shard key the source lacks.

**Filtered or full copy?** Sending each target only its rows needs filtered replication. Copying everything to every target and letting each serve only its range is simpler, and needs only full logical or physical replication. Figma and Twilio both chose this. It costs N times the disk, and a delete plus table rebuild afterwards.

## Backfill

- Walk the primary key: `WHERE id > :last ORDER BY id LIMIT 5000`. Store the checkpoint. Never use `OFFSET`.
- Read from a follower. One long transaction for the entire copy blocks vacuum; use chunks plus the change stream.
- Throttle on source lag, target lag and p99, not at a fixed rate.
- Time: 2 TB at 100 MB/s is about 5.6 hours; at a polite 20 MB/s, 28 hours. The change log must be kept for longer than that.
- Load first, then build secondary indexes.

## Verification

Layered, because each catches different errors:
1. Row counts per bucket (missing chunks).
2. Checksums per key range at an agreed position, drilling into mismatches (wrong values). Normalize timestamps, floats, collation and JSON order first.
3. **Dark reads**: send live reads to both, answer from the source, compare after sorting, sample 1-10%. This catches routing and query mistakes that data comparison cannot.
4. Business totals: sum of balances, orders per day.

Have a **different person** write the verifier than wrote the migration, as Notion did; the same author tends to repeat the same misunderstanding. If a full comparison is too expensive, check random contiguous key ranges instead of scattered rows.

Allow for in-flight changes: re-check a mismatch after a few seconds before reporting it.

## With tools

Vitess, splitting two shards into four:
```bash
vtctldclient Reshard --workflow grow4 --target-keyspace shop create \
  --source-shards '-80,80-' --target-shards '-40,40-80,80-c0,c0-'
vtctldclient VDiff   --workflow grow4 --target-keyspace shop create
vtctldclient Reshard --workflow grow4 --target-keyspace shop switchtraffic --tablet-types 'rdonly,replica'
vtctldclient Reshard --workflow grow4 --target-keyspace shop switchtraffic --tablet-types primary
# reversetraffic undoes it; complete removes the source shards
```
Citus: `SELECT citus_rebalance_start();`, and `isolate_tenant_to_new_shard` for a big tenant. MongoDB 5.0+: `reshardCollection` changes the key online, needing spare disk. Redis Cluster: `redis-cli --cluster reshard`, slot by slot. Check flags for your version.

## Shrinking and rebalancing

A balancer needs hysteresis: act when max ÷ mean exceeds 1.2, stop at 1.05, and limit concurrent moves to one or two per node. Without it, buckets oscillate. Balance on a weighted score of size and load. Never let automatic rebalancing react to a node that is only briefly down: the copying adds load to survivors and can cascade. Wait 15-30 minutes, or require approval.

## Failure modes

| Symptom | Cause | Fix |
|---|---|---|
| Catch-up never finishes | Apply slower than write rate | Parallel apply by key, more target shards, quieter hour |
| Source disk grows | Log retained for the stream | Size for the whole copy; alert |
| Source p99 rises during copy | Cache pollution, I/O | Follower as source, throttle |
| A few rows lost at cutover | A writer bypassed the pause | Revoke permission on the source |
| Duplicate keys after cutover | Sequences not advanced | Step 3 |
| Cannot go back | No reverse stream, or new schema accepted data the old cannot hold | Keep schemas compatible until phase 9 |
| Old map in use | Long-lived clients | Shard rejects by version |

## Effort and timing

Start when the binding resource is near 50-60% and growth gives at least 6-9 months. Copying takes days; preparing queries takes months. Tell stakeholders which phase is irreversible (only 9).

### Three first splits compared

| | [Twilio, 2014](https://www.twilio.com/engineering/2014/06/26/how-we-replaced-our-data-pipeline-with-zero-downtime) | [Notion, 2021](https://www.notion.so/blog/sharding-postgres-at-notion) | [Figma, 2024](https://www.figma.com/blog/how-figmas-databases-team-lived-to-tell-the-scale/) |
|---|---|---|---|
| Limit reached | Node storage; single-threaded replicas lagging | Vacuum stalls, wraparound risk | Vacuum on huge tables, IOPS |
| Routing | A service in front of the database | Application code | Own proxy (DBProxy) |
| Copy method | New shard joins as a replica of the old | Audit table + backfill, 3 days on 96 CPUs | Full logical replication to every shard |
| Pause | None planned | 5 minutes, announced | 10 s of partial write availability, replicas unaffected |
| Way back | Not described after write cutover | Reverse audit log, tested, unused | Kept even after the physical split |
| Duration | Several months | Several months | About 9 months to the first table |

What they would tell you:
- **Notion started too late.** The monolith was so strained that it could not afford logical replication (which fell behind on the block table) or even a backfill of the workspace ID into the old tables. Hence the custom catch-up script, whose slow final pass caused the five minutes. They judged that a week of tuning might have removed the downtime. They also regret keeping `space_id` as a separate column: a combined key would not have to be passed through all code.
- **Figma avoided new storage engines** because only months of headroom remained and its team knew RDS Postgres well; it planned to reconsider once safe. Do not read it as "building a proxy beats Vitess or Citus" for a team with time.
- **Twilio shadowed first.** A proxy sent each request to the old and the new service, compared, and answered from the old. About a month of differences were fixed before any switch. For the write move it set the old shard to odd and the new one to even auto-increment values, so both could insert while replication was still running.

## What to monitor

Stream lag at source and target, copied rows and estimated finish, throttle state, retained log bytes, mismatch count and rate, dark-read differences by query, writes reaching the old source after cutover (must be 0), reverse stream lag during the hold.
