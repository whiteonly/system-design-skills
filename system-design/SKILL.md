---
name: system-design
description: "Entry point for system design work that spans several areas: designing a whole system, reviewing an architecture, planning for growth, or finding which part of a design is weak. Use when someone asks how to build or scale an app, service or platform, or shares an architecture for critique, even if they never say system design. Picks and combines the 21 sd-* skills. For a guided, step-by-step design with a saved document use system-design-workflow; for one area, such as caching or sharding, go straight to that skill."
---

# System design

This skill holds the end-to-end process and a map. The depth lives in the `sd-*` skills. Load the two to four that carry the hardest decisions in the problem, not all of them: context spent on easy parts is lost to the hard ones.

If the user wants to be walked through a design, or wants a design document at the end, use `system-design-workflow` instead: it follows the same process with stops, a saved file and a review.

If a named skill is not installed, continue from your own knowledge and say so.

## Process

1. **Frame it.** Who uses it, what are the few operations that matter, and what must never go wrong (lost money, lost data, leaked data, downtime)? Ask only for what would change the design. Otherwise state an assumption and continue.
2. **Put numbers on it.** Peak requests per second, read to write ratio, data size and growth, latency target, availability target, team size, budget. An estimate within a factor of a few is enough to rule options out. See `sd-core-principles`.
3. **Draw the simplest design that meets the numbers.** Often that is one service, one relational database and a load balancer. Every extra component needs a requirement or a number that forces it.
4. **Define the data and the interfaces.** Entities, access patterns, source of truth for each fact, API contracts. Mistakes here cost the most to undo.
5. **Find what breaks first.** Follow one read and one write through the system at peak load and at ten times peak. Name the first bottleneck and the first single point of failure.
6. **Go deep there.** Load the matching skill and work through mechanism, sizing and failure behaviour.
7. **Check the cross-cutting concerns** below.
8. **Say what you traded away**, what would make you change the design, and what to measure to find out.

## Skill map

| Question in front of you | Skill |
|---|---|
| Will it scale, how many servers, why is it slow, which trade-off | `sd-core-principles` |
| DNS, TCP, UDP, QUIC, HTTP versions, NAT, connection problems | `sd-networking` |
| Load balancers, proxies, CDN, global routing | `sd-traffic-management` |
| REST, GraphQL, gRPC, gateways, webhooks, WebSockets, pagination, versioning | `sd-api-design` |
| Which database, schema, indexes, slow queries | `sd-databases` |
| Replication, sharding, consistent hashing, ID generation, change data capture | `sd-data-scaling` |
| CAP, isolation levels, locks, sagas, consensus, leader election | `sd-consistency-transactions` |
| Redis, Memcached, invalidation, stampedes, eviction | `sd-caching` |
| Files, blocks, objects, S3, HDFS, RAID, durability | `sd-storage` |
| Queues, Kafka, event sourcing, CQRS, batch and stream processing | `sd-messaging-events` |
| Monolith or microservices, service boundaries, discovery, mesh, patterns | `sd-architecture-microservices` |
| Uptime, retries, circuit breakers, rate limits, idempotency, disaster recovery | `sd-reliability` |
| Login, OAuth, tokens, permissions, TLS, encryption, secrets | `sd-security-identity` |
| Logs, metrics, traces, alerts, dashboards, incidents | `sd-observability` |
| Containers, Kubernetes, CI/CD, deployments, autoscaling, cloud cost | `sd-cloud-devops` |
| Search, autocomplete, crawling, maps, nearby, warehouses, analytics | `sd-search-geo-bigdata` |
| Recommendations, model training and serving, RAG, AI agents, MCP, prompts, LLM evaluation and fine-tuning, AI coding tools | `sd-ml-systems` |
| Payments, ledgers, billing, reconciliation, exchanges | `sd-payments-fintech` |
| Interview practice, mock interviews, a classic design question, mobile, front-end and behavioural rounds | `sd-interview` |
| How did a real company build this, which paper introduced it | `sd-case-studies` |
| Operating systems, concurrency, languages, front end, Git, engineering teams | `sd-engineering-practice` |

## Common combinations

| System | Start with | Usual hard part |
|---|---|---|
| Social feed | `sd-data-scaling`, `sd-caching`, `sd-messaging-events` | Fan-out for accounts with many followers |
| Chat or collaboration | `sd-api-design`, `sd-messaging-events`, `sd-consistency-transactions` | Ordering, and routing to live connections |
| Marketplace or booking | `sd-databases`, `sd-consistency-transactions`, `sd-payments-fintech` | Overselling and partial failure at checkout |
| Ride hailing or delivery | `sd-search-geo-bigdata`, `sd-messaging-events`, `sd-reliability` | High-rate location writes and matching |
| Video or file sharing | `sd-storage`, `sd-traffic-management`, `sd-messaging-events` | Egress cost and processing pipelines |
| Business SaaS | `sd-databases`, `sd-security-identity`, `sd-architecture-microservices` | Tenant isolation and permissions |
| Analytics or telemetry | `sd-search-geo-bigdata`, `sd-messaging-events`, `sd-observability` | Ingest rate and cardinality |
| LLM application | `sd-ml-systems`, `sd-search-geo-bigdata`, `sd-security-identity` | Evaluation, latency and untrusted input |

## Reviewing an existing design

Judge it against its own requirements and scale, not against what a large company runs. Report findings in order of consequence. For each, give the condition that triggers it, what the user would see, and the smallest fix. Name what is already right, so nobody "fixes" it. Overbuilding is a finding too: a component with no requirement behind it costs money and on-call time.

## Cross-cutting check

Before finishing, make sure the design answers:

- **Failure:** what happens when each dependency is slow, not just down? (`sd-reliability`)
- **Repeats:** is every write safe if it is delivered twice? (`sd-reliability`)
- **Staleness:** where can a user read old data, and does it matter there? (`sd-consistency-transactions`)
- **Access:** who can read or change each record, and where is that enforced? (`sd-security-identity`)
- **Visibility:** which signal shows users are hurting, and who gets it? (`sd-observability`)
- **Change:** how is it deployed, rolled back and migrated without downtime? (`sd-cloud-devops`)
- **Cost:** which line of the bill grows fastest with usage? (`sd-cloud-devops`)

## How deep to go

Match the depth to the question, then offer the next level. Each skill has the same ladder: concept, mechanism, implementation and configuration, production behaviour and failure, then papers and source code. When the user asks to go deeper, move down one level in the relevant skill. Past what the files hold, open primary sources and separate what you checked from what you remember.
