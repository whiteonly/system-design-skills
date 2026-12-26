# Testing distributed systems

## Why ordinary tests miss the bugs

The bug lives in an *interleaving*: a message late, a node paused, a retry crossing a failover. Three processes of five steps each already have `15!/(5!)³` = 756,756 orderings, and ordinary tests see only the polite ones.

Two encouraging findings from Yuan et al. (OSDI 2014), a study of failures in widely used distributed data systems: nearly all could be reproduced with three nodes or fewer, and most catastrophic ones came from wrong handling of errors that had been signalled. So small clusters suffice, and **testing error handlers** is the cheapest start: empty catch blocks, "should never happen" branches, handlers that only log.

## Which technique

| Technique | Checks | Finds | Cost | Use when |
|---|---|---|---|---|
| Fault tests with a proxy | code | wrong timeouts, handlers | days | always |
| Property-based and stateful | code | unexpected sequences | days | any stateful API |
| Model checking (TLA+, P, Alloy) | design | deep protocol flaws | 1-4 weeks | new protocol, before code |
| Jepsen-style | running system | lost or stale data under faults | weeks | you build or depend on a store |
| Deterministic simulation | code | rare interleavings, replayable | designed in from the start | databases, consensus, ledgers |
| Chaos experiments | production | config and operations | ongoing | [chaos-engineering.md](chaos-engineering.md) |

Most application teams need the first two and chaos. Reach for the rest when you write the coordination yourself; the better move is often not to.

## Say what correct means

Write invariants first, as they serve all techniques:

- **Safety** (nothing bad ever): acknowledged writes survive; at most one leader per term; money sums to zero; no order charged twice.
- **Liveness** (something good eventually): once faults stop, every accepted request completes within X.

Name consistency claims exactly. *Linearizable* (single object, real time) and *serializable* (transactions, some order) are different; both together is strict serializability. See sd-consistency-transactions.

## Fault injection in integration tests

Put a proxy between service and dependency, then assert on behaviour under added latency, reset mid-response, connection refused, partial body, slow trickle.

```python
# db_proxy.toxic(...) is a small context manager you write over your Toxiproxy client
def test_checkout_survives_slow_db(db_proxy, api):
    headers = {"Idempotency-Key": KEY}
    with db_proxy.toxic("latency", latency=3000):
        t = time.monotonic()
        r = api.post("/checkout", json=ORDER, headers=headers)
        assert r.status_code == 503 and time.monotonic() - t < 1.0
    r = poll_until_not(409, lambda: api.post("/checkout", json=ORDER, headers=headers))
    assert r.status_code == 201
    assert count_orders(KEY) == 1          # the first attempt may have committed late
```

Crash tests: end the process between each pair of durable steps, restart, check invariants. Avoid fixed sleeps; poll with a deadline.

## TLA+

