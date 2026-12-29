# Relational modelling

Contents: From requirements to tables · Keys · Dependencies and anomalies · Normal forms · Patterns that recur · Data types · Constraints · Denormalization · Materialized views and other derived data · Failure modes · Monitoring

## From requirements to tables

1. Name entities and the *facts* about them. Write each fact as a sentence: "an order line has one unit price, fixed when ordered".
2. State cardinalities. One-to-many puts the foreign key on the many side; many-to-many gets a junction table, which usually gains attributes of its own (role, joined_at) and deserves a real name.
3. Decide what is history. Is `address` the customer's current address or the one shipped to? Copying a value *at a point in time* is not denormalization; it is a different fact.
4. Normalize, then check each access pattern for a path through indexes.

## Keys

- **Superkey**: any column set that identifies a row. **Candidate key**: a superkey with nothing removable. **Primary key**: the candidate you choose. **Alternate keys**: the other candidates; declare them `UNIQUE`, or the business rule is not enforced. **Composite**: more than one column. **Foreign key**: refers to a candidate key elsewhere. **Surrogate**: generated, meaningless.

Natural keys change (emails, tax IDs, SKUs) and a changed primary key spreads through every reference. Default to a surrogate PK *plus* a unique constraint on the natural key.

| Surrogate | Size | Insert locality | Notes |
|---|---|---|---|
| `bigint` identity | 8 B | Append | Smallest; guessable; needs a central sequence |
| UUIDv4 | 16 B | Random | Page splits, cold cache, larger WAL; worst when it is the InnoDB clustered key |
| UUIDv7 / ULID | 16 B | Roughly append | Client-generated, time-ordered; reveals creation time. `uuidv7()` is built in from PostgreSQL 18 |
| Snowflake-style 64-bit | 8 B | Roughly append | Needs worker IDs and clock handling |

In InnoDB each secondary index stores the PK. For 500 M rows with 5 secondary indexes, a 36-byte text UUID instead of an 8-byte integer adds 28 × 500 M × 5 = 70 GB before page overhead. Store UUIDs as `uuid` or `BINARY(16)`, never text.

