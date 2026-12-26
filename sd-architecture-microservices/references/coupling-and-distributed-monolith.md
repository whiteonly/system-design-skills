# Coupling, cohesion and the distributed monolith

## Cohesion and coupling

**Cohesion**: how strongly the contents of a module belong together. **Coupling**: how much one module must know about, or change with, another. The practical definition: *A is coupled to B if some change to B forces a change to A*. Aim for high cohesion inside and low coupling across.

Cohesion, weakest to strongest: coincidental (a `utils` package), logical (all "handlers"), temporal (all startup code), procedural, communicational (same data), sequential, functional (one well-defined job). Code grouped by technical kind is logically cohesive only; grouping by capability gets closer to functional.

Quick test: state the module's purpose in one sentence without "and". If that fails, first try a better sentence ("add student to course and course to student" is really "enrol student"); if it still fails, split. A class holding one body of data with independent operations on it also counts as good cohesion, so do not break up a well-formed entity in the name of single purpose ([course notes](http://www.math-cs.gordon.edu/courses/cs211/lectures-2009/Cohesion,Coupling,MVC.pdf), 2008).

Total coupling pain is about three factors multiplied: **strength** (how much knowledge is shared) × **distance** (same function, module, service, company) × **volatility** (how often it changes). So:

- Strong coupling at short distance is fine; that is cohesion.
- Strong coupling to something that never changes is tolerable.
- Strong, distant and volatile is where projects suffer. Reduce any one factor.

### Strength levels between components

| Level | Shared knowledge | Example |
|---|---|---|
| Intrusive | Private internals | Reading another service's tables |
| Functional | The same business rule | Both compute VAT |
| Model | A full domain model | Shared `Customer` class library |
| Contract | A purpose-made interface | Versioned API or event schema |

