# Developer platforms: monorepos, CI/CD, automated repair

Tags: [V] opened and checked December 2026, [S] secondary, [R] recalled. Practices themselves belong to sd-engineering-practice and sd-cloud-devops.

## Pinterest: one line, 99% faster clones

Source: guide and secondary coverage of an October 2020 post [S] (original refused loading).

"Pinboard", their oldest and largest monorepo: 350,000 commits, 20 GB when cloned in full, 60,000 pulls each business day. The Jenkins checkout was already shallow (last 50 commits, no tags) yet took 40 minutes, because Git was fetching every ref, over 2,500 branches. Naming one ref cut it to 30 seconds. 40 minutes is 2,400 s, so 98.75% less.

```bash
# default refspec fetches the tip of every branch, each with its own history
git fetch --depth=50 --no-tags origin '+refs/heads/*:refs/remotes/origin/*'
# fetch only what the job builds
git fetch --depth=50 --no-tags origin '+refs/heads/master:refs/remotes/origin/master'
```

> Source note: 99% is the *clone* step, not the whole build. The guide's title says so; its closing sentence is looser.

Lesson: measure each stage before buying hardware. Check with `GIT_TRACE=1 GIT_CURL_VERBOSE=1` or the count of refs from `git ls-remote | wc -l`. The usual follow-ups are a local mirror or reference repository on the runner, and partial clone.

## TikTok: a 200,000-file frontend monorepo

