# Indexing

Contents: What an index buys and costs · Structures at a glance · B-tree mechanics and sizing · Clustered and secondary · Dense and sparse · Composite order · Covering, partial, expression · Other index types · When an index is ignored · Write cost · Indexes in distributed stores · Building and removing · Failure modes · Monitoring

## What an index buys and costs

An index is a second, redundant structure that turns "read everything" into "read a few pages". It costs disk, cache space, work on every write, and planning time. Judge each one by the queries it serves.

## Structures at a glance

| Structure | Lookup | Range | Where found | Notes |
|---|---|---|---|---|
| B+tree | O(log n) pages | Yes | Nearly all relational engines, MongoDB (WiredTiger) | The default |
| Hash | O(1) | No | Postgres `USING hash`, InnoDB adaptive hash, Bitcask-style stores | Equality only; in-memory variants need all keys in RAM |
| Skip list | O(log n) expected | Yes | Redis sorted sets (with a hash table), LSM memtables | Simple concurrent inserts; pointer-heavy, so a memory structure |
| SSTable | Binary search + sparse index | Yes | Cassandra, RocksDB, Bigtable | Immutable sorted file |
| LSM tree | Memtable + several SSTables | Yes | Write-heavy stores | [storage-engines.md](storage-engines.md) |
| Inverted | Term to list of rows | By term | Lucene, Postgres GIN | Text, arrays, JSON; see sd-search-geo-bigdata |
| R-tree / GiST | Overlap, containment, nearest | Spatial | PostGIS, SQLite, InnoDB spatial | Overlapping boxes, so it may follow several branches |
| Suffix tree / array | Any substring | By prefix of suffix | Genomics, some search tools | Memory-hungry; databases use trigram indexes instead |
| Bitmap | One bitmap per value | Combine with AND/OR | Oracle, column stores, Druid | Low to medium cardinality, batch-updated data |
| BRIN / zone map | Skip block ranges by min/max | Yes | Postgres, column stores | Tiny; relies on physical order |
| HNSW / IVF | Approximate nearest neighbour | No | pgvector, vector stores | Trades recall for speed |

## B-tree mechanics and sizing

Databases use the B+tree variant: values only in leaves, leaves linked for range scans, inner pages holding separators. Every node is a page (8 KB in Postgres, 16 KB in InnoDB), and a lookup reads one page per level.

**Worked size, Postgres, `bigint` key, 100 M rows.** An entry is 8 B header + 8 B key + 4 B line pointer = 20 B. About 8,152 usable bytes × 90% fill ÷ 20 = 366 entries per leaf. Leaves: 100 M ÷ 366 ≈ 273,000 pages ≈ 2.1 GiB. Inner pages are filled to 70%, about 285 children each: 273,000 → 959 → 4 → 1 root. Four levels. The inner pages total under 8 MB and stay cached, so a cold lookup costs about one leaf read plus one heap read.

Two consequences: depth barely grows with data (10 billion rows adds about one level), so "the table is large" does not explain a slow point lookup; and *key width* sets fan-out, so a 36-byte text key makes the index several times bigger.

