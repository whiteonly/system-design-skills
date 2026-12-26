# Graph databases and graph data

## When the graph is the workload

All relational data is a graph; that alone is no reason for a graph database. The deciding question is **traversal depth and variability**.

| Query | Store |
|---|---|
| Direct neighbours, mutual friends, "does A follow B" | Indexed edge table or KV adjacency |
| Fixed 2-3 hops with small fan-out | SQL joins or a recursive CTE |
| Variable-length paths, pattern matching, shortest path in milliseconds | Graph database |
| PageRank, communities, whole-graph passes | Analytics framework (GraphX, Neo4j GDS, NetworkX when small) |
| Learned embeddings on graphs | sd-ml-systems |

Typical good uses: fraud rings, access-permission resolution, network and dependency impact, recommendations by path, knowledge graphs, identity resolution.

## Models and languages

- **Property graph**: nodes and typed, directed edges, both with properties. Queried with Cypher/openCypher, Gremlin (imperative steps), or **GQL**, the ISO standard published in 2024. SQL:2023 adds graph pattern matching (SQL/PGQ) over tables.
- **RDF**: subject-predicate-object triples with SPARQL and ontologies. Suits data integration and knowledge graphs. eBay's Akutan, below, is an example.

> Source corrections: "no standard query language" is no longer true since GQL, though product support varies. Access is not limited to REST either; binary protocols and drivers are normal.

## How native engines work

**Index-free adjacency**: a node record points directly to its first relationship, and relationship records are linked. One hop costs a pointer dereference rather than an index descent, so traversal cost depends on edges visited and not on total graph size.

The advantage over an indexed edge table is a constant factor (perhaps 3-4 cached index levels per hop), and it disappears if the pointers lead to uncached pages. Keep the graph in memory. An index is still used to find *starting* nodes.

**Fan-out decides cost in every engine.** With 200 friends each: 1 hop 200, 2 hops 40,000, 3 hops 8,000,000 paths before deduplication. At 1 M edges/s per core, three hops take 8 s. No database removes this; you prune by type, direction, time, limit, or by searching from both ends. Bidirectional search over 4 hops explores 2 × 200² = 80,000 paths in place of 200⁴ = 1.6 billion.

## Modelling

- Nodes are nouns with identity; edges are typed verbs; edge properties hold facts about the relationship (since, weight).
- Specific edge types (`PURCHASED`, `VIEWED`) beat one generic `RELATED {type}`, because engines store and skip by type.
- Adding a new edge type later is easy. Changing the meaning of existing nodes or edges is a data migration over every one of them, so spend design time on relationships first.
- If a relationship needs its own relationships, make it a node: `Employment` between person and company.
- Values many nodes share (country, gender) should be properties, not nodes, or they become supernodes.

```cypher
// accounts within 4 steps through shared devices or cards
MATCH p = (a:Account {id: $id})-[:USED*1..4]-(b:Account)
WHERE b.flagged = true
RETURN b.id, length(p) ORDER BY length(p) LIMIT 50
```
Always cap variable-length patterns. Parameterise queries for plan caching. Use `PROFILE` and look at db hits.

## The same thing in SQL

