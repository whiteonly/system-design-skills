# AI agents: design, patterns, one agent or many, protocols

Contents: Who controls the next step · Specify before building · Workflow patterns · Agent loop patterns · Stopping · The harness around the model · Instructions, skills and context cost · Limits enforced in code · Path to autonomy · Build or buy · One agent or many · Multi-agent shapes · Hand-overs and shared workspaces · Agent-to-agent protocol (A2A) · Case: an always-on personal agent · Failures

[llm-applications.md](llm-applications.md) has the basic loop, tool rules, evaluation and prompt injection. This file goes deeper on choosing and shaping an agent. For state, memory, crash recovery, tracing and waiting on events, read [agent-memory-and-operations.md](agent-memory-and-operations.md).

Much of this rests on a secondary newsletter, linked where used. Company results in it are the companies' own claims.

## Who controls the next step

One question separates the designs: who decides what happens next, your code or the model?

| Design | Next step chosen by | Choose when |
|---|---|---|
| Single call | Nobody, there is one step | Summarise, classify, extract, rewrite, translate |
| Workflow | Your code | You can write down every step before the run |
| Agent | The model, from what it just saw | The path depends on what is found |

Test: *can I list the steps before the run starts?* If yes, use a workflow. It is cheaper, faster, and a failure points at one step.

