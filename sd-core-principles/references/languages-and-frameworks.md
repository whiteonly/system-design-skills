# Languages, runtimes and frameworks

## How much the language matters

Compute it. If a request takes 60 ms, of which 50 ms is waiting for databases and 10 ms is app CPU, a runtime 5x faster makes it 52 ms. The user notices nothing; the *server bill* drops 5x. So language speed is mostly a cost, density and tail question, and a latency question only for CPU-heavy work.

Fleet arithmetic: 20,000 rps × 10 ms CPU ÷ 60% = 333 cores. At 2 ms: 67 cores. Compare the difference in yearly cost with the engineer-years of a rewrite.

"Compiled or interpreted" is a poor way to compare. A [computer science overview (2026)](https://newsletter.systemdesign.one/p/computer-science-101) sorts Python, JavaScript and Ruby as interpreted: source is read and executed directly. **Source correction:** the common engines first compile to bytecode, and V8 and Ruby's YJIT produce machine code while running. What matters in design is *when* the translation happens. Ahead of time (Go, Rust, C++): quick start, a build per platform. While running (JVM, V8): slow first seconds, then fast, so warm up before taking traffic. Details are in `sd-engineering-practice`.

## Choosing

Weigh, in this order: what the team can operate at 3 a.m.; library and SDK maturity for the domain; hiring; concurrency model against workload; CPU efficiency and tail; startup time and footprint.

| Workload | Good fits | Reason |
|---|---|---|
| CRUD product, small team | Rails, Django, Laravel, Spring Boot, ASP.NET Core, TypeScript | Delivery speed; the database is the limit |
| Network services, proxies, CLIs | Go, Rust | Cheap concurrency, static binaries |
| Large business systems | Java/Kotlin, C# | Tooling, profiling, throughput, stable libraries |
| Hard tail or tiny footprint | Rust, C++ | No GC pauses, layout control |
| ML and data work | Python over native kernels | Ecosystem; time is spent in native code |
| Many live connections with isolation | Elixir/Erlang | Lightweight processes, supervision |
| Short-lived functions | Go, Rust, Node, AOT-compiled JVM/.NET | Cold start |

Flip conditions: rewrite when a **profiled, isolated** component dominates cost or breaks the tail target and algorithmic fixes are exhausted. Rewrite that component, not the system. Limit an organisation to a few paved languages, since each needs libraries for auth, telemetry, deployment and security patching.

[TechEmpower benchmarks](https://www.techempower.com/benchmarks/) show framework overhead under highly tuned conditions. Use them to rule out an outlier, not to rank choices: your handler's queries will dwarf the framework.

## Blocking, non-blocking, sync, async

Two independent axes:

- **Blocking or not**: does the call hold the thread until ready?
- **Synchronous or not**: does the caller fetch the result itself, or is it notified on completion?

The practical difference shows when a call cannot finish at once. A **non-blocking** socket call returns an error (`EWOULDBLOCK`, on Windows `WSAEWOULDBLOCK`) and *nothing was started*: you must call again when the socket is ready. An **asynchronous** call returns "pending" (`WSA_IO_PENDING`) and the operation *is running*: the buffer now belongs to the kernel, so do not touch or free it until completion. Readiness tells you that you may try; completion tells you it is done. A Windows trap: opening a socket in overlapped mode is not enough, since a call without an overlapped structure still blocks ([MSDN note, 2009](https://blogs.msdn.microsoft.com/csliu/2009/08/27/io-concept-blockingnon-blocking-vs-syncasync/)).

| Model | Example | Notes |
|---|---|---|
| Blocking + sync | `read()` on a socket, thread per request | Simple stacks; threads cost ~1 MB reserved each and context switches |
| Non-blocking + readiness | epoll/kqueue with an event loop | One thread, many sockets; you still perform the copy |
| Completion-based | io_uring, Windows IOCP | Kernel finishes the operation, then tells you |
| User-space threads | Goroutines, Java virtual threads, Erlang processes | Write blocking code; the runtime parks cheaply |
| async/await | JS, Python, Rust, C# | Explicit suspension points; "coloured" functions |

Little's law tells you which matters: 5,000 rps × 0.2 s = 1,000 in flight. That is feasible on OS threads. At 50,000 in flight it is not, so use lightweight concurrency. Cheap concurrency removes the *thread* limit, and the next limit (DB connections, memory, downstream) then has nothing guarding it. **Add an explicit semaphore.** A thread pool forces you to choose a limit, perhaps a wrong one; an event loop lets you skip the choice and then fails abruptly.

## Runtime notes and traps

### Java and Kotlin
- Virtual threads (JDK 21) suit blocking I/O services; they do not speed CPU work. Do not pool them. Limit resources with semaphores.
- In JDK 21-23, blocking inside `synchronized` pinned the carrier thread and could stall an entire service; [Netflix's account](https://netflixtechblog.com/java-21-virtual-threads-dude-wheres-my-lock-3052540e231d) is the known case. JDK 24 (JEP 491) removed that cause; native calls still pin. (From memory, check the JEP.)
- `ThreadLocal` caches multiply with a million threads.
- DNS answers are cached inside the JVM, so a failover by DNS may go unnoticed; without a connect timeout, calls to the old address hang ([InfoQ, 2008](https://www.infoq.com/articles/scalability-worst-practices)). Set `networkaddress.cache.ttl` (for example 30-60 s) and both connect and read timeouts. **Source correction:** the article says entries live as long as the JVM. That held when a security manager was installed; otherwise OpenJDK has long used about 30 s. (From memory, check your version.)
- Startup: class data sharing, AOT caches, CRaC, or GraalVM native image (trades peak throughput and reflection ease).
- Kotlin: sealed classes with exhaustive `when` make illegal states unrepresentable. Coroutines on the wrong dispatcher block just as threads do. Cases: [Etsy sealed classes](https://www.etsy.com/sg-en/codeascraft/sealed-classes-opened-my-mind), [DoorDash functional Kotlin](https://doordash.engineering/2022/03/22/how-to-leverage-functional-programming-in-kotlin-to-write-better-cleaner-code/).

### Go
- Data races: captured variables, unsynchronised maps, slices sharing an array, `WaitGroup.Add` inside the goroutine. Run tests and a canary with `-race`. Since Go 1.22 loop variables are per iteration. Case: [Uber's race patterns](https://eng.uber.com/data-race-patterns-in-go/).
- Goroutine leaks: always give a goroutine an exit path (context). Watch the count. Go 1.26 has an experimental `goroutineleak` profile.
- `http.DefaultClient` has no timeout, and `MaxIdleConnsPerHost` defaults to 2, so busy clients keep reconnecting.
- Profile-guided optimisation: put a CPU profile at `default.pgo`; typically a few percent for free.
- Case: [Why Trivago chose Go](https://tech.trivago.com/2020/03/02/why-we-chose-go/).

```go
var sem = make(chan struct{}, 64)            // protects the dependency

func fetch(ctx context.Context, id string) (*Item, error) {
    ctx, cancel := context.WithTimeout(ctx, 200*time.Millisecond)
    defer cancel()
    select {
    case sem <- struct{}{}:
        defer func() { <-sem }()
    case <-ctx.Done():
        return nil, ctx.Err()                // waited too long: shed
    }
    return client.Get(ctx, id)
}
```

### Python
- The GIL lets one thread run bytecode at a time, so scale CPU work with processes or native code. Free-threaded builds are officially supported from 3.14, with roughly 5-10% single-thread cost, and need compatible extensions.
- `asyncio`: one blocking call (`requests`, heavy JSON, a sync DB driver) freezes every request on that loop. Turn on debug mode for slow callbacks; push work to an executor.
- Before a rewrite, move the few hottest functions to native code. Reddit did this for filters, Markdown rendering and memcached calls ([2013](http://highscalability.com/blog/2013/8/26/reddit-lessons-learned-from-mistakes-made-scaling-to-1-billi.html)).
- Workers: CPU-bound ≈ cores; I/O-bound use threads or async plus processes per core.
- Import side effects make start-up slow and behaviour fragile, the subject of [Instagram's strict modules](https://instagram-engineering.com/python-at-scale-strict-modules-c0bb9245c834). See also [Python at Netflix](https://netflixtechblog.com/python-at-netflix-bba45dae649e).

### Node.js and TypeScript
- One event loop per process: 20 ms of JSON parsing delays everyone. Use worker threads for CPU work, and stream large bodies.
- `fs`, `dns.lookup` and some crypto share a libuv pool of 4 threads by default (`UV_THREADPOOL_SIZE`). Slow DNS can stall file reads.
- Types vanish at run time, so validate at boundaries. Migrate gradually, strictness rising by directory: [Etsy's journey](https://codeascraft.com/2021/11/08/etsys-journey-to-typescript/).

### PHP, Ruby
- PHP's request-scoped memory makes leaks and shared-state bugs rare; cost is re-bootstrap per request, eased by OPcache or long-running workers. FPM children = memory ÷ RSS per child.
- [Slack's 2016 case for PHP](https://slack.engineering/taking-php-seriously-cf7a60065329) separates the language (which it calls poor) from the environment. Three environment properties outweighed the flaws: each request starts with clean state, so one bug seldom harms the next request; parallelism comes from separate requests that share nothing, not from locks; and edit-then-reload has no restart step. Use the same three questions on any runtime.
- **Outdated in that article:** it proposes HHVM and the typed dialect Hack as the upgrade path, citing 11.6x CPU efficiency at Facebook and 6x at Wikipedia over the PHP interpreter of the time, while Slack had only seen lower latency. HHVM later dropped PHP support, PHP 7 and 8 closed much of the gap, and static analysers add gradual types. PHP 8 also changed two of its examples: `123 == "123foo"` is now false and dividing by zero throws. (These updates are from memory.)
- Ruby: processes × threads (Puma). The global lock is released on I/O. YJIT is a cheap CPU win. Watch N+1 in ActiveRecord. Case: [Rails at GitLab](https://medium.com/gitlab-magazine/why-we-use-ruby-on-rails-to-build-gitlab-601dce4a7a38).

### .NET
- Thread pool starvation from sync-over-async (`.Result`, `.Wait()`): latency climbs, CPU idle, thread count creeps up slowly. Go async all the way.
- Reuse `HttpClient` through a factory; use source-generated JSON, `Span<T>`, pooled buffers. Case: [Agoda](https://medium.com/agoda-engineering/happy-asp-net-core-performance-optimization-4e21a383d299).

### Rust, C++, OCaml
- Rust gives predictable memory and compile-time race freedom; the price is build times and learning. Never block or hold a `std` mutex across `.await` in async code. Cases: [Figma](https://medium.com/figma-design/rust-in-production-at-figma-e10a0ec31929), [Discord](https://blog.discord.com/why-discord-is-switching-from-go-to-rust-a190bbca2b1f) (this address now lands on the blog's front page, so the article was not read).
- OCaml: strong types and fast compile; small ecosystem. Case: [Issuu practices](https://engineering.issuu.com/2018/12/10/our-current-ocaml-best-practices-part-2).

## Framework overhead worth checking

ORM: N+1, loading whole rows, change tracking on read-only queries. Middleware: count and time each one, since 20 layers at 0.2 ms is 4 ms. Logging: synchronous and unsampled. Serialisation: reflection-based. Default pool sizes and **absent default timeouts**.

## Rewriting safely

1. Profile proof plus Amdahl bound. 2. Interface frozen. 3. Shadow traffic with response comparison. 4. Shift by percent. 5. Old path removed by a date. Expect the gain to come partly from redesign, so ask whether the old language with the new design would do.

Choosing a stack as a company: [WeWork](https://engineering.wework.com/choosing-a-language-stack-cac3726928f6).

## Failure modes

| Symptom | Cause | Fix |
|---|---|---|
| All requests stall together, CPU one core | Event loop blocked | Find the sync call; offload |
| CPU idle, latency climbing, threads rising | Pool starvation | Async throughout, separate pools |
| Memory grows with traffic, never falls | Leaked goroutines or tasks | Deadlines, cancellation, count alert |
| Downstream collapses after async migration | Lost implicit limit | Semaphore, bulkhead |
| Rare corrupt data | Data race | Race detector, single ownership |

Monitor: event loop delay, pool queue length, task/goroutine/thread count, CPU per request by version, cold start time, GC share.

## Level 5

Runtime sources and design documents (Go scheduler, Project Loom, Tokio, V8 blog); Nystrom, "What Color is Your Function?"; Welsh et al., "SEDA"; von Behren et al., "Why Events Are a Bad Idea"; Pereira et al. on energy efficiency across languages (and its critiques).
