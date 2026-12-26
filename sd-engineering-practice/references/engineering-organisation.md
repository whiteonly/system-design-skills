# Scaling engineering organisations

Company cases with details below come from posts that were read in full, and carry the year they describe. A link that only names a topic was not opened: read it before quoting it.

Contents: Why structure is architecture · Team design · Growth stages · Levels · Hiring · Decisions · Agile · Metrics · Ownership · Migrations · Incidents · Leadership · Specialist teams · Failure modes

## Why structure is architecture

**Conway's law**: systems mirror the communication paths of the organisation that builds them. Draw the architecture you want, then shape teams to match (the "inverse Conway manoeuvre"). Splitting a monolith while three teams share one backlog yields a distributed monolith.

**Communication paths** grow as n(n-1)/2: 5 people 10, 10 people 45, 50 people 1,225. Hence small teams with narrow interfaces, and Brooks's law: people added to a late project make it later, since they consume the time of those who know it.

## Team design

Four types (Skelton and Pais, *Team Topologies*):

| Type | Purpose | Healthy sign |
|---|---|---|
| Stream-aligned | Owns a slice of customer value end to end | Ships without waiting for others |
| Platform | Reduces others' load through self-service | Adoption by choice |
| Enabling | Teaches, then leaves | Teams stop needing it |
| Complicated subsystem | Deep expertise (codec, pricing maths, ML ranking) | Small, stable interface |

Rules of thumb: 5-9 people; one team per service or a few services, never two teams on one; about 5-8 direct reports per manager who coaches closely, more only where teams really run themselves (bol.com below had 15-20); most teams stream-aligned. Limit **cognitive load**: if the team cannot explain or safely change what it owns, it owns too much.

When teams wait on each other: move the boundary; else make the dependency self-service; else embed temporarily; only then add coordination meetings.

