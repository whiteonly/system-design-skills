# Service boundaries and domain-driven design

Contents: vocabulary · strategic design · context mapping · tactical design · aggregate rules and sizing · code · finding boundaries · testing a boundary · granularity · failure modes.

## Domain-driven design in one paragraph

DDD builds software around an explicit model of the business, developed with domain experts and expressed in code using their words. It has two halves. **Strategic** design decides where one model ends and another begins; it matters for almost every system. **Tactical** design (aggregates, repositories) structures code within one model; it pays only where rules are complex. Teams often copy the tactical patterns and skip the strategic half, which gets the value backwards. Fowler's [short entry](https://martinfowler.com/bliki/DomainDrivenDesign.html) (2020) stresses two points people miss: the model lives in the code and keeps changing for the life of the product, as opposed to an analysis document finished up front, and the strategic half does not depend on object orientation.

## Key terms

| Term | Meaning | Common misreading |
|---|---|---|
| Ubiquitous language | Shared vocabulary within one context, used in talk, code and tests | One company-wide glossary |
| Domain / subdomain | The business problem area and its parts | A technical layer |
| Bounded context | The scope in which a model and its words are consistent | Always equals one microservice |
| Entity | Has identity and a lifecycle; equal by ID | Any database row |
| Value object | Defined by its values, immutable, no ID (Money, DateRange) | A DTO |
| Aggregate | Entities and value objects changed as one unit under a root | A whole object graph |
| Aggregate root | The only entry point; guards invariants | The biggest table |
| Repository | Loads and saves whole aggregates, collection-like | One per table; generic CRUD |
| Factory | Encapsulates complex valid creation | Needed for each class |
| Domain service | Stateless domain logic that fits no single aggregate | Where all logic goes |
| Application service | Use case: load, call domain, save, publish | Contains business rules |
| Domain event | A fact in past tense that experts care about | Row-changed notification |

Source corrections: aggregates can contain value objects, not only entities, and a domain service holds rules rather than workflow; coordinating several aggregates through a use case is the application service's job. Rebuilding state from events is event sourcing, an optional persistence choice, not part of what a domain event is.

## Strategic design

**Classify subdomains first**; it determines investment:

| Type | Test | Do |
|---|---|---|
| Core | Winning customers depends on doing it better | Best people, rich model, build |
| Supporting | Specific to you but not differentiating | Simple build, transaction scripts |
| Generic | Everyone needs it (identity, billing, email) | Buy or adopt |

**Contexts form where language changes.** "Product" in Catalogue has descriptions and images; in Warehouse, dimensions and bin location; in Pricing, cost and margin. A single `Product` class serving all three collects 80 fields and three teams' release conflicts. Keep three models joined only by `product_id`.

## Context mapping

How two contexts relate is a social fact as much as a technical one.

| Pattern | Situation | Consequence |
|---|---|---|
| Partnership | Both succeed or fail together | Joint planning; consider merging |
| Shared kernel | Small shared model | Keep tiny; changes need both teams |
| Customer-supplier | Downstream has influence | Consumer-driven contracts work well |
| Conformist | Downstream has none and accepts the model | Cheap, but their model leaks in |
| Anti-corruption layer | Downstream translates at its edge | Worth it for legacy and vendors |
| Open host service + published language | One provider, many consumers | Versioned public API or event schema |
| Separate ways | Integration costs more than duplication | No dependency |

An anti-corruption layer (ACL) is code: a client, a translator, and your own types on the inside.

```python
class CarrierShipmentGateway(ShipmentGateway):        # port defined by our domain
    def status(self, ref: ShipmentRef) -> ShipmentStatus:
        raw = self._http.get(f"/trk/{ref.value}", timeout=2.0).json()
        try:
            return _CODES[raw["st_cd"]]               # "07" -> DELIVERED
        except KeyError:
            self._metrics.incr("carrier.unknown_status", code=raw.get("st_cd"))
            return ShipmentStatus.UNKNOWN             # never leak their code inward
```

Monitor the unknown-code counter: it is the earliest sign the upstream model changed.

## Tactical design: aggregates

Rules, with reasons:

1. **One transaction changes one aggregate.** The aggregate is the consistency boundary, so also the locking, sharding and later the extraction boundary.
2. **Reference others by ID**, never by object. This prevents accidental large loads and cross-boundary writes.
3. **Keep them small.** Include only data needed to enforce a rule that must hold *immediately*.
4. **Everything else is eventually consistent**, via domain events.

To decide whether a rule needs immediate consistency, ask the expert: "if this were wrong for 5 seconds, what happens?" Often the answer is "we send an apology email", which makes it eventual.

