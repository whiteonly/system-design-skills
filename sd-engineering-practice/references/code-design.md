# Code design: paradigms, OOP, principles, patterns

Design *inside* a codebase. Service-level patterns (CQRS, saga, hexagonal services, DDD contexts) are in sd-architecture-microservices.

## Programming paradigms

| Paradigm | Unit of thought | Strong at | Costs |
|---|---|---|---|
| Imperative | Steps changing state | Performance control, simple scripts | State grows hard to follow |
| Declarative | Desired result | SQL, Terraform, CSS, build files | Hidden cost; you debug the planner |
| Object-oriented | Objects with state and behaviour | Long-lived domain models, plug-in points | Deep hierarchies, scattered state |
| Functional | Pure functions, immutable data | Transformations, concurrency, tests | Allocation, learning curve |
| Aspect-oriented | Cross-cutting advice | Transactions, metrics, security checks | Invisible control flow |
| Reactive | Async streams with propagation | UI events, streaming with backpressure | Hard stack traces |
| Generic | Types as parameters | Containers, algorithms | Complex errors, code bloat or boxing |
| Concurrent | Independent tasks | Servers, parallel work | Races (see `concurrency.md`) |

**Source correction**: functional programming is a relative of declarative style, but the everyday declarative tools are SQL, configuration and markup. Most languages are multi-paradigm; Python, listed under several headings in the source, is the obvious case.

### Imperative, functional and object-oriented, side by side

```python
# imperative
total = 0
for o in orders:
    if o.paid: total += o.amount

# functional
total = sum(o.amount for o in orders if o.paid)

# object-oriented: the rule lives with the data
class OrderBook:
    def __init__(self, orders): self._orders = tuple(orders)
    def paid_total(self): return sum(o.amount for o in self._orders if o.is_paid())
```

**What works in services**: *functional core, imperative shell*. Decisions are pure functions over values; the shell does I/O. Pure logic is tested without mocks, and only the thin shell needs integration tests.

```python
def decide_refund(order, policy, now) -> Decision: ...      # pure, exhaustive unit tests

def handle_refund(cmd):                                     # shell
    order = repo.load(cmd.order_id)
    decision = decide_refund(order, policies.current(), clock.now())
    repo.save(order.apply(decision)); events.publish(decision)
```

**AOP trap (Spring)**: advice runs through a proxy. A `@Transactional` method called from another method of the *same* object bypasses the proxy, so there is no transaction. Checked exceptions also do not roll back by default.

## The pillars of object orientation

- **Abstraction**: expose what a caller needs, hide the rest. Test: can you change storage without touching callers?
- **Encapsulation**: an object protects its own invariants. **Source correction**: private fields with public getters and setters for each are not encapsulation, just longer public fields. Offer operations (`account.withdraw(m)`) that keep the rules true.
- **Inheritance**: subtype takes over supertype behaviour. Use it for genuine substitutability. For reuse, prefer composition, because a subclass depends on the parent's internals (the fragile base class problem).
- **Polymorphism**: one call, behaviour by type. Subtype (virtual dispatch), parametric (generics), ad hoc (overloading, type classes).

### Key OOP concepts beyond the pillars

Class (template) and object (instance with identity); interface (contract); composition (object owns parts); association and aggregation (object knows others); message passing (Smalltalk's original idea: tell, don't ask); dynamic dispatch (an indirect call that also blocks inlining unless the JIT devirtualises); coupling and cohesion (the actual measures of quality).

Favour value objects (`Money`, `EmailAddress`) over bare strings: they remove whole classes of bug such as adding dollars to yen.

## Ten coding principles, with their limits

1. **Follow a style standard** (PEP 8, Google style). Let a formatter and linter enforce it in CI; no human should argue spacing.
2. **Comment the why**, not the what. Record constraints, links to incidents, surprising choices. Delete comments that restate code.
3. **Be robust.** Validate at boundaries, set timeouts, fail loudly. **Source correction**: "catch and handle exceptions" is half advice. Catch only where you can act; a blanket `catch` that logs and continues corrupts state silently.
4. **SOLID** (below).
5. **Design for tests.** Inject the clock, randomness and I/O. If it needs six mocks, the design is telling you something.
6. **Abstract moderately.** Wait for about three real uses. A wrong abstraction costs more than duplication.
7. **Use patterns when you have the problem**, not in advance.
8. **Limit global state.** Pass dependencies. Process-wide mutable singletons break tests and concurrency.
9. **Refactor continuously**, in separate commits from behaviour changes.
10. **Security first**: parameterised queries, output encoding, least privilege, no secrets in code. See sd-security-identity.

## SOLID, critically

| Principle | Useful reading | Overuse |
|---|---|---|
| Single responsibility | One reason (one stakeholder) to change | Hundreds of one-method classes |
| Open/closed | Add a case by adding code at points that really vary | Speculative extension points |
| Liskov substitution | Subtypes honour the contract: no stronger preconditions, no weaker results | n/a. `Square extends Rectangle` with setters is the classic violation |
| Interface segregation | Callers depend on small, role-shaped interfaces | Interface explosion |
| Dependency inversion | Domain defines the interface, infrastructure implements it | An interface for every class with one implementation |

