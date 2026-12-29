# Which skill and file for which step

Open the **first** file of a row directly, in the `references/` folder of that skill. Open the others only if the first leaves your question open. You need the skill's own `SKILL.md` only when no row fits; then use the skill map in `system-design`.

## By step

| Step | Skill | Files |
|---|---|---|
| 2 Numbers | `sd-core-principles` | `estimation.md`; `staged-scaling.md` only for a system that must grow a lot |
| 3 Design, if one application is not clearly enough | `sd-architecture-microservices` | `choosing-architecture.md` |
| 3 Design, drawing | `sd-engineering-practice` | `diagrams.md` |
| 4 Data | `sd-databases` | `relational-modelling.md`, `indexing.md`; `choosing-a-database.md` only if the database is open |
| 4 API | `sd-api-design` | `idempotency-batch-lro.md`, `rest-design.md`, `pagination-filtering.md`; `api-styles.md` only if the style is open |
| 4 Access | `sd-security-identity` | `authorization.md`, `authentication.md` |
| 5 Weak points | `sd-reliability` | `redundancy-and-failover.md`, `cascading-and-metastable-failure.md`, `availability-and-slos.md` |
| 6 Real cases | `sd-case-studies` | `lessons-index.md` |
| 6 Trade-offs | `sd-core-principles` | `tradeoff-catalogue.md` |
| 7 Threats | `sd-security-identity` | `threat-modelling.md` |
| 8 Release | `sd-cloud-devops` | `deployment-strategies.md`, `cost.md` |
| 8 Measuring | `sd-observability` | `signals-and-methods.md`, `alerting.md`. With little traffic, burn-rate alerts misfire: count failures and test the main path from outside instead |

## Deep dives: by hard part

| Hard part | Skill | Files |
|---|---|---|
| Two users must not both get the last one | `sd-consistency-transactions` | `isolation-and-anomalies.md`, `locking-deadlocks.md` |
| Bookings, calendars, times that must not overlap | `sd-databases` | `relational-modelling.md`; then `isolation-and-anomalies.md` in `sd-consistency-transactions`, and the booking designs in `commerce-and-money.md` of `sd-interview` |
| One action spans several services | `sd-consistency-transactions` | `sagas-outbox.md`, `distributed-transactions.md` |
| Several nodes must agree on one owner | `sd-consistency-transactions` | `distributed-locks.md`, `consensus.md` |
| People edit the same thing, perhaps offline | `sd-consistency-transactions` | `conflict-resolution-crdts.md` |
| Reads overload the database | `sd-caching` | `patterns.md`, `invalidation-ttl.md`, `failure-modes.md` |
| Slow queries | `sd-databases` | `query-tuning.md`, `indexing.md` |
| Writes or data outgrow one database | `sd-data-scaling` | `partitioning.md`, `shard-routing-and-queries.md`, `resharding.md` |
| Stale reads after a write | `sd-data-scaling` | `replication-lag.md`, `replication.md` |
| Users in several regions | `sd-data-scaling` | `multi-region.md` |
| One region is lost | `sd-reliability` | `disaster-recovery-and-multi-region.md` |
| Work that can wait; bursts | `sd-messaging-events` | `broker-selection.md`, `task-queues-and-db-queues.md`, `failure-handling.md` |
| Reminders, scheduled work, email and SMS | `sd-messaging-events` | `task-queues-and-db-queues.md`; then the job scheduler in `more-designs-platform.md` and notifications in `messaging-and-email.md`, both in `sd-interview` |
| Order and duplicates of messages | `sd-messaging-events` | `delivery-ordering-dedup.md` |
| A dependency is slow or fails | `sd-reliability` | `timeouts-and-retries.md`, `circuit-breakers-and-bulkheads.md` |
| Overload, abuse, unfair tenants | `sd-reliability` | `overload-control.md`, `rate-limiting.md` |
| Live updates to clients | `sd-api-design` | `realtime-connections.md` |
| Third parties call us, or we call them | `sd-api-design` | `webhooks.md`, `api-security.md`, `versioning-compatibility.md` |
| Large files and media | `sd-storage` | `storage-types.md`, `s3-in-practice.md`, `tiering-cost-and-backup.md` |
| Serving media worldwide | `sd-traffic-management` | `cdn-architecture.md`, `cdn-caching-and-invalidation.md` |
| Spreading traffic over servers or regions | `sd-traffic-management` | `load-balancer-layers.md`, `global-load-balancing.md` |
| Search and suggestions | `sd-search-geo-bigdata` | `search-platform-architecture.md`, `relevance-and-autocomplete.md` |
| Things near me | `sd-search-geo-bigdata` | `geospatial-indexing.md` |
| Reports and analytics | `sd-search-geo-bigdata` | `data-platform.md`, `real-time-analytics.md` |
| Money | `sd-payments-fintech` | `payment-correctness.md`, `ledger.md`, `reconciliation.md` |
| Who may see or do what; tenants | `sd-security-identity` | `authorization.md`, `sensitive-data.md` |
| Sign-in | `sd-security-identity` | `authentication.md`, `tokens.md` |
| Split or keep one service | `sd-architecture-microservices` | `boundaries-and-ddd.md`, `coupling-and-distributed-monolith.md` |
| Working beside a system that stays | `sd-architecture-microservices` | `migration.md`, `boundaries-and-ddd.md`; `change-data-capture.md` in `sd-data-scaling` if you must copy its data |
| Moving off an old system | `sd-architecture-microservices` | `migration.md` |
| Schema change without downtime | `sd-databases` | `connections-migrations.md` |
| Recommendations, ranking | `sd-ml-systems` | `recommendation-and-ranking.md` |
| Chat over documents, AI features | `sd-ml-systems` | `llm-applications.md`, `rag-and-vector-search.md` |
| AI agents | `sd-ml-systems` | `ai-agents.md`, `agent-memory-and-operations.md` |

## Two or more hard parts at once

Take first the one whose answer limits the others. Usually that is, in this order: what must be correct, where the data lives, how it is split, how it is served quickly, how it is run.
