---
name: sd-search-geo-bigdata
description: "Designs, sizes and debugs search, geospatial and analytics systems: Elasticsearch, relevance, autocomplete, vector search, web crawlers, Bloom filters, geohash/H3, proximity, maps and routing, warehouses, lakehouses, Spark, Trino, dashboards, top-K, A/B testing. Use for 'search results are bad', 'add a search bar', 'find drivers near me', 'show what is trending', 'our reports are slow or disagree' or 'how many shards'. For Kafka and stream engines use sd-messaging-events, for ranking models sd-ml-systems, for OLTP stores sd-databases."
---

# Search, geospatial and big data

These systems share one shape: **data is copied from a system of record into a structure built for one kind of question**. An inverted index, a spatial grid, a columnar table and a sketch are all derived data. So the same questions decide most designs: how stale may the copy be, how is it rebuilt, how much is touched per query, and may the answer be approximate?

## How to work a problem here

1. **Classify the question being asked of the data.** Find by words or meaning → search. Find by place → geo. Summarise many rows → analytics. Rank by frequency → top-K. Did a change help → experimentation. Mixed needs usually want two stores fed by one log, not one compromise.
2. **Get the numbers that flip decisions**: items and bytes, growth, writes/s, reads/s at peak, p95 latency, freshness, retention, number of concurrent users. If the user has none, state assumptions and do the arithmetic. Many "big data" problems fit on one machine.
3. **Settle freshness and correctness.** "Real time" may mean 1 second or 15 minutes, with a tenfold difference in cost. Ask who acts on the answer and what a wrong one costs.
4. **Choose the smallest thing that works**, using the guide below. Name the condition that would force the next step up.
5. **Design the feed**: outbox or CDC, idempotent and versioned writes, deletes, backfill, reconciliation. More of these systems fail here than at the query.
6. **Bound the work per query**: pruning, candidates then ranking, pre-aggregation, sketches, limits, deadlines.
7. **Plan rebuild and change.** Mapping, embedding model, sort key and partitioning all change eventually. Version, build beside, compare, switch, keep a way back. Compute how long a rebuild takes.
8. **Define how you will know it is good**: judged queries and NDCG, geo results checked against brute force, reconciliation with the source, sample ratio checks. Then latency, lag and cost.

When debugging, find the layer first: is the data absent (feed), present but not matched (analysis, cell boundary, partition filter), or matched but ranked or aggregated wrongly?

## Decision guide

### Search

| Situation | Recommend | Flips when |
|---|---|---|
| Up to a few million docs, already on Postgres | Postgres full-text plus trigram | Facets, typo tolerance or relevance work become important |
| Product or document search with facets | Elasticsearch or OpenSearch; hosted search for a small team | Ranking CPU dominates → Vespa or a separate ranker |
| Queries paraphrase the content | Hybrid BM25 + vectors with RRF, then rerank | Mostly IDs and names → lexical only |
| Logs, searched often | Elasticsearch data streams | Mostly aggregation → ClickHouse; rarely read → object storage |
| Popular-query autocomplete | Prebuilt prefix → top-k snapshot in memory | Needs permissions or stock filters → edge n-grams in the engine |
| Shard count | Data ÷ 10 to 50 GB per shard; replicas for QPS | Benchmark of one shard says otherwise |

### Geospatial

| Situation | Recommend | Flips when |
|---|---|---|
| Static places, rich filters, under ~10 M | PostGIS | Text relevance too → Elasticsearch |
| Only a key-value store | Geohash or S2 cell key, query the cell and 8 neighbours | Very uneven density → adaptive cells or quadtree |
| Moving objects | In-memory cell → set, with TTL | History needed → also stream to the lake |
| Demand and movement analysis | H3 | Exact containment needed → S2 or polygons |
| Routing | OSRM, Valhalla or GraphHopper, or a maps API | Live traffic at scale → customisable route planning |

### Data platforms

| Situation | Recommend | Flips when |
|---|---|---|
| Under ~100 GB | Replica or DuckDB | Many concurrent users |
| SQL analytics, to tens of TB | Managed warehouse plus dbt | Several engines or heavy ML → lakehouse |
| Several engines on shared tables | Iceberg with a REST catalogue | All Databricks → Delta; constant upserts → Hudi |
| Interactive SQL on files / heavy ETL | Trino / Spark | Long Trino jobs fail on node loss → Spark |
| Sub-second, high concurrency | ClickHouse by default; Pinot for very high QPS | Fixed questions → pre-aggregate into a KV store |
| Freshness of 15 minutes is fine | Micro-batch | An action happens within seconds → streaming |

### Approximate or exact

Use a sketch when errors near 1% are harmless *and* the exact state does not fit. Bloom for membership, HyperLogLog for distinct counts, Space-Saving for top-K, Count-Min for heavy counts, t-digest or DDSketch for percentiles. Money, quotas and legal reports stay exact.

## Reference map

