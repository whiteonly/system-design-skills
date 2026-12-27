# CI/CD pipelines

## CI, continuous delivery, continuous deployment

- **Continuous integration**: everyone merges to trunk at least daily, and every merge is built and tested automatically. A CI server on long-lived branches is not CI.
- **Continuous delivery**: every green build *could* go to production; a person chooses when.
- **Continuous deployment**: every green build *does* go, unless a check stops it.

The purpose is small batches. If one change in 50 is bad, a release of 1 change fails 2% of the time and the culprit is obvious; a release of 50 fails 1 - 0.98^50 = 64% of the time, with 50 suspects.

## Pipeline stages

```
commit -> [pre-merge] lint, types, unit, affected build, secret scan      < 10 min
       -> merge queue: retest against latest trunk
       -> build ONCE: image + SBOM + signature, addressed by digest
       -> [post-merge] integration, contract, security scans               < 30 min
       -> deploy to staging -> smoke / few E2E
       -> production canary -> automated analysis -> progressive rollout
       -> verify SLOs -> done, or automatic rollback
```

**Branching decides what the pipeline can do** ([overview, August 2026](https://newsletter.systemdesign.one/p/how-does-a-ci-cd-pipeline-work), free part only):

| Model | Pipeline runs | Fits | Cost |
|---|---|---|---|
| Trunk-based: tiny branches or direct commits | On each change to trunk | Continuous delivery | Needs fast tests and flags to hide unfinished work |
| Feature branches | On the branch, and again after merging | Most teams, if branches live a day or two | Long-lived ones postpone integration and its conflicts |
| GitFlow: develop, release, hotfix branches | Different per branch type | Several supported versions at once: installed software, SDKs | Slow route to production; fixes must be merged back twice |

Rules:
1. **Build once, promote the same digest.** Rebuilding per environment means you never tested what you shipped.
2. **Fast checks first**, fail early, run in parallel.
3. **The pipeline is code**, in the repo, reviewed.
4. **Everything reaches production through it**, hotfixes included. A bypass path is used exactly when care is lowest.
5. **Deploy is separate from release.** Feature flags turn on behaviour; deploys move code. See [deployment-strategies.md](deployment-strategies.md).
6. **Rollback is a button, practised.**
7. **Name artifacts by identity.** Deploy by digest and tag with the commit SHA; make tags immutable in the registry, and never deploy `latest`, which means something else after every push. Semantic versions are for things with outside consumers (libraries, charts, APIs). For a service deployed ten times a day they add a decision and no information.
8. **A pipeline that never fails needs checking too.** Break something on purpose now and then: a failing assertion, a known-vulnerable package, a bad migration. A gate that lets it pass is decoration.


Minimal example with the security points that matter:

```yaml
name: ci
on: { pull_request: {}, push: { branches: [main] } }
permissions: { contents: read }
concurrency: { group: ci-${{ github.ref }}, cancel-in-progress: ${{ github.event_name == 'pull_request' }} }
jobs:
  test:
    runs-on: ubuntu-latest
    timeout-minutes: 15
    steps:
      - uses: actions/checkout@<full-commit-sha>
      - run: make test
  publish:
    if: github.ref == 'refs/heads/main'
    needs: test
    runs-on: ubuntu-latest
    permissions: { contents: read, id-token: write }     # OIDC: no stored cloud keys
    steps:
      - uses: actions/checkout@<full-commit-sha>
      - run: make image push sign
```

## Test strategy

Many unit tests, fewer integration and contract tests, very few end-to-end. E2E tests are slow, flaky and vague about the cause. Prefer contract tests between services, plus production canaries, over a full shared staging environment that is always broken by someone else.

**Flaky test arithmetic**: 5,000 tests, each failing falsely 1 time in 10,000. P(red build) = 1 - 0.9999^5000 = 39%. Engineers then learn to ignore red. Detect flakes by rerunning the same commit, quarantine automatically with an owner and a deadline, and track the rate. Retrying until green hides real races.

## Artifact and supply-chain security

CI holds production credentials and runs third-party code, so it is a top target.
- Short-lived OIDC credentials scoped to repo, branch and environment. No long-lived keys.
- Pin actions, plugins and images by digest. Tags have been hijacked in real attacks.
- Never run untrusted fork code with secrets (`pull_request_target` plus checkout of the PR head is the classic hole).
- Ephemeral runners, one job each. Separate runners for build and deploy.
- Lockfiles, a proxying registry, a cooling-off period for new dependency versions, provenance (SLSA), signature verification at admission.
- Secret scanning in three places with one engine: pre-commit hook, CI for people without the hook, and a periodic scan of all repos. Yelp's [detect-secrets (2018)](https://engineeringblog.yelp.com/2018/06/yelps-secret-detector.html) adds the step that makes adoption possible: a **baseline** of existing findings, so only new secrets block while old ones are cleaned up. It uses patterns plus an entropy test, so a weak password like `summer2024` passes unseen. A leaked secret must be **rotated**; deleting the commit is not enough.

Glossary for mixed audiences: [Agile, CI/CD, DevOps](https://www.synopsys.com/blogs/software-security/agile-cicd-devops-glossary/).

## Scaling CI

Pressure grows with the *square* of the organisation: more engineers make more commits, and each commit has more tests to run.

### Levers, in order of payback
1. **Do not run unaffected work.** Compute affected targets from the dependency graph. Requires a build system that knows the graph ([repos-builds.md](repos-builds.md)).
2. **Cache** by content: dependencies, layers, test results.
3. **Parallelise and shard** by recorded duration, not by file count. A job ends when its slowest shard does.
4. **Bigger machines.** 30 engineers waiting 10 minutes less, 4 times a day, is 20 hours a day.
5. **Autoscale runners.**
6. **Split** pre-merge from post-merge.

**Worked example: Dropbox's monorepo ([2019](https://dropbox.tech/infrastructure/continuous-integration-and-deployment-with-bazel)).** Affected-only testing raises three follow-up questions, and this post answers each:
- *What is the status of a test that did not run on this commit?* If the commit does not affect it, it inherits the result from the previous one.
- *Still too many runs?* Take the union of affected tests over a time window and run it once, on the last commit of the window. When something fails, bisect the window automatically to find the culprit. The window length trades machines for delay.
- *Must everything be green to deploy?* No. Each deployable package names its own release tests, so an unrelated failure does not block it. Dropbox tried to derive that list from dependencies and gave up: no rule both matched expectations and cut the work.

**Feedback is part of speed.** Betterment ([2018](https://www.betterment.com/resources/ci-cd-shortening-the-feedback-loop/)) first notified on every job change and drowned people. The rule that worked: report the *first* failure of a suite at once and stay silent on repeats, report success once, and name repo, branch, PR and failing job with direct links.

### Runner capacity
**Hosted or your own?** Provider-run machines need no care and come clean for each job, with limited choice of hardware and network. Run your own for GPUs or special hardware, private network access, large local caches or high volume; then patching, scaling and isolation are your work. Never attach your own runners to a public repository: a stranger's pull request would execute code inside your network.

Sharding gives less than its count suggests. 500 tests over 5 machines are five times faster only if the shards take equal time and set-up is free. With 10 minutes of tests, 1 minute of set-up per machine and a slowest shard 30% above average: 1 + 2 x 1.3 = 3.6 minutes instead of 11, a factor of 3.

Concurrency = arrival rate x duration. 400 jobs an hour x 0.25 h = 100 busy runners on average; at 75% target utilisation, 134. Scale on *queued jobs*, keep a small warm pool sized for the arrivals during VM boot (90 s x 400/3600 = 10), and never reuse a runner between trust levels. Spot instances suit CI well: jobs are short and retryable. Flexport describes [an autoscaling cluster that halved testing cost](https://flexport.engineering/how-flexport-halved-testing-costs-with-an-auto-scaling-ci-cd-cluster-8304297222f). 

macOS is the hard case, because it needs Apple hardware that you usually cannot autoscale, so peaks become queue time. Shopify ([2018](https://engineering.shopify.com/blogs/engineering/scaling-ios-ci-with-anka); about 60 iOS developers, 350 jobs an hour by day) replaced Mac Pros on a shared storage network, whose write limit had become the bottleneck and single point of failure, with many Mac Minis on local disks. What carries over to any VM-based runner fleet:
- One VM per host, cloned from a **suspended** image and deleted after the job. Suspended VMs resumed in under a second, against about a minute before.
- Layered images tagged by Git revision, so a small change reached all hosts in under 10 minutes and a new Xcode in about an hour.
- Git checkouts cached on the host, outside the disposable VM.
- Two independent sites; if one fails, builds go to the other.

Cloud Macs exist now (AWS EC2 Mac since late 2020, recalled), but with long minimum allocations, so the fixed-fleet reasoning still holds.

**Build environments as images.** Riot Games ran 3,300+ build jobs on a farm of physical and virtual machines ([part 1 of a series](https://engineering.riotgames.com/news/thinking-inside-container), undated in the copy read). Letting product teams define their build machines raised security and maintenance problems, until each team could own a Dockerfile for its build environment. In a first group of about 500 jobs, one VM carried 300+ jobs of four teams that had needed eight VMs, and engineers could reproduce the build locally. Limits they named: Windows and macOS builds did not fit. Only part 1 was read; parts 2-8 were not in the saved page.

### Merge queues
Two PRs each green on their own can break trunk together. A queue tests each change on top of those ahead of it.

- Serial with 30-minute CI: 48 merges a day at most.
- Batches of 8: up to 384 a day. If 2% of changes are bad, a batch fails 1 - 0.98^8 = 15% of the time and needs bisection.
- Speculative execution runs A, A+B, A+B+C in parallel; a failure throws away the later ones.
- Further: queue only conflicting targets together, using the build graph.

Uber's SubmitQueue paper (EuroSys 2019) is the deep treatment.

**You may not need a queue.** LinkedIn ([2020](https://engineering.linkedin.com/blog/2020/continuous-integration)) decided against one, although some repos take 300 commits a day. `git submit` hands the change to a job that validates it, rebases if trunk has moved, and pushes; whoever finishes first merges first, so nobody waits behind a slow change. Two changes that only break together are caught by the same tests run again after the merge. Their busiest repo saw about 5 such conflicts a year. Choose by that number: count how often trunk broke through *combined* changes last quarter. If rare, use validate-rebase-push plus fast (or automatic) revert. If frequent, or if a red trunk stops many people, pay for the queue.

Match checks to pace as well: LinkedIn's quiet repos (about 5 commits a day) run only lint and security checks before merging and build afterwards; busy ones run the full set both times.

### Facebook: from daily pushes to releasing from trunk
The web front end was pushed three times a day from a release branch, with 500-700 hand-requested cherry-picks daily plus a weekly cut that reached 10,000 changes. By 2016, with over 1,000 changes landing a day, the coordination no longer scaled. In April 2017 all web servers moved to code straight from master ([2017](https://code.fb.com/web/rapid-release-at-massive-scale/)):
- A batch of tens to hundreds of changes every few hours, to **employees, then 2%, then 100%** of production, with alerts that block the push and a stop button.
- Risky features sit behind flags, so the usual remedy is turning one off, not reverting.
- Hotfixes almost vanished: a fix just goes in the next batch.
- The migration itself was a canary: 50% of employees, then 0.1%, 1% and 10% of traffic over a year.

Mobile stayed on a weekly branch with daily builds for testers, because the app store controls delivery. The mobile teams grew 15-fold in the period, yet in the 2012-2016 data output per engineer and the count of critical issues stayed about flat.

### More case studies (not opened for this file)
- Netflix, [Towards true continuous integration](https://medium.com/netflix-techblog/towards-true-continuous-integration-distributed-repositories-and-dependencies-2a2e3108c051), with many repositories.
- [BuzzFeed](https://tech.buzzfeed.com/continuous-deployments-at-buzzfeed-d171f76c1ac4); Yahoo's [Screwdriver](https://yahooeng.tumblr.com/post/155765242061/open-sourcing-screwdriver-yahoos-continuous); [Brainly](https://medium.com/engineering-brainly/ci-cd-at-scale-fdfb0f49e031).

## Netflix delivery stack

A coherent toolchain, as the source describes it: Jira and Confluence for planning; mostly Java on the backend; Gradle with in-house plugins; services baked into **machine images (AMIs)**; chaos tooling as part of testing; **Spinnaker** for deployment with canaries; **Kayenta** for automated canary analysis; Atlas for metrics; PagerDuty for incidents.

What to take from it:
- *Baking* an image per release gives immutability without containers. (Netflix has since run a large container platform, Titus, as well, so do not read this as VM-only.)
- *Automated canary analysis* compares canary to a fresh **baseline** of the old version, not to the long-running fleet, which has warm caches and different heap age.
- *Regional* rollout order gives isolation; see [deployment-strategies.md](deployment-strategies.md).
- Copy the principles. The tools exist because of thousands of services.

## Failure modes

| Symptom | Cause | Fix |
|---|---|---|
| "Green in CI, fails in prod" | Config or data differences | Same digest, config validated in CI, canary |
| Trunk often red | Weak pre-merge checks, combined changes, slow revert | Fuller checks before merge; queue if combined changes are the cause; revert first, debug after |
| CI slowly rises to 45 min | Nobody owns the time | Budget (10 min p90), alert on regression |
| Deploy lock fights | Shared staging | Ephemeral environments per PR; smaller deploys |
| Friday freeze culture | Low confidence in rollback | Practise rollback, automate analysis |
| CI outage stops hotfixes | Single dependency | Documented, audited break-glass that uses the same artifacts |

Measure: p50 and p90 time to signal, queue wait, flake rate, trunk green %, lead time from merge to production, change fail rate. DORA definitions are in [sre-platform.md](sre-platform.md).

## Going deeper
- *Continuous Delivery* (Humble, Farley); Google's "Taming Google-Scale Continuous Testing" (ICSE-SEIP 2017).
- SLSA spec, in-toto, Sigstore docs.
- Open problems: predictive test selection, hermetic E2E, reviewing and gating machine-written changes at volume.
