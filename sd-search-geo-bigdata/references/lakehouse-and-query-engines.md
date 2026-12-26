# Lakehouse, table formats, Spark and Trino

Items marked † were checked in official docs in December 2026 (Spark 4.3, Iceberg spec).

## Columnar files: Parquet

File → **row groups** (128 MB to 1 GB) → **column chunks** → **pages** (about 1 MB). The footer holds the schema and min/max statistics.

A query is fast when it reads little:
1. **Partition pruning** skips directories or files.
2. **File statistics** from table metadata skip files.
3. **Row-group and page statistics** skip parts of files. Useful only if data is **sorted or clustered** on the filter column: random values make every min/max range cover everything.
4. **Column projection** reads only the needed columns.
5. Bloom filters help equality on high-cardinality columns.

Encodings (dictionary, run-length, delta) run before compression (Zstd by default advice, Snappy for speed). Sorting often improves size several-fold as well as pruning.

**File size**: target 128 MB to 1 GB. **Small files** are the classic lake failure: 1 TB in 1 MB files is a million opens, listings and footers against 2,000 files of 512 MB. Streaming writers create them: 200 partitions × a commit each minute × 1,440 minutes = 288,000 files a day.

## Table formats: why and which

Plain directories of files give no atomic multi-file commit, no safe concurrent writers, slow listing, risky schema change and no row deletes. A table format adds a metadata layer that says exactly which files make up each version.

**Iceberg structure (v1 to v3)**: catalogue pointer → table metadata JSON → snapshot → manifest list → manifests (file paths, partition values, column bounds) → data and delete files. A commit writes new metadata and swaps the pointer by compare-and-set. The loser rebases and retries (optimistic concurrency).

| | Iceberg | Delta Lake | Hudi |
|---|---|---|---|
| Metadata | Snapshot tree of manifests | Ordered JSON log with Parquet checkpoints | Timeline plus file groups and indexes |
| Strength | Engine-neutral, hidden partitioning, partition evolution | Deep Spark and Databricks integration, mature `MERGE` | Record-level index, frequent upserts and incremental pulls |
| Pick when | Several engines share tables | Mostly Databricks or Spark | CDC-heavy upsert workloads |

Iceberg spec versions 1, 2 and 3 are complete, and version 4 is still in development†. v2 added row-level deletes. v3 added binary deletion vectors, row lineage, variant, geometry and geography types, and column defaults†. **Check every engine you use before upgrading a table version**: an old reader fails outright.

Key concepts:

- **Hidden partitioning**: `PARTITIONED BY (days(ts), bucket(64, user_id))`. Queries filter on `ts` and pruning follows. With Hive-style partitions, users must also filter on the derived column or scan everything.
- **Copy-on-write** rewrites files on update: fast reads, costly writes. **Merge-on-read** writes deletes separately: fast writes, reads pay until compaction. Choose copy-on-write for nightly merges and merge-on-read for streaming CDC.
- **Write amplification**: updating 1,000 rows spread over 1,000 files of 512 MB rewrites 512 GB under copy-on-write. Cluster by the merge key and restrict the `MERGE` to touched partitions.
- **Time travel**: reproduce a report or roll back a bad write. Old snapshots keep files alive and cost storage.
- **Branches and tags** give write-audit-publish.

**Partitioning**: aim for at least 1 GB per partition. Under about 1 TB often no partitioning, only clustering. Never partition by user ID; use buckets. Multi-column clustering: Z-order or Hilbert, or Delta's liquid clustering.

### Table maintenance (must be scheduled)

```sql
CALL cat.system.rewrite_data_files(table => 'db.events', strategy => 'sort',
     sort_order => 'user_id, ts', where => 'ts >= current_date - 2');
CALL cat.system.rewrite_manifests('db.events');
CALL cat.system.expire_snapshots(table => 'db.events',
     older_than => TIMESTAMP '2026-12-19 00:00:00', retain_last => 20);
CALL cat.system.remove_orphan_files(table => 'db.events');
```

Order matters: compact, expire, then remove orphans. Give orphan removal a safety age longer than the longest running write, or it deletes files of an uncommitted job. Compaction can conflict with concurrent merges; compact cold partitions, or retry.