**Sizing by contention.** With optimistic locking, if an aggregate receives `λ` writes per second and each read-modify-write holds a window of `t` seconds, the chance that a write overlaps with another is roughly `1 - e^(-λt)`. At 5 writes/s and 40 ms: 1 - e^(-0.2) = 18% conflicts. At 50 writes/s: 1 - e^(-2) = 86%: unusable. A single `Event` aggregate holding all concert seats fails; an aggregate per seat, or per block, works. For a hot counter, use reservations, sharded counters, or a serialized queue.

**Enforcing a set-wide rule** (unique email, no double booking) does not require a giant aggregate. Use a unique or exclusion constraint in the database, or a reservation aggregate keyed on the contested value.

### Code

```python
@dataclass(frozen=True)
class Money:                                     # value object
    amount: Decimal
    currency: str
    def __add__(self, o):
        if o.currency != self.currency: raise CurrencyMismatch()
        return Money(self.amount + o.amount, self.currency)

class Order:                                     # aggregate root
    def __init__(self, id, customer_id, version=0):
        self.id, self.customer_id, self.version = id, customer_id, version
        self._lines, self.status, self.events = [], "draft", []

    def add_line(self, sku: str, qty: int, price: Money):
        if self.status != "draft": raise OrderAlreadyPlaced()
        if qty <= 0: raise InvalidQuantity()
        self._lines.append(Line(sku, qty, price))

    def place(self):
        if self.status != "draft": raise OrderAlreadyPlaced()
        if not self._lines: raise EmptyOrder()
        self.status = "placed"
        self.events.append(OrderPlaced(self.id, self.customer_id))

class PlaceOrder:                                # application service
    def __call__(self, order_id):
        with self.uow as tx:                     # one transaction
            order = tx.orders.get(order_id)
            order.place()
            tx.orders.save(order)                # UPDATE ... WHERE version = :v
            tx.outbox.add_all(order.events)      # same transaction as the state
```

`save` must check affected rows = 1 and raise a concurrency error otherwise; the caller reloads and retries a few times.

**When to skip this**: CRUD screens, reporting, thin integrations. Use a transaction script or active record. A model with only getters and setters plus "service" classes holding all logic (anaemic model) pays the mapping cost with none of the protection.

**Reads**: do not load aggregates to render lists. Query projections directly. That is light CQRS (separate read and write models), and needs no event sourcing or second database. 

Full CQRS needs a stronger reason. Fowler's [note](https://martinfowler.com/bliki/CQRS.html) (2011) reports that most uses he had met went badly, even with capable teams. His limits still work as a checklist:
- Apply it to one bounded context, never to a whole system.
- Valid reasons: a complex domain where one model serves neither side well, or read and write loads so different that they must scale or be optimised apart.
- If only a few queries are heavy, use a reporting database: normal reads stay on the main model and just the expensive ones move. That is far cheaper than a second model for every query.

## Finding boundaries

Use several techniques; agreement between them is the signal.

1. **Event storming** (2-4 hours, experts plus engineers): put domain events on a timeline, then the commands that trigger them, then actors and policies ("whenever X, then Y"). Mark hot spots. Boundaries appear at pivotal events where responsibility passes ("Order placed", "Payment captured", "Parcel handed over") and where words change meaning.
2. **Capability map**: what the business does, independent of org chart. Stable for years.
3. **Data ownership table**: for each attribute, which capability *decides* its value? That one owns it.
4. **Change coupling from history**: files that commit together belong together.

```bash
# files changed together, last 12 months
git log --since=12.months --name-only --format='@%h' -- src/ > log.txt
python cochange.py log.txt   # count pairs per commit; skip commits >30 files
```
   Ratio to compute per module pair: `commits touching both / commits touching either`. Above ~0.3 is a warning; the proposed cut would create lockstep releases.
5. **Runtime coupling**: join graph from the query log and call graph from traces.
6. **Volatility and compliance**: separate what changes weekly from what is audited yearly.

Avoid cutting by noun ("UserService", "ProductService"). Entity services expose CRUD, so each use case touches many of them and the workflow has no home. Cut by verb or capability: "Checkout", "Fulfilment", "Pricing".

## Testing a proposed boundary

Before accepting it, run the last 20-30 real feature tickets and the top 5 user journeys through it on paper:

| Question | Healthy | Stop if |
|---|---|---|
| Features needing changes in more than one service | <20% | >40% |
| Synchronous hops per user action | 0-2 | ≥4 |
| Transactions that now span the cut | 0-1, with clear compensation | A money or stock invariant is split |
| Attributes with two writers | 0 | Any |
| Can it do its main job with the neighbour down? | Yes, or queued | No |
| Can one team explain it in a sentence without "and"? | Yes | No |

The percentages are judgement calls to force discussion, not research findings.

## Granularity

Forces to split: different scaling, volatility, security zone, failure profile, team. Forces to keep together: shared transaction, chatty workflow, shared data, always released jointly. When undecided, keep together: splitting later along a clean module line is cheap, merging two live services with separate stores is not.