[TLA+](https://lamport.azurewebsites.net/tla/tla.html) describes a system as states and steps, and the TLC checker explores every reachable state of a small instance. It checks the design, not your code. Half its value is in the writing: you must decide what "acknowledged" means.

A deduplication race, with several workers handling the same message:

```tla
---- MODULE Dedup ----
EXTENDS Naturals
CONSTANT Workers
VARIABLES seen, effects, pc
vars == <<seen, effects, pc>>
Init == seen = FALSE /\ effects = 0 /\ pc = [w \in Workers |-> "check"]
Check(w) == /\ pc[w] = "check"
            /\ pc' = [pc EXCEPT ![w] = IF seen THEN "done" ELSE "apply"]
            /\ UNCHANGED <<seen, effects>>
Apply(w) == /\ pc[w] = "apply"
            /\ effects' = effects + 1
            /\ seen' = TRUE
            /\ pc' = [pc EXCEPT ![w] = "done"]
Next == \E w \in Workers : Check(w) \/ Apply(w)
Spec == Init /\ [][Next]_vars
AtMostOnce == effects <= 1
====
```

With two workers `AtMostOnce` is violated by check, check, apply, apply. Merge the two into one atomic step, which is what a unique constraint inside the transaction does, and it holds. (Turn off TLC's deadlock check, since finished workers stop. The state machine was checked here with a small exhaustive search in Python, not with TLC itself.)

Practice: model 2-3 nodes and 2 values; include crash, message loss and duplication as explicit steps; check safety first; add liveness with fairness later. State explosion is the limit: use symmetry, smaller constants, or Apalache (symbolic). Amazon published on using it for S3 and DynamoDB (Newcombe et al., CACM 2015). Alternatives: **P** (state machines, closer to code), Alloy (structure), FizzBee (Python-like), Quint (typed syntax on the same logic).

A spec drifts from code. Trace validation helps: log state transitions in tests and check that the spec allows each one.

## Jepsen

[Jepsen](https://jepsen.io) runs a real cluster (commonly 5 nodes), drives it from concurrent clients, injects faults (a "nemesis": partitions, pauses, clock jumps, kills), records every operation's start and end, and then checks whether *any* legal order explains the history.

Source correction: the source list links `jenpsen.io`, a typo. The site is jepsen.io.

Reading a history:
```
P1 write x=1 ---ok            P2 read x ---> 1
P3 write x=2 -------- timeout (unknown: may take effect at any later time)
P2 read x ---> 2   P1 read x ---> 1   <- 1 read after a completed read of 2: not linearizable
```

- Timed-out operations are *unknown*, not failed. Treating them as failed creates false alarms; ignoring them hides bugs.
- Checking linearizability is NP-complete in general, so keep histories short per key and use many keys. Tools: Knossos, Porcupine (Go), and Elle for transaction anomalies, which infers dependency cycles from list appends and scales far better.
- Useful workloads: register, set (are all acknowledged elements present?), bank transfers (is the total constant?), append, unique ids.
- A pass means "not found under these faults for this time", never proof. With zero failures in n independent runs, the 95% upper bound on failure probability is about 3/n: 300 clean runs still allow 1%.

Reading a published report: check the version, whether default or "safe" settings were used, and what was fixed later. Then apply that configuration.

## Deterministic simulation testing

Run the whole cluster in one thread, with time, network, disk and randomness replaced by simulated ones driven by one seed. Any failure replays exactly from its seed, and simulated time can run far faster than real time. FoundationDB made it famous; TigerBeetle and others follow it. The source list has a talk on [deterministic testing](https://www.youtube.com/watch?v=4fFDFbi3toc).

Miniature version: a lock with a lease, where the holder may pause.

```python
import heapq, random

def run(seed, fenced):
    rnd = random.Random(seed)
    now, seq, events = 0.0, 0, []
    lock = {"expires": 0.0, "token": 0}
    store = {"token": 0, "log": []}

    def at(delay, fn, *a):
        nonlocal seq
        seq += 1
        heapq.heappush(events, (now + delay, seq, fn, a))

    def acquire(w):
        if now < lock["expires"]:
            return at(rnd.uniform(1, 5), acquire, w)
        lock["expires"] = now + 10
        lock["token"] += 1
        pause = rnd.uniform(0, 30) if rnd.random() < 0.2 else 0.1   # GC pause fault
        at(pause, write, w, lock["token"])

    def write(w, token):
        if fenced and token < store["token"]:
            return                                                  # rejected by storage
        store["token"] = max(store["token"], token)
        store["log"].append(token)

    for w in range(3):
        at(rnd.random(), acquire, w)
    while events:
        now, _, fn, a = heapq.heappop(events)
        fn(*a)
    log = store["log"]
    return all(x <= y for x, y in zip(log, log[1:]))   # invariant: no stale write lands late

bad = [s for s in range(2000) if not run(s, fenced=False)]
assert bad and not run(bad[0], fenced=False)           # same seed, same failure
assert all(run(s, fenced=True) for s in range(2000))   # fencing repairs it
```

What a real one requires:
- All nondeterminism behind interfaces: clock, random, I/O, scheduling, and also hash map iteration order, thread pools, addresses, and floating point across platforms. One leak and replay fails. Run each seed twice and compare a state hash to detect leaks.
- Faults on purpose and often: rare paths made common (tiny buffers, short timeouts), which FoundationDB calls "buggify".
- Invariants checked after every step, not just at the end.
- A liveness phase: stop faults, then require that work finishes.
- An honest disk model: torn writes, lost unsynced data, misdirected writes, corruption.

Options (check current state): in Rust, madsim and turmoil, and loom or shuttle for thread interleavings; Go's `testing/synctest` gives a fake clock for isolated goroutines; Antithesis runs whole systems in a deterministic hypervisor. Retrofitting is painful, so decide at the start. If you cannot, get much of the value by writing the protocol as a pure function, `(state, event) -> (state, actions)`, and simulating only that.

Determinism also pays outside testing: replay for support, and lockstep in games.

### Retrofitting and keeping determinism: Riot's game server

Riot made the existing League of Legends server replayable from a recording of its network input (active work ended in May 2017). The [final part of the series](https://engineering.riotgames.com/news/determinism-league-legends-fixing-divergences) is about finding *divergences*, where a replay departs from the original. Only that part was read here. What transfers to any replayable system:

1. **Log state, not only a checksum.** A checksum per frame says that runs differ, not where. They write hierarchical key-value state each frame, only for values that changed, at two levels of detail: basic in normal use, detailed when hunting.
2. **Look only at the first difference.** Everything after it is noise.
3. **Compare the original with a replay, not just two replays.** Two replays can agree with each other and still both miss a leak from the real environment.
4. **Test on real traffic, continuously.** 2,000 to 3,000 recorded games a day from the public beta, on hardware like production, before release.
5. **Raise the reproduction rate first.** One bug appeared in about 1 of 5,000 games. Suspecting an uninitialised variable, they filled that type with an extreme value and it failed every time.
6. **Then bisect the run.** About 580,000 objects were constructed. Poisoning only those after number N, and halving N, needs 20 replays (`2²⁰ > 580,000`) at about 6 s each. The cause was an uninitialised value in a comparison, far from the symptom.

Two lessons for any retrofit: run new systems beside the old ones until proven, and expect the clean-up of low-level code to be a large part of the gain. The costs are logging overhead, big files and permanent vigilance.

Limits: the simulator tests against its author's idea of the world. Real kernels, drivers and clouds differ, so keep some Jepsen-style or soak runs.

## Programme for a typical service

1. Invariants in writing, and a production checker that verifies them continuously (reconciliation).
2. Error-path tests with a proxy for each dependency.
3. Every write sent twice; crash between steps.
4. Stateful property tests for the core state machine.
5. Mixed-version test: old and new running together, plus rollback. Upgrades are a frequent source of failures. A **dark canary** helps for reads: one production instance with the new version gets a copy of live traffic, its answers are thrown away, and its health and capacity are compared with the current version (LinkedIn's feed, [talk abstract, 2017](https://www.usenix.org/conference/srecon17americas/program/presentation/barot)). Its calls still load shared dependencies, and writes need stubbing.
6. Overload test beyond capacity, with a recovery check.
7. TLA+ or P only if you invented a protocol.

A flaky test in distributed code is often a real race. Quarantine it with an owner and a date, not a retry.

## What to monitor

Seeds or simulated hours per day; time from failure to replay; error handlers never executed in tests (coverage of catch blocks); invariant violations in production; incidents that an existing technique could have caught, and why it did not.