> Source correction: [a 2014 overview](https://www.thoughtworks.com/insights/blog/nosql-databases-overview) says that adding another kind of relationship in a relational database usually means schema changes and moving data. That is true of one foreign key or join table per relationship. A typed edge table like this one takes a new type as an ordinary insert.

```sql
CREATE TABLE edge (
  src bigint, type smallint, dst bigint, created_at timestamptz,
  PRIMARY KEY (src, type, dst));
CREATE INDEX edge_rev ON edge (dst, type, src);

WITH RECURSIVE walk AS (
  SELECT dst, 1 AS depth, ARRAY[src, dst] AS path FROM edge WHERE src = $1 AND type = 1
  UNION ALL
  SELECT e.dst, w.depth + 1, w.path || e.dst
  FROM walk w JOIN edge e ON e.src = w.dst AND e.type = 1
  WHERE w.depth < 3 AND e.dst <> ALL (w.path)
)
SELECT dst, min(depth) FROM walk GROUP BY dst;
```
This enumerates paths, not nodes, so it repeats work in dense graphs. Using `UNION` on `(dst, depth)` without the path array deduplicates per level. For bigger traversals run a breadth-first search in application code: one `WHERE src = ANY($frontier)` query per level with a visited set.

Permission graphs (Zanzibar-style) add caching of expanded groups; see sd-security-identity.

## Social graphs at scale

Large social products mostly serve shallow queries at enormous rates and use specialised edge stores rather than graph databases.

- **TAO** at Facebook ([paper](https://www.cs.cmu.edu/~pavlo/courses/fall2013/static/papers/11730-atc13-bronson.pdf)): objects and typed associations. The core query is an association list `(id1, type)` ordered by time, plus counts. A graph-aware write-through cache in two tiers sits over sharded MySQL. An edge lives on its source's shard, and inverse edges are written separately without cross-shard atomicity; background repair fixes hanging ones. Reads are eventually consistent across regions.
- **FlockDB** at Twitter ([post](https://blog.twitter.com/engineering/en_us/a/2010/introducing-flockdb.html)): adjacency lists on sharded MySQL for set operations, not multi-hop traversal. It serves a single level of relationships only. The project has long been retired as open source.

Copy the shape: store each edge in both directions, ordered by time, with a separate count, partitioned by source.

## Partitioning

Graphs resist sharding. Cutting a dense graph makes many edges cross machines, and each crossing is a network hop: 4 sequential hops at 0.5 ms adds 2 ms, but thousands of cross-shard edges per hop add coordination and tail latency. Options:

- **Scale up and replicate**: the whole graph on each node. 1 billion edges × ~50 B ≈ 50 GB, which fits in RAM. Try this first.
- **Partition by a natural boundary**: tenant, region.
- **Hash by node** with batched frontier expansion (JanusGraph over Cassandra, Dgraph, TigerGraph-style engines).
- **Vertex cut**: split supernodes over machines.

**A central log as the backbone.** eBay's [Akutan](https://tech.ebayinc.com/engineering/akutan-a-distributed-knowledge-graph-store/) (2019, Apache 2.0) stores facts as subject-predicate-object and queries them in a SPARQL-like language. All writes go into one replicated log (Kafka). View servers read it in order and each builds its own index in RocksDB: some partitions by subject and predicate, others by predicate and object, usually with three replicas of each. An API tier plans queries by cost and fans out in batches.
- Gain: cross-partition transactions, consistent snapshots, replication and new kinds of index all follow from one order of events.
- Limit: the log's append rate caps changes to the whole graph. They expected tens of thousands per second, which reads and data size do not share.
- Seen in practice: 2.5 billion facts on 20 servers, for development and offline use, not production serving.
- The release came with the news that eBay could not keep working on it full time, after four person-years. Read it to learn the design. Do not adopt an abandoned engine as a system of record, and take the effort as a warning against building your own.

The two index orders are the general lesson: a fact table needs one ordering per question ("what does S have?", "who has P = O?").

## Supernodes

A celebrity or a "United States" node with millions of edges ruins any traversal touching it. Fixes: filter by edge type and direction early; vertex-centric indexes ordering edges by a property; bucket edges by time through intermediate nodes; refuse to expand nodes above a degree threshold; keep degree as a stored property so queries can check it cheaply.

## Failure modes

| Symptom | Cause | Fix |
|---|---|---|
| Most queries fast, a few never return | Supernode or uncapped path | Depth cap, degree check, timeout |
| Slows sharply past a data size | Graph no longer in page cache | RAM, prune properties, archive edges |
| Deadlocks on writes | Edge creation locks both endpoints | Order and batch by node; retry |
| One-directional relationships | Inverse edge write failed | Repair job; transaction or log |
| Exploding results | Cartesian product between disconnected patterns | Check plan |

## Monitoring

Page cache hit ratio, db hits per query, traversal timeouts, degree distribution (p99 and maximum), lock waits, heap and GC, inverse-edge mismatch counts.

For evaluating engines, use the LDBC Social Network Benchmark, and always test with your own degree distribution: synthetic uniform graphs hide supernodes. (A [2013 benchmarking paper](https://www.eecs.harvard.edu/margo/papers/systor13-bench/) is often listed here, but the link now opens the author's home page, so it was not read.)