- Lower bound: a service should not be smaller than an aggregate, and rarely smaller than a coherent subdomain.
- Upper bound: one team can own it, hold it in their heads and rebuild it.
- Lines of code and "fits in two weeks' rewrite" are poor guides.
- So is table count. A [round of CTO interviews](http://highscalability.com/blog/2018/4/5/do-you-have-too-many-microservices-five-design-attributes-th.html) (2018) quotes Scalyr's sweet spot of one or two tables per service. Read it as a sign of focus, not a target: an order with lines, payments and history needs several tables that change in one transaction.
- A useful signal in the other direction from the same article (Swiftype): a group of tables with almost no links to the rest of the schema is a natural candidate to extract.

**Case: SparkPost merged two services** ([2018](http://highscalability.com/blog/2018/4/5/do-you-have-too-many-microservices-five-design-attributes-th.html)). It had a Users API (users, API keys, authentication) and an Accounts API (billing). The split looked logical on paper, but each kept calling the other, sometimes in a circle. They combined them and deleted the internal calls, which simplified the code. The nouns differed; the use cases did not. Calls in *both* directions between two services are the cheapest merge signal there is.

**Grouping many services.** Past ~50 services, individual boundaries stop helping. Uber's [domain-oriented architecture](https://eng.uber.com/microservice-architecture/) collects services into domains with one gateway each, arranges domains in layers so dependencies point down, and lets others add behaviour through extension points instead of editing the domain. The same ideas (public facade, layering, extension hooks) apply inside a modular monolith.

**When several domains need the same entity.** SoundCloud describes three layers: a BFF per client, a middle layer that serves whole aggregates, and foundation services that each hold one kind of state ([part 3 of its series](https://developers.soundcloud.com/blog/service-architecture-3)). The middle layer appeared because the BFFs were repeating the same fetching and authorization rules. How it grew is the lesson:
1. *Reads.* The Tracks service fans out to foundation services, assembles a track and drops those blocked in the listener's territory.
2. *Fan-out grew with every feature*, although a given client needs only part of the track. Callers now send a field mask naming the parts they will use. Masks can save backend calls too, but shaping them one to one after the calls would leak the service topology into the schema.
3. *Commands moved in too.* "Like a track" needs a permission check, yet the Likes service only stores links between users and items. The check belongs in the layer that knows track access, not in each BFF.
4. *One service per entity would not scale*, since listeners and creators use tracks for different purposes, under different rules, in different teams. The entity service became one **domain gateway per business domain** over the same foundation services.

Step 4 deliberately duplicates code to gain autonomy. It pays when access patterns and features hardly overlap, or when the teams cannot easily work together (distant time zones). With one team or mostly shared rules, keep one service.

## Keeping boundaries inside a modular monolith

```
src/
  ordering/   api/        # only this package is importable by others
              internal/
              migrations/ # tables in schema ordering
  billing/    api/ internal/ migrations/
```

Enforce mechanically, or it will erode:

| Ecosystem | Tool |
|---|---|
| Java/Kotlin | Spring Modulith `ApplicationModules.of(App.class).verify()`, ArchUnit, Gradle modules |
| .NET | Internal visibility per project, NetArchTest |
| Python | import-linter |
| Ruby | Packwerk |
| TypeScript | dependency-cruiser, Nx module boundary rule |
| Go | `internal/` packages |

```ini
# .importlinter
[importlinter:contract:modules]
name = Modules use each other only through api
type = forbidden
source_modules = billing
forbidden_modules = ordering.internal
# without this, billing -> ordering.api -> ordering.internal would fail
allow_indirect_imports = True
```

Data rule: a schema and database role per module, with grants only on its own schema. Cross-module foreign keys and joins are the hidden coupling that blocks later extraction. Module-to-module events can use an in-process bus backed by an outbox table, so switching to a broker later changes only the transport.

Introduce enforcement on an old codebase with a baseline file of existing violations, fail CI only on new ones, and chart the count downwards.

## Failure modes

| Symptom | Cause | Fix |
|---|---|---|
| Optimistic lock failures climb with load | Aggregate too large | Split by the rule actually protected |
| "Get user" called on every request by all services | Entity service | Move decisions to the owning capability; publish events; put claims in the token |
| Same field differs between services | Two writers | Appoint an owner; others hold read-only copies with `as_of` |
| Debates about what a word means | Context line in the wrong place | Split the term, name both |
| ACL grows business rules | Missing context | Give it a home and an owner |
| Events carry entire tables | Data sync masquerading as domain events | Publish intentional events with a schema |

Going further: Evans, *Domain-Driven Design* (2003); Vernon, *Implementing DDD*, for aggregate design; Khononov, *Learning DDD* and *Balancing Coupling in Software Design*; Fowler's [DDD entry](https://martinfowler.com/bliki/DomainDrivenDesign.html).
