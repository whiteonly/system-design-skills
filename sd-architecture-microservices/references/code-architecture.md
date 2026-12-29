# Structure inside a service: tiers, layers, hexagonal, clean, MVC family

## Layers and tiers

A **layer** is a logical grouping of code with a dependency direction. A **tier** is a separately running process or machine. Three layers can run in one tier. Confusing them leads to needless network hops.

## N-tier architecture

| Form | Shape | Where it still fits |
|---|---|---|
| 1-tier | UI, logic and data in one process | Desktop tools, embedded, SQLite apps, prototypes |
| 2-tier | Client talks straight to the database | Internal tools on a trusted network |
| 3-tier | Presentation, application, data | Most web systems |
| N-tier | Adds gateway, cache, queue workers, integration tier | Differing scale or security zones |

Source corrections: 2-tier does not mean that business logic is absent; it lives in the thick client or in stored procedures. In 3-tier, the logic layer receives its input from the *presentation* tier. Extra tiers do not raise availability by themselves; every synchronous tier in series lowers it unless each is redundant.

2-tier costs worth naming: database credentials on clients, one connection per client, and no way to change rules without shipping clients.

### Thin or thick client

Client and server are *roles* in one call, not machines: a payment service is the server for orders and the client of fraud checks ([client-server lesson, 2026](https://algomaster.io/learn/system-design/client-server-architecture)). How much logic to put on the user's side:

| | Thin (server-rendered) | Thick (single-page or native app) |
|---|---|---|
| Change a rule | One deploy | Old versions live on for months, so the API must serve them |
| Feel | A round trip per action | Instant for local actions |
| Offline | No | Possible, with sync and conflicts to solve |
| Weak point | Latency | Two copies of the rules drift apart |

Whatever the choice, **the client proposes and the server decides**. Accept `{product, quantity}`, never a price; recheck permission on each call; ship no secrets in an app, since they can be extracted. Rules may be repeated on the client for quick feedback only.

A chatty screen is the common failure: five calls in sequence at 250 ms are 1.25 s before anything useful appears. Give the screen one aggregated endpoint, or run the calls in parallel.

**Tier sizing**: three tiers in series at 99.95% each give 0.9995³ = 99.85%. Each additional synchronous tier costs around 0.5-1 ms same-zone. Placing tiers in different zones costs more latency and, on many clouds, transfer fees.

**Security**: put the data tier in a private subnet and permit only the app tier's identity. A tier boundary acts as a control only if it authenticates and authorizes; mere position does not.

### Closed vs open layers

- **Closed**: call only the next layer down. Isolates change; risks the *sinkhole*, where layers pass calls through untouched.
- **Open**: may skip layers. Quicker, more coupling.

Rule of thumb: closed by default. If most use cases are pass-through, mark that layer open for queries, or use a simpler style.

### Layered architecture in code

Controller → service → repository → database. Good for small CRUD systems. Weaknesses: domain logic depends on persistence types; a feature is scattered over four folders; "service" classes swell. Correct with **package by feature** first: `invoicing/{Controller,Service,Repo}`, not `controllers/…`. Vertical slices keep what changes together in one place.

## Hexagonal architecture (ports and adapters)

Alistair Cockburn's idea ([original, 2005](https://alistair.cockburn.us/hexagonal-architecture/)): the application can be driven equally by users, tests or batch jobs, and developed without its real database or devices.

His argument against plain layers is practical. Teams add a layer and promise to keep business logic out of it, but nothing detects a broken promise, so some years later the logic has leaked again. Business rules in the UI and business rules tied to the database are the *same* mistake: inside mixed with outside. The remedy is to make the whole application callable through an API with no UI and no database, and to run a regression suite that way on every build. The suite is the leak detector. A hexagonal folder structure without such a suite has the cost and not the protection.

- **Port**: an interface owned by the application, phrased in its terms.
- **Driving (primary) adapter**: calls in (HTTP controller, CLI, consumer, test).
- **Driven (secondary) adapter**: called by the app (Postgres repository, payment client).
- **Dependency rule**: adapters depend on the core, never the reverse.

```python
# core/ports.py: no framework imports in core
class Payments(Protocol):
    def capture(self, order_id: str, amount: Money, key: str) -> CaptureResult: ...

# core/usecases.py
class CaptureOrder:
    def __init__(self, orders: Orders, payments: Payments): ...
    def __call__(self, order_id: str) -> None:
        order = self.orders.get(order_id)
        r = self.payments.capture(order.id, order.total, key=f"capture:{order.id}")
        order.record_capture(r)
        self.orders.save(order)

# adapters/stripe_payments.py implements Payments; maps vendor errors to CaptureResult
# main.py wires them (composition root)
```

A database transaction must not stay open during that network call. Load, call, then save in a short transaction with a version check.

What it buys: core tests in milliseconds with in-memory adapters, and replaceable integrations. Netflix's [Ready for changes with hexagonal architecture](https://netflixtechblog.com/ready-for-changes-with-hexagonal-architecture-b315ec967749) describes using it so data sources could be swapped.

What it costs: mapping code, more files, indirection. A leaky port is worse than none: `findBySpecification(JpaSpecification)` exposes the ORM. Name ports by purpose ("ActiveSubscriptions"), not technology.

**Purpose over technology: Cockburn's weather system.** It took storm and earthquake alerts from a wire feed and phoned subscribers. Its interfaces were defined per technology, so adding an HTTP feed and e-mail, plus different bundles for different customers, threatened a version to maintain for each combination. Redefined by purpose, there were four ports (alerts in, notifications out, administration, subscriber data), and HTTP and e-mail became just two more adapters.

**How many ports?** One per use case gives hundreds; one for "in" and one for "out" says nothing. Cockburn usually ends up with two to four and sees little harm in a slightly wrong number. The hexagon's six sides mean nothing; they only leave room to draw.

**Order of work** that follows: tests + in-memory store, then UI + in-memory store, then tests + real database, then UI + real database. Write use cases at this boundary too, without naming screens or tables, and they stay short and stable.

Every fake needs the *same* contract test suite as the real adapter, or the fakes will drift and the fast tests will lie.

## Clean architecture and onion

[Clean Architecture](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html) is concentric: entities → use cases → interface adapters → frameworks, with source dependencies pointing only inward. Onion (Palermo) is nearly the same. (Source correction: one list labels this link "Clean Code", a different subject.)

What the [2012 article](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html) adds to the picture:
- **Entities vs use cases.** Entities hold rules true for the whole business, whichever application runs. Use cases hold the rules of *this* application. Test: would the rule survive if you replaced the application? In a single application, entities are simply its core business objects.
- **Data crossing inward takes the shape the inner ring wants.** Passing an ORM row or a framework request object to a use case breaks the rule even when no import does, as the core then knows the outer format.
- **Calls outward need an interface owned inside.** A use case that must reach a presenter calls an output port that it declares and the presenter implements.
- **Four rings are an illustration.** Only the direction of dependencies is fixed. Adding rings to match the diagram is the usual way to overbuild.

Its promise that the database becomes replaceable is overstated for most systems: transactions, locking and query cost shape the use cases, whatever the imports say. The dependable gain is fast tests.

| | Layered | Hexagonal | Clean/Onion |
|---|---|---|---|
| Direction | Down to the DB | Into the core | Into the core |
| Prescribes inner structure? | No | No | Yes: entities vs use cases |
| Boilerplate | Low | Medium | High |
| Use when | CRUD | Real rules, several integrations | Long-lived complex core |

Dependency inversion is the common mechanism: the core declares the interface and the outer ring implements it. Runtime calls go outward while compile-time dependencies go inward.

**Pragmatic rule**: choose per module. Core subdomain: hexagonal. Supporting: layered or a transaction script. A module with 5 endpoints and no rules needs none of this. Signs of excess: four near-identical DTOs per field, use-case classes with a single delegating line, interfaces with only one implementation *and* no fake.

Enforce it:

```java
@ArchTest static final ArchRule coreIsPure = noClasses().that().resideInAPackage("..core..")
    .should().dependOnClassesThat().resideInAnyPackage("..adapters..", "org.springframework..", "jakarta.persistence..");
```

## Failures and fan-out inside a service

Many services mostly call several others and combine the answers. Two habits keep that code honest, described by a [SoundCloud team](https://developers.soundcloud.com/blog/inside-a-soundcloud-microservice) working in Scala with Finagle (post undated in the copy read; the time of Scala 2.12):

1. **Separate domain failures from operational ones.** Timeouts and broken connections are exceptions, handled by retry and breaker policy. "Not found" and "access denied" are ordinary outcomes, so they belong in the return type, where the compiler makes the caller deal with them. One place at the edge maps them to 404 or 403.
2. **Make parallelism explicit.** Sequential-looking async code runs sequentially.

```ts
type AppError = 'NotFound' | 'AccessDenied';
type Result<T> = { ok: true; value: T } | { ok: false; error: AppError };

// slow: 40 ms + 60 ms = 100 ms, although neither call needs the other
const track = await fetchTrack(id);
const comments = await fetchComments(id);

// 60 ms: started together
const [t, c] = await Promise.all([fetchTrack(id), fetchComments(id)]);
if (!t.ok) return t;                          // domain failure travels as a value
return { ok: true, value: { track: t.value, comments: c.ok ? c.value : [] } };  // optional part
```

`Promise.all` rejects on the first exception but does not cancel the others; pass an abort signal with the deadline. SoundCloud wrapped async plus error type into one small internal type, which works in a team fluent in functional Scala. Elsewhere a plain result type gives most of the benefit without monad transformers.

## MVC, MVP, MVVM, MVVM-C and VIPER

All separate the view from the state and rules; they differ in who updates the view and who owns navigation.

| Pattern | Mediator | View updates by | View-mediator ratio | Testability | Typical home |
|---|---|---|---|---|---|
| MVC (Smalltalk, late 1970s) | Controller handles input | View observes the model | 1 controller, several views possible | Moderate | Desktop origins |
| Web MVC | Controller per request | Template rendered from a model | Per route | Good | Rails, Spring MVC, Django (as MTV) |
| MVP | Presenter | Presenter calls a view interface | 1:1 | High; mock the view | Older Android, WinForms |
| MVVM | View model exposes observable state | Data binding or subscription | 1 VM to many views | High; no view reference | WPF, SwiftUI, Jetpack |
| MVVM-C | MVVM plus a Coordinator for navigation | As MVVM | - | High | Large iOS apps |
| VIPER | View, Interactor, Presenter, Entity, Router | Presenter | 5 parts per screen | Very high | Big iOS teams |
| MVI / unidirectional | Reducer: `state = f(state, event)` | Render from a single state | 1:1 | Very high; replayable | Redux, Compose |

Classic MVC and web MVC share a name but not a mechanism: on the web there is no live link from model to view after the response is sent.

**Choosing**: declarative UI (SwiftUI, Compose, React): MVVM or unidirectional state. Simple screens: whatever the framework gives. VIPER only if many developers work on the same app and screens are complex: five files for a settings page is overhead.

**Failure modes**
- *Massive view controller*: networking, formatting and navigation in the controller. Move data access to repositories, formatting to the view model, navigation to a coordinator.
- *Leaks*: presenter or closure retains a destroyed view. Weak references, or cancel in lifecycle hooks.
- *Impossible states*: `isLoading`, `error`, `data` as independent flags allow 8 combinations when only about 4 are valid. Use a sum type: `Idle | Loading | Loaded(data) | Failed(reason)`.
- *Stale result wins*: an earlier slow request overwrites a later one. Cancel previous, or compare request IDs.
- *Business rules in the view model* get duplicated on iOS, Android and web. Put them on the server or in a shared core.

These patterns organise a client, not a system. Do not answer "what architecture?" for a backend with "MVC".

## Watch over time

Cyclic dependencies between packages (0), architecture rule violations (falling), share of tests needing a database, median files touched per feature, size of the largest class in the core.

Go deeper: Fowler, *Patterns of Enterprise Application Architecture* (transaction script, domain model, unit of work, data mapper); Reenskaug's MVC notes from Xerox PARC; Cockburn's page above.
