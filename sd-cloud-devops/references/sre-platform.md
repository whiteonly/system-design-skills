# DevOps, SRE, platform engineering and testing ownership

## DevOps, SRE and platform engineering

| | DevOps | SRE | Platform engineering |
|---|---|---|---|
| Is | A culture and set of practices | A role and method for running services | A product team whose users are engineers |
| Began | Around 2009, against the dev/ops handover | Google, early 2000s | Late 2010s, against cognitive overload from "you build it, you run it" |
| Main question | How do we ship quickly *and* safely? | How reliable should this be, and are we spending that budget well? | How does a team get to production without learning 30 tools? |
| Instruments | CI/CD, IaC, shared on-call | SLOs, error budgets, toil limits, postmortems | Internal platform, golden paths, self-service |
| Fails as | A renamed ops team | A ticket queue with pagers | A portal nobody asked for |

They answer different questions and coexist: DevOps is the goal, SRE one rigorous implementation of the operations side, platform engineering the way to scale both over many teams.

### What to set up, by size
- **Under ~20 engineers**: no separate team. Managed services, one pipeline, shared on-call.
- **20-100**: 2-4 people owning paved roads: service template, CI, observability defaults.
- **100+**: a platform team with a product manager and adoption goals, and SREs embedded or consulting for the most critical services.

## SRE mechanics

**Error budget** = 1 - SLO. For 99.9% over 30 days: 43,200 min x 0.001 = 43.2 minutes, or 0.1% of requests. A budget turns "is it safe to ship?" into a rule agreed in advance: budget left, ship; budget gone, reliability work takes priority. Without that agreed consequence an SLO is only a chart.

**Toil** is manual, repetitive, automatable work that scales with service size. Google's guideline caps it at 50% of an SRE's time. Automation case: a 15-minute task 20 times a week is 260 hours a year; spending 40 hours to remove it pays back in 8 weeks. Count the errors avoided too.

**Production readiness review** before taking a service: SLOs, dashboards, alerts that need action, runbooks, capacity plan, tested rollback and restore, dependency failure behaviour, owner.

**On-call health**: aim at no more than two incidents per shift, every page actionable, primary and secondary, time off after bad nights. Postmortems are blameless and have tracked actions with owners.

SLO design and burn-rate alerts: `sd-observability`. Disaster recovery: `sd-reliability`.

## Platform engineering

Treat it as a product: find the most common painful journey (usually "new service to production"), and make the **golden path** faster than doing it by hand.

A thin first platform:
1. A service template: repo, CI, Dockerfile, deployment, dashboards, alerts, all working at first commit.
2. A small abstraction over the deployment target, for example 20 lines instead of 300 of YAML:
```yaml
service: checkout
tier: critical
http: { port: 8080, public: true }
scale: { min: 6, max: 60, cpu: 60% }
needs:
  postgres: { size: medium }
  queue: { name: order-events }
```
3. A catalogue: who owns what, its dependencies, its runbook (Backstage or simpler).
4. Self-service for databases, secrets and environments, with guardrails in place of tickets.

Principles: optional but attractive (forced adoption hides bad design); **escape hatches**, so a team can drop one layer without leaving the platform; upgrades done *for* teams by automated PRs; the platform's own SLO, since its outage stops everybody.

**Who does the upgrade?** Spotify's answer ([2023](https://engineering.atspotify.com/2023/5/fleet-management-at-spotify-part-3-fleet-wide-refactoring)): the team that publishes a library updates all its users, through one shared tool. A small team owns the *tool*; 49 teams used it for their own changes within a year, so no central refactoring team became a bottleneck. Automatic merging was the default, with opt-out, and teams soon asked for more of it. The gate is test quality, which gave owners a reason to improve their tests. How it works: [repos-builds.md](repos-builds.md).

Measure: time to tenth PR for new hires, time from idea to running service, percentage of services on the path, ticket count per deploy, user satisfaction. Portal page views prove nothing.

Typical failures: building a portal before the automation behind it; a leaky abstraction that hides errors; a platform team with no on-call exposure; copying a hyperscaler's stack for 40 engineers.

## Measuring delivery

DORA metrics (names have shifted over the years; check dora.dev):

| Metric | Question | Strong performance |
|---|---|---|
| Deployment frequency | How often to production? | On demand, several a day |
| Change lead time | Commit to production | Under a day |
| Change fail rate | Share of deploys needing intervention | About 5% or less |
| Failed deployment recovery time | How fast is it fixed? | Under an hour |
| Rework rate (newer) | Share of unplanned fix deploys | Low |

The central finding of *Accelerate*: speed and stability go together, because small batches improve both. Use the metrics for a team against its own past. As targets between teams they are gamed at once (split deploys, relabel incidents).

## Developer to tester ratio

Why dedicated testers became rarer is an economic story about **the cost of a bug after release**:

| Era | Distribution | Dev:test (rough) | Logic |
|---|---|---|---|
| Late 1990s | Physical media, releases years apart | 1:1 | A shipped bug is nearly permanent, so certify before release |
| About 2009 | Web services, patches in weeks or days | 10:1 | Developers test and run their own services |
| 2015-2020 on | Continuous release | up to 100:1 | Test infrastructure replaces test staff; detection and rollback are cheap |

These ratios are the source author's round figures for a few large firms, not industry averages.

What must be true before copying it: fast rollback, canaries, good production telemetry, shared test frameworks, and developers with time to write tests. Remove testers without these and the users become the testers.

It does **not** transfer where bugs are still expensive: medical, automotive, aviation, payments core, firmware, app-store releases, games. There, dedicated verification stays, and regulators may demand independence.

Where testing specialists now add most: building test infrastructure, exploratory testing of new flows, performance and chaos, accessibility, and test strategy coaching. Pipeline design is in [ci-cd.md](ci-cd.md).

## Books

| Book | Read it for | When |
|---|---|---|
| *The Phoenix Project* | A novel that makes flow and bottlenecks obvious | Persuading managers |
| *The DevOps Handbook* | Practices by the "three ways": flow, feedback, learning | Planning a change programme |
| *Accelerate* | Evidence for which capabilities matter | Arguing priorities |
| *Continuous Delivery* | Deployment pipelines, database change, branch by abstraction | Building pipelines |
| *Site Reliability Engineering* + *Workbook* (free online) | SLOs, toil, on-call, release engineering | Running services. The Workbook is the more practical |
| *Effective DevOps* | Culture, collaboration, hiring | Team problems |
| *Team Topologies* | Platform and stream-aligned teams, cognitive load | Designing the organisation |
| *Release It!* | Stability patterns | Designing services |

## Going deeper
- DORA annual reports, reading the methodology section; CNCF Platforms white paper and maturity model.
- Google "Borg" and "Monarch" papers for the systems SRE grew up around.
- Open questions: measuring platform value, ownership and review of machine-generated changes, on-call for shared platforms.
