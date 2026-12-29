---
name: sd-architecture-microservices
description: "Choose and structure software architecture: monolith, modular monolith, microservices or serverless, service boundaries and DDD, strangler migrations, splitting a shared database, sagas, cells, micro frontends, peer-to-peer, service discovery and mesh, hexagonal or MVC code, design patterns, contract tests, ADRs. Use for 'should we split this app', 'our services always deploy together', 'where does this logic belong', 'too many services'. For API or gateway design use sd-api-design, for brokers sd-messaging-events, for running Kubernetes sd-cloud-devops."
---

# Architecture and microservices

Helps decide how a system is divided, how the parts cooperate, how code is organised inside a part, and how to move from one shape to another.

Core belief to work from: **modularity and distribution are different things.** Modularity is nearly always worth it. Distribution is a price paid for independent deployment, scaling or isolation, and should buy something nameable.

## How to work a problem here

1. **Get the pain, not the solution.** "We want microservices" → what hurts: release queue, incidents, scaling cost, slow builds, unclear ownership? Ask for a number. Half of such pains are solved by modularising, better CI or a separate worker fleet.
2. **Get the facts that decide it**: number of teams and engineers, deploy frequency, peak rps and latency targets, data size, transactions that must be atomic, compliance zones, operations maturity (tracing, automated rollback), and what exists now. If the user cannot be asked, state assumptions and which of them would flip the answer.
3. **Find the domain boundaries** by capability, language and data ownership before discussing any technology.
4. **Test the boundaries** on real features and top user journeys: count services touched, sync hops, split transactions.
5. **Choose the least distributed option** that removes the pain.
6. **Design collaboration**: what is synchronous, what is an event, who owns each multi-step process, what users see when a neighbour is down.
7. **Plan the path**: incremental steps, each releasable and reversible, with data moved deliberately.
8. **Record the decision** with rejected options, negative consequences and a revisit condition.

Give a recommendation, its main cost, and what would change it. Do not hand back a neutral list of pros and cons.

## Decision guide

### Which architecture

| Situation | Recommend | Flips if |
|---|---|---|
| New product, 1-3 teams | Modular monolith + managed services + queue workers | Domain is known and many teams start at once: coarse services |
| Messy monolith, few teams | Modularise in place | A module has a distinct scaling, security or failure need: extract that one |
| Teams block each other each week | Extract along team and domain lines | Blocking comes from slow CI or manual release: fix that first |
| One part needs GPUs, huge memory or bursts | Extract that part, or run it as its own fleet | It shares transactions with the core |
| Spiky, event-driven, tiny team | Serverless | Sustained load above break-even, or long connections |
| Microsecond or per-frame latency | One process, state in memory | Never for the hot loop; split what surrounds it |
| Many small services, few people | Merge by domain | - |
| Card or health data in a big app | Isolate it in a small service | - |
| One bad release or tenant takes everybody down | Progressive delivery first, then cells | Customers constantly share data |
| Many teams queue for one frontend release | Modular frontend; micro frontends by route if that fails | Slow CI is the real cause |
| Same large file to thousands of machines at once | Peer-to-peer data path with a central tracker | A mirror or CDN meets the time target |

Reasons that do **not** justify a split: messy code, "scale" without a number, résumé value, a wish for a new language, imitation of Netflix.

### Other quick calls

| Question | Default |
|---|---|
| Sync call or event? | Sync only if the user needs the answer now; otherwise event or queue |
| Orchestrate or choreograph? | Orchestrate ordered processes with compensation or deadlines; choreograph independent reactions |
| Two services need one ACID transaction? | Boundary is probably wrong: merge. Saga only if the business accepts intermediate states |
| Need another service's data often? | Local copy through events with a stated staleness bound |
| Shared database? | One writer per table, enforced by grants |
| Shared library? | Technical code yes, domain code no |
| Two services call each other both ways? | Merge them |
| Several domains use one entity (track, product)? | A gateway per domain over shared foundation services, once rules and teams differ |
| Full CQRS? | Rarely, in one bounded context; try a projection or reporting database first |
| ID only, or data, in an event? | ID, version, time and the facts it is about; more only for consumers that keep a copy |
| Service mesh? | Only with several languages, mandated mTLS or L7 traffic control, *and* an owner team |
| Discovery? | Platform DNS/Service; client-side balancing for heavy gRPC |
| Hexagonal? | Where real rules and several integrations meet; plain layers for CRUD |
| Service size? | Capability owned by one team; never smaller than an aggregate |
| End-to-end tests? | A handful of journeys; contract tests for the rest |

### Numbers to keep at hand

- Series availability multiplies: five at 99.9% → 99.5%; ten → 99.0%.
- Fan-out tail: P(at least one call beyond its p99) = 1 − 0.99ⁿ; n = 10 → 9.6%, n = 100 → 63%.
- In-process call ~10 ns; same-zone RPC ~0.5-2 ms.
- Concurrency = rate × latency.
- Retries multiply across layers: 3 × 3 = 9.

## Reference map

Read only what the question needs.

