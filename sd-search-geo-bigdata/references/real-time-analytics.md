# Real-time analytics

Queries over fresh events in under a second, often for many users at once. Stream processing engines belong to sd-messaging-events; this file covers serving.

## Pin down "real time"

| Question | Why it decides the design |
|---|---|
| Freshness: 1 s, 1 min or 15 min? | At 15 minutes, micro-batch into a warehouse is enough |
| Latency p95? | Below 1 s usually needs a real-time OLAP store |
| Concurrency: 20 analysts or 20,000 customers? | Warehouses queue; Pinot, Druid and ClickHouse with rollups serve |
| Query shapes known? | Known → pre-aggregate; ad hoc → raw columns |
| Updates and late data? | Upserts are the weak spot of these engines |
| Exact or approximate? | Sketches cut cost by orders of magnitude |

## Patterns

1. **Pre-aggregate in the stream, serve from a KV store.** Fastest reads; every new question needs a new job.
2. **Stream into a real-time OLAP store.** Flexible slicing. Default for dashboards.
3. **Materialised views or rollups in that store.** Middle ground; usually added to pattern 2.
4. **Search engine aggregations.** Fine when text filters dominate and volume is moderate.

```
events → Kafka → (Flink: clean, enrich, dedupe) → OLAP store (raw 7 d + rollups) → query API → UI
                         └→ lake (full history, reprocessing) ──batch segments──┘
```

## Engine choice

| | ClickHouse | Apache Pinot | Apache Druid |
|---|---|---|---|
| Character | Fast columnar SQL database | User-facing analytics at high QPS | Time-series slicing with ingest rollup |
| Index | Sparse primary index on sort key, skip indexes, projections | Many per column: inverted, range, star-tree, JSON | Bitmap on dimensions, time partition |
| Joins | Good, improving | Limited but improving; lookups are best | Limited; lookups |
| Upsert | `ReplacingMergeTree` (eventual), lightweight updates | Native by primary key, memory cost | Reindex |
| Operations | One binary; sharding is your job unless managed | Controller, broker, server, ZooKeeper, minions | Many process types |
| Pick when | General default, logs and events, small team | Thousands of QPS inside a product | Time-filtered dashboards with strong rollup |

Also: StarRocks and Doris (stronger joins), BigQuery or Snowflake with streaming ingest (seconds of latency, few operations). Uber's cases show the range: [crash analytics on Pinot](https://www.uber.com/en-SG/blog/real-time-analytics-for-mobile-app-crashes/) and the GPU-based [AresDB](https://eng.uber.com/aresdb/).

### Time-series and metrics

Metrics (name, labels, timestamp, number) are a special case: Prometheus-style stores compress with delta-of-delta timestamps and XOR floats, reaching about 1 to 2 bytes per sample. The danger is **label cardinality**: series count is the product of label values, so user ID as a label is fatal. Send high-cardinality events to a column store instead. See sd-observability.

### One table, two feeds

LinkedIn's reporting platform (slides from 2015, Pinot in production since 2012) loads recent minutes from Kafka and older hours from Hadoop into the same Pinot table. Queries stay below a second because joins are not offered; data is joined before loading ([slides](https://cdn.oreillystatic.com/en/assets/1/event/137/Building%20a%20self-serve%20real-time%20reporting%20platform%20at%20LinkedIn%20Presentation%201.pdf)). Batch data replacing stream data also repairs late and duplicate events.

## How the speed is achieved

- **Columns plus compression**: a query reads 3 of 100 columns.
- **Sorted storage with sparse index**: ClickHouse keeps one mark per 8,192 rows by default. A billion rows need about 122,000 marks, which fit in memory. Filtering on the sort-key prefix reads few granules; filtering on anything else scans.
- **Vectorised execution** over batches with SIMD.
- **Pre-aggregation**: rollups, star-tree (materialises some dimension combinations with a bound on rows scanned).
- **Scatter-gather** with partial aggregates merged by a broker, so aggregates must be mergeable.

**Sort key rule**: low-cardinality and always-filtered columns first, time last: `ORDER BY (tenant_id, event_type, ts)`. Putting `ts` first makes tenant filters useless.

