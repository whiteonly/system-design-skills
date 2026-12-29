# Concurrency inside a service

Concurrency across machines (distributed locks, consensus, isolation levels) is in sd-consistency-transactions. Scaling laws (Amdahl, USL) are in sd-core-principles.

## Concurrency versus parallelism

- **Concurrency** is structure: several tasks are in progress and may interleave, even on one core. It buys responsiveness and hides I/O waits.
- **Parallelism** is execution: several tasks run at the same instant on several cores. It buys CPU throughput.

| Workload | Bottleneck | Use | Useless |
|---|---|---|---|
| API calling three services | Waiting | Async, goroutines, virtual threads | More cores |
| Image resizing | CPU | Pool of about one thread per core | Async/await |
| Mixed | Both | Event loop plus a bounded CPU pool | One shared pool |

A server with 16 cores and 10,000 open requests has concurrency 10,000 and parallelism at most 16.

The two are independent, so all four combinations exist ([overview, 2024](https://blog.algomaster.io/p/concurrency-vs-parallelism)):

| | Not parallel | Parallel |
|---|---|---|
| **Not concurrent** | A plain script | One job cut into pieces on many cores, or SIMD on one core |
| **Concurrent** | Node event loop; threads on one core | A web server on 16 cores |

**Source correction**: the overview gives web crawlers as an example of parallelism. A crawler mostly waits for remote servers, so *concurrency* is what speeds it up: one core can keep thousands of fetches open. Only parsing gains from more cores.

One cook preparing three orders by switching while things fry is concurrent; three cooks are parallel ([article](https://newsletter.systemdesign.one/p/concurrency-is-not-parallelism), 2025, public part). More cooks do not help when everybody waits for the same oven: shared resources and coordination limit the gain. **Source correction**: the article says that while one thread holds a lock, another can use the CPU only after its release. A lock guards *data*, not the processor. Threads that do not need that lock keep running, and a thread waiting for it normally sleeps and gives its core away. That is why small, separate locks restore parallelism.

## Choosing a model

| Model | Strength | Weakness | Pick when |
|---|---|---|---|
| Threads and locks | Direct, uses cores | Races, deadlock, memory per thread | In-memory shared state, native code |
| Event loop (Node, nginx, Redis) | Cheap idle connections, no data races between callbacks | One slow callback stalls all | I/O-heavy with short CPU bursts |
| async/await | Event loop with readable code | Splits code into sync and async; blocking calls sneak in | Python, C#, Rust, JS services |
| CSP: goroutines and channels | Blocking style, cheap | Goroutine leaks, still shared memory | Go services |
| Virtual threads (Java 21+) | Keeps blocking libraries | Does not speed CPU work; downstream limits still needed | JVM services with blocking I/O |
| Actors (Erlang, Akka) | One mailbox per state owner, supervision | Unbounded mailboxes, harder request/response | Many independent stateful entities |
| Processes | Isolation, avoids GIL | IPC cost, memory | Python CPU work, untrusted code |

Python: the GIL lets one thread run bytecode at a time. Free-threaded builds exist from 3.13 and became officially supported in 3.14, though optional; check library support. Java: before JDK 24, blocking inside `synchronized` pinned a virtual thread to its carrier.

## Multithreading patterns

### Producer-consumer
A **bounded** blocking queue between producers and workers. The bound is the design: full means block, drop, or reject. An unbounded queue turns overload into latency, then into out-of-memory.

### Thread pool
Reuses threads. Size it (below), name its threads, and separate pools per dependency (bulkhead) so that one slow dependency cannot take every thread.

### Futures and promises
A *promise* is the writable end that somebody completes; a *future* is the readable end. **Source correction**: the source describes the promise as merely holding the result; the split between writer and reader is the point. Always set a deadline, propagate cancellation, and handle the failure of each branch.

### Monitor object
A lock plus condition variables tied to one object (`synchronized`/`wait`/`notifyAll`). Wait in a loop, since wakeups may be spurious and the condition may be taken by another thread:

```java
lock.lock();
try {
  while (queue.isEmpty()) notEmpty.await();   // while, never if
  return queue.removeFirst();
} finally { lock.unlock(); }
```

### Barrier
All parties wait at a point until everyone arrives, as in iterative simulation or synchronous training steps. Speed is set by the slowest participant. A *latch* is the one-shot version.

### Read-write lock
Many readers or one writer. It only pays when reads are common **and** critical sections are long. For short sections, updating the reader count bounces a cache line and can be slower than a mutex. Watch for writer starvation. Alternatives: immutable snapshot behind an atomic pointer (copy-on-write), RCU, or sharded locks.

### Also worth knowing
- **Semaphore**: caps concurrency on a dependency; the main safety device with virtual threads.
- **Single writer / Disruptor**: one thread owns the state, fed by a ring buffer; no locks.
- **Singleflight**: merges identical in-flight calls, stopping cache stampedes.
- **Structured concurrency**: child tasks cannot outlive their scope, so errors and cancellation propagate (Go `errgroup`, Kotlin scopes, Python `TaskGroup`, Java's version was still in preview in JDK 25).

```go
g, ctx := errgroup.WithContext(ctx)
g.SetLimit(8)                         // bounded fan-out
for _, id := range ids {
    g.Go(func() error { return fetch(ctx, id) })   // per-iteration id needs go 1.22+
}
if err := g.Wait(); err != nil { return err }      // first error cancels the rest
```

## Sizing pools

**Little's law**: concurrency = throughput x latency. 2,000 req/s at 50 ms needs 100 in flight. If the dependency slows to 500 ms you need 1,000, so a fixed pool of 200 saturates at 200 / 0.5 = 400 req/s and queues the rest. That is how a slow dependency becomes your outage.

**CPU bound on threads**: `cores x target utilisation x (1 + wait/compute)`. For 16 cores, 80%, 45 ms wait and 5 ms compute: 16 x 0.8 x 10 = 128 threads. Cross-check: 128 / 0.05 s = 2,560 req/s x 5 ms = 12.8 cores = 80%.

Use the smaller of what CPU allows and what the downstream (database connections) tolerates.

**Java `ThreadPoolExecutor` trap**: threads grow beyond `corePoolSize` only when the queue is *full*. With an unbounded queue, `maximumPoolSize` never applies. `Executors.newFixedThreadPool` has an unbounded queue. Build it explicitly:

```java
new ThreadPoolExecutor(64, 64, 30, SECONDS,
    new ArrayBlockingQueue<>(128),                 // 128/2,000 rps = 64 ms of waiting at most
    namedFactory("pricing"), new ThreadPoolExecutor.AbortPolicy());
```

## Memory models: why "it works on my machine"

Compilers and CPUs reorder. Without synchronisation, a write in one thread may never be seen, or be seen out of order, in another. You need a **happens-before** edge: unlock→lock, volatile/atomic store→load, channel send→receive, thread start and join.

- x86 is strongly ordered, ARM is not. Racy code that passed for years on x86 can fail after moving to ARM servers.
- `volatile` in Java gives visibility, not atomicity: `count++` is still three steps. In C and C++ `volatile` is not a threading tool at all.
- In C, C++ and Go a data race can corrupt memory, not merely give a stale value.

**False sharing**: two counters on one 64-byte cache line ping-pong between cores although the threads share nothing logically. Pad or use per-core counters (`LongAdder`). Detect with `perf c2c`.

**CAS and ABA**: compare-and-swap can succeed when a value went A→B→A. Use version tags or hazard pointers. Lock-free means the *system* progresses, not that it is faster; under heavy contention retries burn CPU.

## Failure modes

| Failure | Symptom | Diagnose | Fix |
|---|---|---|---|
| Deadlock | Throughput zero, CPU idle | Thread dump shows a cycle | Global lock order, `tryLock` with timeout, no callbacks under a lock |
| Pool-induced deadlock | Tasks wait for subtasks in the same pool | All workers blocked in `get()` | Separate pools or compose without blocking |
| Livelock / retry storm | CPU busy, no progress | Repeated conflict counters | Random backoff |
| Starvation | Some requests never finish | Wait-time histogram tail | Fair locks or separate queues |
| Priority inversion | High-priority task waits on low | Lock holder is preempted | Priority inheritance, short sections |
| Race | Rare wrong totals | ThreadSanitizer, `go test -race`, jcstress | Confine, make immutable, or lock |
| Leak of goroutines or threads | Count and memory climb | `/debug/pprof/goroutine` | Context cancellation, buffered or closed channels |
| Event loop blocked | All endpoints slow together | Loop delay metric | Move CPU work off the loop |
| Lock convoy | Throughput falls as threads rise | Off-CPU flame graph | Shorten or shard the section |

Deadlock needs all four: mutual exclusion, hold-and-wait, no preemption, circular wait. Lock ordering breaks the last and is the easiest to enforce:

```python
first, second = sorted((a, b), key=lambda acct: acct.id)
with first.lock, second.lock:
    a.balance -= amt; b.balance += amt
```

## Decision order for shared state

1. Avoid sharing: partition by key or confine to one thread.
2. Share immutable data and swap a reference.
3. Use a proven concurrent structure (`ConcurrentHashMap.compute`, channels).
4. One lock with a small section and no I/O inside.
5. Sharded or read-write locks after profiling.
6. Hand-written lock-free code: almost never.

## Monitor

Active threads and pool utilisation, queue depth and **time in queue**, rejections, lock wait time, context switches, event-loop delay p99, goroutine/thread count, deadline-exceeded count.

## Level 5

Herlihy and Shavit, *The Art of Multiprocessor Programming*; Goetz, *Java Concurrency in Practice*; Lamport, *Time, Clocks, and the Ordering of Events*; McKenney's free *Is Parallel Programming Hard*; the Java, C++ and Go memory model documents. Model tricky protocols in TLA+ and test with deterministic simulation. Reading real code: `java.util.concurrent` (AQS), Go's `runtime/proc.go`, the LMAX Disruptor paper.
