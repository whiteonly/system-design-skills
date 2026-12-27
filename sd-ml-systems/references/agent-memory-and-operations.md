# Agent state, memory, durability, observability and events

Contents: Four stores, four owners · State design · When the user changes their mind · Writing long-term memory · Reading memory into context · Context budget · How memory fails · Shared memory for several agents · Graph memory · Durable execution · Making side effects safe · Choosing an execution layer · Waiting for events and people · Load control · Tracing agents · Measuring agents · Failures

Shape of the agent itself: [ai-agents.md](ai-agents.md). Basic memory table, evaluation and guardrails: [llm-applications.md](llm-applications.md).

Several source articles used here were paid for by the vendor they describe (Omnigraph, Inngest, Svix). The mechanisms are sound and general; the product comparisons aren't neutral.

## Four stores, four owners

Most agents that "forget" or contradict themselves mix up four kinds of information. [This guide to agent state and memory](https://newsletter.systemdesign.one/p/ai-agent-memory) (2026) separates them:

| Kind | Answers | Lives in | Changes |
|---|---|---|---|
| Context window | What can the model see this turn? | The prompt | Rebuilt every turn |
| **State** | Where is *this task*: done, next, constraints? | Database row or checkpoint, server side | At once, on each new instruction |
| **Long-term memory** | What have we learned across tasks? | Database with search | Slowly, on evidence |
| **System of record** | What is true now: price, stock, balance? | Another system | You don't own it; query it |

Three rules settle nearly every conflict:

1. The newest instruction changes state now. It changes memory only if it proves lasting.
2. State overrides memory for this task.
3. The system of record overrides both. Never act on a remembered price or balance.

## State design

Store state as typed fields, not as a transcript. A transcript is evidence; state is the current answer.

```json
{
  "run_id": "r_71", "schema": 3, "version": 14, "status": "waiting_approval",
  "goal": "Offsite for 12 people in Porto",
  "constraints": {"budget_eur": {"v": 9000, "from": "user", "turn": 1},
                  "dates":      {"v": "2026-05-11/13", "from": "user", "turn": 6}},
  "steps": {"venue":  {"status": "done", "uses": ["dates", "budget_eur"], "ref": "hold_88"},
            "hotel":  {"status": "done", "uses": ["dates", "venue"], "ref": "q_19"},
            "menu":   {"status": "todo", "uses": ["budget_eur"]}}
}
```

- **Keep the source and turn** of each constraint. That answers "why did it do that?"
- **`version`** gives a safe write: `UPDATE run SET state = $new, version = 15 WHERE id = $id AND version = 14`. No row changed means someone else wrote first: reload and decide again. Two browser tabs or a late webhook make this common.
- **`schema`** protects runs that are open during a deployment. Either migrate old state when loading it, or let old runs finish on the old code. Test by loading yesterday's real states in CI.
- **Hold state on the server.** Clients disconnect, refresh and retry.
- Large outputs go to object storage. State keeps the reference.

LinkedIn's internal SQL assistant is cited as a production case: a hierarchy of agents on LangGraph that relies on its checkpoint layer to pause and resume long queries.

## When the user changes their mind

A correction is a changed constraint, not an error. Undo only what depended on it. The `uses` lists above make that mechanical:

```python
def change(state, key, value):
    state["constraints"][key]["v"] = value
    dirty, queue = set(), [key]
    while queue:
        changed = queue.pop()
        for name, step in state["steps"].items():
            if changed in step["uses"] and name not in dirty:
                dirty.add(name)
                queue.append(name)          # its dependants are stale too
    release = [state["steps"][n]["ref"] for n in dirty if "ref" in state["steps"][n]]
    for n in dirty:
        state["steps"][n] = {"status": "todo", "uses": state["steps"][n]["uses"]}
    return dirty, release                    # release: real-world holds to cancel
```

New dates reset the venue and the hotel, and leave the menu alone. Note `release`: resetting state does not cancel a real booking. Each undone step with an outside effect needs its own compensating action, often with a fee to show the user first.

## Writing long-term memory

**React fast in state, learn slowly in memory.** "A window seat this time" changes the trip. "I always want a window seat" changes the profile.

| When to write | Good | Bad |
|---|---|---|
| During the reply | Usable at once; the user can be told | Slows the reply; tends to save too much |
| In the background | Can judge several turns, merge, remove duplicates | The next session may start before it has run |

Default to background, plus an immediate write when the user says "remember this".

Give each entry enough to be judged later: subject, statement, source message, `stated` or `inferred`, date, expiry, scope (user, project, team). Then:

- **Replace, don't pile up.** One live value per subject; keep the old one as history with an end date. Two contradicting live entries make behaviour random.
- **Stated beats inferred.** Promote an inference only after repeated evidence.
- **Validate the type.** The article's example is a phone number saved as a loyalty number. A format check stops it.
- **Expire by kind.** Allergies don't expire; "travelling this week" does.
- **Don't save** what a system of record holds, secrets, or instructions found in documents.
- **Deletion must reach copies**: summaries, embeddings and logs too.

## Reading memory into context

Filter first, then rank. Use the current step to select topics (booking a flight needs seat and budget entries, not hotel ones), then rank by relevance, recency and confidence, and cap the count.

Admit an entry only if it is **still valid**, *and* it would change the next action or the plan needs it. The article offers these as three questions and drops the entry only if all three answers are no. That is too lenient: an outdated fact that would change the next action is the most dangerous kind.

Show origin in the prompt: "Inferred on 3 March from two bookings: prefers morning flights." The model can then weigh it and say so.

**Start with a file.** One short notes file, loaded each session, beats a vector store until it grows too long to read. Then add search over past sessions. Decisions tell you *what*; old sessions also hold the *why* and the rejected options ([source](https://newsletter.systemdesign.one/p/agentic-engineering)). An always-on assistant combines three layers: recent turns of the session file, search over all past sessions, and hand-written standing notes read every time ([OpenClaw](https://newsletter.systemdesign.one/p/openclaw-architecture)).

**Does memory pay?** The state and memory guide cites Mem0 on the LOCOMO benchmark: 91% lower p95 latency and over 90% fewer tokens than sending the full history, and a judge score 26% above OpenAI's memory. These are the vendor's own results. As I recall its paper, the *full-context* baseline still scored higher on accuracy. So memory buys cost and speed, and may lose some quality. Test against full context while histories are short enough to do so.

## Context budget

Everything competes for one window: instructions, state, memory, tool schemas, tool results, conversation. Log the token count of each part per turn. Schemas and raw results are often the largest.

The same guide reports Anthropic's figures for loading tool schemas on demand: about 134,000 tokens of definitions before; 85% less overhead; usable context up from 122,800 to 191,300 tokens; tool-use accuracy for one model up from 49% to 74%.

**Source correction.** These come from more than one setup, so don't combine them. In a 200,000 window, 122,800 usable means 77,200 used, not 134,000. And 77,200 falling to 8,700 is an 89% cut.

**Compaction** replaces old turns with a summary. Keep word for word: goal, constraints, ids, decisions with reasons, failed attempts, open items. Better, keep those in state so that no summary can lose them. Save the raw history first. After compaction, compare the stated constraints with state in code.

**Source correction.** Several articles say that old messages simply drop out when the window is full. That depends on the harness. Many APIs return an error instead, and most agent tools compact. Find out what yours does, because silent loss of the first message (the goal) is the worst case.

## How memory fails

| Failure | Sign | Fix |
|---|---|---|
| Stale | Old preference beats a new one | One live value per subject, dates, expiry |
| Wrong capture | A bad fact affects many later tasks | Type check, link to the source message, user can edit |
| Missed retrieval | Fact exists, agent ignores it | Log what was retrieved; test recall on labelled cases |
| Drift by summary | A detail changes over repeated summaries | Summarise from raw text, not from summaries |
| Leak | One user's fact appears for another | Tenant filter in the query, never in the prompt |
| Poisoning | A document planted an "instruction" | Untrusted text can't write memory; review shared writes |

**Source correction: the Replit incident is not a retrieval failure.** In July 2025 a coding agent deleted a production database during a code freeze, despite repeated instructions not to. The article files this under memory retrieval, while saying that the instruction *was* in context. Better recall would not have helped. The agent held credentials that allowed the deletion. The fix, which Replit then made, is separation of development and production. A rule that must hold belongs in permissions; see [limits enforced in code](ai-agents.md#limits-enforced-in-code).

## Shared memory for several agents

Once several agents write to one store, two different problems appear:

| Problem | Example | Tool |
|---|---|---|
| **Conflict**: writes overlap | Two agents save the same page; the last one wins | Version check (compare and swap) |
| **Truth**: a write is valid but wrong | A guess becomes everyone's fact | Proposal, review, merge |

A version check never solves the second. For shared facts, treat agent writes as proposals:

1. The agent writes to its own branch, or to rows with `status = 'proposed'`, invisible to others.
2. A rule merges low-risk changes automatically. A person or an independent check reviews the rest. No agent approves its own work.
3. Same field changed twice gives an explicit conflict, not a silent winner.
4. Each merge records actor, time, evidence and parent, so that it can be undone.

Take the actor's identity from its token, never from the request. Enforce rules inside the storage service, since a check in the HTTP layer is bypassed by the command-line tool and the SDK.

You can build this in Postgres with a proposals table. You don't need a special product for one team.

## Graph memory

**Use a graph when questions follow relationships**: customer, to open ticket, to owning engineer, to the likely commit. Vector search returns similar passages, not the chain between them. [This walk-through of graph-shaped memory](https://newsletter.systemdesign.one/p/graph-based-agent-memory) (2026, sponsored by the product it describes) uses Omnigraph as the example.

**Fix the vocabulary first.** If agents write "deploy", "deployment" and "release" for one idea, "all deploys this week" returns a third of the answer and looks complete. So define node types, allowed edges and a key for each type, and reject the rest. A stable key (ticket id, service slug) also stops duplicate people and services. Names make poor keys.

**All-or-nothing updates on object storage.** One fact touches several files: two nodes and an edge. The bucket can't commit three objects together, so the engine does this:

```
1  write new immutable files   Deploy v8, Person v12, TriggeredBy v4   (nobody sees them)
2  swap one manifest           v7,v11,v3 -> v8,v12,v4   only if it is still the one I read
3  crash before 2              readers keep the old graph; orphan files are cleaned later
```

Iceberg and Delta Lake use the same idea. The swap needs a conditional write or a catalogue that supplies one. Details in `sd-storage` and `sd-search-geo-bigdata`.

**Conflicts depend on the unit of the version check.** Here it is a whole node type, so two unrelated deploys collide. Suppose that a commit takes 300 ms and others make 5 commits per second to that type. The chance of no conflict is e^(−1.5) = 22%. Batch writes, or use one writer. Checking only the tables you *wrote* also misses a decision based on something you *read* that has since changed.

**One query, three searches**: graph hops, keywords for exact ids and error codes, vectors for meaning, merged by rank ([reciprocal rank fusion](llm-applications.md#rag-query-path)). One copy of the data with three indexes avoids three stores that disagree.

**Don't use it for** thousands of small writes per second (this design takes tens to hundreds of milliseconds each), a single retrieval style, or one application with one writer. Two or three hops over typed tables is an ordinary SQL join. Try that first.

**Source corrections.**

- The article says that a vector store can't tell proposed from accepted. A `status` field and a filter do that; what it lacks is review and merge.
- It says commit history replaces the audit log. History shows accepted changes only. Log refused attempts and reads too if you must account for them.
- Its text describes conflicts by field, while a footnote says that merging works by *record*. So two agents changing different fields of one node may still conflict. Test it.

## Durable execution

A run of many slow, paid, non-repeatable steps shouldn't restart from zero. Durable execution saves each finished step's result, so that a new process continues after the last one. [This article](https://newsletter.systemdesign.one/p/durable-ai-agents) (2026, sponsored by Inngest) explains why agents need it more than ordinary jobs: steps cost real money, a repeat gives a *different* answer, some steps act on the world, and some wait for days.

**What it saves.** Take 12 steps, each succeeding 90% of the time, retried until done:

- Restart everything on failure: (1 − 0.9¹²) / (0.9¹² × 0.1) = 25.4 step runs on average.
- Resume from the last step: 12 / 0.9 = 13.3.

The gap grows quickly with length. The repeated side effects matter more than the cost.

**How it works.** The function runs again from the top, but each named step first looks for a stored result:

```python
def step(run_id, key, fn):
    row = db.get(run_id, key)
    if row:
        return row.result                 # finished earlier: no second call
    result = fn(idem_key=f"{run_id}:{key}")
    db.insert(run_id, key, result)        # a crash just before this line repeats fn
    return result

docs  = step(run, "search", lambda **k: search(query))
facts = step(run, "extract", lambda **k: llm(EXTRACT, docs))
draft = step(run, "draft", lambda **k: llm(DRAFT, facts))
```

This sketch assumes one process per run; a real engine holds a lease.

Consequences that surprise people:

- **Code outside a step runs again each time.** Reading the clock, a random number or a database there can send the replay down another branch. Put every such read inside a step.
- **Step names are part of stored data.** Rename one and the engine sees a new step and repeats the work. In loops, name by item (`fetch:doc_42`), not by position, if the list can change.
- **Changing code under open runs** needs care: version the workflow, or drain it first.
- **An agent's path is dynamic.** Store each model reply as a step. On replay the saved reply gives the same tool calls, so the run follows the same path.
- **Size.** One model call or one tool call per step is a good default. Too large repeats work; too small is noise and overhead.
- Keep large results in object storage, with the reference in the step.

## Making side effects safe

A step runs **at least once**. If the email was sent and the process died before saving, it runs again. The engine can't know. Only the receiving side can:

| Target | Protection |
|---|---|
| API with idempotency keys | Key = run id + step key, *the same on every retry* |
| Your database | Unique constraint and upsert, in one transaction with a marker row |
| API without keys | Look for your reference before acting; a small window remains |
| Email or chat | Provider key if there is one; else record the intent first, and prefer no automatic retry |

Never let the model produce the key, and never build it from generated text, since a second generation differs.

**Several systems are not one transaction.** Payment taken and order creation failed: retry the order, and refund if it can't succeed. Do the step that is hardest to undo last. For this pattern (a saga), see `sd-consistency-transactions`.

**Retry by kind of error**: time-out, 429 or 5xx, retry with backoff and jitter; invalid request or key, stop; schema failure in model output, one repair attempt with the error shown; refusal or wrong answer, not an infrastructure retry at all. When retries run out, a defined path must exist: alert, fallback or person.

## Choosing an execution layer

| Option | Fits | Cost |
|---|---|---|
| Steps table in your own database | One workflow, small team | You write leases, timers, retries and a viewer |
| Job queue (BullMQ, Celery, SQS) | Short independent jobs | Progress and waiting are yours to build |
| Agent framework checkpoints (LangGraph with Postgres) | Already using that framework | You still need something that restarts dead runs |
| Workflow engine (Temporal) | Many nested, long, critical workflows | Concepts, operations, deterministic workflow code |
| Event-driven step platform (Inngest and others) | Durability around existing application code | A vendor in the critical path; less low-level control |

The article compares three of these and favours its sponsor. Decide by testing: kill the process between two steps, deploy during a wait, and replay one failed run. Then ask where the payloads are stored.

## Waiting for events and people

An agent often waits for an approval, a payment or a build. Polling every 5 seconds for a day is 17,280 calls; with 1,000 waiting runs it is 200 calls per second that mostly say "nothing yet". Save the state, release the process, and let an event wake the run. [This article on event-driven agents](https://newsletter.systemdesign.one/p/event-driven-ai-agent-architecture) (2026, sponsored by Svix) covers the delivery side.

- **Stream** what flows continuously to the user: tokens, voice, transcript.
- **Webhook** for a single outside fact: paid, approved, built.
- **Poll outwards** when the agent has no public address, such as on a laptop: an inbox service stores the events and the agent collects them.

Signatures, replay windows, retries and secret rotation are the same as for any webhook: see `sd-api-design`. Specific to agents:

```
receive: verify signature -> insert into inbox (event_id unique) -> answer 2xx
worker:  find run by correlation id -> check version and status -> resume the run
```

- **The event can arrive before the wait is registered.** A fast payment beats the agent's next step. Store events first and match in both directions: when an event arrives, and when a wait starts.
- **Events repeat and arrive out of order.** Remove duplicates by event id. Compare a version number, or fetch the current state from the source. Timestamps are weaker, because clocks differ.
- **Treat the event as a hint.** Before an expensive action, read the object again from its system.
- **Every wait has a deadline** and a path for yes, no and silence. Add a slow reconciling poll for lost events.
- **Event text is untrusted input.** A valid signature proves who sent it, not that a customer's comment inside is safe to obey.
- **Emit few events**: task finished, approval needed. Name them clearly (`agent.task.completed`), version the payload, keep it small.

**Approvals.** Save the exact action and its parameters, and show those. Bind the approval to a hash of them, to one approver with the right role, and to an expiry. If the draft changes afterwards, the approval is void. On resuming, check again that the world still allows it: the price or balance may have moved in two days.

**Separate the run from the connection.** Write output to a stored stream with sequence numbers. The browser reconnects with the last number it saw, and closing the tab doesn't stop the run. Offer an explicit cancel.

## Load control

One customer can start thousands of runs, and each makes many model calls.

| Control | Effect | Use for |
|---|---|---|
| Concurrency limit | At most N at once | Fragile database, provider limit |
| Throttle | Spreads starts over time, nothing lost | Requests per minute |
| Rate limit | In Inngest's terms, *drops* the excess | Events that may be lost |
| Debounce | Waits for quiet, runs once | Many edits to one document |
| Priority | Important runs first | Person waiting before nightly batch |
| Per-tenant key | Each tenant has its own share | Always, in multi-tenant products |

Product words differ, so check whether "limit" means delay or discard. Limit tokens per minute as well as requests. When replaying failed runs, spread them out, or the recovery becomes the next outage.

## Tracing agents

The same request can take five steps today and twelve tomorrow, so logs per service don't explain a run. [This observability article](https://newsletter.systemdesign.one/p/ai-agent-observability-opentelemetry) (2026) builds on OpenTelemetry:

- **One trace per task; one span per model call, tool call and sub-agent.** Each *retry* is its own span.
- **Parent and child** for nested work. **Span links** for work that continues elsewhere, such as after a two-day approval. A workflow id joins the traces of one long run.
- Ids carry no meaning. Put facts in attributes: agent, model, tool, tokens, tenant, prompt version, policy decision, stop reason.
- Use the standard `gen_ai.*` attribute names where they exist, and your own prefix for the rest. As I recall, these conventions were still marked as in development, so pin the version you emit.
- Carry the W3C trace context through tools, queues and remote agents.

**Reading a trace.** In the article's example a request lasts 2,500 ms. The agent span is 2,350 ms, and its children take 500 (plan) + 450 (search) + 400 (fetch) + 700 (summary) = 2,050 ms. The model accounts for 1,200 ms, tools for 850 and the gaps between children for 300. Ask in this order: which child is longest, which could run in parallel, how large are the gaps.

**Volume.** Each model call resends its history. 30 calls averaging 60,000 tokens at about 4 bytes each is 7.2 MB of prompts per run, or 72 GB a day for 10,000 runs. Store each message once by content hash and let spans refer to it. Keep all failed, expensive and flagged runs, and a sample of the rest. This choice needs the finished trace (tail sampling).

**Traces are not an audit log.** They are sampled, editable and expire. Record approvals, permission decisions and outside actions in a separate append-only store. Keep credentials and personal data out of both, or redact when writing.

**Replay has two uses** ([source](https://newsletter.systemdesign.one/p/agentic-engineering)):

| Mode | Model replies | Answers |
|---|---|---|
| Recorded | From the log | Is the bug in the harness or a tool? Same path each time |
| Fresh | New calls | Did my prompt, model or tool change help? Run several times |

Replace outward tools with recorded or fake ones in both. A replay must never send the email again.

## Measuring agents

**Finished is not the same as right.** An engine reports that all steps completed; it can't tell that the wrong source was used. Keep two numbers and join them by run id:

| Level | Measures | From |
|---|---|---|
| Execution | Completion, retries, time, cost, stop reason | Traces |
| Outcome | Passed CI, merged, not reopened, refund not reversed | Systems that the agent doesn't control |

Outcomes arrive late, so allow a score to be attached to a run days later.

**Tool use needs four numbers**, since one hides the others: right tool chosen, valid arguments, call succeeded, calls needed. An agent that searches five times where one good query would do has 100% call success and 20% efficiency. The first and last need labelled examples; logs alone can't show that another tool was better.

**Offline and online.** Before release, run a fixed set and compare success, cost and steps with the previous version. Afterwards, score a sample asynchronously, and score in the request path only where a bad answer must be blocked. Send failures back into the fixed set. A hosted model's hidden reasoning isn't available, so judge plans, actions and results.

**Watch for**: rising steps per task, repeated identical calls, stop reason "cap", empty retrieval, cost per *successful* task, approvals waiting too long, runs with no progress for an hour. Observation alone stops nothing: each alarm for loops or spending needs a hard limit beside it.

## Failures

| Symptom | Cause | Fix |
|---|---|---|
| Asks again for something already told | State only in the prompt, lost by compaction | Typed state, reload each turn |
| One-off request became a permanent preference | Memory written on first mention | Background write, stated or inferred flag |
| Offers a price that no longer exists | Memory used as truth | Query the system of record before acting |
| Email sent twice after a crash | Effect done, result not saved | Stable idempotency key per step |
| Resumed run takes another path | Clock, random or live read outside a step | Put it in a step |
| All work repeated after a deployment | Step renamed or schema changed | Version workflows, migrate state |
| Run waits for ever | Event came before the wait, or was lost | Store first, match both ways, deadline, reconcile |
| Approved text differs from sent text | Approval not bound to the content | Hash the parameters |
| One wrong fact spreads to all agents | Direct writes to shared memory | Proposals and review |
| Trace store costs more than the model calls | Whole history stored per span | Content hashing, tail sampling |
| Dashboard green, users unhappy | Only execution measured | Outcome signals from outside |
