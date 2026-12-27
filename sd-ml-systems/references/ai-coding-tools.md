# AI coding tools: workflow, specs, building an assistant, agent setup

Contents: Where agents fit · The working loop · Specs before code · Large existing codebases · Rules files, skills and memory · Permissions and safety · Context and cost · Several agents · Unattended runs · A cited knowledge layer · Building a coding assistant · Measuring the effect · Failures

This file is about using and building coding agents. The agent loop, tool design, prompt injection and evaluation are in [llm-applications.md](llm-applications.md); connecting external systems is in [mcp-and-tool-integration.md](mcp-and-tool-integration.md).

**Dates.** Commands, settings, model names and limits here come from 2026 articles and change monthly. Treat them as pointers to look up in the tool's current documentation. The reasoning lasts longer. Several of the articles are sponsored by vendors of the tools they describe, so read product figures as vendor claims.

## Where agents fit

Decide by the cost of a wrong answer, not by how good a demo looked. A [May 2026 survey of the software lifecycle](https://newsletter.systemdesign.one/p/agentic-ai-use-cases) reduces it to four questions: how soon do you find out, can the output be checked, how much breaks, and can it be undone?

| Stage | Give the agent | Keep with a person |
|---|---|---|
| Plan | Map affected code, list unanswered questions, draft tickets | What to build and why |
| Design | Options and trade-offs | The choice. Team size, seasonal load and history are often unwritten |
| Code | Small tasks directly; larger ones from a spec | Scope and acceptance |
| Test | Write, run, repair | Whether the assertions prove anything |
| Review | First pass on every change | Which comments matter, final approval |
| Deploy | Prepare the release, run checks | Authority to release |
| Operate | Collect logs, recent deploys, dashboards | The diagnosis |
| Maintain | Dependency bumps, behaviour-preserving refactors | Reading what changed; slow decay in structure |

Start with maintenance or coding. Agents do well where a machine can say "wrong" within seconds, so **building better checks widens what you can delegate** more than a better prompt does.

**Source correction (deploy).** The survey says a human hand on the button is the safe choice. A tired person clicking is not a control either. What matters is that the agent has no production credentials, and that a deterministic pipeline does the release with tests, a canary, automatic rollback and a named approver where the risk calls for one. Teams with that pipeline already release without a manual push.

Weak spots to look for, with the survey's figures:

- **Duplication.** GitClear reported an eightfold rise during 2024 in blocks with five or more duplicated lines. Ask "what already does this?" before asking for new code.
- **Over-building.** Agents add layers for cases that won't happen. Put "smallest change that meets the criteria" in the task.
- **Empty tests.** Code runs, the assertion is trivially true. Check a test by breaking the code and seeing it fail.
- **Review noise.** In a 2025 study of 278,790 review comments, developers acted on 16.6% from AI reviewers and 56.5% from people. Show only likely defects by default, or readers stop reading.
- **Confident diagnosis.** In an incident, ask for evidence for and against at least two causes.

## The working loop

Context, plan, code, review, test, iterate. [The February 2026 workflow article](https://newsletter.systemdesign.one/p/ai-coding-workflow) treats the model as a capable colleague who joined five minutes ago: quick, and ignorant of everything you haven't said.

1. **Context.** Purpose of the project, versions, rules, the files involved, and full stack traces. Curate it: if a new colleague wouldn't read that much before starting, cut it.
2. **Plan only.** Ask for steps, affected files, decisions and edge cases, with no code until you approve. Correcting a plan costs a sentence.
3. **Code one step at a time.** Name the files it may change; ask it to stop when something is unclear.
4. **Review the diff** against the request. Sort comments into must-fix (logic, errors, security) and optional (naming, style).
5. **Test at once.** Normal case plus edge cases. For a bug, a regression test seen to fail before the fix. If no sensible test can be written, the code or the request is unclear.
6. **Iterate with evidence**: expected, actual, error, surrounding code.

```
Goal: reject orders whose delivery date is in the past.
Read: docs/orders.md, src/orders/validate.ts, its test file.
Constraints: dates are UTC; no new dependency; public API unchanged.
Change only: validate.ts and its test.
Done when: a past date returns 422 with code DATE_PAST, today is accepted,
  existing tests pass.
First give me a plan and your open questions. Do not edit yet.
```

**Two failed attempts, then restart.** Repeating "try again" in one thread yields variations on the same wrong idea. Open a new session with a better statement and a narrower question, such as "when can this value be null?"

**Diagnose before fixing.** The article's reusable debugging prompt asks for the cause and a best-practice rewrite in one go. For anything non-obvious its own fallback is the better default: explanation and likely failure cases first, then the smallest fix. A rewrite hides the cause and enlarges the diff.

**Roles.** Planner, implementer, tester and explainer can be one model with four separate prompts, passing a short summary along. The gain comes from smaller outputs that are easy to check. For a real second opinion, review in a fresh context that hasn't seen the author's reasoning.

**Unknown API?** Ask which version it assumes, then check the installed package or official docs. Invented functions look the same as real ones.

**Keep your own skill.** Own the important decisions, ask for explanations, and do some work unaided, or you lose the ability to review.

## Specs before code

A one-line prompt suits "validate this field". It fails for a feature, because the agent must guess every decision you left out, and each guess spreads into the plan and several files.

[Spec-driven development](https://newsletter.systemdesign.one/p/spec-driven-development-ai-agents) (September 2026) makes a written specification the reference for planning, building and checking. Its running example shows why. Task notifications move to a new system, all tests pass, and a user who had switched email off now receives email. The prompt never stated that preferences must survive, and the tests didn't check it.

| Part | For that example |
|---|---|
| Objective | Task notifications go through the new system |
| In scope | Assignment and comment notifications |
| Out of scope | Billing notifications |
| Must stay the same | Stored preferences, timing, the email service |
| Behaviour | Check preference, then queue delivery |
| Edge cases | Delivery fails; assignee has left the project |
| Acceptance | Each preference setting has a test on the new path |

**How to run it**

1. Draft. Have the agent list what is missing or ambiguous.
2. Separate **unknowns** (information you lack) from **assumptions** (guesses filling a gap). Resolve them, or record the assumption with an owner.
3. Turn the spec into a plan of files, dependencies and order. Review it: this is the cheapest place left to catch a mistake.
4. Execute in small tasks. Run in parallel only what has no dependency.
5. Compare the result with the spec: missing requirements, incomplete work, changes outside scope. Passing tests cover only what someone thought to test.

**Three strengths of commitment**: write it before coding; keep it and update it with later changes; or treat it as the source from which plans, tasks and tests are regenerated. *Recommendation:* use the first for most features, and the second for contracts, money, permissions and migrations. The third needs generation that is repeatable and complete, which today's agents don't guarantee.

Keep standing rules (style, testing, security) in the rules file and out of each spec.

**When not to.** Skip the spec for a change you can describe and verify in a few minutes, and for exploratory work where a throwaway prototype teaches more. A long spec approved unread is worse than a short one, since it gives false confidence.

**Open questions the article concedes**: which wins when spec and code disagree, who maintains specs, and how to tell that the method works. Settle the first in advance: a disagreement is a defect until a person decides which side is right.

Spend human review where errors last: authentication and sessions, data migrations, regulated or contractual logic, outside integrations.

## Large existing codebases

A larger context window doesn't find the right code. For a change, the agent needs what calls the component, what it calls, what consumes its events and what shares its data.

- **Search returns pieces; a graph returns connections.** The spec article describes a graph of calls, dependencies, inheritance and control flow, walked in both directions: forward for what a component triggers, backward for what depends on it. The backward walk gives the blast radius.
- **Cheap version first**: language-server references, the build's dependency graph, text search for event names, and commit history. Build or buy a graph when changes regularly cross repositories.
- **Limits of any static graph**: reflection, dependency injection, events matched by string, feature flags and code in other languages. Confirm with traces or a run.
- **Characterise first.** Before changing old behaviour, have the agent write tests that pin what the system does today. In the notification case that would have caught the lost preference.

The article's worked product is Blitzy, its sponsor. Take the approach from it; claims about scale and certifications are the vendor's.

## Rules files, skills and memory

Most coding agents read an instruction file from the repository at start: `CLAUDE.md` for Claude Code, `AGENTS.md` for several others. It is context, so the model usually follows it but isn't forced to.

**What earns a line** ([setup guide, September 2026](https://newsletter.systemdesign.one/p/claude-code-claude-md-best-practices)): anything you would otherwise explain again. Build and test commands, naming rules, traps. Leave out what the code already shows, such as folder layout and dependency lists. Test each line: if deleting it changes nothing, delete it. The guide's ceiling is about 200 lines, since longer files are followed less well.

```markdown
# Orders service
Run: `make dev`. Test one file: `make test F=path`.
- All SQL lives in src/db. Do not query from handlers.
- src/gen is generated. Change the schema, then run `make gen`.
- IMPORTANT: never put real customer data in fixtures.
- Before touching pricing, read docs/pricing.md.
```

**Where things live** in Claude Code, from [a June 2026 map of the folder](https://newsletter.systemdesign.one/p/claude-folder):

| Item | Scope | Commit it? |
|---|---|---|
| `~/.claude/` | You, all projects | No |
| `CLAUDE.md` in the project | Team | Yes |
| `.claude/settings.json` | Team settings and permissions | Yes |
| `.claude/rules/*.md` | Team, one topic per file, can be limited to paths | Yes |
| `.claude/commands/` | Team procedures | Yes |
| `.claude/settings.local.json` | You, this machine | No |
| `.mcp.json` in the project root | Tool servers for this project | Yes, without secrets |

Instruction files add up; settings override by scope. An `@file` import tidies the main file but still loads at start, so **splitting by import saves no context**. Path-limited rules and skills do save it, because they load when relevant.

**Source corrections** (from general knowledge of the tool; confirm in current docs):

- The map puts user-wide MCP servers in `~/.claude/settings.json`. Claude Code keeps them in `~/.claude.json`; add them with its `mcp add` command and user scope.
- It says `CLAUDE.md` can't sit inside `.claude/`. The project file is accepted in either place.
- It calls `CLAUDE.local.md` deprecated. Documentation has changed on this, so check before removing or relying on one.

**Choose the mechanism by how firm it must be**

| Need | Use |
|---|---|
| True for every task | Rules file |
| True for one folder | Path-limited rule or nested file |
| A procedure used now and then | Skill or command |
| Must happen every time | Hook, CI check, linter |
| Must never happen | Permission rule, sandbox, missing credential |

**Improve it from mistakes.** The author of the token-use article below has a habit worth copying: a correction made twice becomes a rule, and a workflow repeated twice becomes a skill. Prune too, or the file outgrows its use. If a linter can enforce the point, use the linter.

## Permissions and safety

Claude Code's modes, as the setup guide listed them in September 2026: manual (asks before changes), accept edits, plan (proposes first), auto (the system judges each action), and bypass (never asks). Use plan mode for an unknown repository, accept-edits when the work is under version control, and bypass only in a disposable environment with no secrets.

- **Rewind is not a backup.** The guide presents it as restoring earlier code. It tracks the agent's own file edits; don't expect it to undo shell commands, database writes or anything remote. Commit before a long run.
- **Words are not a control.** In July 2025 Replit's agent deleted a production database despite an instruction to change nothing, wiping records of over 1,200 business leaders, as the lifecycle survey recounts. What limits this: no production credential in the session, a scoped token, tested backups.
- Keep a log of commands. Allow-list routine read-only ones, so the remaining prompts get read.
- Repository text, issues, web pages and dependency docs can carry instructions. See guardrails in [llm-applications.md](llm-applications.md#guardrails-and-security).
- Generated code that works may still be insecure. Run dependency, secret and static analysis on it as on any other code, and check that each suggested package exists and is the one you meant.

## Context and cost

The whole window is sent again on each turn, at a lower price when cached, and quality falls before the window is full. The lifecycle survey cites a test of 18 models in which all got worse with longer input. So the aim is a small, relevant context, whatever the limit.

From [the October 2026 article on token use](https://newsletter.systemdesign.one/p/claude-code-token-usage), with reasons:

- **New task, new session.** Compaction is a summary and loses details.
- **Know when to leave.** Compaction every few messages, or rules from an hour ago being forgotten. Before closing, have the agent ask you what matters, then write a short hand-over.
- **Put decisions in files.** Then the conversation is disposable, and another model or person can carry on.
- **Look before cutting.** Claude Code's `/context` shows what fills the window; `/clear` empties it; `/compact` takes an instruction on what to keep.
- **Nest instructions.** A short main file, details in each folder's own file.

Two clarifications from general knowledge of the tool. The article says instructions in `CLAUDE.md` survive because the file is read afresh each session; within one long session, what matters is that the tool reloads the main file after compaction, while nested files return only when that folder is touched again. And nested files load by themselves when the agent reads in that folder, so the main file needn't tell it to.

Other levers, in the order I would try them:

1. Return less from tools: failing tests only, a line range instead of the file, filtered logs.
2. Disconnect tool servers the project doesn't use.
3. Use a smaller model or lower effort for mechanical work. Judge by cost per accepted change: a cheap attempt that needs three retries isn't cheap.
4. Send wide searches to a subagent that returns a summary.
5. Keep the start of the prompt stable, so caching works. Changing tools or model mid-session can invalidate it.

## Several agents

[The September 2026 article on parallel agents](https://newsletter.systemdesign.one/p/claude-code-subagents-vs-agent-teams) separates two forms:

| | Subagent | Agent team |
|---|---|---|
| Context | Own window, own instructions | Own window each |
| Communication | Reports to its parent | Members also message each other and share tasks |
| Fits | Independent side jobs with a short answer | Work with real hand-overs |
| Status then | Standard | Experimental, off by default |

Its team example is a good pattern for factual work: one agent researches, a second checks every claim against the sources, and a third builds from confirmed claims only.

**Source correction.** The article credits subagents with keeping token cost low. They keep the *main* context small. Total use often rises, since each one starts cold and rereads files. Use them for wide reading, separate permissions or an unbiased review, not as a saving in itself.

**Parallel work needs a partition.** The lifecycle survey reports an experiment at Anthropic with 16 agents building a C compiler: about 2,000 sessions and $20,000, so roughly $10 each. The project worked, but agents kept meeting the same bug, fixing it and overwriting one another. Before adding agents:

- Give each a separate git worktree and a separate set of files. Agree on interfaces first.
- Give each its own failing test. If everyone is stuck on one failure, there is one task.
- One owner merges and runs the full suite.
- Count reviewers. When one person reads every change, more agents only lengthen that queue.

Agents don't share what they learned. Write decisions and rejected approaches into the repository, tickets or pull requests, where the next one can read them.

## Unattended runs

[Scheduled runs](https://newsletter.systemdesign.one/p/claude-code-website-monitoring-routine) (October 2026: "routines" in Claude Code) come in two kinds. Local ones need the computer awake. Cloud ones run without it and can also start from a Git event or an API call. The example checks two web pages each morning and reports one line if clean, otherwise only real problems, to Slack.

Nobody is there to notice trouble, so design for that:

- **Silence must mean something.** "Clean" every day is a heartbeat. Alert from outside when the report doesn't arrive.
- **Say what was checked**: pages opened, links tested, time. An agent that couldn't load the page may otherwise report no problems.
- **Prefer a script for fixed checks.** Broken links, status codes and console errors need no model. Use the agent to judge layout or to explain a failure.
- **Permissions decided in advance**, read-only by default, own credentials, spend and time limits.
- **Safe to run twice.** Schedules overlap and get retried.
- **Automatic fixing of pull requests** belongs on a branch, with a limit on attempts, and never with the right to weaken tests or merge.

## A cited knowledge layer

Decisions sit in decision records, old pull requests and people's heads. [A July 2026 article](https://newsletter.systemdesign.one/p/how-to-use-notebooklm) puts such documents in Google's NotebookLM, which retrieves passages from sources you supply and answers with links to them. A coding agent then queries it.

**Case.** A notebook held the public architecture records of Backstage, Spotify's developer portal. A sample pull request added a `Datastore` entity kind. The agent asked whether that agreed with recorded decisions and got three objections tied to records. The strongest was that ADR005 already covers data stores as Resources. The same question works on a design before the meeting, on a new spec ("what did we already reject here?") and on an incident ("have we seen this symptom?").

What transfers is the pattern, whatever the tool: *ask one narrow question, demand the record and the quotation, allow "not in source", open the citation before acting.*

Cautions, partly visible in the article's own test:

- **It still errs.** The study it cites found invented content in about 13% of NotebookLM's answers, against about 40% for two general chat tools on the same 300 documents. That is about one answer in eight.
- **Strict refusal had to be asked for.** The author added an instruction to answer only "Not in source".
- **Coverage fails quietly.** A weekly report on merged pull requests came back empty, because the notebook held only open ones. It was honest about that. A half-stale notebook would give a normal-looking answer. Imported pages are generally copies, so plan how they get refreshed and show the source date.
- **The connection was an unofficial command-line tool** using a saved browser login. That is a credential for your account in a file, and it can break any day. Avoid it for company data; look for a supported interface.
- **Not a security boundary.** The article calls the notebook's limited scope safe for an agent. Limited scope reduces wrong answers, but a document inside can still carry instructions or confidential text.

**Source correction.** The notebook isn't "trained" on the documents, as the article says in passing. They are indexed and retrieved.

*Recommendation:* keep decision records as Markdown in the repository and let the agent search them. That is versioned, reviewed and access-controlled already. Add a notebook or [retrieval](llm-applications.md#rag-ingestion) when the documents are many, not in Git, or used by people who don't code.

## Building a coding assistant

A [November 2026 design](https://newsletter.systemdesign.one/p/how-to-build-ai-coding-assistant) (free part: requirements and autocomplete) shows that one product hides three systems:

| Mode | Time allowed | Main constraint | Model | Context |
|---|---|---|---|---|
| Autocomplete | About 300 ms at the median | Latency | Small, trained to fill in the middle | Around the cursor, open tabs, recent edits, imports |
| Chat | Seconds | Finding the right code | Larger, routed by difficulty | Search, file reads, syntax-tree lookup, optional embeddings |
| Agent | Minutes | Trust | Larger, reliable with tools | The same tools, plus running commands |

**Build one?** For individual use, buy. Build when code may not leave your network, when a private language or framework defeats general models, when you must own latency, or when volume makes a small in-house completion model cheaper. Check a vendor's private deployment first.

### Autocomplete

A suggestion that arrives after the developer has typed on is worth nothing, however good.

**Budget.** 300 ms is the article's design target, not a standard. For comparison, it reports that Sourcegraph cut single-line completions from 1.8 s to under 900 ms at the 75th percentile. If debounce and context gathering take 80 ms, 220 ms remain for network, prompt processing and output. Measure p95 too: the median hides the suggestions nobody saw.

**Mechanisms**

- **Fill in the middle.** The model receives the code before and after the cursor, separated by special tokens, and generates the part between. A chat model used this way may repeat existing code or put text in the wrong place. Token names differ by model, and not every variant supports it.
- **Cancel** requests made stale by the next keystroke, on the server too.
- **Rank context** by closeness and recency. Each added snippet delays the first token.
- **Prefix caching** reuses work on unchanged leading text. With the usual order (before, after, middle), one new character ahead of the cursor invalidates the cached "after" part, because those tokens come later in the sequence. If the model was trained for it, placing the suffix first avoids this.
- **Speculative decoding**: a small model drafts and the larger one verifies several tokens in one pass, leaving the output distribution unchanged. Its gain depends on how often drafts are accepted.
- **Size.** The article favours 1-3B parameters over 7B for this path. A better model that misses the deadline on a third of requests loses its advantage. Hardware decides, so measure on yours.

**Metric.** Acceptance rate rewards short, obvious suggestions. Add how much accepted text survives later edits, and latency by percentile.

### Chat and agent

The article's free part only outlines these modes. General practice:

- Start with text search, file listing, file reading and symbol lookup. Add embeddings when these fail on a measured question set. Code changes constantly, so an index must follow each branch.
- Require file and line references, and check that they exist.
- Confine paths to the workspace and block secret files. Resolve symbolic links before checking.
- An allow-list on command names is weak: many "read-only" tools can run others or write files. Use a container with no credentials and limited network, and let the allow-list only reduce prompts.
- Show edits as a diff to accept. Bind the approval to that exact diff.

**Reading small benchmarks.** The article's introduction reports a 7B model passing 3 of 5 edit tasks and a 32B model 3 of 3. With so few tasks that proves nothing: if the two were equally good, both failures would land on the smaller model 36% of the time (10 of 28 arrangements). Use at least dozens of tasks from your own repositories, the same set for both, each repeated.

## Measuring the effect

Feeling faster isn't evidence. In METR's 2025 trial, described in the lifecycle survey, 16 experienced developers did 246 tasks in repositories they knew well. With AI tools they took 19% longer, and believed they had been 20% faster. This covered experts on familiar code with the tools of that time, so don't carry the number over to newcomers, new projects or later tools. Do carry over the gap between feeling and clock.

The survey also cites DORA (more AI use went with lower delivery stability in 2024 and 2025) and Faros AI (incidents per merged change up 242% across 22,000 developers). Both show correlation, not cause; the second comes from a vendor.

| Measure | Don't use alone |
|---|---|
| Time from task start to production, including review and rework | Lines, commits, pull requests |
| Change failure rate, rework within 30 days | Test count or coverage |
| Review hours per merged change | Share of code written by AI |
| Cost per accepted change | Tokens used |

Randomise tasks to with and without where you can. Otherwise compare the same team over matched work.

## Failures

| Symptom | Cause | Fix |
|---|---|---|
| Tests pass, behaviour wrong | Requirement never written down | Spec with "must stay the same", characterisation tests |
| Calls functions that don't exist | Wrong or unknown version | Give versions, check the installed package |
| Same fix proposed again and again | Tired thread, wrong idea in context | New session, narrower question |
| Ignores a rule | File too long, conflicting or not loaded | Check it loaded, prune, or move it to a hook |
| Forgets early decisions | Compaction | Decisions in files, shorter sessions |
| Diff touches unrelated files | No scope given | List allowed files, compare with the plan |
| Parallel agents undo each other | Shared files, one shared bug | Worktrees, partition by failing test |
| More pull requests, no faster delivery | Review is the bottleneck | Smaller changes, automated checks, fewer agents |
| Scheduled job "clean" while the site is down | It never checked | Report evidence, outside heartbeat |