```sql
CREATE TABLE events (
  tenant_id UInt32, event_type LowCardinality(String), ts DateTime,
  user_id UInt64, amount Decimal(18,2)
) ENGINE = MergeTree
PARTITION BY toYYYYMM(ts) ORDER BY (tenant_id, event_type, ts)
TTL ts + INTERVAL 90 DAY;

CREATE TABLE events_1m (
  tenant_id UInt32, event_type LowCardinality(String), minute DateTime,
  cnt SimpleAggregateFunction(sum, UInt64),
  users AggregateFunction(uniq, UInt64)
) ENGINE = AggregatingMergeTree ORDER BY (tenant_id, event_type, minute);

CREATE MATERIALIZED VIEW events_1m_mv TO events_1m AS
SELECT tenant_id, event_type, toStartOfMinute(ts) AS minute,
       count() AS cnt, uniqState(user_id) AS users
FROM events GROUP BY tenant_id, event_type, minute;

-- always re-aggregate at read time: background merges may be unfinished
SELECT minute, sum(cnt), uniqMerge(users) FROM events_1m
WHERE tenant_id = 42 AND minute >= now() - INTERVAL 1 HOUR GROUP BY minute;
```

A ClickHouse materialised view is an insert trigger: it does not see old rows, and a view on a join reacts only to its left table.

## Sizing example

200,000 events/s at 200 bytes raw:
- 200,000 × 86,400 = 17.3 billion events, 3.46 TB raw a day.
- At an assumed 8× compression, 0.43 TB a day; 30 days with 2 replicas ≈ 26 TB.
- Minute rollup of 5,000 tenants × 20 types × 1,440 = 144 M rows a day at most, 120× fewer. Dashboards read this; drill-down reads raw.

Measure compression on your own data; it varies from 3× to over 20×.

## Correctness

- **Duplicates**: Kafka delivery is at least once in practice. Deduplicate by event ID in the stream, or in the store within a window. Counters cannot be repaired after double counting unless raw data is kept.
- **Late events**: rollups must accept updates to past buckets. Show recent minutes as provisional.
- **Averages do not merge**: store sum and count. **Percentiles do not merge**: store t-digest or DDSketch states. **Distinct counts do not add**: store HyperLogLog states.
- **Batch repair**: nightly recomputation from the lake replaces whole partitions. Agree which number is official.
- **Time zones**: bucket hourly or finer in UTC; a daily UTC rollup cannot be regrouped into local days.

## Serving in a product

- Put a query API in front: enforce tenant filter, time range, limits; no raw SQL from clients.
- Cache by (query, rounded time window). Cache closed windows for long and only recompute the open one.
- Protect with per-tenant quotas, row and time limits per query, and a separate replica pool for heavy exports.
- **Funnels** (step order per user) need rows per user together: partition by user, then `windowFunnel` or sequence functions. Uber's [Maze](https://eng.uber.com/maze/) is a funnel product.
- **Refresh**: polling every 5 to 30 s is enough for most dashboards.

## Failure modes

| Symptom | Cause | Fix |
|---|---|---|
| "Too many parts" on insert | Many tiny inserts, or too fine partitions | Batches of 10,000+ rows, async inserts, monthly partitions |
| p99 grows with tenants | Sort key does not start with tenant | New sort key or projection |
| Memory errors on `GROUP BY` | High-cardinality grouping | Spill settings, approximate top k, prefilter |
| Freshness falls behind | Partition skew or slow enrichment | More partitions, better key, async lookups |
| Counts exceed the source | Replays | Dedupe key, partition replace |
| Upsert table out of memory | Primary-key map held in RAM | Partition by key, TTL, tiered design |

**Monitor**: end-to-end lag (event time to queryable), rows scanned per row returned, part or segment count, query queue, rejected queries by tenant, difference from batch totals.

Cases: King's [RBEA](https://techblog.king.com/rbea-scalable-real-time-analytics-king/), Uber's [AthenaX](https://eng.uber.com/athenax/), Netflix's [Keystone](https://medium.com/netflix-techblog/keystone-real-time-stream-processing-platform-a3ee651812a), Pinterest's [analytics architecture](https://medium.com/@Pinterest_Engineering/behind-the-pins-building-analytics-f7b508cdacab).

## Level 5 pointers

Papers on Druid, Pinot (SIGMOD 2018), ClickHouse (VLDB 2024), Gorilla (time-series compression), MonetDB/X100 (vectorised execution). Read the ClickHouse `MergeTree` source and Pinot's star-tree docs. Open areas: incremental view maintenance for full SQL, cheap upserts in column stores.