Read only the file you need.

| File | Read when |
|---|---|
| [inverted-index-and-bm25.md](references/inverted-index-and-bm25.md) | How engines work; analyzers, languages, synonyms, scoring, "document exists but is not found" |
| [relevance-and-autocomplete.md](references/relevance-and-autocomplete.md) | Results are poor; measuring quality, query understanding, spelling, typeahead |
| [hybrid-and-vector-search.md](references/hybrid-and-vector-search.md) | Semantic search, ANN choice, vector memory, filters, fusion |
| [elasticsearch.md](references/elasticsearch.md) | Mappings, shard sizing, tuning checklist, ELK, aggregations, reindexing, outages |
| [search-platform-architecture.md](references/search-platform-architecture.md) | Index sync, permissions, federation, multi-cluster, company designs |
| [web-crawling.md](references/web-crawling.md) | Crawler design, politeness, URL and content dedupe, Bloom filter maths |
| [geospatial-indexing.md](references/geospatial-indexing.md) | Geohash, quadtree, S2, H3, R-tree, nearby places, drivers, geofences |
| [maps-and-routing.md](references/maps-and-routing.md) | Tiles, geocoding, shortest paths, traffic, ETA, navigation |
| [data-platform.md](references/data-platform.md) | Warehouse, lake or mesh; pipelines, modelling, pandas joins, quality, metric definitions, lineage, access, private reporting, Hadoop at scale, cost, cloud services |
| [lakehouse-and-query-engines.md](references/lakehouse-and-query-engines.md) | Parquet, Iceberg, Delta, Hudi, small files, Spark tuning, Trino |
| [real-time-analytics.md](references/real-time-analytics.md) | Fresh dashboards, ClickHouse, Pinot, Druid, rollups |
| [top-k-and-sketches.md](references/top-k-and-sketches.md) | Leaderboards, trending, heavy hitters, distinct counts |
| [experimentation-platforms.md](references/experimentation-platforms.md) | A/B test systems, assignment, sample size, broken results |
| [sources.md](references/sources.md) | 100+ links by company. Search it by name; do not read it whole |

## Going deeper

| Level | Where |
|---|---|
| 1 Concept | This file; opening tables of each reference |
| 2 Mechanism | Structure and formula sections of each reference |
| 3 Implementation and configuration | Config, SQL and code blocks; sizing sections |
| 4 Production and failure | Failure mode tables, runbooks, monitoring lists |
| 5 Papers, source, open problems | "Level 5 pointers" at the end of most references |

When the user wants more, go one level down on the part they care about instead of widening. Past what the files hold, open primary sources: official docs for the version in use, the paper, the source code, or a company post from `references/sources.md`. Say which statements you verified there and which you recall. Defaults, limits, prices and product names change often. The files mark what was checked and when; recheck before a costly decision. Link titles are not evidence of what an article says, so open it before quoting it.

## Common mistakes

- **Search engine as the primary store.** It has no transactions, and a mapping mistake needs a rebuild from somewhere.
- **Writing to the database and the index from the app.** They diverge after the first crash. Use an outbox or CDC, plus reconciliation.
- **More shards on the same nodes for more throughput.** Each query hits every shard. Copies on spare nodes add QPS. Splitting helps only when per-document scoring is heavy and each shard gets its own node.
- **Tuning ranking when matching is broken**, or tuning by eye without a judged set.
- **Replacing BM25 with vectors**, then losing product codes and names.
- **Filtering after a vector search**, which returns too few results.
- **Querying one geohash cell.** Neighbours just over the border vanish. A longer shared prefix does not prove a point is closer.
- **Nearest by straight line** where travel time is what matters.
- **An overfilled Bloom filter**, or forgetting that a false positive silently drops an item.
- **Partitioning by a high-cardinality column**, giving millions of small files.
- **No compaction or snapshot expiry** on a lakehouse table.
- **Jobs that append on retry** or depend on `now()`.
- **Averaging percentiles or summing distinct users** over time buckets.
- **"Trending" by raw volume**, which always shows the same giants.
- **Stopping an A/B test at the first significant p-value**, or ignoring a sample ratio mismatch.
- **Leaking hidden documents** through facet counts, suggestions or an unfiltered vector branch.

## Related skills

- **sd-messaging-events**: Kafka, CDC transport, Flink, windows, exactly-once.
- **sd-ml-systems**: ranking and embedding models, recommendations, feature stores.
- **sd-databases**: OLTP stores and their indexes. **sd-data-scaling**: sharding and hot keys.
- **sd-storage**: object stores and distributed file systems.
- **sd-caching**: result caches and CDNs, including map tiles.
- **sd-observability**: logs, metrics and traces as a practice.
- **sd-security-identity**: authorisation models behind permission-aware search.
- **sd-case-studies**: whole products such as Uber or Yelp. **sd-interview**: running the interview.
- **system-design**: router when the problem spans several areas.