**Catalogue** is the commit point and a critical dependency. The Iceberg REST catalogue protocol is the interoperable choice (Polaris, Glue, Unity, Nessie, Lakekeeper and others). Never let two catalogues own one table. Early file-system-based catalogues on S3 lacked atomic rename and could lose commits.

## Spark

**Model**: driver plans; executors run tasks. Narrow operations stay in a stage; wide ones (`groupBy`, `join`, `repartition`) cause a **shuffle**: write sorted data locally, others fetch it. The shuffle is where most time, disk and failure occur.

**Defaults to know**†: `spark.sql.shuffle.partitions` 200, `autoBroadcastJoinThreshold` 10 MB, adaptive execution on, advisory partition size 64 MB, input split 128 MB, skew handling when a partition is over 5× the median *and* over 256 MB.

**Partition maths**: 2 TB of shuffle at 200 MB each needs about 10,000 partitions. With the default 200, each is 10 GB and spills or dies. Adaptive execution merges small partitions and splits skewed joins but cannot raise the initial count, so set it high and let it coalesce.

**Memory per executor**: (heap − 300 MB) × 0.6 is shared by execution and storage. For 16 GB heap: (16,384 − 300) × 0.6 ≈ 9,650 MB; with 4 cores, about 2.4 GB per task. Python workers and off-heap live in `memoryOverhead` (10% of heap or 384 MB at least for JVM jobs); PySpark with pandas needs far more.

**Join choice**

| Join | When | Risk |
|---|---|---|
| Broadcast hash | One side fits in memory (raise the threshold to ~100 MB with care) | Driver or executor out of memory from a bad estimate |
| Sort-merge | Both large | Shuffle and skew |
| Shuffle hash | One side moderately smaller | Memory |
| Bucketed / storage-partitioned | Both tables laid out on the key | Layout must match; avoids the shuffle |

**Skew**: stage at 199 of 200 for an hour. Check max against median task time. Fixes in order: filter null or junk keys, broadcast, adaptive skew join, salting:

```python
big   = big.withColumn("s", (F.rand() * 16).cast("int"))
small = small.crossJoin(spark.range(16).select(F.col("id").cast("int").alias("s")))
out   = big.join(small, ["key", "s"])
```

(A retried stage re-evaluates `rand()`, which can produce wrong results after fetch failures. Salt from a hash of a stable row ID instead for correctness-critical jobs.)

