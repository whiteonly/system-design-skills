# Career growth for engineers

How organisations define levels is in `engineering-organisation.md`. Interview preparation is in sd-interview. This file is for the individual.

## From junior to senior

The usual skill checklist (the source gives eleven):

| Area | Junior can | Senior can |
|---|---|---|
| Collaboration tools (Jira, Slack, docs) | Report status | Write a document that settles an argument |
| One or two languages | Write working code | Explain memory, concurrency and failure behaviour |
| APIs (REST, gRPC, GraphQL) | Add an endpoint | Evolve a contract without breaking clients |
| Servers, cloud, Kubernetes | Deploy with a guide | Debug production at 3 a.m. |
| Authentication and testing | Use a library, write unit tests | Threat-model a flow, choose what to test |
| Databases | Write queries | Model data, read a plan, run a safe migration |
| CI/CD | Use the pipeline | Improve it for everyone |
| Data structures and algorithms | Know big-O | Spot the quadratic path in review |
| System design | Draw boxes | Defend trade-offs with numbers |
| Design patterns | Name them | Leave them out when unneeded |
| AI tools | Generate code | Specify, verify and stay accountable |

**Tools do not make a senior.** The change is in *what you can be handed*: a task, then a problem, then a goal. Seniors lower risk for others: they clarify the vague, foresee failure, say no with reasons, finish the dull 10%, and make colleagues better.

### Moves that speed it up
1. Own something in production from design to on-call. Nothing teaches design like living with yours.
2. Write design docs, even short ones. Include options you rejected.
3. Read incident reviews, your company's and public ones.
4. Go one layer below what you use: `EXPLAIN ANALYZE`, `strace`, library source.
5. Review others' code daily, and ask *why* about decisions you do not understand.
6. Keep a log of results with numbers ("cut p99 from 900 to 210 ms"). It writes your promotion case.
7. Agree with your manager in writing on what the next level looks like, and check quarterly.
8. Find a mentor for advice, and a sponsor who names you when you are not in the room.

### Stuck?

| Symptom | Usually | Try |
|---|---|---|
| "Needs more impact" | Work chosen by interest | Ask what the team's worst problem is and take it |
| Strong code, no promotion | Invisible or solo work | Lead a project involving others; write it up |
| Always busy, no project | Interrupts | Timebox help; turn repeats into docs or automation |
| Senior for years, wants staff | Same scope, better done | Find a cross-team problem; build agreement |
| Same year repeated five times | Comfort | Change system, team or company |

Senior is a fine place to stay. Staff and management are different jobs, not rewards.

## Full-stack roadmap

Breadth areas: front end, back end, databases, mobile, cloud, UI/UX, infrastructure and DevOps. Nobody is deep in all. Aim for a **T shape**: one deep area, working knowledge of the rest.

| Stage | Build | Learn |
|---|---|---|
| 1. Foundations | A page with a form | HTML, CSS, JavaScript, HTTP, Git |
| 2. One vertical slice | CRUD app with login | One framework each side, SQL, sessions, tests |
| 3. Make it real | Deploy it, with a domain | Linux, containers, CI, logs, backups |
| 4. Make it good | Real users, however few | Performance, accessibility, security, UX feedback |
| 5. Make it scale | Load-test and fix the first three bottlenecks | Caching, queues, replication, observability |
| 6. Specialise | A hard version of one part | Go to levels 4 and 5 there |

Choose mainstream tools for learning (TypeScript, one back-end language, PostgreSQL, one cloud). Finish stage 3 before collecting frameworks. Mobile only if the product needs it. For design, learn spacing, hierarchy, contrast, and watch five people use your app.

## Books worth the time

| Area | Book | Read for | Caution |
|---|---|---|---|
| General | *The Pragmatic Programmer* (Hunt, Thomas) | Habits | |
| | *Code Complete* (McConnell) | Construction practice with evidence | Dated examples |
| Coding | *Clean Code* (Martin) | Naming, intent | Disputed on tiny functions and comments; pair with *A Philosophy of Software Design* |
| | *Refactoring* (Fowler) | Safe steps, catalogue | |
| Architecture | *Designing Data-Intensive Applications* (Kleppmann) | The best single book for this whole skill set | Newer second edition exists |
| | *System Design Interview* (Xu) | Interview format | Introductory; the source's authors recommend their own book |
| Design | *Design Patterns* (Gamma, Helm, Johnson, Vlissides) | Vocabulary | Several patterns are now language features |
| | *Domain-Driven Design* (Evans) | Contexts, shared language | Dense; start with the strategic part |
| Algorithms | *Introduction to Algorithms* (Cormen et al.) | Reference | Not a cover-to-cover read |
| | *Cracking the Coding Interview* (McDowell) | Practice | Interviews are changing |

**Source correction**: the first *Design Patterns* author is Erich Gamma, not Eric.

Add: *Site Reliability Engineering* (free online), *Release It!* (Nygard), *Database Internals* (Petrov), *Staff Engineer* (Larson).

Read actively: one idea per chapter, tried at work the same week. Then move to papers and source code, which age better than posts.

## Using this skill as a coach

When someone asks for career help, find out: current role and scope, the target, time frame, what feedback they have had, and what their daily work permits. Then give at most three actions, each with a visible result in 30-60 days. For technical gaps, set an exercise on their own system rather than a course: "find your slowest endpoint and explain each millisecond".

Do not promise outcomes on pay or promotion; companies differ. Suggest checking the written framework and asking the manager.

## Level 5

Ericsson's work on deliberate practice (and its critics); Majors, *The Engineer/Manager Pendulum*; Larson's staff archetypes at staffeng.com; Hamming's talk *You and Your Research*. Unsettled: how juniors gain judgement when assistants do the work juniors learned from. A cautious habit is to predict or write your own answer first, then compare.
