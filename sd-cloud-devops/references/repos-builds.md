# Repositories, build systems and dependency management

## Monorepo versus many repos

The real question is **when dependency conflicts are paid for**. A monorepo pays at commit time, by the person making the change. Many repos pay later, at upgrade time, by each consumer.

| | Monorepo | Many repos (polyrepo) |
|---|---|---|
| Cross-cutting change | One atomic commit | N PRs, versions, a long tail of laggards |
| Internal dependencies | Head of trunk; one version | Published versions; teams upgrade on their schedule |
| Third-party versions | Usually one per library for all | Each repo its own; diamond conflicts at integration |
| Ownership | OWNERS / CODEOWNERS by directory | Repo permissions |
| Read access control | Weak in Git: whole repo or nothing | Natural |
| Tooling needed | Graph-aware builds, remote cache, merge queue, VCS tuning | Templates, version bots, search across repos, artifact registry |
| Fails by | Slow CI and slow Git when tooling is neglected | Drift, duplicated code, unpatched services |

Google, Meta and Uber are known for large monorepos; Amazon and Netflix for many repos. LinkedIn had over 10,000 codebases in [2018](https://engineering.linkedin.com/blog/2018/09/managing-software-dependency-at-scale), and Spotify keeps backend code in thousands of repos but its mobile and desktop clients in monorepos ([2023](https://engineering.atspotify.com/2023/5/fleet-management-at-spotify-part-3-fleet-wide-refactoring)), so one company may sensibly do both. Both work at scale **because each invested in tools for its side**. Google's [single-repository paper](https://cacm.acm.org/magazines/2016/7/204032-why-google-stores-billions-of-lines-of-code-in-a-single-repository/fulltext) is explicit about that investment and about trunk-based development.

Decision:
- Up to about 50 engineers with shared code: **monorepo**. Ordinary Git handles it and coordination is cheapest.
- Strong isolation (contractors, regulated code, open-source parts, acquisitions): separate repos.
- Many languages and teams and nobody to own build tooling: many repos with generated templates.
- Middle path: one repo per domain (5-20 repos), not per service.

A monorepo is not a monolith: services in one repo still deploy independently. And one repo per service does not decouple services that must release together.

> **Source correction.** "Everyone upgrades at once" in a monorepo is a *policy* (one-version rule), not a property of the repo. Workspace tools (pnpm, Nx, Cargo) allow several versions, at the cost of diamond conflicts returning.

## Scaling Git

Git clones all history and compares the whole working tree, so cost grows with files, history and refs.

| Pain | Remedy |
|---|---|
| Slow clone | Partial clone `--filter=blob:none`; shallow clone only for throwaway CI |
| Huge working tree | `git sparse-checkout set services/checkout` |
| Slow `status` | fsmonitor and untracked cache |
| Slow log / merge-base | commit-graph, `git maintenance start` |
| Large binaries | Git LFS or an artifact store |
| CI clone load on the server | Local mirrors, reference clones, bundle URIs |

`scalar clone` applies most of these.

**Case: Windows on Git (2017).** About 3.5 million files, 300 GB, 4,000 engineers and 1,760 official builds a day, previously split over 40+ depots; submodules had been tried and failed. GVFS, a filesystem driver, fetched file contents on first use:

| Operation | Plain Git | With GVFS ([InfoQ](https://www.infoq.com/news/2017/02/GVFS)) |
|---|---|---|
| Clone | 12+ hours | A few minutes |
| Checkout | 2-3 hours | 30 s |
| Status | 10 minutes | 4-5 s |

Lessons from the [rollout report](https://blogs.msdn.microsoft.com/bharry/2017/05/24/the-largest-git-repo-on-the-planet/), which outlive the tool:
- **Make cost follow the files you changed, not the files you have ever opened.** The first version scaled with files *read*, and it slowed week by week as engineers wandered through the tree. Scaling with files *modified* made `status` almost 5 times faster. Sparse checkouts decay the same way if people keep adding directories.
- **Put a cache near each office and in front of build machines.** From North Carolina a clone took almost 25 minutes, and 70 s through a local proxy.
- **Migrate in waves.** 2,000 engineers over one weekend, then groups of about 1,000 and 300-400, comparing check-ins across old and new systems to see that work continued.
- The price is offline work, and a slower first build.

The filesystem driver was a Windows-only step. Its ideas moved into Git as partial clone and sparse checkout, so start there.

Server side: a Git host must replicate repositories. GitHub's [DGit](https://githubengineering.com/introducing-dgit/) (later Spokes) replicates at the Git level across servers instead of using block-level disk replication, so replicas also serve reads. Palantir's [Stemma](https://medium.com/@palantir/stemma-distributed-git-server-70afbca0fc29) is another distributed server design. For newcomers, the [illustrated DVCS intro](https://betterexplained.com/articles/intro-to-distributed-version-control-illustrated/) (2007, Mercurial commands) explains why every clone is a full repository; it also warns that colleagues' clones are not a backup, so back up the central one.

## Build systems

### Why Bazel-style builds are fast
The build is a graph of **actions**. Each action declares its inputs, command, and outputs. If declarations are complete (hermetic), then:

`action key = hash(input digests + command + env + toolchain)`

and an identical key can reuse a result from *anyone's* earlier run (**remote cache**) or execute elsewhere (**remote execution**). Tests are actions as well, so unaffected tests are cached passes.

`make` uses timestamps and undeclared inputs, which is why `make clean` exists.

| Tool | Granularity | Fits | Cost |
|---|---|---|---|
| Bazel, Buck2, Pants | Target, sandboxed | Large, multi-language monorepos | A dedicated team; BUILD files; IDE friction |
| Nx, Turborepo | Package | JavaScript/TypeScript workspaces | Weaker hermeticity; undeclared env gives false hits |
| Gradle, Maven | Task / module | JVM; Gradle has build cache | Hermetic only by discipline |
| Nix | Package / environment | Reproducible toolchains | Steep learning curve |
| Lerna (now with Nx) | Package | Publishing JS packages | |
| CMake, npm scripts | Project | Single projects | No cross-project cache |

Adopt Bazel when full builds exceed about 30 minutes, several languages share code, and you can fund 2+ people. Below that, language-native caching plus affected-only CI is better value. See Airbnb's [Adopting Bazel for Web](https://medium.com/airbnb-engineering/adopting-bazel-for-web-at-scale-a784b2dbe325); how Dropbox drives test selection from the Bazel graph is in [ci-cd.md](ci-cd.md).

Cache value: 2,000 CI actions averaging 6 s of CPU, 92% hit rate. Work falls from 12,000 s to 160 x 6 = 960 s plus fetches. A drop to 80% makes it 2,400 s, 2.5 times as much, so **alert on hit rate**, not only on duration.

Cache failure modes:
- *Low hit rate*: timestamps, absolute paths, host env or git SHA in inputs. Compare execution logs from two machines.
- *Wrong hits*: undeclared inputs. Enforce the sandbox, block network in actions.
- *Poisoning*: laptops with write access. Only trusted CI writes; others read.
- *One hot target*: everything depends on `//common`. Split it; watch the rebuild fan-out.

## Amazon Brazil and version sets

Brazil shows that many repos can be made consistent by a **central dependency model** instead of a central repo.

- Each package has its own repository and a small config naming the interface version, dependencies and build tool.
- A **version set** is a closed, tested list of exact package versions that a service builds against, comparable to a lockfile shared by a whole dependency graph. Bringing in a new dependency version is a merge into the version set, which rebuilds what depends on it and exposes conflicts before release.
- A shared "live" set acts as the public source from which teams take updates when they choose.
- Local builds resolve the graph from the version set and call language-native tools. The central package builder does the same for each platform, recording the build so it can be repeated.
- Its output feeds the deployment pipeline (internally Apollo and Pipelines), so a deployed environment maps to an exact set of versions.

Trade-off: teams move independently, but consumers lag. Someone must run campaigns to pull security fixes through. Outside Amazon, approximate it with: internal registry + lockfiles or a BOM/platform package + Renovate + enforced build templates.

## Dependency management at scale

- **Diamond**: A needs C v1, B needs C v2. npm nests both; Maven picks nearest; Go picks the minimum satisfying version; Python and static C++ must agree. Avoid by keeping shared libraries tiny and never breaking an API without a new major import path.
- **SemVer is a promise, not a proof**: any observable behaviour is depended upon by someone (Hyrum's law). Test consumers before releasing a library.
- **BOM / platform package**: publish a tested set of versions that teams import as one unit.
- **Automated upgrades** in small steps, auto-merged when tests pass. Ten small upgrades are safer than one annual jump.
- **Campaigns**: codemod, open PRs everywhere, auto-merge if green, track the tail.
- **Emergency patch drill** (Log4Shell type): can you list every service with library X at version < Y within an hour? That needs SBOMs linked to *deployed* artifacts.

### Changing thousands of repos: Spotify
The [2023 account](https://engineering.atspotify.com/2023/5/fleet-management-at-spotify-part-3-fleet-wide-refactoring) is the best public recipe. The principle: a library team's release is finished when every consumer runs it, not when it is announced.

1. **One BOM** for backend services, compatibility-tested on each change. 96% of production services used it, and 80% ran a BOM under seven days old.
2. **A change is a container image** run against each repo as a Kubernetes Job, which then opens the PR. Any tool fits, from `sed` to AST rewriting. A dry run shows the diffs, and a second tool runs every target repo's tests before anyone receives a PR.
3. **Auto-merge when tests pass, opt-out not opt-in**, in the owners' working hours only, at a limited rate. Opting out needs a written reason and ideally an expiry date; about 50 of thousands of repos do. Weak tests become the owner's visible problem.
4. **Watch after merging.** Failed deploys and pipeline runs are matched to automated merges. Risky changes go through cohorts, least critical first, and the next cohort waits for enough successes. Batch jobs need this most: they may run once a day and can corrupt data without failing.

Result: a framework release reached 70% of services in under 7 days, from about 200. In 2022 the tool opened 270,000 PRs, 77% auto-merged. When Log4j broke in 2021, 80% of backend services were patched within 9 hours. It does not transfer without good tests and a standard stack, and at that time it did not serve monorepos well.

### A queryable dependency graph: LinkedIn
Build tools answer "what does this module use?". Operations needs the reverse: who uses this library, which version ended up in the deployed artifact, what must be retested. LinkedIn's [2018 service](https://engineering.linkedin.com/blog/2018/09/managing-software-dependency-at-scale) stores the graph for 10,000+ products: 1.3 billion nodes, 4.8 billion edges, 5 TB, up to a million queries a day. Design points:
- Record the graph **as the native tool resolved it** (Gradle, Yarn, CocoaPods), per module and per configuration. Their first version stored unresolved, product-level data and raised false alarms: imaginary cycles, end-of-life warnings for libraries that never shipped. False circular-dependency errors fell 60%.
- Separate build, test and runtime dependencies.
- A published version's graph never changes, so **precompute the graph and its reverse and store them as documents**. A graph database was their first choice and did not hold the scale; live edge traversal was not needed.
- Import on the publish event, plus a scheduled rescan for missed events.

Measure: time to patch p90, percentage of services on supported versions, clone and build p90, cache hit rate.

## Going deeper
- "Build Systems à la Carte" (ICFP 2018) classifies build systems by scheduler and rebuilder.
- *Software Engineering at Google*, chapters on version control, build systems and dependency management.
- Bazel docs on hermeticity; `--execution_log_compact_file` for cache debugging. Meta's Sapling and Google's Piper/CitC for VCS beyond Git.