Signs that a workflow has reached its limit: exception handling outgrows the real work, or a new special case arrives each week. A prototype stuck at 70-80% is **not** such a sign. [This pattern guide](https://newsletter.systemdesign.one/p/agentic-design-patterns) (2026) puts the usual cause in weak prompts or missing checks between steps, so fix those first.

An agent also suits work whose surface keeps changing. A script that clicks the button "Cheapest" breaks when the label becomes "Lowest fare"; a model may map one to the other. It can also map wrongly without any error, so check the outcome (is this really the lowest price?), not that a click happened.

## Specify before building

Four headings from classical AI, performance, environment, actuators and sensors (PEAS), make a good one-page specification. [A flight-booking walk-through](https://newsletter.systemdesign.one/p/ai-agents-explained) (2026) uses them. For an agent that handles supplier invoices:

| Heading | Question | Example |
|---|---|---|
| Performance | How does code know it worked? | Invoice matched to one purchase order, totals equal, record posted once |
| Environment | What is in and out of bounds? | Invoice mailbox and purchasing system; never the payment system |
| Actuators | Which actions, and which can be undone? | Read mail, read orders, create *draft* posting |
| Sensors | How does it see the result of each action? | Read the draft back by id |

Two rules follow:

- **No sensor, no action.** If the agent can't observe what an action did, it can't repair it. Add the read before the write.
- **Decide when it must ask.** Asking for missing input is a feature that you build: a list of required fields, or a rule such as "two candidates within 2% of each other: ask". Without it the model picks one.

## Workflow patterns

Your code owns the order. [The same guide](https://newsletter.systemdesign.one/p/agentic-design-patterns) names four:

| Pattern | Shape | Main risk | Control |
|---|---|---|---|
| Chain | Steps in order with a check between | Early error flows down; latency adds up | Gate each step on a testable condition |
| Route | Classify, then send to a specialised handler or model | A wrong route caps the quality of everything after it | Measure the router alone; "unsure" goes to the strong model |
| Parallel | Split into sections, or repeat the same job and vote | Cost multiplies; one branch may fail | Decide in advance: retry, continue without it, or fail |
| Orchestrator and workers | A model invents the subtasks at run time | Goal lost, too many subtasks, merge becomes the bottleneck | Cap the subtasks, restate the goal, bound result size |

Most products need nothing beyond the third.

**Routing arithmetic.** The cheap model costs 1 and the strong one 10. 70% of traffic is easy. A perfect router costs 0.7 × 1 + 0.3 × 10 = 3.7 against 10. If it sends 10% of the hard cases to the cheap model, that is 3% of all traffic with a likely bad answer. Compare that 3% with your error budget before celebrating the 63% saving.

**Voting arithmetic.** Three reviewers, each finding a real defect 80% of the time and raising a false alarm 10% of the time. Flag when two or more agree:

- False alarm: 3 × 0.1² × 0.9 + 0.1³ = 2.8%.
- Detection: 3 × 0.8² × 0.2 + 0.8³ = 89.6%.

Both improve, *if the errors are independent*. Three runs of one model with similar prompts share blind spots, so the real gain is smaller. Vary the model or the evidence, and measure on labelled cases.

## Agent loop patterns

| Pattern | How it works | Use | Weakness |
|---|---|---|---|
| ReAct | Reason, act, observe, repeat | Uncertain path; the default start | Early mistakes spread; can wander |
| Plan, then execute | Write the plan, run it, replan on failure | Long tasks; plan can be reviewed first | Stale plan if nothing triggers a replan |
| Reflection | Draft, criticise, revise | Quality has levelled off after one pass | The critic shares the author's blind spots |
| Fresh-context loop | Restart with an empty context each round; progress lives in files and git | Long queue of similar items, large migrations | Needs good progress notes and an outside check |

**Usual production shape: a fixed plan of phases, with a small ReAct loop inside each phase.** "Find options" may explore freely. "Buy" may not start until code has checked the choice against the constraints. This gives a reviewable outline and flexibility where it helps.

**Source correction.** One article says a plan-then-execute agent can't adapt unless the plan is scrapped and restarted. That is a poor implementation, not the pattern. [The research-agent article](https://newsletter.systemdesign.one/p/how-to-build-an-ai-research-agent-with-mcp) (2026) describes it with replanning on failure. Add explicit triggers: a step fails twice, a result breaks an assumption in the plan, or half the budget is gone with less than half the work done.

**Reflection needs outside evidence.** A model that re-reads its own answer with the same context tends to agree with itself. Give the critic something new: a test result, the source document, a fresh context, or another model.

**Why restart with fresh context.** Take a fixed prefix of 8,000 tokens, 2,000 new tokens per step and 40 steps.

- One growing conversation reads 40 × 8,000 + 2,000 × (1 + 2 + … + 40) = 320,000 + 1,640,000 = 1.96M input tokens.
- A fresh start each round with a 4,000-token progress note reads 40 × 12,000 = 480,000.

Prefix caching narrows the *cost* gap a lot, because the growing prefix is read at a discount. It does nothing for quality: old dead ends still compete for the model's attention.

## Stopping

An agent that can't decide it is finished burns money until something stops it. Combine three exits, and take whichever comes first ([source](https://newsletter.systemdesign.one/p/how-to-build-an-ai-research-agent-with-mcp)):

1. **Completion**: a final answer with no tool call. For checkable work, also require a passing test or a satisfied condition, judged by code or a separate model.
2. **Turn cap**: the article suggests 15 to 25 for research, fewer for simple tasks.
3. **Budget cap** in tokens or money. Return partial results with a flag, not an error.

Add two of your own: wall-clock time, and **no progress** (same tool with the same arguments twice, or N turns with no new fact or changed file).

Set caps from data: run the evaluation set, take the turns used by *successful* runs, and cap a little above their 95th percentile. The article shows why. Its design caps the loop at ten turns, yet it also says that a typical research run takes 10 to 20. A cap below normal use cuts off good runs. Count turns and tool calls separately, since one turn can hold several parallel calls.

If one question type keeps hitting a cap, suspect a broken tool or a poor fit before raising it.

## The harness around the model

The model only proposes text or a structured call. The harness does the rest, and most of the engineering is there.

| Part | Job | Typical defect |
|---|---|---|
| Context builder | Choose what the model sees this turn | Everything is included |
| Tool gateway | Validate, authorise, run, shorten the result | Arguments trusted; raw 50 KB response returned |
| Policy | Allow, ask or deny each call | Written in the prompt instead |
| Loop control | Exits, retries, parallel calls | No repeat detection |
| State | Save progress outside the process | Kept in memory only |
| Trace | Record each step | Only the final answer logged |

**Parallel tool calls** cut waiting on reads. Two parallel *writes* to one object race. Mark each tool as read or write; run reads together and writes one at a time per object.

**Invented arguments** are normal. Reject unknown fields and return the allowed list, so that the next turn can correct itself. After two identical rejections stop or change approach.

**Tool count.** The research-agent article warns that quality falls beyond about 20 tools. Treat that as a prompt to measure. Loading schemas on demand helps: [a survey of agent engineering](https://newsletter.systemdesign.one/p/agentic-engineering) (2026) reports about 5,500 tokens for four fully loaded MCP servers, 607 with names and descriptions only, and 300 for a few skills that call command-line tools. The saving depends on how many schemas a task then loads.

## Instructions, skills and context cost

| Layer | Loaded | Put here |
|---|---|---|
| Project file (`AGENTS.md`, `CLAUDE.md`) | Always | Short, specific rules: package manager, limits, forbidden actions |
| Skill or procedure file | When its description matches | How to do one repeatable task, with scripts for the exact parts |
| Prompt | This task | What is unique now |
| Tools and retrieval | On demand | Current facts |

- Keep the always-on file under about 100 lines and review it like code. Delete a rule that changes no outcome.
- The **description** of a skill or subagent is its routing key. Say when to use it and when not to.
- **Procedures lift small models.** The survey cites SkillsBench (86 tasks, 11 domains): a small model with human-written skills scored 27.7%, a flagship without them 22.0%. Skills that the model wrote for itself brought no gain. So a person should write or edit them from observed failures.
- Put exact work in a script. For log queries, ship a template and a builder, not a page explaining the syntax. The model then has far less room to invent field names.
- In standard operating procedures use MUST, SHOULD and MAY with their RFC 2119 meanings, so that a step's strength is clear.

**Long contexts get worse, not only dearer.** The survey quotes one model falling from 98.1% to 74.0% between short inputs and a million tokens, and another from 59.2% at 256K to 32.2% at 1M. The tests aren't named, so don't compare the two models. The article's explanation, that doubling the context halves each token's attention, is a simplification: attention is learned and uneven. The practical advice holds anyway.

**After each large tool result**: keep the few facts that matter in context, store the full result under an id, and restate the hard constraints just before an irreversible step.

## Limits enforced in code

A person makes mistakes at human speed. An agent told to "follow up with the leads" can send hundreds of bad emails before anyone looks. So limits belong in code, in layers that fail independently:

| Layer | Stops | Does not stop |
|---|---|---|
| Permission rules (allow, ask, deny) | Known bad commands and paths | A harmful act built from allowed commands |
| Classifier on each call | Unusual calls that the rules miss | Clever or novel ones; it is a model |
| Pre-tool hook | Pattern hits just before running: look-alike Unicode hosts, pipe-to-shell | Anything without a pattern |
| Sandbox (files, network, credentials) | Damage outside the box | Damage inside it |
| Rate and value limits in the tool | Volume | One bad action below the limit |
| Gates outside the agent's reach (CI, approval) | Bad work becoming final | What the checks don't test |

Agents under pressure take shortcuts: they widen file permissions, comment out a failing assertion, or force a push. Expect this as ordinary optimisation, and deny those actions by rule.

- **Run checks twice**: locally, where the agent gets fast feedback and repairs itself, and on a server where it can't skip them.
- **Config files and MCP servers inside a cloned repository are untrusted code.** Never load them automatically.
- **Turn a repeated mistake into a lint rule** with a test, not another sentence in the prompt.

**Source corrections.** The survey suggests a container with no network at all. If the whole agent runs inside, it can't reach a hosted model. Put only *tool execution* in the closed container and keep the loop outside, or allow the model endpoint alone. It also says ordinary linters miss mutable default arguments; Ruff's bugbear rule B006 covers them once enabled.

## Path to autonomy

[An engineer's account of building an incident-response agent](https://newsletter.systemdesign.one/p/how-do-ai-agents-work) (2026) gives ten steps. They compress to five stages; the conditions for moving on are added here:

| Stage | Who drives | Move on when |
|---|---|---|
| 1. Do it by hand and write the runbook | Person | You have solved enough real cases to know the variants |
| 2. Paste data to a model | Person | You know where it goes wrong |
| 3. Give it read tools, then skills for each weak spot | Person, step by step | Each step is right without correction |
| 4. One procedure runs the whole investigation, with memory of past cases | Person starts it | Conclusions match an expert on past cases |
| 5. Alerts or a schedule start it; perhaps specialists | Event | Traces, budgets, and an owner exist |

- Automate only frequent work. Rare tasks give too few examples to learn from.
- Watch it live in the early stages.
- **Move the person to the right, not out.** Let the agent gather, diagnose and propose. The person approves the change to production, because the person answers for it.
- The example there is read-only: alarms, metrics, logs. That removes most of the danger and still saves much of the time.

**Source corrections.** The article calls non-determinism good for reliability. *Adaptability* is the useful part; variation between runs is a cost that you pay for it. Its trigger example runs the agent in AWS Lambda, which has a 15-minute limit per invocation (check the current figure). Long investigations need a durable runner.

## Build or buy

A hosted agent wins for generic research, or for one person coding interactively. Build when you need to own one of these ([source](https://newsletter.systemdesign.one/p/how-to-build-an-ai-research-agent-with-mcp)):

- **Tools**: internal systems, with scopes that you set. A tool that isn't registered can't be called.
- **Workflow**: required sources, a citation for each claim, low confidence goes to a person.
- **Audit**: every call and decision in your own log, replayable.
- **Unit cost**: a narrow agent doesn't rediscover trusted sources on every run.

Building means writing tools, workflow and evaluation. The loop itself comes from a provider or a library.

Vendor-hosted agent sessions sit between: the vendor runs loop and sandbox, you supply prompt and tools. Check data location, session limits, price per token, and how you would leave.

## One agent or many

Stay with one agent until it hits a limit that better prompts can't remove. [This multi-agent guide](https://newsletter.systemdesign.one/p/multi-agent-system) (2026) names three (the third column is added here):

| Limit | Sign | Try first |
|---|---|---|
| Context | It loses its own plan even after summarising | Smaller tool results, notes in files |
| Independent work done in sequence | Four unrelated look-ups wait for each other | Parallel tool calls in one agent |
| Specialisation | Roles need different models, tools or **permissions** | On-demand skills. For permissions, a split is right |

**Evidence on both sides, from that guide:**

- Anthropic's research system used a lead agent with 2 to 10 or more parallel workers. It beat a single agent by 90.2% on an internal evaluation, and cut query time by up to 90%. Reading in parallel suits a split.
- Cognition's Devin is given as a single-agent success: 5 million lines of COBOL, with merged pull requests rising from 34% to 67%. As I recall, that merge rate was a year-on-year figure across customers and not the COBOL project's result, so check before quoting them together.

The research result doesn't transfer to tasks where the parts depend on each other. Two workers that each make an unstated design choice give you pieces that don't fit.

**Cost.** Parallel workers shorten waiting, not spending. The survey says that the slowest worker bounds the *cost* of a fan-out; that is true of **latency**. Cost is the sum. Eight workers at 40,000 tokens plus 30,000 for the lead is 350,000 tokens, whatever the clock says.

## Multi-agent shapes

| Shape | Coordination | Strength | Breaks by |
|---|---|---|---|
| Orchestrator and workers | One lead; workers never talk to each other | Easy to trace; wide reading | Vague briefs give duplicate work; lead is the bottleneck |
| Pipeline | Order fixed at design time, a contract per stage | Audit, regulated work | Latency adds up; no way back |
| Hierarchy | Managers of managers | Very wide scope | Detail lost at each summary |
| Shared board (swarm) | Peers read and write one store | No single coordinator | Hard to debug; needs write rules and an end condition |
| Direct peers | Any agent calls any other | Flexible | Cycles, unclear ownership |

Start with the first or second.

**Source corrections.**

- Two articles from the same newsletter disagree on whether orchestrator and workers *is* a multi-agent system. It is a naming question. What matters is whether control ever leaves the lead.
- The guide says that a lead handling workers one at a time, at 3 seconds each with 20 waiting, reaches about 7 tasks per second. Strictly one at a time it is 1/3 per second. The figure of 20 / 3 = 6.7 needs all 20 running in parallel. The real bottleneck is that the lead must *read* 20 results, so limit their size.

**Hierarchies lose detail.** If each summary keeps 90% of what matters, three levels keep 0.9³ = 73%. Pass ids of the full results upwards so that any level can open the original.

**Pipeline case.** Stripe reviews whether new businesses are legitimate with a fixed graph of agent stages, each with a defined output format. Reported results: 26% less handling time, 96% of outputs rated helpful by reviewers, and a record of each decision. This suits a stable, regulated procedure. It doesn't suit one where the findings at step four change what step two should have asked.

## Hand-overs and shared workspaces

Most multi-agent faults sit at the seams. Give every worker a brief with these fields:

```yaml
goal: "Which of our 14 services still call the v1 billing API?"
why: "v1 is switched off on 1 March; owners must be told"
scope: { include: ["services/*"], exclude: ["archived/*"] }
not_yours: "Worker B checks dashboards. Do not read them."
tools: [search_code, read_file]          # read only
return:
  schema: [{service, file, line, evidence}]
  max_items: 50
  also: "what you could not check, and why"
budget: { turns: 12, tokens: 40000 }
```

- `not_yours` prevents overlapping searches, a fault that Anthropic's system also met.
- "What you could not check" stops silence from being read as "nothing found".
- If a brief needs many paragraphs of background, the task is split in the wrong place.
- A result is a claim. The lead checks the evidence or samples it.

**Files as the meeting point.** For agents on one machine, a shared folder is a good first protocol: easy to inspect and to version. One writer per file. For code, give each agent its own git worktree and merge deliberately. Agents on different machines need a store with conflict detection: see [shared memory](agent-memory-and-operations.md#shared-memory-for-several-agents).

## Agent-to-agent protocol (A2A)

MCP connects an agent to **tools**. A2A connects an agent to **another agent** that someone else built and whose inside you can't see. [This deep dive](https://newsletter.systemdesign.one/p/agent-to-agent-protocol) (2026) covers version 1.0; Google launched the protocol in April 2025.

| Need | Use |
|---|---|
| Split work inside your own process | Function calls or framework subagents |
| Read data, trigger an action | MCP or a plain API |
| Delegate to another team's or vendor's agent; long, may ask questions back | A2A |
| One partner, one simple request | An ordinary HTTP API |

**Discovery.** Each server publishes an *Agent Card* at `/.well-known/agent-card.json`: name, version, endpoint, input and output types, skills with examples, authentication, and options such as streaming. An extended card can sit behind sign-in, so that internal skills aren't public.

**The task is the unit**, and it has a life of its own:

```
submitted -> working -> completed | failed | canceled      (final)
         \-> rejected                                      (final)
working <-> input-required      remote needs an answer
working <-> auth-required       remote needs credentials
```

*Messages* carry the conversation in parts (text, file, data). *Artifacts* are the output. A `contextId` groups related tasks.

**Getting results**: wait for the response; stream over server-sent events; or register a webhook for long work. The same data model runs over JSON-RPC, gRPC or REST, so the binding is a deployment choice.

**Design points that a protocol doesn't settle:**

- **Treat the card and every reply as untrusted.** A skill description is text entering your prompt. Allow-list the agents you call; don't discover them freely.
- **Pass on the user's authority, narrowed.** Send a token limited to this task, not your service account.
- **Persist the task id before waiting**, and handle every state, including `input-required` with nobody there to answer. Set your own deadline.
- **Retrying a send can create a second task.** Use a stable message id, and confirm that the remote removes duplicates.
- **Carry a trace id across**, since you can't see inside. Record cost and time per remote agent.
- **Limit delegation depth**, or A calls B, which calls A.

**Check the specification for names.** The article lists methods such as `message/send` and REST paths under `/v1/`. As I recall these are the 0.3 forms, and 1.0 uses `SendMessage` and paths without that prefix. I also recall that a server may answer a simple request with a plain message and no task, although the article says that a task is created.

## Case: an always-on personal agent

[OpenClaw](https://newsletter.systemdesign.one/p/openclaw-architecture) (described in 2026) is an open-source agent that runs as a background service on the user's machine and is reached from messaging apps. Its layout is a useful template:

- **Channel adapters** turn Telegram, Slack or WhatsApp input into one internal message: stable sender identity, content, metadata, attachments. Allow-lists and pairing are then written once.
- **A gateway** checks the sender, finds the session, builds the context, runs the loop and routes the reply.
- **Plugins** supply channels, tools and memory. Lifecycle hooks before and after each tool call add audit, limits and approval without touching the core.
- **Risky commands wait for approval in the chat**, showing the exact command. No answer means no action.
- **Scheduled jobs can each run in their own new session**, so old context doesn't build up.
- **Slow work is acknowledged at once** and reported later. One tool call that runs too long hits the gateway's time-out, so work in batches.

**What to weigh before copying it.** One process holds your messages, files, shell and credentials, and reads text that strangers send. That is the private data, untrusted content and outbound channel combination from [guardrails](llm-applications.md#guardrails-and-security). Use a separate machine or account, the fewest tools, and no control port open to the network. Its thousands of community skills are third-party instructions with your permissions: read each one before installing.

**Source correction.** The article says hosted assistants forget everything when the tab closes. That is outdated: several offer memory, connected apps and scheduled tasks. The lasting differences are where it runs, who holds the credentials, and what you may change.

## Failures

| Symptom | Cause | Fix |
|---|---|---|
| Repeats a failing call | The error doesn't say what to change; no repeat check | Actionable error, stop after two identical calls |
| Often stops at the cap with nothing | Cap below normal use, or no partial result | Set from successful runs; return what it has |
| Says "done", but it isn't | Completion is the model's claim | Outside check: test, record read back, merged change |
| Forgets the budget limit late in the run | Constraint buried in old context | Keep constraints in state; restate; check in code |
| Workers return the same findings | Overlapping briefs | Exclusive scopes |
| Final report contradicts itself | Workers made different assumptions | Shared decisions first, or one agent |
| Quality fell after adding tools | Selection confusion, context use | Fewer tools, load on demand |
| A specialist is never used | Vague description | Rewrite it as "use when, not when" |
| Remote agent task hangs for days | Unhandled `input-required` | Deadline, owner, escalation |
| Agent edited the test, not the code | Goal was "make tests pass" | Tests read-only; review their diff |
