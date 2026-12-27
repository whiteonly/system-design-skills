# Team fit, architecture decisions and the architect's job

## Conway's law and team topology

Systems come to mirror the communication structure of the organisation that builds them (Conway, 1968). So a service boundary crossing a team in half, or a team owning a third of a service, will not hold. The **inverse Conway manoeuvre** shapes teams to match the wanted architecture; it works only if reporting lines, on-call and budgets move too.

Four team types (Skelton and Pais, *Team Topologies*):

| Type | Purpose | Architectural counterpart |
|---|---|---|
| Stream-aligned | Delivers a flow of value end to end | One or a few services in one domain |
| Platform | Reduces load on others through self-service | Paved road, runtime, telemetry |
| Enabling | Teaches, then leaves | No owned service |
| Complicated-subsystem | Deep specialists | Codec, pricing engine, ML ranking |

Three interaction modes: **collaboration** (discovery, time-boxed), **X-as-a-service** (steady state), **facilitating**. Permanent collaboration between two teams signals a wrong boundary.

### Matching the service count to people

- One owner team per service; no co-ownership. A sustainable on-call rota needs about 6-8 people for a one-in-six-to-eight week.
- A team can typically keep 2-6 production services healthy, depending on complexity. Example: 40 engineers in 6 teams carrying 90 services is 15 each; upkeep will crowd out features. Consolidate to about 20-30.
- Test cognitive load by asking the team: can you explain, change, deploy and debug everything you own without help?

### Platform

Treat it as a product with voluntary adoption: template, pipeline, telemetry, secrets, database provisioning, catalogue. "Golden path" measure: time from idea to a new service in production serving traffic safely (goal: a day or less). Catalogue entry minimum: owner, on-call, tier, SLO, dependencies, runbook, data class.

