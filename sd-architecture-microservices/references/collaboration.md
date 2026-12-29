# How services collaborate: orchestration, choreography, data flow patterns

## First choose the interaction style

| Need | Style | Notes |
|---|---|---|
| Caller needs the answer to continue | Synchronous request-response | Deadline, few hops |
| Caller needs acceptance only | Command on a queue, 202 plus status | Work survives restarts |
| Others may care that something happened | Published event | Producer does not know consumers |
| Consumer often needs another's data | Event-carried state, local copy | Bounded staleness |
| Multi-step process with money or deadlines | Orchestrated workflow | Explicit state |

**Command vs event**: a command addresses one receiver and may be refused (`ReserveStock`); an event is a fact with any number of listeners (`StockReserved`). An event named like an order ("SendEmailRequested") is a command in disguise and hides the coupling.

**How much to put in an event.** [One view](http://highscalability.com/blog/2018/4/5/do-you-have-too-many-microservices-five-design-attributes-th.html) (2018) is to send only the ID and let consumers ask the owner, which keeps a single source of truth. The price is a callback from every consumer for every event: 200 events/s × 6 consumers = 1,200 reads/s on the owner, and consumers stop when it is down. They also read the state *now*, not at the time of the event. Default: ID, version, time and the few facts that the event is about. Send the ID alone when data is sensitive or large; send fuller state when consumers keep a copy.

## Orchestration vs choreography

- **Orchestration**: one component holds the process state, tells participants what to do, and handles timeouts and compensation.
- **Choreography**: each participant reacts to events; the process exists only as the sum of the reactions.

| | Orchestration | Choreography |
|---|---|---|
| Where is the process defined? | One place | Nowhere; reconstructed from traces |
| Add a passive listener (analytics) | Needless coupling if routed through it | Subscribe, no producer change |
| Insert a step in the middle | Change the orchestrator | Change who listens to what, in several services |
| Timeouts and "stuck" instances | Natural: durable timers | Each needs an owner; often forgotten |
| Compensation | Explicit reverse list | Failure events that every earlier step must handle |
| Coupling | Orchestrator knows participants | Participants know event schemas |
| Latency | An extra persisted hop per step (often 5-50 ms) | Broker hop per step |
| Risk | Becomes a god service | Cyclic event chains, no overview |

**Decision rule.** Orchestrate when the process has ≥3-4 steps with a required order, compensation, human waits, deadlines, or someone who asks "where is order 123?". Choreograph notifications and independent reactions. Common and good: orchestration *inside* a domain, events *between* domains.

Source corrections to the usual summary: (1) adding a service to choreography does not oblige all others to change; a new subscriber typically touches nothing else. It is mid-flow changes that spread. (2) An orchestrator outage does not stop services talking to each other; it stalls the workflows it runs. With durable state they continue on recovery. (3) An orchestrator is not automatically a throughput limit: modern engines partition by workflow ID. (4) It does not provide ACID transactions across services, only reliable step progress with compensation.

## Durable workflow engines

Netflix built [Conductor](https://medium.com/netflix-techblog/netflix-conductor-a-microservices-orchestrator-2e8d4771bf40); Netflix stopped maintaining its open-source repository at the end of 2023 and a community fork (`conductor-oss`) continues (recalled; check its status). Others: Temporal, Cadence, Camunda/Zeebe, AWS Step Functions, Azure Durable Functions, AWS Lambda durable functions.

| Model | Example | Mechanism | Pitfall |
|---|---|---|---|
| Code with replay | Temporal, Durable Functions | Event history persisted; on recovery code reruns and recorded results are substituted | Code must be deterministic; changing deployed code breaks replay of open workflows |
| Declarative state machine | Step Functions, Conductor | JSON graph interpreted | Awkward logic, provider limits |
| BPMN | Camunda | Business-readable model | Modelling skill needed |
| Home-made table + poller | Your DB | `saga(id, state, step, next_run_at)` | Fine for 1-2 flows; you will rebuild retries, timers and visibility |

```ts
import { proxyActivities } from '@temporalio/workflow';
import type * as acts from './activities';
const a = proxyActivities<typeof acts>({
  startToCloseTimeout: '10s',
  retry: { initialInterval: '1s', backoffCoefficient: 2, maximumAttempts: 5,
           nonRetryableErrorTypes: ['CardDeclined'] },
});

export async function placeOrder(o: Order): Promise<string> {
  const undo: Array<() => Promise<void>> = [];
  try {
    undo.unshift(() => a.releaseStock(o.id));      // register BEFORE the call
    await a.reserveStock(o.id, o.lines);
    undo.unshift(() => a.refund(o.id));
    await a.charge(o.id, o.total);                 // activity uses o.id as idempotency key
    await a.createShipment(o.id);
    return 'CONFIRMED';
  } catch (e) {
    for (const u of undo) await u();
    return 'CANCELLED';
  }
}
```

The compensation is registered before the action since a timeout leaves the outcome unknown: the stock may be reserved. So each compensation must be safe when its action never happened. If the compensations themselves can exhaust retries, raise a human task; never drop them. Cancellation needs a non-cancellable scope for the undo loop.

Capacity: 500 orders/s with 3 activities each and roughly 5-6 history events per activity plus overhead is about 500 × 20 = 10,000 history writes/s. The engine's database is the thing to size.

## Saga essentials

A saga is a series of local transactions with compensations. Order the steps: **compensatable** first, then the **pivot** (the go/no-go, usually payment capture), then **retriable** steps that must eventually succeed.

There is no isolation: other requests see intermediate states. Countermeasures: a semantic lock (`status = PENDING`), commutative updates, rereading before commit, putting the riskiest step late. A refund is not an undo; customers see both lines on the statement, so prefer authorize → later capture or void. Depth on isolation, 2PC, TCC and outbox: sd-consistency-transactions. 

### Case: a payment orchestrator at Merpay (2019)

One purchase of 1,000 yen might take 600 from points (internal service) and 400 from a credit card (external), credit the merchant and publish an event. A timeout at any step leaves the state unknown, and if the final local commit fails, even the transaction ID is lost. PaymentService's answer ([article](https://engineering.mercari.com/en/blog/entry/20210831-2019-06-07-155849/), written 2019, translated 2021):

1. **Persist the transaction and its ID first**, as a phase of its own, before touching money.
2. **Cut the process into recorded phases**, roughly one per remote dependency. The size is chosen by what can be retried or undone as a unit. Too many phases slow the payment.
3. **Drive the phases with a state machine.** Retry and rollback are defined transitions, so recovery is generic code. Honest costs: control flow is harder to read, newcomers take longer, debugging depends on good logs.
4. **The transaction ID is the idempotency key** for every downstream call. Merpay requires services to accept such a key, instead of having callers ask "did it happen?" first, because that adds a call and somebody will forget it.
5. **Reserve, then execute** where a plain reversal would leave clutter in the customer's history.
6. **Reconcile anyway**: a batch that queries dependents by ID, plus workers that compare local rows with the dependents' result events. Upstream callers reconcile against PaymentService too.
7. **Inject faults in tests** for every payment flow ([testing](testing-and-contracts.md)).

Steps 1, 4 and 6 are worth copying at any size. A custom state machine is not: today start from a workflow engine unless you have very few flows.

### Can services share a real ACID transaction?

eBay's [GRIT](https://tech.ebayinc.com/engineering/grit-a-protocol-for-distributed-transactions-across-microservices/) (2019) shows what it takes. While the business logic runs, the database services only collect read and write sets. At commit, a transaction manager per database checks for conflicts, a global manager combines the votes, and the transaction is final once the write sets are in replicated logs. Log players update the actual stores later. No locks are held during execution and nobody waits for the physical write.

Conditions: conflicts must be rare (optimistic checks abort and retry), and *every* database must sit behind a service that captures these sets. A card network or a vendor's API cannot join. The article gives no measurements and works through a single-database example only, so treat it as a design and not as proof at scale. It also ties all participants to one commit system. If two services need this often, merging them is cheaper.

## Data and communication flow patterns

| Pattern | What it does | Use when | Fails by |
|---|---|---|---|
| Request-response | Ask and wait | Queries, immediate decisions | Cascading slowness |
| Peer-to-peer ([more](peer-to-peer.md)) | Direct exchange, no coordinator | Media calls, file distribution, gossip | Churn, NAT |
| API gateway | One entry for clients | Many services, external clients | Logic creep, shared failure point |
| Publish-subscribe | Broker fans out to subscribers | Independent reactions | Invisible consumers, duplicates |
| Event sourcing | Store changes as an ordered log; state is a fold | Audit, temporal queries, ledgers | Schema evolution, erasure requests, replay time |
| ETL / ELT | Extract, transform, load to analytics | Reporting | Freshness, silent schema drift |
| Batching | Accumulate, process together | Throughput, bulk I/O | Latency, large retry units |
| Stream processing | Continuous computation with windows | Fraud, metrics, live joins | Late data, state size |
| Orchestration | Central process owner | Multi-step workflows | God service |

Batching arithmetic: with 2 ms fixed overhead and 0.05 ms per item, single items cost 2.05 ms each (488/s); batches of 100 cost 7 ms (about 14,286/s), at the price of waiting for the batch to fill. Always bound by size *and* time.

## Which pattern for which pain

The names below are the 22 in a [field guide from July 2026](https://newsletter.systemdesign.one/p/microservices-design-patterns). Only its first seven explanations are public (gateway, database per service, breaker, events, discovery, retry, decomposition), so the advice here is this skill's own. Read it by pain, not as a checklist: each pattern repairs something that the split caused.

| Pain | Pattern | Add it when | Depth |
|---|---|---|---|
| Where to cut | Decompose by business capability or subdomain | Before the first service | [boundaries-and-ddd.md](boundaries-and-ddd.md) |
| Getting out of the monolith | Strangler fig; anti-corruption layer at the border | From the first extraction | [migration.md](migration.md) |
| Packaging | One service instance per container | From the start | [twelve-factor.md](twelve-factor.md) |
| Schema changes break others | Database per service | From the start, at least schema and credentials | [migration.md](migration.md) |
| Clients know too many services | API gateway; backend for frontend if clients differ a lot | Second public service; BFF at the second kind of client | sd-api-design |
| Finding instances | Service discovery, health check API | The platform usually supplies both | [discovery-and-mesh.md](discovery-and-mesh.md) |
| Need an answer now | Remote call (REST, gRPC) with a deadline | Default for queries | sd-api-design |
| Brief failures | Retry with back-off and jitter, one layer, idempotent calls only | First remote call | sd-reliability |
| A slow neighbour takes you down | Circuit breaker, bulkhead | A dependency can hold your threads | sd-reliability |
| Callers wait for work that they do not need | Event-driven messaging | Reactions, peaks | sd-messaging-events |
| Database commit and event disagree | Transactional outbox | **With the first event** | sd-messaging-events |
| Duplicate messages | Idempotent consumer | **With the first consumer** | sd-messaging-events |
| A process spans services | Saga | Only if intermediate states are acceptable | below, and sd-consistency-transactions |
| A page needs data from several services | API composition: call each owner and join in memory | Few owners, small results | sd-api-design |
| Composition is too slow or must filter across services | CQRS: a read model fed by events | Measured need | sd-messaging-events |
| Full history needed | Event sourcing | Audit or time travel is a requirement | sd-messaging-events |
| Which service was slow? | Distributed tracing | Before the third service | sd-observability |
| Same network code in many languages | Sidecar, service mesh | See the test in the mesh file | [discovery-and-mesh.md](discovery-and-mesh.md) |

Patterns come in sets. Events without an outbox and idempotent consumers lose or repeat work. Retries without a breaker and a budget amplify an outage. Database per service without a plan for joins ends in direct reads of a neighbour's tables.

Composition limit: listing 50 orders with customer names from another service is one call if the owner offers a batch lookup and 50 if not. Sorting orders *by* customer name cannot be done page by page at all; that is the moment for a read model.

## Most-used distributed system patterns

| Pattern | Problem | Core idea | Depth |
|---|---|---|---|
| Ambassador | Client networking logic duplicated per language | Local proxy handles outbound calls | [discovery-and-mesh.md](discovery-and-mesh.md) |
| Circuit breaker | Failing dependency holds resources | Open after threshold, probe half-open | sd-reliability |
| CQRS | Read and write shapes conflict | Separate models, optional separate stores | sd-messaging-events |
| Event sourcing | Need full history | Log as truth, snapshots for speed | sd-messaging-events |
| Leader election | Exactly one active worker | Lease in etcd/ZooKeeper plus fencing token | sd-consistency-transactions |
| Pub/sub | Producer coupled to consumers | Broker topic | sd-messaging-events |
| Sharding | One node too small | Partition by key | sd-data-scaling |

Leader election trap: a lease can expire during a GC pause while the old leader still thinks it leads. The protected resource must reject older fencing tokens; the election alone cannot guarantee safety.

## Failure modes in collaboration

| Symptom | Cause | Fix |
|---|---|---|
| Orders stuck in an intermediate state | Lost event, no timeout owner | Orchestrate, or a sweeper that finds rows past their deadline |
| Event storm | Cycle: A reacts to B reacts to A | Correlation and causation IDs, hop limit, detect cycles in trace graph |
| Retry outlives its caller | Each attempt gets the full timeout | One deadline for all attempts together, with back-off inside it |
| Duplicate charge | Retry without idempotency key | Key derived from business ID, unique constraint |
| Replay failures after deploy | Non-deterministic workflow change | Workflow versioning, replay tests in CI |
| Orchestrator needs a change for every feature | It holds participants' rules | Push decisions into participants; keep only sequence |
| Events published but state rolled back | Publish outside the transaction | Outbox |

Monitor: age of oldest open workflow per type, counts by state, compensation rate, step retry rate, consumer lag, end-to-end completion time against the promise to the user.

Go deeper: Garcia-Molina and Salem, "Sagas" (1987); Helland, "Life beyond Distributed Transactions"; Temporal documentation on determinism and versioning.