**Rotation** is the cheap way to spread knowledge without moving boundaries. [Zalando](https://engineering.zalando.com/posts/2019/03/rotating-engineers-at-zalando.html) tried it in December 2018 with five developer-productivity teams for two weeks; it was voluntary and about 20% of the engineers signed up. Every host team had to have onboarding documentation, a starter issue and a named buddy ready, which paid off by itself because stale documentation got fixed. One group of rotators drove a deployment view across front end and back end that was rolled out to all clusters. Lessons: size the first issue to fit the period, avoid holiday weeks, and repeat it regularly. Two weeks builds contacts and context, not the ability to be on call for the other team's system.

Other posts: [BBC on refactoring an organisation](https://medium.com/bbc-product-technology/refactor-organisation-80e4e171d922), [Scaling Engineering Teams at Twitter](https://www.youtube.com/watch?v=-PXi_7Ld5kU).

## What breaks at each stage

| Engineers | Breaks | Install |
|---|---|---|
| ~8 | One team, unclear priorities | Two teams with separate missions |
| ~20 | Founders cannot decide everything | Managers, on-call, written decisions |
| ~50 | Nobody knows everyone | Levels, onboarding, service catalogue |
| ~100-150 | Tool sprawl, duplicate systems | Platform team, RFCs, tech radar |
| ~300+ | Cross-team programmes stall | Programme managers, staff engineers, org-wide migration process |

Reorganise rarely: each one costs weeks to months of output. Growth sets the share of newcomers: at 50% a year, a third of the staff has under a year's tenure; at 100%, half. Mentors run out before budget does.

**Growing by splitting teams**: [Vinted](http://engineering.vinted.com/2018/09/04/how-we-approach-engineering-at-vinted/) went from 30 to 41 engineers in the first half of 2018 and chose not to go faster, treating more than doubling in a year as a risk. New hires join a healthy existing team; when it is big enough for two, it is cut into halves balanced by seniority and tenure, so no new team starts without people who know the system. Two limits supported this: every junior needs a mentor, and operational work may take at most half of an SRE team's time. It costs the old team its cohesion, and it does not supply a skill nobody in the company has.

Founders' views: [TransferWise, 2 to 1000](https://medium.com/transferwise-ideas/from-2-founders-to-1000-employees-how-a-small-scale-startup-grew-into-a-global-community-9f26371a551b), [Five lessons from Pinterest](https://medium.com/@sarahtavel/five-lessons-from-scaling-pinterest-6a699a889b08), [Instagram's Datagram team](https://instagram-engineering.com/scaling-the-datagram-team-fc67bcf9b721), [Gojek on scaling data science](https://blog.gojekengineering.com/the-dynamics-of-scaling-an-organisation-cb96dbe8aecd).

## Engineering levels and career frameworks

Levels exist for fair pay, clear growth and consistent hiring. The axes are **scope, ambiguity, influence**, not years or lines.

| Level | Scope | Ambiguity | Evidence |
|---|---|---|---|
| Junior | Task | Given problem and approach | Finishes with guidance, learns fast |
| Mid | Feature | Given problem | Designs and ships alone |
| Senior | System or project | Given goal | Leads a project, raises the team, runs it in production |
| Staff | Several teams | Finds the problem | Direction others follow, resolves cross-team conflict |
| Principal | Organisation | Defines what matters | Multi-year technical bets |

Scope can also be written as a *radius of effect*. [SoundCloud](https://developers.soundcloud.com/blog/engineering-levels) defined five levels as self, team, neighbouring teams, engineering organisation, whole company, each described along five dimensions: delivery, mindset, technical skill, influence, communication. Candidates assemble their own case with peer feedback, and a mixed panel decides twice a year. The post also argues that writing levels down helps under-represented people, because unwritten hierarchies favour the majority.

Provide a parallel management track with equal pay and a safe way back. Write observable behaviours with examples; calibrate across managers; promote people already operating at the next level; do not require every senior to seek staff.

Pitfalls: checklists gamed by building unneeded systems, invisible work (mentoring, migrations, incident fixes) going unrewarded, titles inflated in hiring.

**A framework rewards what it names, so maintain it like code.** [Dropbox](https://dropbox.tech/culture/our-updated-engineering-career-framework) (update used for the 2022 reviews, published 2023) found that promotions leaned toward large, showy projects while ownership, on-call and upkeep counted for little, which pushed people to build the wrong things. In a survey of 106 engineers, over a quarter said the text did not match their daily work and over a fifth did not know what the next level required.
- They added explicit expectations, such as reducing toil and debt in components the team owns, plus senior *archetypes* (tech lead, architect) so different kinds of work can be judged fairly.
- They previewed the change before a light mid-year review and finalised it afterwards, so nobody's criteria moved mid-cycle.
- Each role and level is a Markdown file in Git, changed by reviewed diff with a changelog. Large tables diffed badly, and text repeated across roles was costly to keep consistent.
- Nine in ten respondents to a smaller follow-up survey said it fitted their work better. Complaints that remained: too wordy, and differences between adjacent levels hard to see. Publish a level-to-level comparison.

Another published scheme: [Palantir roles](https://medium.com/palantir/dev-versus-delta-demystifying-engineering-roles-at-palantir-ad44c2a6e87) (product-facing and customer-facing engineers). Copy the structure, then rewrite it in your own words.

## Hiring

**Funnel arithmetic** for 10 hires, with 70% offer acceptance, 25% onsite pass, 30% screen pass: 10/0.7 → 15 offers → 60 onsites → 200 screens. At 5 interviews x 1.5 h (with write-up) per onsite and 1 h per screen: 450 + 200 = **650 engineer-hours, 65 per hire**. Raising the screen's precision is the cheapest lever.

- Define the job and scorecard before sourcing.
- Structured interviews: same questions, scored on a rubric, notes before discussion. Unstructured talk predicts poorly.
- Work samples near the real job beat puzzles. State the policy on AI tools and test accordingly.
- Decide within a couple of days; good candidates have other offers.
- Hire for the next 12-18 months' problems. A specialist from a giant may be unhappy where there is no platform.
- **Onboarding**: first change in production in week one, a named buddy, a 30/60/90 plan. Real capacity arrives after 3-6 months while mentors lose perhaps 20-25% in the first; put this in the roadmap.

Reading: [Typeform's CTO on hiring and scaling](https://medium.com/@eleonorazucconi/toby-oliver-cto-typeform-on-hiring-managing-and-scaling-engineering-teams-86bef9e5a708), [Wish analytics team: recruiting](https://medium.com/wish-engineering/scaling-the-analytics-team-at-wish-part-4-recruiting-2a9823b9f5a).

## Decisions at scale

| Tool | Use | Trap |
|---|---|---|
| **DRI** | One named decider | Naming two |
| **RACI** (responsible, accountable, consulted, informed) | Cross-team work such as a vendor or cloud choice | More than one "A"; everybody "C" |
| **RAPID** (recommend, agree, perform, input, decide; expansion recalled) | One team proposes, another owns the system | Leaving the decider unnamed |
| **RFC / design doc** | Expensive or cross-team choices | Open-ended comments; set a deadline |
| **ADR** | One-page record of context, decision, consequences, in the repo | Never revisited |
| **Tech radar** | Adopt / trial / hold list | Unenforced |

Sort by reversibility: two-way doors are decided by the nearest person today; one-way doors (data model, public API, main cloud) get review. Escalate disagreement within days, then *disagree and commit*.

**Getting another team to do work that is not on its roadmap.** [LinkedIn](https://engineering.linkedin.com/blog/2018/03/scaling-decision-making-across-teams-within-linkedin-engineering) (2018) has a formal class for this, the *horizontal initiative*, and rations it. A project must be important, urgent, proven (proof of concept with a partner team, estimated effort, written instructions), worth millions of dollars or the avoidance of a legal or monetary threat, and truly company-wide. Agree in this order: impact, priority, dates; settle roles at the start. If priority cannot be agreed, escalate cleanly to people with the wider view, with the data. Example: the performance team wanted service workers in a stack owned by the presentation infrastructure team. It brought prototype measurements; the *owning* team's leader was the decider, the proposer only recommended, and both teams did the work. The rule to reuse: the decider sits where the code is owned, not where the idea came from. The post reports smoother teamwork, but no figures.

Etsy describes RACI in [selecting a cloud provider](https://codeascraft.com/2018/01/04/selecting-a-cloud-provider/).

**Spread standing responsibilities, not just decisions.** [Asana](https://blog.asana.com/2017/12/distributed-responsibility-engineering-manager/) (2017) gives each *area of responsibility* to one named person: a part of the code, but also the review process, the intern programme or university recruiting. It also separates the *program lead*, who decides what a group works on, from the *manager*, who coaches and checks that every area is held; one person may do both. This gives people growth steps smaller than a promotion. It needs a public list that is reviewed when people leave, and code is still better owned by a team (see Ownership below).

Design doc skeleton: problem and non-goals, constraints with numbers, options with trade-offs, choice and why, failure modes, rollout and rollback, security and privacy, cost, open questions.

## Agile at scale

Principles that survive scale: small batches, short feedback, limited work in progress, teams that own outcomes. Ceremonies are optional.

- **Scrum** suits a new team needing rhythm; **Kanban** suits interrupts and platform work.
- Little's law: cycle time = work in progress / throughput. 20 items open, 5 finished a week: 4 weeks each. Limit to 10 and it is 2 weeks, same throughput.
- Across teams: align on quarterly outcomes, expose dependencies early, then prefer removing dependencies over heavier frameworks (SAFe and the like). The "Spotify model" was a snapshot, not a recipe.
- Estimates are for sizing decisions, not promises. Give ranges, and forecast from past throughput.

Three companies at three sizes:

| Company, year | Size | How work is aligned |
|---|---|---|
| [Intercom](https://blog.intercom.com/how-we-build-software/), 2015 | 25 engineers, 5 product teams | Roadmap in three horizons: 4-6 weeks firm, next few months as briefs, beyond that loose ideas. Weekly team goals, Friday demos |
| [bol.com](https://hackernoon.com/how-we-run-bol-com-with-60-autonomous-teams-fe7a98c0759), 2018 | 350+ engineers, 60 teams | 4-5 related teams form a *fleet*, fleets form a *space*. Company plan from above, ideas and votes from below, T-shirt sizing. Teams run their own software 24/7 on shared platform components |
| [Zalando](https://engineering.zalando.com/posts/2018/05/scaling-agile-zalando.html), 2018 | ~30 business units, each under ~100 people | Each unit holds every discipline it needs, commercial included, and adapts its own practices |

What transfers:
- **Define the product widely enough.** Five Zalando app teams had a separate product, backlog and owner per platform, and spent their effort synchronising. They redefined the product as the whole store app, reorganised to match and merged the backlogs.
- **Let engineers write the goals.** Six Zalando personalisation teams drafted the press releases behind next quarter's epics together, and understanding and commitment rose.
- **Spread practices as stories, not rules.** Zalando collected what worked, with its context and a contact person, in try/avoid sessions. It ended up close to the LeSS framework without adopting it.
- **Assign failure in advance.** Intercom lists who answers for what: wrong problem analysis or no success measure, the product manager; design that misses the problem, the designer; late delivery or too much time lost to bug fixing, the engineering lead. Each release has one owning team, and a project brief stays under a page and contains no solution.

These are self-descriptions, the bol.com one by an outside consultant, with no before/after figures. Intercom said its process might not survive doubling, and it relied on teams sitting together. Also: [Miro on agile data engineering](https://medium.com/miro-engineering/agile-data-engineering-at-miro-ec2dcc8a3fcb).

**Pair programming** pays for hard, risky or teaching work, and as live review. It is tiring: break at least every two hours and mix it with solo work. From [Shopify's guide](https://engineering.shopify.com/blogs/engineering/pair-programming-explained) (2019; practice advice, no measurements):

| Pair | Best for | Watch for |
|---|---|---|
| Expert + novice | Most situations, onboarding | The expert performs while the novice watches |
| Expert + expert | Different specialities on one hard problem | Same view twice: more hours, little gained |
| Novice + novice | Exploring something new | Getting stuck, learning bad habits; set a time limit |

- The *driver* types and cares about the code in front of them; the *navigator* holds the plan, the task list and the wider design. "Expert" means in this problem, not by seniority.
- **Disengagement is the main failure**, and the usual cure is swapping roles more often. Use a rule so nobody grabs the keyboard: *ping-pong* (one writes a failing test, the other makes it pass and refactors, then swap) or a 25-minute timer.
- Either person must be able to drive: a shared editor, familiar shortcuts, and for remote pairs a setup where control passes without lag.

**Experiment review**: test ideas against hypothesis, metric, minimum detectable effect and cost *before* building. Example: [Pinterest's experiment idea review](https://medium.com/pinterest-engineering/how-pinterest-supercharged-its-growth-team-with-experiment-idea-review-fd6571a02fb8).

## Metrics for engineering

DORA: deployment frequency, lead time for change, change failure rate, time to recover from a failed deployment; recent reports add rework rate. Speed and stability rise together in their data, because both come from small batches.

Balance with SPACE (satisfaction, performance, activity, communication, efficiency) and a quarterly developer survey. Measure **teams and systems, not people**. Commits, lines or points per head get gamed at once (Goodhart). Start from a question ("why do changes take 9 days?") and break lead time into coding, waiting for review, CI, waiting to deploy; waiting usually dominates.

Individual data can still help the *person it describes*. [Indeed](https://engineering.indeedblog.com/blog/2018/10/using-metrics-to-improve-the-development-process-and-coach-people/) (2018) uses it for self-questions (how has my work changed, how do I engage with other teams, what do I miss?) under two cautions: a measure turned into a target stops measuring, and people must not be reduced to numbers. A falling feature count may mean harder features, or a support load that grew with the customer base. So a number opens a conversation and never closes one: no targets, no bonuses, no ranking.

## Code and service ownership

Every service, repository, table, queue, dashboard and alert has exactly one owning *team*. Ownership means authority to change, duty to operate, and duty to retire.

1. Build a catalogue: service → team, on-call, tier, docs, dependencies.
2. Resolve orphans: assign, fund, or delete. "Shared" is orphaned.
3. Enforce in CI: a new service without an owner cannot deploy.
4. Re-check at each reorganisation.

**How Yelp built it** ([post, 2021](https://engineeringblog.yelp.com/2021/01/whose-code-is-it-anyway.html)). Owners used to be a person, a team or an organisation, some under invented names, and several migration projects each kept a private list. The fix was one ownership service:
- Only a *canonical* team, as recorded in the HR system, can own something. Members and channels are looked up there and not copied into each repository, where they went stale.
- An `OWNERS` file at the repository root, or per directory in a monorepo, holds the team name. Git hooks reject a missing or invalid one and suggest a likely team.
- Batch *indexers* load ownership from each source: repositories, API endpoints, packages, tests, chat channels, on-call schedules.
- Managers transfer items in a web page after a reorganisation, and a periodic check opens a ticket when a team's channel or project is archived.

The return comes from what plugs in: incident routing, automatic reviewers, health scores per team, on-call load, overdue incident actions. Below a few dozen services, a YAML file and a CI check do the same job.

Strong ownership (only owners merge) protects quality; collective ownership speeds cross-cutting work. A good middle: anyone may propose, owners approve within a day.

## Technology migrations

Migrations are the main way large organisations pay down debt. They start with energy and stall in a long tail of teams that never moved, leaving two systems to run.

1. **Justify**: what ends when it is finished? If you cannot switch the old thing off, do not start.
2. **De-risk**: migrate the hardest representative case early, and an easy one to prove the tooling.
3. **Enable**: the platform team automates it: codemods, bots opening PRs, compatibility layers. Rule: the team that wants the migration does most of the work.
4. **Stop the bleeding**: block new use of the old system in CI from day one.
5. **Track in public**: percentage by team, burn-down, named owner, date.
6. **Finish**: the last 10% takes dedicated people. Then delete, and celebrate the deletion.

> 400 services at 3 engineer-days each = 1,200 days, about 5.5 engineer-years (220 days). Two engineers building automation for 3 months (~120 days) that cuts the unit to 0.5 days: 120 + 200 = 320 days, a saving of 880.

Limit simultaneous migrations per team to one or two.

**Spotify's version** ([post, 2020](https://engineering.atspotify.com/2020/06/25/tech-migrations-the-spotify-way/); about 300 teams). In 2017 each platform team mailed its own urgent deprecation notices, often with short deadlines and no instructions. Upgrades worth weeks took months, because the receiving teams were swamped.
1. **One company-wide migration map.** Nothing is asked of teams unless it is on the map, with an estimated cost, the teams affected, a deadline and a priority agreed with the architecture group. The developer portal shows this quarter and the next.
2. **Run each migration as a product.** One accountable product manager, alpha and beta with small groups before it reaches the map, training for unfamiliar technology, the benefit explained to managers as well as engineers, progress visible per team, and hands-on help until 100%.
3. **Automate it away.** Change what lies under the platform unseen; otherwise open the pull request for the team. The stated goal was to hide 99% of migrations from product teams.

The post names no completion rates. Spotify leans on persuasion because its teams are autonomous; for a security or end-of-support deadline, combine this with the hard block in step 4 above.

For live data: dual write or change capture, backfill, compare, shift reads, then stop the old writes (see sd-data-scaling).

## Incident practice

Technical resilience is in sd-reliability, alerting in sd-observability. The human system:

**Severity**, tied to user impact and to an expected response:

| Sev | Example | Response |
|---|---|---|
| 1 | Checkout down, data loss, breach | Page now, incident commander, updates every 30 min |
| 2 | Major feature degraded | Page, updates hourly |
| 3 | Minor or with workaround | Working hours |

**Roles**: *incident commander* (coordinates, does not debug), *operations lead* (makes changes), *communications* (status page, stakeholders), *scribe*. One person may hold several in a small event, but name the commander aloud.

**Flow**: declare early → stabilise (roll back, fail over, shed) → diagnose → resolve → review within a week. Automate the admin in chat: a command that creates the channel, pages, starts the timeline and assigns roles. Airbnb: [Automated Incident Management through Slack](https://medium.com/airbnb-engineering/incident-management-ae863dc5d47f).

**Blameless review**: ask how the action made sense at the time. Several contributing factors, not one root cause. Few actions, each with owner and date, prioritised with product work; track completion, since an open action list is a predicted repeat.

**On-call health**: Google's SRE book suggests at most about two incidents per 12-hour shift, and at least eight engineers for a single-site weekly rotation with primary and secondary (six per site when split over two). Pay or compensate, allow recovery after night pages, and remove any alert nobody acts on.

## Leadership and trust

Managers set context, grow people, and clear obstacles. Weekly one-to-ones belong to the report. Feedback is specific, prompt and private; praise specific too. Psychological safety predicts whether bad news arrives in time. Remote or multi-site: write by default, overlap hours, decisions in documents. One Zalando lead opening a new site reduced the job to [empathy, inspiration, trust and honesty](https://engineering.zalando.com/posts/2018/10/four-pillars-leadership.html) (2018, a personal essay). Its usable part: honesty carries the other three, and it includes a lead admitting what they do not know.

## Design, data and platform teams

- **Design**: embed designers in product teams with a central craft lead; run the design system as a product. [Flexport](https://medium.com/flexport-design/designing-a-design-team-a9a066bc48a5), [Adobe, 10 to 170](https://medium.com/thinking-design/lessons-learned-growing-a-ux-team-from-10-to-170-f7b47be02262).
- **Data and ML**: centralised gives craft but a ticket queue; embedded gives relevance but isolation. Hub-and-spoke is the usual end state.
- **Platform**: product manager, user research, adoption and satisfaction as metrics. Mandating a poor platform hides the signal you need.

## Failure modes

| Symptom | Likely cause | Move |
|---|---|---|
| Everything needs five teams | Boundaries cut across the value stream | Redraw around it |
| Same outage twice | Review actions unfunded | Reserve capacity; escalate overdue |
| Seniors leave | No path, constant firefighting | Staff track, fix on-call |
| More people, same output | Coordination and onboarding cost | Pause hiring, cut work in progress |
| Architecture group ignored | Rules without help | Paved road, embedded advisors |
| Endless debate | No DRI | Name one, set a date |
| Heroics praised | Weak systems | Reward prevention |

## Level 5

Brooks, *The Mythical Man-Month*; Conway, *How Do Committees Invent?* (1968); Larson, *An Elegant Puzzle* and *Staff Engineer*; Fournier, *The Manager's Path*; Skelton and Pais, *Team Topologies*; Reinertsen, *The Principles of Product Development Flow*; Dekker on just culture; the free Google SRE books. Open question: how team size, levels and review change when agents write much of the code.