Two companies describe the same principle: keep *running* a service apart from *building* it, so product engineers write business logic only.
- **Medium** ([2018](https://medium.engineering/microservice-architecture-at-medium-9c33805eb74f)): a service states its port and its build, test and start commands; the platform tool does the rest. Dashboards, alerts and log search appear for every service without asking. If each team builds its own, the data exists but cannot be joined during an incident.
- **Snap** ([2020](https://eng.snap.com/monolith-to-multicloud-microservices-snap-service-mesh)): the design goal was that an intern could have a production-ready service up by lunch. Provisioning, pipelines and network settings expose a handful of fields and fix everything else.

**Generate what must be uniform.** A [short piece from 2025](https://newsletter.systemdesign.one/p/how-to-scale-microservices) (told as a story about an unnamed start-up, without figures) argues that automation, not more people, is what lets the number of services grow. Three things are produced from definitions instead of by hand:
- *Servers* from infrastructure code.
- *APIs*: definitions live as JSON in one Git repository, separate from the services. A linter checks paths and names, a tag marks each version, and clients and server stubs are generated, so services in different languages look alike.
- *Databases*: one per service, with database names, tables and the first indexes created by the same tool.

The central API repository is the part worth copying: all contract changes become visible in one review stream, and a compatibility check can block breaking ones ([testing-and-contracts.md](testing-and-contracts.md)). Two limits. Generated code that people edit by hand can never be regenerated, so keep it in its own folder. And a generator owned by nobody becomes the shared library that all teams wait for.

Source correction: the piece returns HTTP 422 from the health endpoint of an unhealthy service. Balancers treat any code outside the success range as unhealthy, so it works, but 4xx says that the *caller* made a mistake, and dashboards and proxies count it that way. Return 503.

The shared lesson is to be opinionated: few options, strong defaults. Limit languages as well, since each one multiplies libraries, templates and on-call knowledge.

### Ownership models across boundaries

| Model | Works when |
|---|---|
| Strong ownership, requests go to the owner | Critical domains |
| Internal open source: anyone proposes, the owner reviews | Owner is a bottleneck for small changes |
| Extension points / plugins | Many teams need variation in one domain |
| Collective ownership | One or two teams, single codebase |

## Architecture decision records

An ADR captures one significant decision, its context and consequences, stored with the code. Write one if the decision is costly to reverse, affects several teams, or somebody will ask "why?" in a year.

```markdown
# ADR-014: Extract document rendering from the monolith
Status: Accepted (2026-05-12). Supersedes: -. Owner: Documents team
## Context
PDF rendering takes 70% of web-fleet memory and caused 4 of the last 9 incidents (OOM).
It has one caller path and no shared transactions. Team of 6 owns it. ~12 jobs/s at peak.
## Decision
Run rendering as a queue worker service with its own store for results.
Callers enqueue a job and receive a completion event.
## Alternatives
1. Separate worker fleet from the same artifact: fixes memory, keeps the native library
   and its patching in the main image. Rejected, close second.
2. Hosted rendering API: customer data may not leave the region. Rejected.
## Consequences
+ Web instances shrink from 8 to 4 GiB; a rendering crash no longer hits checkout.
- Results become asynchronous: UI needs a pending state. New on-call surface.
- Duplicate jobs possible: handler is idempotent on document_id + version.
## Revisit when
Rendering volume < 1/s, or a second team needs to change it.
```

Practice: one page; number sequentially; never rewrite an accepted record, supersede it; review by pull request with a deadline; list the rejected options honestly, since they are what future readers need. Statuses: proposed, accepted, deprecated, superseded.

**Common failures**: written after the fact as justification; no negatives listed; hidden in a wiki nobody opens; one decision per 15 pages.

**Reversibility**: spend effort in proportion to the cost of undoing. A two-way door (a library behind a port) needs a quick decision by the owner. A one-way door (partition key, public API, data store of record, tenancy model) needs a spike, an ADR and wider review. Where possible convert one into the other with a port, a flag or a small pilot.

## Turning requirements into decisions

Quality attribute scenario: *source, stimulus, environment, response, measure*. "During the November peak (3× normal), a shopper submits checkout; it is confirmed in p99 < 800 ms and none are lost if a zone fails." Vague words such as "scalable" cannot select an architecture; this can.

Procedure:
1. List 5-8 scenarios, ranked by importance and difficulty.
2. Sketch 2-3 truly different options, including "change nothing".
3. Walk every scenario through each option; note sensitivity points and trade-offs (light ATAM).
4. Prototype only the riskiest assumption.
5. Decide, record, define a check.

**Fitness functions** keep the decision true automatically: dependency rules in CI, p99 budget in a load test, "no service writes another's schema" query, maximum sync depth from traces, cost per order alarm.

## Communicating

- **C4**: context → containers → components (→ code, rarely). Label each arrow with protocol, purpose and sync/async. Keep diagrams as text in the repository.
- A design document answers: problem, scale numbers, chosen design, alternatives, failure handling, data ownership, rollout and rollback, cost, open questions.
- Review questions: what happens when each arrow is slow, down or duplicated? Who is paged? How do we undo it?

## The software architect knowledge map

| Area | What competence means in practice | Skill |
|---|---|---|
| A programming language, deeply | Read a profile, reason about memory and concurrency; still ships code | sd-engineering-practice |
| Tools | Source control, CI, issue tracking, log search, static analysis | sd-engineering-practice |
| Design principles | Cohesion and coupling, SOLID, DDD, CAP and ACID used as trade-offs | [design-patterns.md](design-patterns.md), sd-core-principles |
| Architectural styles | Choose between, combine and leave them | [choosing-architecture.md](choosing-architecture.md) |
| Platform | Containers, orchestration, serverless, CDN, gateway | sd-cloud-devops |
| Data | SQL/NoSQL choice, streaming, OLAP, migration | sd-databases, sd-search-geo-bigdata |
| Network and security | DNS, TCP, TLS, OAuth/OIDC, secrets, threat modelling | sd-networking, sd-security-identity |
| Supporting skills | Estimation, writing, negotiation, saying no, leading without authority | here |

Missing from most maps and often decisive: cost modelling, operating what you design, migration planning, and removing systems.

Healthy habits: architects embedded in delivery teams; decisions made as near the work as possible with advice from those affected; standards limited to interfaces (telemetry, identity, contracts) while internals are free. An approval board that sees designs only when finished adds delay without adding quality.

## Signals to watch

| Signal | Points to |
|---|---|
| Tickets waiting on another team rise | Boundary or ownership mismatch |
| Services without an owner | Reorganisation not followed through |
| On-call pages per person per week > ~2 | Too many services or weak reliability |
| Same decision re-argued | Missing ADR |
| Platform bypassed | It does not meet a need; interview users |

Go deeper: Conway, "How Do Committees Invent?" (1968); Forsgren, Humble and Kim, *Accelerate*; Ford, Parsons and Kua, *Building Evolutionary Architectures*; Nygard, "Documenting Architecture Decisions" (2011); Bass, Clements and Kazman, *Software Architecture in Practice*. Domain-level organisation in practice: [SoundCloud](boundaries-and-ddd.md); Uber's [article](https://eng.uber.com/microservice-architecture/) was not found in December 2026.
