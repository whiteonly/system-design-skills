---
name: sd-engineering-practice
description: "Engineering foundations and team practice: Linux and OS internals, threads, garbage collection, data structures, OOP, UML, Git, code review, web performance, SEO, i18n, mobile release, career growth, scaling teams. Use for 'server at 100% CPU', 'container keeps getting OOM killed', 'merge or rebase', 'page loads slowly', 'support more languages', 'app store release', 'how big should my thread pool be', 'how do I reach senior', 'we doubled the team and got slower'. For CI/CD or cloud use sd-cloud-devops; for service-level patterns use sd-architecture-microservices."
---

# Engineering practice

Everything that decides whether a design works once people build and run it: the machine, the runtime, the code, the client, the release and the team.

## How to work a problem here

1. **Classify it.** The scope is wide, and most bad answers come from solving the wrong layer.

   | The user describes | Layer | Start with |
   |---|---|---|
   | A slow or dying process | OS or runtime | Evidence before theory |
   | A choice of structure, language or paradigm | Code | Dominant operation and team skill |
   | A slow or invisible web page | Client | Field data at p75 |
   | A launch in new countries or stores | Product platform | Which of language, money, time, law apply |
   | Slow delivery, conflict, repeated incidents | Organisation | Where work waits |

2. **Get the facts that change the answer.** Versions (kernel, JDK, browser), limits (container CPU and memory), workload shape (I/O or CPU bound, request rate, data size), team size, what changed recently. If the user cannot answer now, state an assumption and continue.
3. **Find the constraint, with a number.** Little's law for pools and work in progress, bytes per entry for memory, round trips for page load, n(n-1)/2 for coordination. One calculation usually ends the debate.
4. **Recommend one option**, say why, and name the condition that would reverse it.
5. **Give the check.** The command, metric or experiment that shows it worked, and what failure would look like.
6. **During a live incident, reverse the order**: mitigate, capture evidence, then explain.

## Decision guide

### Machine and runtime

| Situation | Recommendation | Flips when |
|---|---|---|
| Many connections, mostly waiting | Event loop, goroutines or virtual threads | CPU work per request is large: add a pool of about one thread per core |
| CPU-bound work | Threads ≈ cores | Python with the GIL: processes or native code |
| p99 spikes in containers, average CPU fine | Check CPU quota throttling, then GC | Neither appears: look at lock waits and downstream |
| Exit code 137 | Compare memory limit with heap *plus* native memory | Host-level OOM: another process is the cause |
| JVM collector | G1 | Pause-sensitive or very large heap: ZGC. Batch: Parallel |
| Local IPC | Unix domain socket | Copying proven dominant: shared-memory ring |
| Shared mutable state | Partition, or immutable snapshot | Simple small section: one mutex |
| Queue or pool | Bounded, with a stated rejection policy | Never unbounded |

### Code and repository

| Situation | Recommendation | Flips when |
|---|---|---|
| Update a private branch | Rebase | Others use it: merge |
| Undo on main | `revert` | Leaked secret: rotate first |
| Branching | Trunk-based, short branches, flags | Several supported releases: release branches |
| Reuse | Composition | True substitutability: inheritance |
| Next change depends on one still in review | Stack small changes, land bottom up | Independent work: separate PRs from main |
| Third similar piece of code | Extract | Different reasons to change: keep apart |
| Huge set membership or distinct count | Bloom filter, HyperLogLog | Exact answer required |
| Architecture picture | C4 container + one sequence diagram, in Mermaid | Exploring: whiteboard |

### Client and markets

| Situation | Recommendation | Flips when |
|---|---|---|
| Public content site | Static or cached SSR | Behind login: client rendering is fine |
| Poor LCP | Fix TTFB and the LCP image first | FCP is late too: blocking CSS/JS |
| Poor INP | Ship and run less JavaScript | One heavy handler: split it or use a worker |
| Server data in the client | Query cache with key and stale time, not a global store | Theme, session: small store |
| Past timestamps | UTC | Future local event: local time + IANA zone |
| Money | Integer minor units + ISO code | Never floats |
| Mobile change with risk | Server flag, staged rollout | No flag possible: longer beta, smaller stages |

### Organisation

| Situation | Recommendation | Flips when |
|---|---|---|
| Delivery slows as headcount grows | Redraw team boundaries, cut work in progress | Single obvious skill gap: hire |
| Old and new system both alive | Fund the finish or stop the migration | |
| Teams swamped by platform upgrades | One prioritised migration map, owner per migration, automated PRs | Security deadline: hard block |
| Another team must do unplanned work | Agree impact, priority, dates; decider sits with the code's owner | Cannot agree: escalate with the data |
| Reviews take days | Under ~200-400 lines, one concept, first response in ~4 working hours, severity labels | One expert gate: spread ownership |
| Cross-team decision stuck | One named decider, deadline, short doc | Reversible: nearest person decides today |
| Under ~50 engineers wants a big-tech stack | Managed services and a monolith | Proven scaling or isolation need |

## Reference map

Read only what the question needs.