| File | Read for |
|---|---|
| [references/choosing-architecture.md](references/choosing-architecture.md) | Monolith vs modular monolith vs microservices vs SOA, cost arithmetic, what a network call changes, scoring procedure, catalogue of styles, components of a production setup, best practices |
| [references/boundaries-and-ddd.md](references/boundaries-and-ddd.md) | Bounded contexts, context maps, aggregates and their sizing, event storming, testing a boundary, enforcing modules |
| [references/coupling-and-distributed-monolith.md](references/coupling-and-distributed-monolith.md) | Services that deploy or fail together, cohesion and coupling, diagnosing and undoing it, merging services |
| [references/migration.md](references/migration.md) | Strangler fig, branch by abstraction, cheap two-way moves, splitting a database, backfill, cutover and rollback runbook |
| [references/collaboration.md](references/collaboration.md) | Orchestration vs choreography, workflow engines, saga shape, a payment orchestrator case, ACID across services, 22 microservice patterns by pain, data-flow patterns |
| [references/cells.md](references/cells.md) | Cell-based architecture: copies of the whole stack per customer group, routing, cell size, releases in waves, moving tenants |
| [references/micro-frontends.md](references/micro-frontends.md) | Splitting a web frontend between teams: when, where to cut, composition methods, shell, shared code, contracts |
| [references/discovery-and-mesh.md](references/discovery-and-mesh.md) | Ways to find services, registry API design, health checks, Kubernetes DNS traps, graceful shutdown, sidecar uses and costs, node agent, ambassador, mesh sizing and config, Snap's mesh |
| [references/code-architecture.md](references/code-architecture.md) | N-tier, thin or thick client, layered, hexagonal, clean, error and fan-out handling in a service, MVC, MVP, MVVM, VIPER |
| [references/design-patterns.md](references/design-patterns.md) | GoF patterns by symptom, modern forms, misuse, principles |
| [references/twelve-factor.md](references/twelve-factor.md) | Config, statelessness, shutdown, containers, resource sizing, safe schema releases, containerising an existing app |
| [references/testing-and-contracts.md](references/testing-and-contracts.md) | Test strategy, Pact and schema checks, environments, canary analysis |
| [references/serverless.md](references/serverless.md) | Function limits, cold start, cost break-even, design rules |
| [references/peer-to-peer.md](references/peer-to-peer.md) | Peer-to-peer: when it pays, trackers, DHTs, swarm arithmetic, churn and repair cost, NAT, attacks, hybrids |
| [references/teams-and-decisions.md](references/teams-and-decisions.md) | Conway, team types, services per team, platform and code generation, ADR template, architect skills |
| [references/sources.md](references/sources.md) | Links to the original articles; search by company or technology |

Typical combinations: *"split our monolith"* → choosing, boundaries, migration. *"Microservices are slowing us down"* → coupling, teams. *"Order flow across services gets stuck"* → collaboration. *"Structure this new service"* → code-architecture, twelve-factor.

## Going deeper

Move down one level at a time as the user asks for more.

| Level | Where |
|---|---|
| 1 Concept | This file and the opening of each reference |
| 2 Mechanism | Tables and "how it works" parts of each reference |
| 3 Implementation and configuration | Code blocks: module rules, cutover SQL, Temporal saga, Istio, Pact, SAM, shutdown |
| 4 Production behaviour and failure | "Failure modes" tables, sizing arithmetic and monitoring lists; cutover runbook in migration.md |
| 5 Papers, source code, open problems | "Go deeper" lines, then primary sources |

Beyond the files: open primary sources from `references/sources.md` or official documentation (Istio, Envoy, Kubernetes, Temporal, Pact, AWS). Many listed links are old and may be dead. State plainly what you verified now and what you are recalling. Recheck versions, limits, prices and project status every time: mesh products and function quotas have changed repeatedly.

Open problems worth discussing at level 5: predicting good boundaries from code and history, safe evolution of long-running workflow code, isolation guarantees for sagas, cost-aware service granularity, verifying whole-system behaviour without whole-system tests.

## Common mistakes

- **Splitting code and leaving the shared database.** The schema remains the real, unversioned interface.
- **Entity services** (`UserService`, `ProductService`): CRUD over the network, with workflows that have no home.
- **Extracting the hardest core first**, before the pipeline is proven on something easy.
- **Dual writes treated as reliable.** A crash between them diverges silently. Use CDC or an outbox, with reconciliation.
- **No reverse sync at cutover**, so the rollback plan is fiction.
- **Calling a saga a transaction.** No isolation; users see intermediate states, and compensation can fail.
- **Compensation registered after the call.** A timeout means "unknown", not "did not happen".
- **Readiness probes on shared dependencies**, which remove every replica at once.
- **Retries at the client, mesh and gateway together.**
- **HTTP/2 or gRPC behind a connection-level balancer**: new pods sit idle.
- **Shared domain library** forcing lockstep upgrades.
- **Hexagonal with four mapping layers on a CRUD service.**
- **More services than the team can operate.** Count them per team.
- **Size rules as boundaries** (lines of code, one or two tables). Test with real features instead.
- **A new service to avoid fixing the old one.**
- **Sizing from average load.** Use peak and a measured rate per instance.
- **Mesh or gateway configuration pushed everywhere at once.** Stage it like a deployment.
- **Assuming a split raises availability.** It does only if callers work without the callee.
- **Never deleting the old path**, so both systems are maintained for years.

## Related skills

- sd-api-design: interface style, versioning, gateways, BFF
- sd-messaging-events: brokers, event sourcing, CQRS, outbox mechanics
- sd-consistency-transactions: saga isolation, 2PC, leases, idempotency theory
- sd-reliability: timeouts, breakers, bulkheads, chaos
- sd-cloud-devops: Kubernetes, CI/CD, deployment strategies
- sd-traffic-management: load balancing and rate limiting
- sd-databases, sd-data-scaling: stores and sharding once data is split
- sd-observability: tracing across services
- sd-security-identity: service identity and authorization
- sd-core-principles: estimation and trade-off basics
- sd-case-studies: whole-company architectures
- sd-engineering-practice: code review, delivery habits
- system-design: router when the topic is unclear