Give *every* table a primary key, including logs and junctions. Row-based replication, CDC and online schema tools all need one to identify a row. Facebook had to add keys to its remaining keyless tables before it could finish moving to row-based replication for MySQL 8.0 ([2021](https://engineering.fb.com/2021/07/22/data-infrastructure/mysql/)).

Do not use 32-bit identity columns for anything that grows: signed INT ends at 2,147,483,647, and widening it on a live table is a project. Alert at 50% of range.

> Source correction: the primer suggests INT for values up to 2^32. That holds only for unsigned types; Postgres has none.

## Dependencies and anomalies

A **functional dependency** X → Y means equal X implies equal Y. It is a statement about the business, not about today's rows.

- **Partial dependency**: a non-key attribute depends on only *part* of a composite key.
- **Transitive dependency**: key → A → B where A is not a key.

Redundancy caused by these produces three anomalies. In `staff(id, name, role, team, team_office)`:
- *Insertion*: a team with no members cannot be recorded.
- *Update*: moving an office means changing every member's row; miss one and the data contradicts itself.
- *Deletion*: removing the last member erases the team.

> Source correction: one source describes a partial dependency as the primary key determining some attributes. That is ordinary functional dependency; the defect is dependence on a *proper subset* of the key. A superkey is likewise one identifying set of columns, not the set of all keys.

## Normal forms

Example: `order_line(order_id, product_id, qty, product_name, customer_id, customer_city)` with key `(order_id, product_id)`.

| Form | Rule | Applied here |
|---|---|---|
| 1NF | Each column holds one value of its type; no repeating groups (`phone1, phone2`), a key exists | Already met |
| 2NF | No partial dependency | `product_name` depends on `product_id` only: move to `product`. `customer_id` depends on `order_id` only: move to `orders` |
| 3NF | No transitive dependency | `order_id → customer_id → customer_city`: move city to `customer` |
| BCNF | Every determinant is a superkey | Matters with overlapping candidate keys |
| 4NF | No independent multi-valued facts in one table | `(person, skill, language)`: split in two |
| 5NF | No table that is only valid as a join of smaller ones | Rare |
| 6NF | One non-key attribute per table | Temporal and anchor modelling |

**BCNF example.** `(student, course, tutor)`, where each tutor teaches one course and a student has one tutor per course. `tutor → course` holds but tutor is not a key, so the tutor-course fact is repeated. Splitting into `(tutor, course)` and `(student, tutor)` fixes that, but "one tutor per student and course" can no longer be enforced by a simple key. BCNF may cost dependency preservation while 3NF never needs to; this is the one case where stopping at 3NF is principled.

Target 3NF/BCNF for systems of record. Nothing about normalization requires slow reads: joins on indexed keys are cheap, and narrower tables fit more rows in cache.

## Patterns that recur

**Many-to-many with both directions**
```sql
CREATE TABLE membership (
  team_id   bigint NOT NULL REFERENCES team,
  user_id   bigint NOT NULL REFERENCES app_user,
  role      text   NOT NULL CHECK (role IN ('owner','editor','viewer')),
  joined_at timestamptz NOT NULL DEFAULT now(),
  PRIMARY KEY (team_id, user_id)
);
CREATE INDEX membership_user ON membership (user_id, team_id);  -- the other direction
```

**Subtypes.** One table with nullable columns and a `CHECK` per type (few differences); a table per subtype sharing the parent's PK (many differences); or a common table plus `jsonb` for the long tail. Avoid polymorphic references (`owner_type, owner_id`): no foreign key can protect them. Use separate nullable FKs with `CHECK (num_nonnulls(a_id, b_id) = 1)`.

**Entity-attribute-value** destroys types, constraints and plans. `jsonb` with a few promoted, typed columns nearly always replaces it.

**Trees.** Adjacency list plus recursive CTE as the default; materialized path or `ltree` for subtree reads; closure table when both ancestor and descendant queries are hot (rows ≈ nodes × average depth); nested sets only for near-static trees.

**History.** Effective ranges with an exclusion constraint so periods cannot overlap:
```sql
CREATE EXTENSION btree_gist;
CREATE TABLE price (
  product_id bigint NOT NULL,
  amount     numeric(12,2) NOT NULL,
  valid      tstzrange NOT NULL,
  EXCLUDE USING gist (product_id WITH =, valid WITH &&)
);
```

**Soft delete.** `deleted_at` infects every query and breaks uniqueness. If needed: partial unique index `WHERE deleted_at IS NULL`, a view for live rows, and a purge job. An archive table is often cleaner, and privacy erasure requires real deletion anyway.

**Multi-tenancy.** `tenant_id` first in primary keys and indexes, enforced through composite FKs or row-level security. This also leaves a sharding key ready.

## Data types

| Data | Use | Avoid |
|---|---|---|
| Money | `numeric(p,s)` or integer minor units, with a currency column | Float |
| Instants | `timestamptz` (Postgres); UTC `DATETIME` or `TIMESTAMP` with its 2038 limit in mind (MySQL) | Local time without a zone |
| Future local events | Local time + zone name | UTC only: rules change |
| Short enumerations | Lookup table or `text` + `CHECK` | Native enums when values are often removed |
| Text | `text` / `varchar(n)` where *n* is a business rule | `varchar(255)` by habit |
| Large binaries | Object storage, with key, size and checksum in the row | BLOBs in the hot table |

Large values are stored out of line (Postgres TOAST, InnoDB overflow pages) and cost extra reads only when selected: one concrete reason to avoid `SELECT *`.

In Postgres, column order affects padding: put 8-byte columns first, then 4, 2, 1 and variable. A row header is 23 bytes plus a 4-byte line pointer, so very narrow tables are mostly overhead.

> Source corrections: `CHAR` is not generally faster than `VARCHAR`. In Postgres it is padded and never quicker, and with multi-byte character sets InnoDB stores it as variable length. `VARCHAR(255)` is a leftover from one-byte length prefixes; under utf8mb4, 255 characters can need 1,020 bytes and a two-byte prefix.

## Constraints

Constraints are the only rules that hold for every writer, including scripts and future services. They also inform the planner: `NOT NULL` permits simpler anti-joins, uniqueness bounds join output.

- Declare `NOT NULL` unless absence means something. NULL is "unknown": `x <> 5` is not true for NULL, and `NOT IN (subquery)` returns nothing if the subquery yields a NULL. Use `NOT EXISTS`.
- Unique constraints treat NULLs as distinct by default; PostgreSQL 15+ offers `NULLS NOT DISTINCT`.
- Foreign keys cost an index probe and a shared lock on the parent. Postgres does **not** index the referencing column for you (MySQL does), so deleting a parent scans the child until you add it.
- Dropping FKs for scale is reasonable only across shards or at extreme write rates, and then requires a scheduled orphan check.

## Denormalization

It trades write work and drift risk for read work. Do the comparison:

A feed page needs 20 posts plus author name: one ordered index scan and 20 PK probes, well under a millisecond when cached. Copying the name onto posts saves those probes, but a rename then updates every post by that author. Not worth it. By contrast, counting likes for 20 posts at 50,000 likes each reads a million index entries per page view; a stored counter reads 20 rows. Worth it.

| Technique | Good for | Keep it right by |
|---|---|---|
| Copied column | Rarely changing parent value | Trigger or same transaction |
| Counter or sum | Expensive aggregates | Same transaction; split into *n* slots if one row is hot |
| Pre-joined table | Fixed read shape | CDC consumer, periodic rebuild |
| JSON snapshot | Aggregate returned whole | Rewrite on change |
| Hot/cold split (vertical partition) | Frequently updated or read columns beside bulky ones | One-to-one PK |

Hot counter fix: `counter(id, slot, n)` with a random slot in 0..15 spreads lock contention 16 ways, and reads sum 16 rows.

**The aggregate as one column.** When a table is only ever read whole by key, keep the columns you filter on and fold the rest into one JSON column. [Wix](https://www.wix.engineering/post/scaling-to-100m-mysql-is-a-better-nosql) (undated page) replaced a four-table site object this way. It also orders writes so that readers never see half a site: insert the site row first, then the route that points to it. A crash in between leaves an unreachable row, which is harmless, instead of a route to nothing. Use this for one hot keyed path; you give up constraints, partial updates and any query on the folded fields.

> Source correction: that article also advises against transactions, on the grounds that they lock tables, against serial keys, and against `ALTER TABLE`. InnoDB transactions take row locks, and ordinary reads take none. Auto-increment has not needed a table-level lock by default since MySQL 8.0, and many ALTERs are now instant. Client-generated keys remain right for several writable sites, but as `BINARY(16)` in time order, not the `varchar(50)` shown there.

Checklist: name the source of truth, the repair job, the tolerated staleness, and the write fan-out. If a single write must touch thousands of copies, compute at read time instead. Across shards or services joins are unavailable, which makes denormalization a necessity rather than a tuning choice.

## Materialized views and other derived data

| Pattern | What it is | Use when | Where it goes further |
|---|---|---|---|
| Materialized view | Stored query result | Repeated aggregates, tolerable staleness | below |
| Index table | Second table keyed by another attribute, maintained by you | Store lacks (or cannot shard) secondary indexes | [key-value-dynamodb.md](key-value-dynamodb.md), [wide-column.md](wide-column.md) |
| Cache-aside | App checks cache, loads on miss | Read-heavy, tolerant of brief staleness | sd-caching |
| CQRS | Separate write model and read model(s) | Read shapes differ sharply from the write shape | sd-architecture-microservices |
| Event sourcing | Events are the truth, state is a fold over them | Audit, temporal questions, replay | sd-messaging-events |
| Sharding | Rows split over servers | One primary is not enough | sd-data-scaling |

The first five are one idea at different scales: keep one truth, derive the rest. Event sourcing does not provide "rollback" for free. You append compensating events, and you must version every event schema forever.

Refresh options:
- **Full refresh** (Postgres): `REFRESH MATERIALIZED VIEW CONCURRENTLY v` avoids blocking readers but needs a unique index and does the whole query again.
- **Incremental**: `pg_ivm`, TimescaleDB continuous aggregates, Oracle fast refresh, SQL Server indexed views (updated within the transaction), Redshift and BigQuery for supported query shapes, or streaming engines such as Materialize.
- **Do it yourself**: a summary table updated by upsert from new rows, using a watermark. Late data needs an overlap window: recompute the last *k* buckets every run.

MySQL has no materialized views; use a summary table.

PostgreSQL does not refresh on a timer by itself. Use an outside scheduler or the `pg_cron` extension, and alert on the age of the view, because a failed job leaves old numbers that look fine:
```sql
SELECT cron.schedule('daily-sales', '15 0 * * *',
                     'REFRESH MATERIALIZED VIEW CONCURRENTLY daily_sales');
```

> Source corrections, to a 2024 list of [eight ways to scale a database](https://blog.algomaster.io/p/system-design-how-to-scale-a-database). Its refresh job uses a `CREATE SCHEDULE` statement that neither PostgreSQL nor MySQL has; it resembles MySQL's `CREATE EVENT`, in an engine without materialized views. Its denormalization example keeps all posts and comments of a user as JSON arrays in the user's row. That row has no upper size, each new comment rewrites a large value, and all writers meet on one lock. Embed only what has a stated maximum, such as the last 20 posts. The eight items also come in no useful order; the order to try them in is the ladder in sd-data-scaling.

> Source correction: the primer says materialized views keep redundant copies consistent for you. In PostgreSQL they are stale from the moment they are created until somebody refreshes them.

## Failure modes

| Symptom | Cause | Fix |
|---|---|---|
| Two rows disagree on one fact | Missing decomposition or missing unique constraint | Pick truth, dedupe, add the constraint |
| Deleting a parent takes minutes | Unindexed FK column | Create the index concurrently |
| Totals drift from detail | Copy updated outside the transaction | Reconcile job; one code path |
| Refresh overlaps the next one | Full refresh grew with the table | Incremental summary, partitions |
| Lock waits on one row | Hot counter | Slotted counter, or append and roll up |
| Inserts fail suddenly with out-of-range | INT key exhausted | Emergency: use the negative range; then widen |

## Monitoring

Constraint validity (`pg_constraint.convalidated`), sequence usage against type maximum, orphan and drift counts from reconciliation, materialized view age, table width growth, and the ratio of index size to table size.