The older code-level scale (weakest first, as in the same [notes](http://www.math-cs.gordon.edu/courses/cs211/lectures-2009/Cohesion,Coupling,MVC.pdf)) carries over to services. The third column is this file's extension:

| Kind | In code | Between services | Loosen by |
|---|---|---|---|
| Data | Pass a value and use it whole | Pass an ID or a date | Nothing to fix |
| Stamp | Pass a whole `Person`, use only the birth date | Send the full customer to a service that needs a tier | Pass only what is used |
| Control | A flag selects the behaviour: `update(kind, x)` | `POST /process?mode=…` | One operation per intent |
| Common | Shared global variable | Shared config key or cache entry with two writers | Put it behind its owner |
| Content | Reaching into internals | Reading another service's tables | An API or events |

Common coupling fails quietly. The notes' example is a global rental rate that changes from dollars to integer cents: customers are charged a hundredfold. A shared cache key does the same across services, with no compiler to help.

### Dimensions of runtime coupling

| Dimension | Question | Loosen with |
|---|---|---|
| Temporal | Must both be up at once? | Queue, cached or replicated data |
| Location | Must I know the address? | Discovery, broker |
| Data format | Must we agree on every field? | Tolerant reader, schema evolution rules |
| Behaviour | Must I tell it what to do and in what order? | Events, or a clear command API |
| Transaction | Must both commit together? | Saga, or merge them |
| Deployment | Must we release together? | Compatibility and contract tests |

Loosening is never free: a queue removes temporal coupling and adds duplicates, ordering questions and lag.

### Measuring

- Afferent coupling `Ca` (who depends on me), efferent `Ce` (whom I depend on). Instability `I = Ce / (Ca + Ce)`. Depend in the direction of stability: with Ca = 12, Ce = 3, I = 0.2, so this module should change rarely and carefully.
- Co-change ratio from version history ([method](boundaries-and-ddd.md)).
- Cycles in the module or service graph. Target zero; a cycle means the members are one unit.

## The distributed monolith

A system deployed as many services that must be changed, released or run as if it were one. You pay for both architectures and get the advantages of neither.

Diagnosis, ordered by strength of evidence:

| Test | How to measure | Verdict |
|---|---|---|
| Lockstep release | % of releases that needed another service released in the same window | >10% is serious |
| Multi-service changes | % of tickets with PRs in ≥2 services | >30% means wrong cuts |
| Shared database | List DB roles by the tables they write | Any table with 2 writing services |
| Shared domain library | A version bump requires redeploying many services | Any business rule in a shared package |
| Runtime dependency | Stop one non-core service in staging: what else stops? | Everything stops |
| Call depth | Longest synchronous chain in traces | >3-4 |
| Test environment | Do teams need all services up to test one? | Yes |

Thresholds are working heuristics.

Source correction: a source lists "requires low-latency communication" and "dependency between services" as proof of a distributed monolith. Services always have some dependencies, and a latency target alone proves nothing. The defining property is loss of *independent change and deployment*.

### Causes and remedies

| Cause | Remedy |
|---|---|
| Split by layer (UI service, logic service, data service) | Re-cut vertically by capability |
| Entity services | Move behaviour to capability owners, fold thin CRUD services in |
| Shared database | Assign writer per table, then follow [data decomposition](migration.md) |
| Shared library with domain types | Keep only technical code in libraries (logging, tracing, auth client). Duplicate types at each consumer. Even technical libraries cost a redeploy of every service per security fix, and one copy per language |
| Synchronous query chains | Consumer keeps a local copy fed by events, or caller passes the data along |
| Breaking API changes | Expand/contract plus contract tests in CI ([testing](testing-and-contracts.md)) |
| Shared release train | Per-service pipeline; forbid cross-service deploy ordering |
| One team's workflow spread over 6 services | Merge them. Merging is a legitimate fix |

### Replacing a synchronous chain with a local copy

Before: Checkout calls Customer, Pricing and Inventory on every request: three points of failure.

After: Customer publishes `CustomerTierChanged`; Checkout stores `(customer_id, tier, version, updated_at)`.

```sql
INSERT INTO customer_tier (customer_id, tier, version, updated_at)
VALUES (:id, :tier, :version, now())
ON CONFLICT (customer_id) DO UPDATE
  SET tier = EXCLUDED.tier, version = EXCLUDED.version, updated_at = now()
  WHERE customer_tier.version < EXCLUDED.version;   -- ignores duplicates and stale order
```

State the staleness bound ("p99 under 10 s"), alert on it, provide a rebuild path (compacted topic or snapshot endpoint), and copy the fewest fields possible. Keep the synchronous call when the value must be right now, such as the final stock reservation or a payment authorization.

**Choosing the feed.** Medium faced this with a recommendation service that needed post data from the monolith's DynamoDB table ([2018](https://medium.engineering/microservice-architecture-at-medium-9c33805eb74f)). Reading the table directly was rejected for reasons worth reusing: cache invalidation would have to be copied, visibility rules would be implemented twice and drift, a storage change would break the reader, and the reader would be stuck with a store that does not suit its queries.

| Option | Use when | Cost |
|---|---|---|
| Owner service with an API | Fresh values, several consumers | Expensive up front if the owner still lives in the monolith |
| Owner pushes changes through a queue | Seconds of delay are fine | Needs a rebuild path |
| ETL job produces a read-only copy | Batch use such as recommendations or reports | Hours old; breaks silently when the schema changes |

With the last two the consumer owns its copy and may pick any store. They also work *before* the owner has been extracted.

Arithmetic of the change: three dependencies at 99.9% cap checkout at 99.7%. With two replaced by local copies, the cap is 99.9% and two network hops disappear from the latency budget.

### Merging services back

1. Pick services that co-change, share an owner, and talk to each other most.
2. Put both codebases into one repository as modules with their existing interfaces.
3. Deploy the combined artifact under both names; route both names to it.
4. Replace network clients by in-process implementations of the same interface.
5. Collapse the duplicate copies and events between them.
6. Merge databases last, if at all: two schemas in one instance is sufficient for local transactions.

## Reuse: library, service, sidecar or copy

| Option | Good for | Cost |
|---|---|---|
| Copy | Small, stable or likely to diverge | Bugs fixed twice |
| Library | Pure technical functions, same language | Version drift; security patch means N deploys |
| Sidecar | Cross-cutting network concerns, many languages | Memory and latency per instance |
| Service | Behaviour with its own data and owner | Runtime dependency for all callers |
| Platform default | Telemetry, auth, deployment | Needs a platform team |

"Avoid sharing code" is too blunt as a rule: share *infrastructure* code freely, share *domain* code almost never.

## Watch in production

- Service dependency graph from traces, with cycles and depth; diff it weekly.
- Percentage of deploys done alone.
- Count of cross-service database grants (target 0).
- Freshness of each replicated dataset.
- Blast radius: during game days, stop a service and record which user journeys fail.

Research level: Parnas, "On the Criteria To Be Used in Decomposing Systems into Modules" (1972), is the origin of information hiding: modularise around decisions likely to change. Also read Stevens, Myers and Constantine on structured design (1974) and the connascence literature. A listed slide set covers [cohesion, coupling and MVC](http://www.math-cs.gordon.edu/courses/cs211/lectures-2009/Cohesion,Coupling,MVC.pdf).