**Writing few files**: `repartition(partition_cols)` before `partitionBy` avoids tasks × partitions files. Airbnb covers this in [Spark partitioning strategies](https://medium.com/airbnb-engineering/on-spark-hive-and-small-files-an-in-depth-look-at-spark-partitioning-strategies-a9a364f908).

**Prefer built-in functions** over Python UDFs, which serialise each row; Arrow-based UDFs are the middle ground. Avoid `collect()` on large data.

**Debug from the Spark UI**: longest stage → task time distribution → spill → shuffle read size → GC time → SQL plan (was the join broadcast? were filters pushed down?).

| Failure | Meaning | Fix |
|---|---|---|
| Container killed, exit 137 | Exceeded memory including overhead | More overhead, fewer cores, smaller partitions |
| `FetchFailed` | Executor holding shuffle files died | Fix its cause; external or remote shuffle service; decommissioning on spot nodes |
| Driver out of memory | `collect`, large broadcast, huge file listing | Remove; table format metadata |
| Many tiny tasks | Small files | Compact |

## Trino and Presto

MPP SQL engine with no storage: a coordinator plans, workers stream pages in memory between stages. Connectors read lakes, databases and Kafka. PrestoDB (Meta) and Trino (formerly PrestoSQL) split in 2019 and differ now.

| | Trino | Spark |
|---|---|---|
| Aim | Interactive SQL, seconds to minutes | Long ETL, code, ML |
| Data exchange | In memory, pipelined | Shuffle on disk by stage |
| A worker dies | Query fails by default | Task retried |
| Federation | Excellent | Fair |

Trino's fault-tolerant mode (`retry-policy=TASK` with an exchange manager on object storage) makes batch possible at higher latency.

- **Join order**: relies on table statistics. Without `ANALYZE`, the large table may become the hash build side and exhaust memory. `EXPLAIN ANALYZE` shows estimates against actuals.
- **Dynamic filtering** sends build-side keys to the probe scan and can skip most files.
- **Limits**: set per-query memory and run-time, and resource groups per team, so one query cannot take the cluster.
- **Federation caution**: joining an OLTP database can overload it. Check that predicates push down; use a replica; import repeated joins.
- Routine: coordinator is a single point; run several clusters behind a gateway for upgrades and isolation.
- **Gateway and standard SQL**: Uber (2016) put one ANSI SQL gateway before Hive (batch) and Presto (interactive). It picked the queue, rejected bad queries and audited the rest. Because users wrote standard SQL, engines could be swapped later ([slides](https://cdn.oreillystatic.com/en/assets/1/event/160/Big%20data%20processing%20with%20Hadoop%20and%20Spark%2C%20the%20Uber%20way%20Presentation.pdf)).
- **Upgrades**: the engine holds no state, so upgrading is easy, but keep the rollback ready. LINE (2017) had to go back after several releases because of stuck queries or memory errors. It keeps about 400 views as its reporting layer. Each day it runs `SELECT ... LIMIT 1` on every view and compares its definition with Git, which shows breakage quickly. It ran scheduled batches on Hive for fault tolerance and used Presto for ad hoc work ([slides](https://www.slideshare.net/wyukawa/strata2017-sg)).

Lyft's slides describe going [from Redshift to Hive and Presto](https://cdn.oreillystatic.com/en/assets/1/event/269/Lyft_s%20analytics%20pipeline_%20From%20Redshift%20to%20Apache%20Hive%20and%20Presto%20Presentation.pdf).

## Which engine

| Workload | Engine |
|---|---|
| Fits on one machine (to ~1 TB with pruning) | DuckDB or Polars |
| Interactive SQL on the lake | Trino, Athena, StarRocks |
| Heavy joins and ETL, ML features | Spark |
| Governed BI with little operations | Snowflake, BigQuery, Redshift, Databricks SQL |
| High-concurrency, sub-second | Pinot, Druid, ClickHouse |

**Scale up before out.** eBay's open-source [Accelerator](https://www.ebayinc.com/stories/blogs/tech/announcing-the-accelerator-processing-1-000-000-000-lines-per-second-on-a-single-computer/) (2018) processed 6.3 billion rows of 14 columns, 1.1 TB, on one 72-core machine with a fast disk:

| Step | Rows/s | Time for all rows (computed) |
|---|---|---|
| Import from gzip CSV | 1.0 M | 1 h 45 min |
| Convert types | 3.3 M | 32 min |
| Partition by hash of a column | 1.3 M | 1 h 21 min |
| Read three columns, write their product | 77 M | 82 s |
| Sum one column | 1,000 M | 6 s |

The famous billion rows a second is only the last line; preparation takes hours. The lesson is to pay that once. Three ideas to reuse with any tool: store columns separately and typed; hash-partition on the key first, so parallel workers need no merge; and cache each job's result under its code, parameters and inputs, so a rerun returns at once and every result can be traced. Today start with DuckDB or Polars.

**Separation of storage and compute** gives elastic clusters and isolation. It costs object-store latency (tens of ms per request) and request charges, so engines rely on large reads, metadata pruning and local SSD caches.

## Monitoring

Average file size and small-file count per table, delete files per data file, snapshot count, metadata size, planning time against execution time, bytes scanned per query, commit conflicts, shuffle and spill, compaction backlog.

## Level 5 pointers

Papers: MapReduce, Dremel, Spark RDD, Spark SQL (Catalyst), Presto, Snowflake, Delta Lake, Lakehouse, Photon. Specs: the [Iceberg table spec](https://iceberg.apache.org/spec/), Delta protocol, Parquet format. Open areas: multi-table transactions across catalogues, low-latency commits, columnar formats for ML (Lance, Vortex, Nimble), GPU engines.