A complementary view from Ousterhout: prefer **deep modules**, a small interface over substantial functionality. Shallow layers that only forward calls add complexity.

## Design patterns that earn their keep

| Problem | Pattern | Modern form |
|---|---|---|
| Vary an algorithm | Strategy | A function parameter |
| Create the right variant | Factory | Function or DI container |
| Fit a foreign interface | Adapter | Anti-corruption layer |
| Simplify a subsystem | Facade | SDK or service class |
| Add behaviour around | Decorator, Proxy | Middleware chain |
| React to change | Observer | Events, with explicit unsubscribe |
| Behaviour depends on state | State | Explicit transition table or sum types |
| Undo, queue, audit | Command | Serializable message |
| Build complex values | Builder | Named arguments |
| Single instance | Singleton | Usually avoid; inject one instance |

Catalogue to browse: [101 Design Patterns & Tips for Developers](http://sourcemaking.com/design-patterns-and-tips), one sentence and a link per entry. **Source correction**: it is mostly not patterns. Of its 102 entries (number 34 is used twice), 26 are patterns: the 23 classic ones plus Object Pool, Private Class Data and Null Object. The rest are refactoring steps, five of them listed twice.

Its refactoring half is the more useful one when read as *pairs of opposites*, because the skill is knowing the direction:

| If the code has | Move | Opposite, when overdone |
|---|---|---|
| A long method, or a fragment that needs a comment | Extract Method | Inline Method: the body is as clear as the name |
| One class with two jobs | Extract Class | Inline Class: it hardly does anything |
| Callers reaching through one object to another | Hide Delegate | Remove Middle Man: the class only forwards |
| Subclass using a fraction of its parent | Replace Inheritance with Delegation | Replace Delegation with Inheritance: you forward the entire interface |
| Nested conditions hiding the normal path | Guard clauses for special cases | |
| The same `switch` on type in many places | Replace Conditional with Polymorphism | Keep one `switch` if it is the only one |
| A query that also changes state | Separate Query from Modifier | |
| Values that always travel together | Introduce Parameter Object, value object | |

Two entries have aged. *Encapsulate Field* with plain accessors gives no real encapsulation (see the pillars above). *Object Pool* pays for connections, threads and large buffers, seldom for ordinary objects on a modern collector.

**State machines deserve more use than any pattern above.** Orders, payments and jobs with six booleans have 64 combinations, most invalid. One `status` column with an allowed-transition table makes illegal states unrepresentable, and `UPDATE ... SET status='shipped' WHERE id=? AND status='paid'` makes the transition safe under concurrency.

## Refactoring at system scale

- **Characterisation tests first**: pin current behaviour, including the odd parts.
- **Branch by abstraction**: put an interface over the old part, build the new one behind it, switch by flag, delete the old.
- **Parallel run**: execute both, serve the old result, compare. Beware side effects.
- **Boundaries as tests**: enforce module rules with ArchUnit, `import-linter`, `dependency-cruiser`. Unenforced rules decay.
- Target **hotspots**: files with both high complexity and high change frequency. Ugly code nobody touches is cheap.

```bash
git log --since=1.year --name-only --format= | sort | uniq -c | sort -rn | head -20
```

**Keep up with the platform in small steps.** A headline platform feature usually builds on duller ones released earlier, so skipping those turns the next one into a project. [eBay](https://tech.ebayinc.com/engineering/how-creating-an-agile-code-base-helped-ebay-pivot-for-apple-silicon/) (2021, mobile code over 13 years old) had reworked its iOS app for iPad multitasking although no product goal required it: the code stopped assuming a fixed screen and reacted to size classes changing at run time. When Apple announced in June 2020 that iOS apps could run on its new Macs, the app already had resizable windows and needed only minor changes to ship by the end of that year. Two habits made it possible:
- one shared component library, so a change such as Dark Mode is made in one place;
- one architecture pattern at a time. Two or three generations side by side need translation layers, and each new feature must cross them.

This is an argument for a small steady allowance, not for guessing. The change also removed a false assumption, so it was worth having even if the bet had failed. No cost figures are given.

## Failure modes

| Smell in production life | Root cause | Remedy |
|---|---|---|
| Small change touches 15 files | Knowledge spread out | Move the decision to one module |
| Tests break on each refactor | Tests bound to internals | Test through the public interface |
| Nobody dares to edit a class | No tests, hidden coupling | Characterisation tests, seams |
| `utils` or `common` grows forever | Missing domain concept | Split by concept; watch shared-library coupling across services |
| Bug fixed in one copy only | Duplicated *knowledge* | Unify it; identical-looking code with different reasons to change can stay apart |
| Inheritance five levels deep | Reuse by extension | Composition |

Signals: change failure rate and lead time by module, hotspot list, build and test time, escaped defects.

## Level 5

Parnas, *On the Criteria To Be Used in Decomposing Systems into Modules* (1972), still the best paper here; Ousterhout, *A Philosophy of Software Design*; Fowler, *Refactoring*; Feathers, *Working Effectively with Legacy Code*; Hughes, *Why Functional Programming Matters*; Moseley and Marks, *Out of the Tar Pit*. Contrast *Clean Code* with Ousterhout: they disagree on function size and comments, and the disagreement is instructive.