**Splits.** A full page splits in two. Ascending inserts split at the right edge and leave pages nearly full. Random inserts settle around 69% full, dirty pages all over the tree, and need the whole index in cache. That is the case against UUIDv4 keys. Timescale measured the cliff on Postgres 9.6.2 with 8 cores and network SSD: single-row inserts into a table with an index on a random ID began above 15,000/s, fell sharply after about 50 M rows, and at times dropped to hundreds per second ([vendor post, tested on 9.6](https://blog.timescale.com/blog/time-series-data-why-and-how-to-use-a-relational-database-instead-of-nosql-d0cd6975e87c)). Nothing about the statement had changed; the index had outgrown memory. The counterpart problem is contention on the right-most page at extreme insert rates.

**Deduplication.** Postgres 13+ stores repeated keys once with a list of row pointers, shrinking low-cardinality indexes greatly.

## Clustered and secondary

- **InnoDB**: the table *is* the primary key B-tree. PK range scans are sequential. A secondary index lookup returns the PK, then descends the clustered tree again. Choose a short, mostly ascending PK, or one that matches the main range query, such as `(user_id, order_id)`.
- **Postgres**: the table is an unordered heap and every index is secondary, holding a physical address. `CLUSTER` sorts once and is not maintained. An update that changes any indexed column, or cannot fit on the same page, adds entries to *all* non-summarising indexes; otherwise a heap-only tuple (HOT) update avoids that. Setting `fillfactor` to 80-90 on update-heavy tables increases the HOT share. Worked cost: on a table with a primary key and two secondary indexes, changing one indexed column writes 1 new row version + 3 index entries in Postgres, against 1 row change + 1 index change in InnoDB, and each is logged. Avoid indexing columns that change constantly (`last_seen_at`): that one index disables HOT for every such update. This difference drove [Uber's 2016 argument](choosing-a-database.md#ubers-2016-case-and-what-has-changed).
- **SQL Server, Oracle**: heap or clustered (index-organized) by choice.

## Dense and sparse

| | Dense | Sparse |
|---|---|---|
| Entries | One per row | One per block of rows |
| Requires sorted data | No | Yes |
| Size | Large | Small enough to hold in RAM |
| Lookup | Direct | Find block, then search inside it |
| Existence check | From index alone | Must read the block |
| Examples | Any secondary index | Inner levels of a clustered B-tree, SSTable block index, ClickHouse primary index |

A table has one physical order, so it can have one sparse index of this kind; all others must be dense. Scale of the saving: ClickHouse keeps one mark per 8,192 rows by default, so 1 billion rows need 1,000,000,000 ÷ 8,192 ≈ 122,071 marks. At 16 bytes that is about 2 MB, against 20 GB for a dense index at 20 B an entry. The price is reading at least 8,192 rows to fetch one, which is fine for analytics and wrong for OLTP.

Postgres BRIN applies the sparse idea to a heap: min/max per 128 pages. It works only when values follow physical order (check `pg_stats.correlation` is near ±1), typically `created_at` on append-only tables.

"Sparse index" has a second meaning in MongoDB and DynamoDB: an index that omits items lacking the field. That is closer to a partial index.

## Composite order

An index on `(a, b, c)` is sorted by a, then b within a, then c. A query can *seek* using equalities on a leading prefix plus one range; columns after the first range only *filter* entries already read.

Rule: **equality, sort, range (ESR).**

```sql
-- query
SELECT id, total FROM orders
WHERE tenant_id = $1 AND status = 'open' AND total > 100
ORDER BY created_at DESC LIMIT 50;

-- good: seeks to the tenant's open orders, already in date order,
-- filters total as it walks, stops at 50
CREATE INDEX ON orders (tenant_id, status, created_at DESC) INCLUDE (total, id);
```

Placing `total` before `created_at` would narrow the scan but force a sort of every match. That is better when the range is very selective, and worse when many rows match and the limit is small. ESR is a strong default, not a law.

> Source corrections, to a 2026 [lesson on indexes](https://algomaster.io/learn/system-design/indexing) that is otherwise a clear introduction:
> - It orders composite columns as equality, range, then sort. With a range in front of the sort column, entries are in date order only *within* each range value, so the engine must sort. Its own worked index (customer, status, date) has no range filter and hides the difference.
> - It selects January with `BETWEEN '2026-01-01' AND '2026-01-31'`. On a column with a time of day that stops at the first instant of the 31st and loses nearly the whole day. Use `>= '2026-01-01' AND < '2026-02-01'`.
> - It covers a lookup by primary key by indexing `(id, email, signup_date)`. That saves at most one heap page in Postgres and nothing in InnoDB, where the primary key already holds the row. Covering pays on range reads, where it can save a fetch *per row*.

Selectivity order among *equality* columns does not matter for that query. Put first the column that other queries also use alone. `(a, b)` makes `(a)` redundant.

Leading column missing: the index is usable only through a full index scan or **skip scan** (Oracle, MySQL 8.0.13+ in limited forms, PostgreSQL 18+), which is efficient when the skipped column has few distinct values.

`OR` across different columns needs a bitmap or index merge of two indexes; `UNION ALL` of two queries is often better. Mixed directions (`a ASC, b DESC`) need an index declared that way; MySQL honours `DESC` from 8.0.

## Covering, partial, expression

- **Covering**: every needed column is in the index, so the table is skipped. `INCLUDE (cols)` (Postgres 11+, SQL Server) adds payload to leaves without affecting order or uniqueness. In InnoDB the PK is already included. In Postgres an index-only scan still visits the heap for pages not marked all-visible, so a poorly vacuumed table shows high `Heap Fetches` and little benefit.
- **Partial** (Postgres, SQL Server "filtered", SQLite): `CREATE INDEX ON jobs (run_at) WHERE state = 'queued'`. If 0.1% of 100 M rows are queued, the index holds 100,000 entries (about 2 MB) rather than 2 GB, and finished jobs leave it. The query must imply the predicate; a bind parameter `state = $1` in a generic plan will not match.
- **Unique partial**: enforces rules such as one active subscription per user.
- **Expression**: `CREATE INDEX ON users (lower(email))`. The query must use the same expression. MySQL 8.0.13+ supports functional key parts.

Instagram's [five Postgres tips](https://engineering.instagram.com/handling-growth-with-postgres-5-tips-from-instagram-d5d7e7ffdfcb) include partial and functional indexes as growth tools; both remain current advice.

## Other index types

**GIN** (jsonb, arrays, full text). One row creates many entries, so writes are expensive; Postgres buffers them in a pending list that is flushed in bursts. Latency spikes on inserts are often this. Tune `gin_pending_list_limit` or set `fastupdate = off`. For `jsonb`, `jsonb_path_ops` is smaller and supports containment only.

**Trigram** (`pg_trgm`): makes `LIKE '%foo%'` and similarity indexable, with patterns of at least three characters. B-trees support only `LIKE 'foo%'`, and in Postgres need `text_pattern_ops` or C collation for it.

**GiST / SP-GiST**: ranges, geometry, nearest-neighbour ordering (`ORDER BY location <-> point`).

**Hash**: smaller than B-tree for long keys, equality only, not unique, single column. Crash-safe since Postgres 10. Seldom worth choosing.

**Bloom index / filter**: see [probabilistic-structures.md](probabilistic-structures.md).

## When an index is ignored

| Reason | Check | Remedy |
|---|---|---|
| Too many rows match | Estimated vs table rows | Correct behaviour; reduce work |
| Function or cast on the column | `date(ts) = ...`, `varchar_col = 123` in MySQL | Rewrite as a range; match types; expression index |
| Leading column absent | Index definition | Reorder or new index |
| Leading wildcard | `LIKE '%x'` | Trigram or reversed expression |
| Collation or type mismatch across a join | Schema of both sides | Align them |
| Bad statistics | Estimates off by 10× or more | `ANALYZE`, extended statistics |
| `random_page_cost = 4` on SSD | Settings | 1.1-1.5 |
| Invalid index | `pg_index.indisvalid` | Reindex concurrently |

**Break-even.** 1 M rows at 100 per page is 10,000 pages. Ignoring CPU and correlation, a sequential scan costs 10,000 page units; index fetches at 4 units each break even at 2,500 rows, 0.25% of the table. At `random_page_cost = 1.1` it is about 9,090 rows, 0.9%. Bitmap scans, which visit each page once in physical order, stretch the useful range to several percent.

## Write cost

Each insert writes the table plus every index. With six indexes and random keys on data larger than RAM, one insert can cause six random page reads. Deletes and updates leave dead entries for cleanup.

For bulk loads: load first, then build indexes; the build sorts and writes dense pages sequentially. Raise `maintenance_work_mem` and use parallel build. Do it on a new table or partition, since dropping live indexes harms current queries.

## Indexes in distributed stores

| | Local (per partition) | Global (partitioned by indexed value) |
|---|---|---|
| Write | One node | Two or more nodes: distributed transaction or async |
| Read by indexed value | Ask every shard | One shard |
| Examples | MongoDB sharded, Cassandra SAI, Elasticsearch | DynamoDB GSI (async), CockroachDB and Spanner (transactional) |

With a scatter-gather read to 50 shards, if each has a 1% chance of being slow, the chance that at least one is slow is 1 − 0.99^50 = 39%. See sd-data-scaling.

## Building and removing

```sql
-- Postgres: no write block, slower, cannot run in a transaction
CREATE INDEX CONCURRENTLY orders_open ON orders (tenant_id, created_at) WHERE status = 'open';
-- a failed build leaves an INVALID index that still costs writes: drop and retry
REINDEX INDEX CONCURRENTLY orders_open;
```
MySQL/InnoDB builds secondary indexes online (`ALGORITHM=INPLACE, LOCK=NONE`), but replicas may lag while replaying it.

Before dropping: check `pg_stat_user_indexes.idx_scan` on the primary **and all replicas** since the last statistics reset, confirm it does not back a constraint, and cover a full business cycle (month-end jobs). MySQL lets you make an index `INVISIBLE` first, which is an instant rehearsal.

## Failure modes

| Symptom | Cause | Fix |
|---|---|---|
| Insert latency climbs as the table passes RAM size | Random-key index no longer cached | Ordered key, partition, fewer indexes |
| Index many times its computed size | Bloat after mass delete or blocked vacuum | `REINDEX CONCURRENTLY`; find the old transaction |
| Same query sometimes 100× slower | Skewed values, generic plan | Partial index, `plan_cache_mode`, statistics target |
| Wrong results or duplicates after OS upgrade | glibc collation change altered sort order | Reindex text indexes; prefer ICU or C collation |
| Disk fills during build | Sort spill plus new index | Free space of at least 2-3× the final index size |

## Monitoring

Unused and duplicate indexes, index hit ratio, `Heap Fetches` on index-only scans, bloat estimates, HOT update ratio (`n_tup_hot_upd / n_tup_upd`), rows read vs rows returned (MySQL `Rows_examined`), and index bytes per table.

Going further: [Use The Index, Luke](https://use-the-index-luke.com/sql/testing-scalability) for query-side practice. The linked page only opens its scalability chapter (the sub-pages were not read), but its framing is worth keeping: scalability is first how a query behaves as data and load grow, and only then how much hardware you can add. Test an index at 10× the rows before buying servers. For internals, Graefe's survey "Modern B-Tree Techniques".
