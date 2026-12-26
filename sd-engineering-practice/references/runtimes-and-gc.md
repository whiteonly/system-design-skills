# Language runtimes, garbage collection and choosing a language

Contents: How code executes · JVM warm-up · JavaScript engine and event loop · WebAssembly · Memory management strategies · GC by language · Tuning · Choosing a language · Language history

## How C++, Java and Python code executes

| Path | Examples | Start-up | Peak speed | Ships as |
|---|---|---|---|---|
| Ahead-of-time to machine code | C, C++, Rust, Go, Swift | Fast | High, immediate | Binary per CPU and OS |
| Bytecode then JIT | Java, C#, Kotlin | Slow, warms up | High, can use runtime profiles | Portable bytecode |
| Bytecode then interpreter | CPython, Ruby (YJIT optional) | Medium | Low for pure-language loops | Source |
| Source to bytecode to JIT in one engine | JavaScript in V8 | Fast | High on stable types | Source |

**Source corrections**
- Python and JavaScript are compiled, to bytecode, before running. "Interpreted" describes an implementation, not a language: PyPy JITs Python, GraalVM compiles Java ahead of time.
- "Compiled is faster" holds for CPU-bound inner loops. In a service that spends 45 of 50 ms waiting for a database, a 5x faster language saves at most 4 ms of 50.
- Python data work is fast because the loops run in C, C++ or Rust (NumPy, Arrow, Polars).

## JIT warm-up in production

HotSpot interprets first, compiles warm methods with C1, then hot ones with C2 using collected profiles. Wrong assumptions trigger deoptimisation. Effects: a fresh pod is slow for seconds to minutes, CPU spikes while compiling, and a rolling deploy can raise p99 across the fleet.

Mitigate: send synthetic traffic before readiness, slow-start in the load balancer, give start-up CPU headroom (do not set the limit to steady-state use), AppCDS or the JDK 24+ AOT cache, CRaC checkpoint/restore, or GraalVM native image (instant start, lower peak in some cases, reflection needs configuration). .NET equivalents: tiered compilation, ReadyToRun, Native AOT.

Watch the code cache: when full, compilation stops and the service quietly slows.

## JavaScript engine and event loop

Language traits: dynamic types, functions as values, prototype-based objects (`class` is syntax over prototypes), automatic GC, standardised as ECMAScript. V8 pipeline: parse → Ignition bytecode → Sparkplug → Maglev → TurboFan. It assigns objects **hidden classes** and caches property lookups; objects created with fields in differing orders make call sites megamorphic and slow.

**Event loop**: one thread runs one task to completion, then drains *all* microtasks (promise callbacks), then in browsers may render.

```js
setTimeout(() => console.log('task'));
Promise.resolve().then(() => console.log('microtask'));
console.log('sync');              // sync, microtask, task
```

An endlessly self-queuing microtask starves timers and rendering.

Node.js specifics:
- Network I/O uses the OS readiness API. File I/O, `dns.lookup`, some crypto and zlib use the **libuv pool: 4 threads by default** (`UV_THREADPOOL_SIZE`). Four slow file reads can stall DNS lookups.
- Parsing a 50 MB JSON body blocks every request. Cap body size, stream, or use `worker_threads`.
- Scale with processes (`cluster`, or one process per pod). Watch `monitorEventLoopDelay` p99; above ~50-100 ms something is blocking.
- `await` in a `for` loop is sequential. `Promise.all` over 10,000 items is an outage; bound it (`p-limit`).

**TypeScript** adds compile-time types that are erased. It checks nothing at runtime, so validate data at the boundary (zod or JSON Schema). Its type system is deliberately unsound in places (`any`, casts).

Framework fit: React has the largest ecosystem and leaves choices to you; Vue is cohesive and approachable; Angular is opinionated and batteries-included, which helps many teams stay consistent; Svelte and Solid compile away much of the runtime.

## WebAssembly

A portable, sandboxed bytecode with structured control flow and linear memory, compiled by the browser or a standalone runtime (Wasmtime, WasmEdge).