| File | Read it for |
|---|---|
| `references/linux-os.md` | Processes, threads, scheduling, CPU quotas, virtual memory, paging, IPC, signals, I/O models, packet path, byte order, boot, file system, permissions, server roles |
| `references/linux-troubleshooting.md` | A live machine: first-minute commands, 100% CPU causes, memory, disk, sockets, profiling |
| `references/concurrency.md` | Concurrency models, six threading patterns, pool sizing, memory models, deadlock and race diagnosis |
| `references/runtimes-and-gc.md` | How C++, Java, Python, JS and WebAssembly run; JIT warm-up; GC choice and tuning; picking a language; history; energy |
| `references/data-structures-algorithms.md` | Structure choice, Java collections, Bloom/HLL/count-min sizing, library sorting (Timsort), algorithms behind systems |
| `references/code-design.md` | Paradigms, OOP, SOLID, coding principles, patterns, refactoring |
| `references/diagrams.md` | Which diagram, UML notation, C4, Mermaid, PlantUML, Diagrams, JSON viewing |
| `references/git-and-code-review.md` | Git internals, commands and traps, merge/rebase, stacked changes, recovery, monorepo scale, SemVer, review practice, CODEOWNERS |
| `references/frontend-and-seo.md` | Browser rendering, CSS, Core Web Vitals, optimisation order, SSR/SSG/CSR, client state and storage, offline/PWA, accessibility, SEO |
| `references/internationalization.md` | Locales, translation, layout, Unicode, time zones, currency, legal entities |
| `references/mobile-release.md` | Store process, staged rollout, version gates, crash response |
| `references/shipping-testing-tools.md` | Delivery process by company size, DevOps/NoOps, API test types, dev and AI tools, adopting and publishing open source, standards |
| `references/engineering-organisation.md` | Team design, levels, hiring, decisions, agile, metrics, ownership, migrations, incidents, leadership |
| `references/career-growth.md` | Junior to senior and beyond, full-stack roadmap, books, coaching |
| `references/sources.md` | All source links; search by company or topic |

Common pairs: high CPU → troubleshooting, then runtimes or concurrency. New market → internationalization, then frontend (hreflang) and mobile. Slow delivery → organisation, then git-and-code-review and shipping.

## Going deeper

There is no fixed end to depth here. Move one level at a time and offer the next.

| Level | Content | Where |
|---|---|---|
| 1 Concept | What it is, when it matters | Opening tables of each file |
| 2 Mechanism | How it works inside | Body: page tables, tri-colour marking idea, Git objects, render pipeline |
| 3 Implementation | Config, code, sizing | Code blocks and worked numbers |
| 4 Production | Failure, diagnosis, monitoring | Failure-mode tables and Monitor sections |
| 5 Frontier | Papers, source, open problems | "Level 5" at the end of each file |

Past what the files hold:
- **Go to primary sources**: man pages and kernel docs, JEPs, Go and V8 docs, WHATWG/IETF/ECMA/Unicode specs, store policy pages. For company practice, find the link in `references/sources.md` and open it.
- **Say what you verified and what you recall.** Defaults, limits, fees and store rules change; recheck them and name the version.
- **Prefer an experiment.** Most claims here can be tested in minutes with `perf`, a heap dump, a small benchmark, or a week of the team's own lead-time data.
- **Do not turn a company's blog title into a claim** about what it did. Cases in `engineering-organisation.md`, `git-and-code-review.md` and `code-design.md` that give details and a year were read; bare links were not. Nearly all are companies describing themselves without before/after data, so offer them as options, not proof.

## Common mistakes

- Reading `wa` or load average as CPU use, or low free memory as a shortage.
- Sizing a pool from core count while the database allows 50 connections in total.
- Heap set equal to the container limit, leaving nothing for stacks and native memory.
- Restarting before taking a thread dump or profile, then having nothing to explain the incident.
- Blaming the language when the time goes to I/O.
- Quoting big-O while ignoring cache misses and per-entry overhead.
- Treating a clean merge as a tested merge.
- Squash-merging the bottom of a stack, then merging the next layer without `rebase --onto`.
- Lazy-loading the hero image; judging speed by a Lighthouse score alone.
- "Store everything in UTC" applied to future appointments and birthdays.
- Shipping mobile version 1 without a forced-update path.
- Reorganising to fix a problem caused by unclear priorities.
- Starting a migration with no date for switching off the old system.
- Using delivery metrics to rank individuals.

## Related skills

- **sd-core-principles**: latency, throughput, scaling laws, estimation.
- **sd-architecture-microservices**: service boundaries, DDD, service-level patterns.
- **sd-cloud-devops**: CI/CD, containers, Kubernetes, deployment strategies, cost.
- **sd-observability**, **sd-reliability**: metrics, alerting, SLOs, resilience, chaos.
- **sd-networking**, **sd-traffic-management**, **sd-caching**: protocols, proxies, CDN.
- **sd-api-design**: API versioning and contracts.
- **sd-databases**, **sd-data-scaling**, **sd-storage**: storage engines, live data migration.
- **sd-consistency-transactions**: locks and agreement across machines.
- **sd-security-identity**: authentication, secrets, threat modelling.
- **sd-payments-fintech**: ledgers, currency settlement.
- **sd-search-geo-bigdata**, **sd-ml-systems**: search analysers, geo indexes, models.
- **sd-interview**, **sd-case-studies**: interview technique, whole-system examples.
- **system-design**: the router, when unsure.