Source: [Sparo announcement, 2024](https://developers.tiktok.com/blog/2024-sparo-faster-git-for-frontend-monorepos) [V]. Over 1,000 projects and 200,000 source files in TypeScript.

| Operation | Git | Sparo | Ratio |
|---|---|---|---|
| Clone | 23 min 16 s | 2 min 3 s | 11.3x |
| Checkout | 1 min 26 s | 30 s | 2.9x |
| Status | 7 s | 1 s | 7x |
| Commit | 15 s | 11 s | 1.4x |

> Source correction: the guide says cloning took 40 minutes. The announcement says 23 min 16 s. Timings depend on the network.

It wraps standard Git features:

```bash
git clone --filter=blob:none --sparse --single-branch <url>   # history yes, file contents on demand
git sparse-checkout set apps/shop packages/ui                 # only these folders on disk
git config core.fsmonitor true && git config core.untrackedcache true   # faster status
git maintenance start                                         # background repack, commit-graph
```

Sparo's addition is *profiles*: a team names its projects, and dependencies are worked out from the workspace graph. Plain sparse checkout makes people list folders by hand. `git blame` or `log -p` on a blobless clone fetches contents on demand, so it can be slow. For CI that is thrown away, use shallow; for a developer, use blobless.

**Choosing a monorepo** [R]: it gives atomic changes across projects, one version of each dependency and shared tooling. It needs affected-only builds, a remote cache, code owners and a merge queue. Without them, CI time grows with the company. Do not confuse monorepo with monolith; Uber runs thousands of services from monorepos.

Related: [scaling Git at Microsoft, talk](https://www.youtube.com/watch?v=g_MPGU_m01s), and [Google's distributed build, talk](https://www.youtube.com/watch?v=K8YuavUy6Qc).

## Meta: SapFix, automated repair

Source: guide [S]; paper "SapFix: Automated End-to-End Repair at Scale", ICSE 2019; [Meta's post](https://engineering.fb.com/2018/09/13/developer-tools/finding-and-fixing-software-bugs-automatically-with-sapfix-and-sapienz/).

```text
diff submitted → Sapienz picks and runs UI tests → crash found and located
  → candidates: template fix, mutation, full revert, partial revert
  → each candidate built and tested → one sent to a human reviewer (the diff's author)
```

Ninety-day pilot on six apps, each with tens of millions of lines: 165 candidate patches for 57 crashes, with a median of 69 minutes from detection to a fix awaiting approval. A secondary summary adds that 131 passed the tests and 55 crashes got a reported fix [S]. "Reported" is not "correct" or "merged".

**What to take**

- The hard part was the *test generator* and crash localisation. Repair without a trustworthy check produces plausible wrong patches.
- Scope was narrow: mostly null dereferences in freshly changed code, where the cause is in the diff.
- A person decides, and it is the person who knows the change.
- Reverting is an honest candidate, often the best one.

The same structure suits LLM-based repair today: reproduce, propose, verify with tests the proposer did not write, limit the diff, and require review. Measure accepted fixes that were not later reverted, not patches produced.

> Source correction: the guide describes Phabricator as a CI system. It is mainly a code review tool.

## Meta: XFaaS, functions as an internal platform

Source: [newsletter summary, October 2025](https://newsletter.systemdesign.one/p/serverless-architecture) [S], free part only; the primary is Meta's SOSP 2023 paper [R]. Load: 11.5 million function calls a second (about 1 trillion a day).

**Trigger**: teams built pre-sized infrastructure for bursty work such as notifications and thumbnails. **Goal**: little idle hardware *and* no cold starts, which normally trade against each other.

| Problem | Mechanism |
|---|---|
| Cold start | One worker pool per language ("namespace"), runtime always up; code and images are pushed to local SSDs beforehand. Any worker in the pool can run any function in that language |
| Code caches too large for that | Locality groups: functions often run together go to the same subset of workers |
| Every machine compiling the same code | A few workers run the JIT compiler and send the result to the rest |
| Functions overwhelm a backend | The backend signals overload; calls to it are cut, then raised slowly, as in TCP. Concurrency starts low so that caches can warm |
| Peaks | Limits per function, spreading over data centres, and low-priority calls wait for quiet hours |

The last row is the largest idea: many calls are not urgent. Record how long each may wait, and peak capacity shrinks without faster code. A plain job queue with priority and deadline gets much of this [R].

**Does not transfer** to running strangers' code. Functions share a worker as separate Linux processes, which suits one company's trusted code; public platforms need stronger isolation [R]. See sd-cloud-devops, `serverless-lambda.md`.

> Source notes: "144 servers idle for 10 minutes" is indeed one server-day (1,440 minutes). The 33,400 extra servers named next are not explained in the free part, so do not quote them. The claim that 81% of functions run at most once a minute matches a 2020 study of Microsoft Azure [R]; do not present it as evidence about Meta.

## Yelp: Seagull, 20 million tests a day

Source: [How Yelp Runs Millions of Tests Every Day, April 2017](https://engineeringblog.yelp.com/2017/04/how-yelp-runs-millions-of-tests-every-day.html) [V].

Yelp's main application was a monolith, and the whole suite ran before each deploy: nearly 100,000 tests, about 2 days in sequence. About 300 runs a day were started. Seagull brought one run to 30 minutes.

```text
build artifact + test list → S3
→ bin packer: past durations → 300+ bundles of about 10 minutes each
→ one scheduler per run (Mesos) → one executor per bundle: sandbox, Docker services, tests
→ results in Elasticsearch, logs in S3 → UI
```

- **Why ten-minute bundles**: 2 days is 2,880 minutes, and 2,880 / 10 = 288, which agrees with the 300+ reported. The longest bundle sets the floor. The other 20 minutes are build, image download, waiting and uneven packing (an inference; the post gives no breakdown).
- **Packing**: sort by past duration and fill greedily. If some tests must run together, solve a small linear programme that minimises the number of bundles.
- **Failure**: when a machine disappears, its scheduler reschedules the bundle or marks its tests as *not executed*. Keep that state separate from failed.
- **Cost**: the cluster moved between about 1,500 and 10,000 cores each day. Spot machines plus scaling on current and past use cut cost by about 80% against fixed on-demand capacity. Tests suit spot, because a lost bundle can simply run again.
- 2 million+ containers a day / 300 runs = about 6,700 per run, or some 20 per bundle. Service dependencies, not tests, make up much of the work.

> Source note: 300 runs of 100,000 tests would be 30 million, while the post says more than 20 million, so the round figures do not match exactly. It also gives the peak as 30-40 simultaneous runs in one place and per hour in another.

The post does not discuss flaky tests, or running only the tests a change affects. **Today** [R]: Mesos is retired; use the CI provider's test splitting by timing first, then affected-only selection. Build a scheduler only if neither is enough. The packing idea and spot capacity still apply.

## Uber tech stack: CI/CD

From a guide compiled out of Uber blogs [S], so dates are mixed.

| Stage | Tool | Purpose |
|---|---|---|
| Repository | Monorepos with Bazel | Hermetic, cached builds |
| Static checks | NullAway, NEAL, Piranha | Null safety, lint, removing old feature flags |
| Build | uBuild on Buildkite | Container images |
| Test | SLATE; Shadower; Ballast | Short-lived environments beside production; replayed traffic; load testing |
| Deploy | Spinnaker | Pipelines and rollout |
| Configuration | Flipr | Dynamic settings |
| Observe | uMetric, uMonitor, M3 | Metrics, alerts |
| Capacity | Peloton, Crane | Scheduling, multi-cloud infrastructure |

The guide lists Pyro, a probabilistic programming library, as the experiment platform; it is a separate open-source project from Uber's AI group [R].

Two ideas worth copying:

- **Piranha**: remove stale flags automatically. Each flag doubles the paths through code; ten flags give 1,024 combinations. Give each one an owner and an expiry date.
- **Test in production, isolated**: once there are thousands of services no staging copy is faithful, so route tagged requests to a new version beside production. This needs request context passed everywhere, and test data kept apart from real accounts.

Netflix's pipeline, with canary analysis, is in [netflix.md](netflix.md).

## Others

Titles only.

| Link | Note |
|---|---|
| eBay library releases: [web-scale-classics.md](web-scale-classics.md) | Workers pull, most-blocking item first |
| [Etsy: scaling infrastructure, talk](https://www.youtube.com/watch?v=LfqyhM1LeIU) | Etsy was known early for many deploys a day [R] |

## Checklist for slow delivery

| Symptom | Measure | First fix |
|---|---|---|
| Slow checkout | Refs, pack size, seconds per stage | One ref, shallow, cached mirror |
| Slow build | Cache hit rate, critical path | Remote cache, affected-only builds |
| Slow tests | Time per test, flake rate, longest bundle | Split by past duration (see Yelp); quarantine flakes |
| Merge conflicts, broken main | Failures after merge | Merge queue |
| Slow or risky deploys | Lead time, failure rate, recovery time | Smaller batches, canary, one-step rollback |