- **Good**: existing C, C++ or Rust libraries in the browser (codecs, CAD, SQLite, Figma-like editors), predictable CPU speed, plug-in systems (Envoy filters, database UDFs), edge functions with sub-millisecond instance start.
- **Poor**: DOM-heavy UI (calls pass through JS), small functions where crossing and copying dominate, anything where a multi-MB download hurts.
- 32-bit linear memory caps at 4 GiB; 64-bit memory arrived with the Wasm 3.0 standard. Threads need `SharedArrayBuffer`, so the page must send `Cross-Origin-Opener-Policy: same-origin` and `Cross-Origin-Embedder-Policy: require-corp`. WASI and the component model are still moving: check support per runtime.

**Source correction**: JavaScript is JIT-compiled, not merely interpreted, so optimised JS often lands near Wasm. The gain is predictability and code reuse more than a guaranteed multiple. Benchmark your case.

## Memory management strategies

| Strategy | Languages | Cost | Failure |
|---|---|---|---|
| Manual | C, older C++ | Developer care | Use-after-free, double free, leak |
| Ownership / RAII | Rust, modern C++ | Compile-time discipline | Reference-counted cycles leak |
| Reference counting | CPython, Swift, Objective-C | Counter update on each reference change | Cycles; atomic updates contend |
| Tracing GC | Java, Go, C#, JS | Pauses, barriers, spare heap | Leaks through reachability |

**Tracing basics**: start from roots (stacks, globals), mark reachable objects, reclaim the rest. Work is proportional to **live** data, not garbage. The *generational hypothesis* says most objects die young, so a small young space is collected often. *Moving* collectors compact and give bump-pointer allocation. *Concurrent* collectors mark while the program runs and need barriers to track changed references.

You trade three things: throughput, pause time, memory footprint. Doubling heap headroom roughly halves collection frequency.

## GC by language

**Java**

| Collector | Aim | Use |
|---|---|---|
| Serial | Minimal overhead | Small containers; the JVM selects it below 2 CPUs or ~1.8 GB |
| Parallel | Throughput | Batch where pauses are acceptable |
| G1 (default from JDK 9) | Balance; pause *goal* 200 ms | Most services |
| ZGC | Sub-millisecond pauses, terabyte heaps | Latency-critical; generational since JDK 21 |
| Shenandoah | Low pauses | Similar, in many OpenJDK builds |

**Source correction**: the source lists CMS as an option. It was deprecated in JDK 9 and removed in JDK 14. Use G1 or ZGC.

**Go**: concurrent, non-moving, non-generational mark-sweep, pauses usually well under 1 ms. The bill is CPU and *mark assist*: allocating goroutines are drafted into marking when allocation outruns the collector, which shows as latency. The newer Green Tea marker (experiment in 1.25, default since 1.26) improves locality.

**Python**: reference counts free most objects at once; a cyclic collector handles loops. Pre-fork servers lose copy-on-write sharing because counts live inside objects; `gc.freeze()` before forking helps.

**JavaScript (V8)**: copying scavenger for the young space, mostly concurrent mark-compact for old. The old-space limit may be below container memory; set `--max-old-space-size` to about 75% of the limit.

**.NET**: generations 0/1/2 plus a large-object heap for objects of 85,000 bytes or more. Server GC uses a heap per core, costing memory in small containers.

## GC tuning

1. **Turn on logs**: `-Xlog:gc*:file=gc.log`, `GODEBUG=gctrace=1`, `node --trace-gc`.
2. **Compute allocation rate and live set.** Allocation of 2 GB/s with an 8 GB eden means a young collection every 4 s. If the live set after full GC is 3 GB, start with a heap of roughly 3x: 9-10 GB.
3. **Reduce allocation** before touching flags: reuse buffers, avoid boxing, stream rather than materialise.
4. **Set heap correctly in containers.** The JVM defaults to 25% of container memory for the heap. Leave room for metaspace, stacks, code cache, direct buffers:

```bash
# 8 GiB container
java -XX:MaxRAMPercentage=70 -XX:+UseG1GC -XX:MaxGCPauseMillis=100 \
     -XX:+HeapDumpOnOutOfMemoryError -XX:+ExitOnOutOfMemoryError -jar app.jar
# Go: same container
GOMEMLIMIT=7GiB GOGC=100 ./app
```

