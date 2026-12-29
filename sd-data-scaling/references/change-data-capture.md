# Change data capture

> The Yelp case (with its year) was read from the linked post in December 2026. Product limits, defaults and other company details are recalled; check current docs before relying on a figure.

CDC turns a database's committed changes into an ordered stream for other systems: search, caches, warehouses, other services, a new shard. The database stays the single authority, which removes the disagreement that dual writes create. The background idea, treating the log as the primary structure and tables as views of it, is argued in LinkedIn's essay on [the log](https://engineering.linkedin.com/distributed-systems/log-what-every-software-engineer-should-know-about-real-time-datas-unifying).

## Ways to capture

| Method | Sees deletes | Sees every version | Load on source | Use when |
|---|---|---|---|---|
| Poll `updated_at` | Only soft deletes | No, just the latest | Repeated index scans | One small table, minutes are fine |
| Triggers to a change table | Yes | Yes | Extra write in each transaction | No log access |
| **Log based** | Yes | Yes | Low: reads the log | Default |
| Outbox + log | You decide | Yes, as business events | One extra insert | Other teams consume |
| Snapshot diff | Yes | No | Full scan | Legacy sources |

Polling also misses rows: `updated_at` is set when the statement runs, and the row becomes visible at commit. A poller that has moved past that time never sees it. Overlap the window by more than the longest transaction and deduplicate.

## Pipeline

1. A transaction commits; the engine writes its log.
2. A connector connects as a replica and decodes changes: Postgres logical slot plus `pgoutput`, MySQL row-format binlog, MongoDB change streams, SQL Server and Oracle through their own facilities.
3. It emits an event: before, after, operation, source position, transaction.
4. A broker stores it, keyed by primary key so that changes to a row stay ordered.
5. Sinks apply it idempotently.

Debezium on Kafka Connect is the common open-source choice; it also runs without Kafka (Debezium Server, or embedded). Normal end-to-end delay is from under a second to a few seconds.

"Transparent to users" is optimistic. The producing team now has a public contract: its table schema. Agree on who owns changes.

## Configuration (Postgres and Debezium)

```sql
-- wal_level = logical   (restart needed)
CREATE ROLE cdc WITH REPLICATION LOGIN;              -- plus SELECT on the tables, set a password separately
CREATE PUBLICATION shop_pub FOR TABLE orders, outbox;
ALTER TABLE orders REPLICA IDENTITY FULL;            -- only if you need full "before" rows; increases WAL
```
```json
{
  "connector.class": "io.debezium.connector.postgresql.PostgresConnector",
  "database.hostname": "pg-leader", "database.dbname": "shop", "database.user": "cdc",
  "topic.prefix": "shop",
  "plugin.name": "pgoutput",
  "publication.name": "shop_pub", "publication.autocreate.mode": "disabled",
  "slot.name": "shop_cdc",
  "table.include.list": "public.orders,public.outbox",
  "snapshot.mode": "initial",
  "heartbeat.interval.ms": "10000",
  "signal.data.collection": "public.debezium_signal"
}
```
MySQL needs `binlog_format=ROW`, `binlog_row_image=FULL`, GTIDs, and `binlog_expire_logs_seconds` longer than the longest outage you want to survive (7 days is a sensible aim). Property names vary by Debezium version.

**What `before` contains.** With Postgres's default replica identity (the primary key), `before` is empty on an ordinary update and holds only the key on a delete. Introductory examples, such as the pending-to-shipped order in this [2026 CDC lesson](https://algomaster.io/learn/system-design/change-data-capture-cdc), show the full old row. In Postgres that needs `REPLICA IDENTITY FULL`; in MySQL, the full row image. Decide by consumer: upserting sinks need only the key and `after`, while audit or "which field changed" needs both. A delete is by default followed by a second message with the same key and a null value, so that compaction can drop the key. A sink that parses every message must skip it.

## Snapshots and the handover

A consumer needs existing rows and then changes, with no gap.
- **Classic**: note the log position, read all tables in one consistent snapshot, then stream from that position. For a large table this means hours of an open transaction, and a restart from zero if it fails.
- **Incremental (watermark)**: write a low watermark to the log, read one chunk by primary key, write a high watermark. For rows of the chunk also changed between the two marks, keep the log version. Chunks interleave with live changes, can pause and resume, and can be triggered for one table. The approach comes from Netflix's [DBLog](https://netflixtechblog.com/dblog-a-generic-change-data-capture-framework-69351fb9099b), and Debezium's incremental snapshots follow it.

Use incremental for anything above a few tens of GB, and to repair one table without a full restart.

## Ordering, delivery and idempotency

Delivery is **at least once**: after a crash the connector resumes from the last saved position and repeats events.

- Order holds per key within a partition, not across keys or tables. An order line may arrive before its order; sinks must cope (upsert, retry, or join later).
- Increasing the partition count remaps keys and breaks order at that moment. Choose generously at the start, for example 24 or 48.
- Guard sinks by position:
```sql
INSERT INTO orders_copy (id, status, src_lsn) VALUES ($1,$2,$3)
ON CONFLICT (id) DO UPDATE SET status = EXCLUDED.status, src_lsn = EXCLUDED.src_lsn
WHERE orders_copy.src_lsn < EXCLUDED.src_lsn;
```
- Physical deletes: an old event replayed after the row is gone would recreate it. Keep a tombstone row, or soft delete for as long as the topic keeps data.
- For caches, **delete** the entry on change instead of writing the value; it is safe to repeat.
- Transaction boundaries are lost in per-table topics. If consumers need them, use transaction metadata or an outbox event that contains the entire change.

## Outbox pattern

Raw table events couple consumers to your columns. Write a business event in the same transaction:
```sql
BEGIN;
UPDATE orders SET status = 'paid' WHERE id = $1;
INSERT INTO outbox (id, aggregate_type, aggregate_id, type, payload)
VALUES ($2, 'order', $1, 'OrderPaid', $3);
COMMIT;
```
Debezium's event router sends each row to a topic by `aggregate_type`, keyed by `aggregate_id`. Rows can be deleted right after insertion, since the log already has them; or partition by day and drop. In Postgres `pg_logical_emit_message()` puts the event into the WAL without any table.

Rule: raw CDC for copies you own (replicas, warehouse staging, search). Outbox for events other teams rely on.

## Schema changes

- Adding a nullable column is safe. Renames and type changes break consumers: add new, write both, move consumers, remove old.
- Use a schema registry with backward compatibility, so a breaking change fails in the producer's build.
- The Postgres logical stream does not carry DDL. Apply target DDL first for additions, last for removals.
- Large unchanged values (TOAST) are absent from Postgres update events. Debezium sends a placeholder, and a sink that writes it literally corrupts data.

## Failure modes

| Symptom | Cause | Fix |
|---|---|---|
| **Leader disk filling** | Slot retains WAL for a stopped connector | `max_slot_wal_keep_size` (the slot is invalidated beyond it, so you resnapshot), alert on retained bytes, drop unused slots |
| WAL retained though the connector is healthy | Watched tables are quiet while others are busy | Heartbeat with a small write, so the position advances |
| Connector cannot resume | Log expired | Longer retention; incremental resnapshot |
| Events missing after failover | Slot absent on the new leader | Postgres 17+ with `failover` slots and `sync_replication_slots`; earlier: Patroni permanent slots or resnapshot |
| Delay jumps to an hour | Bulk update produced 50 million events | Announce bulk jobs, throttle, scale sinks by partition |
| One bad event stops everything | Poison message | Dead-letter queue plus alert; remember that later events for the key overtake it |
| Copy drifts slowly | Sink bug, manual edits on the target | Reconciliation |

How fast can it hurt? At 50 MB/s of WAL, a stopped connector uses 180 GB per hour. With 500 GB free, you have under 3 hours, so page early.

## Reconciliation

No pipeline proves its own completeness. Compare source and target continuously: counts and checksums by key range up to a time safely in the past, sampled row comparison, and a synthetic row written each minute to measure real delay. When drift is found, repair with an incremental snapshot of that range.

**When the two sides are never still.** If writes land all over the key space and the copy trails, an equality checksum fails for nearly every range, although only a few rows are late. Two ways out: compare only rows older than a cutoff (needs an immutable or reliable timestamp), or measure *how* different a range is.

Yelp took the second path for MySQL → Kafka → Redshift ([2018](https://engineeringblog.yelp.com/2018/04/black-box-auditing.html)). There was no way to take matching snapshots of both systems, so plain Merkle-style comparison did not fit. One SQL statement runs on each side and returns, per fixed range of the primary key:
- row count, lowest and highest key;
- an **equality** signature: MD5 each row, cut it into four 32-bit parts, sum each part over the range (order does not matter);
- a **similarity** signature: k MinHash values, whose share of matches estimates the Jaccard similarity (error about 1/√k).

Score = (equal ranges + sum of estimated similarity of unequal ranges) ÷ all ranges. In the post's toy table 2 of 32 rows differ. Equality alone condemns 2 of 4 ranges, half the table; the score is (2 + 0.75 + 1.0) / 4 ≈ 0.94, against a true 30/34 ≈ 0.88. With k = 4 the error band is 0.69 to 1.0, too wide to alert on, so production uses larger k. A daily report lists the divergent ranges when a table falls below its threshold. Tables whose writes are concentrated keep the simpler equality audit.

Use it with two cautions. A score cannot tell a late row from a lost one, so re-check the same ranges after the normal delay: lateness heals, loss stays. And build the row hash with a separator and a distinct NULL marker; the published SQL joins columns directly, so `('1','23')` and `('12','3')` hash alike, as do NULL and the text "NULL".

## Security and privacy

A CDC topic is a full copy of the table, including old values. Exclude or mask columns at the connector, encrypt, restrict topics as strictly as the database, and set retention. Erasure requests must reach topics as well: compaction with tombstones, or per-user encryption keys that you destroy.

## What to monitor

Slot retained bytes and `wal_status`; connector state per task; milliseconds behind source; consumer lag per partition; heartbeat round trip; dead-letter count; snapshot progress; mismatch rate; log retention headroom in hours.
