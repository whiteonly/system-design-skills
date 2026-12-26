# Design patterns

A pattern names a recurring problem, a structure and its consequences. Its main value is shared vocabulary. Start from the force ("this varies independently of that"), not from the pattern. Many GoF patterns are workarounds for languages lacking first-class functions or sum types, so the modern form is often smaller.

## Picking by symptom

| Symptom | Look at |
|---|---|
| Growing `switch` on a type or mode | Strategy, State, or a sum type with exhaustive matching |
| Constructor with 9 parameters, many optional | Builder, or named/default arguments |
| Vendor SDK types all over the code | Adapter (as an anti-corruption layer) |
| Retry, cache, metrics copied around each call | Decorator or middleware |
| Callers need six calls in order | Facade |
| Many objects each know many others | Mediator, or events |
| Undo, audit or queue an action | Command |
| New operations on a fixed set of node types | Visitor or pattern matching |
| Millions of objects, much shared data | Flyweight |

## Creational patterns

| Pattern | Problem and idea | Modern form | Misuse |
|---|---|---|---|
| Factory Method / simple factory | Decouple caller from the concrete class | A function returning an interface | Factory for a class with one variant |
| Abstract Factory | Create families that must match (cloud A's queue + blob store) | Module of functions, DI profile | Adding a new *product* touches all families |
| Builder | Stepwise construction, validate once at `build()` | Named args, functional options in Go | Builder permitting an invalid object |
| Prototype | Copy a configured instance | `copy()`, spread | Shallow copy shares mutable parts |
| Singleton | One instance with global access | DI container with singleton *scope* | Hidden global state, test pollution, one per process rather than per system |

The last point matters in distributed design: a singleton cache or lock in a class exists once **per instance**. With 20 replicas there are 20. System-wide uniqueness needs a lease.

## Structural patterns

| Pattern | Problem and idea | System-scale cousin | Misuse |
|---|---|---|---|
| Adapter | Convert one interface into the expected one | Anti-corruption layer | Leaking vendor errors through |
| Bridge | Two dimensions vary separately (notification type × channel): m + n classes instead of m × n | Driver models | Used when only one dimension varies |
| Composite | Treat leaf and tree alike | Org charts, UI, policy trees | Operations that make no sense on leaves |
| Decorator | Wrap to add behaviour, same interface | Middleware, sidecar | Order bugs |
| Facade | One simple entry to a subsystem | Gateway, module API | Grows into a god object |
| Flyweight | Share immutable intrinsic state | Interning, glyph caches | Shared state turns out mutable |
| Proxy | Same interface, controls access (lazy, remote, protective) | Reverse proxy, RPC stub | Remote proxy hiding that a call can fail or take 100 ms |

Bridge arithmetic: 4 message types × 5 channels = 20 subclasses by inheritance, 9 classes by bridging.

Decorator order is behaviour, not style:

```python
client = Metrics(CircuitBreaker(Retry(Timeout(HttpClient(), 0.3), attempts=2)))
```
Here the breaker counts a retried call as one outcome and the metrics show what the caller experiences. With `Retry(CircuitBreaker(...))` each attempt counts, and the retry should not retry a breaker-open error. Put Timeout inside Retry for per-attempt limits, and an overall deadline outside.

## Behavioral patterns

| Pattern | Problem and idea | Modern form | Misuse |
|---|---|---|---|
| Chain of Responsibility | Pass along until handled | HTTP middleware | Silent fall-through: always have a terminal handler |
| Command | Request as data: queue, log, undo | Job message, CQRS command | Command object holding live references, not serializable |
| Iterator | Traverse without exposing structure | Generators, cursor paging | Mutating while iterating |
| Mediator | Centralise interactions | Orchestrator | God mediator |
| Memento | Snapshot and restore without exposing internals | Immutable state history | Memory growth; use deltas |
| Observer | Notify dependents of change | Signals, in-process events | Leaked subscriptions, re-entrancy, exceptions in one listener stopping the rest |
| State | Behaviour depends on state | Explicit state machine table | Flags scattered elsewhere |
| Strategy | Interchangeable algorithms | Pass a function | One strategy only |
| Template Method | Fixed skeleton, variable steps | Higher-order function | Fragile base class |
| Visitor | Add operations to stable node types | Pattern matching | Node types change often |
| Interpreter | Evaluate a small language | Parser + AST | Growing your own language by accident |

The full GoF catalogue has 23 patterns: 5 creational, 7 structural, 11 behavioral. The popular "18" list omits Factory Method, State, Strategy, Template Method and Interpreter, of which Strategy and State are among the most useful in backend code.

### State machine worked example

```python
TRANSITIONS = {
  ("pending",    "authorize"): "authorized",
  ("authorized", "capture"):   "captured",
  ("authorized", "void"):      "voided",
  ("captured",   "refund"):    "refunded",
}
def apply(conn, payment_id, action):
    row = conn.one("SELECT state, version FROM payment WHERE id=%s", payment_id)
    nxt = TRANSITIONS.get((row.state, action))
    if nxt is None: raise IllegalTransition(row.state, action)
    n = conn.execute("UPDATE payment SET state=%s, version=version+1 WHERE id=%s AND version=%s",
                     nxt, payment_id, row.version)
    if n != 1: raise ConcurrentUpdate()
```
The table can be reviewed by the business, drawn as a diagram and property-tested. The version check makes it safe across replicas, which an in-memory State pattern is not.

## Enterprise and integration patterns

- **Repository / Data Mapper / Unit of Work**: persistence separated from the model, one commit per use case. Active Record is simpler and fine for CRUD.
- **Specification**: composable predicates; dangerous if evaluated in memory over a large table.
- **Null Object**: removes null checks; can hide missing data.
- **Object Pool**: only for costly resources (connections). Pool size and acquisition timeout are the settings that matter.
- **Dependency Injection**: constructor parameters. A framework is optional.
- **Outbox, Idempotent Receiver, Claim Check, Content-based Router**: see sd-messaging-events.
- **Bulkhead, Circuit Breaker, Retry**: see sd-reliability.

Architecture-scale patterns: [collaboration.md](collaboration.md) (distributed) and [choosing-architecture.md](choosing-architecture.md) (styles).

## Concurrency traps in common patterns

| Pattern | Trap | Fix |
|---|---|---|
| Lazy Singleton | Double-checked locking without `volatile` in Java publishes a half-built object | Holder class or enum |
| Observer | Listener added while iterating | Copy-on-write list |
| Flyweight cache | Unbounded map is a leak | Bound or weak references |
| Command queue | In-memory queue lost at restart | Durable queue |
| Caching Proxy | Stampede at expiry | Single flight per key |

## Principles behind the patterns

- **SRP**: one reason to change, meaning one group of stakeholders. Not "does one tiny thing".
- **OCP**: extend at points that have *already* varied. Speculative extension points cost more than they save.
- **LSP**: a subtype keeps the promises. An override that throws "not supported" breaks it.
- **ISP**: narrow, client-specific interfaces.
- **DIP**: own the abstraction at the consumer's side.
- Composition over inheritance; encapsulate what varies; wait for the third duplicate before abstracting, because a wrong abstraction is harder to remove than duplication.

## Review questions

What varies today, with evidence? What does the pattern let us avoid changing? Would a function do? Can a newcomer follow a call without a debugger? If the pattern were deleted, what would break?

Go deeper: Gamma, Helm, Johnson, Vlissides (1994); Norvig, "Design Patterns in Dynamic Languages"; Hohpe and Woolf, *Enterprise Integration Patterns*; for real usage read Netty's channel pipeline (chain), Java I/O streams (decorator), LLVM's visitors.