Go's peak is about live x (1 + GOGC/100): 2 GB live gives 4 GB at GOGC=100. `GOMEMLIMIT` is soft; if the live set approaches it the collector runs nearly continuously (a death spiral instead of an OOM).

5. Above ~32 GB the JVM loses compressed 32-bit object pointers, so a 34 GB heap can hold *less* than a 31 GB one. ZGC does not use them at all.

| Symptom | Cause | Fix |
|---|---|---|
| Regular long pauses | Heap too small, or live set big | Size up, ZGC |
| `Humongous Allocation` in G1 | Objects ≥ half a region | Larger `G1HeapRegionSize`, chunk arrays |
| `To-space exhausted`, full GCs | Allocation outruns concurrent marking | Lower `InitiatingHeapOccupancyPercent`, more heap |
| Post-GC heap rising daily | Leak through caches, listeners, `ThreadLocal`, static maps | Heap dump, dominator tree |
| p99 spikes, pauses fine | Go mark assist, CPU throttling, or safepoint delay | Check each; `-Xlog:safepoint` |

Watch: pause p99, GC CPU share (over 5-10% needs a look), allocation rate, heap after GC, promotion rate.

## Choosing a language

Order the criteria: team skill and hiring, ecosystem for the domain, operational fit (cold start, memory), then raw speed. Each extra language multiplies build, security, library and on-call cost, so keep a short approved list with an owner for each.

| Need | Usual fit |
|---|---|
| Network services, tooling | Go |
| Large business systems, data platforms | Java, Kotlin, C# |
| ML and glue | Python with native kernels |
| Browser and full-stack teams | TypeScript |
| Memory-safe systems code, latency-critical paths | Rust |
| Existing engines, embedded, GPU, games | C++ |

### Where C++ persists
Embedded, game engines, operating system parts, databases, trading systems, browsers, network devices, scientific computing. The common thread is control over layout, allocation and hardware with no runtime pauses. The cost is memory unsafety; new code in these areas is increasingly Rust, particularly at untrusted-input boundaries. The Linux kernel itself is C with some Rust, not C++.

### Energy use of languages
The study usually cited is Pereira et al. (SLE 2017), 10 problems from the Computer Language Benchmarks Game. Relative energy from its summary table: C 1.00, Rust 1.03, Java 1.98, Go 3.23, JavaScript 4.45, TypeScript 21.5, Python 75.88.

Read with care. **Source correction**: the study covers 27 languages, not 28. TypeScript differing about 5x from the JavaScript it compiles to shows that it measures particular programs, not languages. Later work (van Kempen et al., *It's Not Easy Being Green*) attributes differences mostly to run time and core use. In a real system, utilisation, idle capacity and data movement dominate: consolidating servers from 10% to 40% utilisation usually beats a rewrite.

## A short history of programming languages

- **1940s-50s**: machine code (often on punched cards), then assembly. Fortran (1957) and Lisp (late 1950s), which brought garbage collection and recursion.
- **1970s**: C (1972, for Unix), Smalltalk (objects, messages, live tooling), SQL, ML (type inference).
- **1980s**: C++ and Objective-C bring objects to systems work; Erlang for telecom reliability.
- **1990s**: Python (1991), then Java, JavaScript, PHP and Ruby in 1995: productivity, portability, the web.
- **2000s**: C#, Scala, Go (2009): managed runtimes, then simple concurrency.
- **2010s on**: Rust, Kotlin, TypeScript, Swift, Zig: null safety, memory safety without GC, gradual types.

**Source correction**: punched cards are a medium, not a language generation; machine code is the first. Early Fortran had neither GC nor recursion. Go belongs to the C and CSP lineage rather than the Java family.

The pattern to use in arguments about languages: features move from research to mainstream in 20-30 years, and adoption follows platforms (Unix, browser, iOS, Android) more than elegance.

## Level 5

Jones, Hosking and Moss, *The Garbage Collection Handbook*; JEPs for G1, ZGC and Shenandoah; Go's *Guide to the Garbage Collector*; the V8 blog; Bacon et al., *A Unified Theory of Garbage Collection* (tracing and counting are duals). Open questions: GC on tiered memory, safe native interop, Python without the GIL.
