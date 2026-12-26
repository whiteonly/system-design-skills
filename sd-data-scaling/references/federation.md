# Federation

One word, two nearly opposite ideas. Ask which is meant.

| | Functional partitioning | Federated database system |
|---|---|---|
| Direction | Split one database into several by domain | Present several databases as one |
| Goal | Scale and ownership | Unified access without moving data |
| App sees | Several databases | One query endpoint |
| Example | `users`, `orders`, `forums` on separate clusters | Trino over Postgres, MySQL and a data lake |

## Functional partitioning

### What it gives
- Each domain gets its own leader, so total write capacity rises.
- Smaller working sets fit in memory; less log per server, so less lag.
- Separate failure domains, upgrade schedules and engine choices.
- A natural step toward service ownership (`sd-architecture-microservices`).

It is cheaper than sharding because rows keep their full SQL behaviour inside a domain. It runs out when a single domain, often one table, needs more than one server.

### Finding the cut
1. Build a graph: tables are nodes; joins, foreign keys and shared transactions are edges weighted by frequency. Take it from query logs, not from the ORM diagram.
2. Cut where edges are light. A cut through a busy transaction is the wrong cut.
3. Rank candidates by load removed ÷ edges broken. Append-heavy tables with few joins (events, notifications, messages, audit) usually win and may cut a large share of writes for little work.
4. Check growth: move what grows fastest, not only what is largest today.

Example: a leader handles 12,000 writes/s, of which notifications are 5,000, messages 3,000 and everything else 4,000. Moving the first two removes 8,000, two thirds, and leaves core transactions intact.

How far it goes: Figma ran one Postgres on the largest AWS instance in 2020 and about a dozen functional partitions, plus caches and replicas, by the end of 2022, while the database stack grew almost 100-fold between 2020 and early 2024 ([2024](https://www.figma.com/blog/how-figmas-databases-team-lived-to-tell-the-scale/)). It called this step fairly easy for its effect, and reused the same failover tooling when single tables outgrew a server and had to be sharded.

Splitting by **lifecycle** can be better than splitting by entity. Twilio ([2014](https://www.twilio.com/engineering/2014/06/26/how-we-replaced-our-data-pipeline-with-zero-downtime)) kept calls and messages in one MySQL cluster from ringing to billing. Records in progress change constantly; finished ones never change and are only read. It gave each phase its own store and service, with an aggregator for lists that need both.

### Moving a domain
1. Enforce the boundary in code: one module owns the tables, others call it. Log violations.
2. Remove cross-boundary joins, foreign keys and transactions while still on one server. This is most of the work, and it can be undone.
3. Give the domain its own connection string and user, pointing at the same server. Revoke that user's access to other tables, and the others' to its tables.
4. Create the new cluster as a follower of the old one. Physical: whole copy, drop the extras later. Logical: only the tables needed.
5. Verify, pause writes to the domain for seconds, wait for catch-up, promote, switch the connection string.
6. Keep reverse replication for the hold period, then drop old tables.

The detailed cutover and rollback table is in [resharding.md](resharding.md). [Airbnb](https://medium.com/airbnb-engineering/how-we-partitioned-airbnb-s-main-database-in-two-weeks-55f7e006ff21) documents moving part of its main database this way.

### Replacing what the single database did

| Lost | Replacement | Cost |
|---|---|---|
| Join | Batch call by IDs; copied fields kept fresh by events; read model | Staleness, or an extra round trip |
| Foreign key | Check on write; soft delete; daily orphan scan | Orphans possible for a time |
| Transaction | Outbox and saga; keep the invariant in one domain | Visible intermediate states |
| Consistent backup | Per-database recovery plus reconciliation | Restores disagree near the edge |
| One report query | CDC to a warehouse | Minutes of delay |

Availability changes too. If a page needs three databases, each 99.95% available, it works 0.9995^3 ≈ 99.85% of the time unless it can degrade. Decide which parts may be missing.

## Federated query layers

An engine speaks to many sources through connectors, maps their schemas to one catalog, pushes work down and joins the rest itself. Properties usually claimed: location transparency, heterogeneity, source autonomy, extensibility.

| Tool | Scope |
|---|---|
| `postgres_fdw`, `mysql_fdw` | Few tables, from inside Postgres |
| SQL Server linked servers | Similar, within SQL Server; the old "server link" approach |
| Trino, Presto, Athena federated query, BigQuery external queries | Analytics across stores and lakes |
| GraphQL federation | API composition, not a database; same fan-out risks |

```sql
CREATE EXTENSION postgres_fdw;
CREATE SERVER billing FOREIGN DATA WRAPPER postgres_fdw
  OPTIONS (host 'billing-replica', dbname 'billing', fetch_size '10000', use_remote_estimate 'true');
IMPORT FOREIGN SCHEMA public LIMIT TO (invoices) FROM SERVER billing INTO ext;
EXPLAIN (VERBOSE) SELECT ... ;   -- read "Remote SQL": is your filter in it?
```

**Pushdown decides performance.** If a filter reaches the source, 1,000 rows travel. If not, a 100-million-row table of 100-byte rows is 10 GB, or 80 s on a 1 Gbit/s link. Functions, type casts and collation differences are the usual blockers.

Use it for exploration, low-frequency reports, migrations, and joining a small set to a large one. Avoid it in request paths: latency is that of the slowest source, availability is the product of all sources, and there is no shared snapshot. Protect sources by pointing at followers, with a low-privilege user, concurrency limits and statement timeouts. When a federated query becomes regular, copy the data into a warehouse.

Federated writes need two-phase commit. `postgres_fdw` commits remotely without full 2PC, so a crash at the wrong time can commit one side only. Treat federated access as read-only.

## Failure modes

| Symptom | Cause | Fix |
|---|---|---|
| A page became 10x slower after the split | A join turned into one call per row | Batch endpoint, copied fields |
| Copied field is wrong for days | Event lost or handler bug | Idempotent upsert with version; nightly reconcile |
| Source overloaded by an analyst | No pushdown, full scan | Follower, limits, timeouts |
| Split done, load hardly changed | Moved large but cold tables | Rank by write rate and I/O |
| Two owners write one table | Boundary not enforced | Separate credentials |

## What to monitor

Per-domain writes/s, lag and disk; cross-domain calls per request; orphan and mismatch counts from reconciliation; for query layers, bytes read from source against rows returned, and slowest connector.

**Source correction.** Some introductions define federation as functional partitioning and then list the characteristics of the unified-view kind. They are separate designs: the first makes the application aware of several databases, the second hides them.
