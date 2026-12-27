# Prompt and context engineering

Contents: Which one is at fault · Writing the prompt · Examples in the prompt · Reasoning instructions · Tool-use rules in the prompt · Sampling settings · Structured output · What fills the window · Assembling context at run time · Keep, cut, place · Loading up front or on demand · Long tasks · Cost and latency of context · Testing · Failures

A prompt is what you write once. Context is everything the model reads for this call: rules, examples, history, documents, tool results and state. [llm-applications.md](llm-applications.md) has the short rules for prompts, caching and injection. [rag-and-vector-search.md](rag-and-vector-search.md) covers fetching documents. Storing memory between sessions is in [agent-memory-and-operations.md](agent-memory-and-operations.md).

## Which one is at fault

Read the exact text sent to the model for a failed case, then ask: *could a careful person who knows only this text have answered correctly?*

| Answer | Problem | Work on |
|---|---|---|
| No, a fact is missing | Context | Retrieval, a tool, user profile, or a question to the user |
| No, two parts contradict each other | Context | Precedence, versions, removing the old one |
| Yes, but only after a long hunt | Context | Cut, reorder, shorten tool results |
| Yes, but the request was open to two readings | Prompt | State task, audience, limits, format |
| Yes, clearly | Model or method | Stronger model, smaller steps, a tool for the exact part |

**Case.** [This comparison](https://newsletter.systemdesign.one/p/context-engineering-vs-prompt-engineering) (2026) tells of a travel assistant asked for a hotel in Paris for a conference. It books in Paris, Kentucky. No wording fixes that. The missing facts were the user's home city, the conference location, and the company's hotel limit. One look-up of the conference settles the first question. It is an illustrative story, not a published incident, but the test above finds this class of fault quickly.

## Writing the prompt

Treat a prompt as named parts. When output is wrong, find the part that is missing or unclear and change only that; rewriting everything hides what helped ([source](https://newsletter.systemdesign.one/p/prompt-engineering-guide), 2026).

| Part | Leave it out and the model guesses |
|---|---|
| Task, one verb and one object | What to do |
| Audience and purpose | Depth, tone, vocabulary |
| Facts to use, and whether others are allowed | Content, sometimes invented |
| Limits: length, scope, what to refuse | How much, how far |
| Output format | Layout, field names |
| What to do when input is missing or odd | It fills the gap |

- Start short, run real cases, and add a rule only for a failure you saw. Rules that are too strict break on unusual input; rules that are too vague give a different answer every time.
- Say what to do, not only what to avoid. Give the reason for a rule that looks arbitrary, so that the model can apply it to cases you didn't list.
- A role line ("you are a tax clerk") sets vocabulary and tone. It adds no knowledge.
- Keep one owner for each rule. The same rule in the system prompt, a tool description and an example drifts apart.

**Source correction.** The guide says that a language model can't ask follow-up questions. It can, if the prompt allows it. For actions with a cost, list the required fields and tell it to ask for a missing one. In a batch job, where nobody will answer, return a `needs_input` status instead.

## Examples in the prompt

Examples show the model a pattern for this call only. Nothing is learned; leave them out of the next call and the effect is gone.

- **Pick examples for coverage, not number.** If all your support examples are plain praise or plain complaint, a sarcastic review has no pattern to follow. [Another article](https://newsletter.systemdesign.one/p/advanced-ai-concepts-explained) (2026) gives the matching trap: when every billing example contains "invoice", the model may key on the word.
- Include one unclear case, one that should be declined, and one of each rare class.
- Vary order and length. Models copy accidental features such as answer length or the last label shown.
- Start with two to five. With hundreds ("many-shot"), consider fine-tuning: 200 examples of 60 tokens add 12,000 input tokens to every call. A cached prefix cuts the price, not the space.
- Never use examples from the test set in the prompt.
- For many classes, retrieve the few examples nearest to the input rather than sending all.

## Reasoning instructions

Asking a general model to work step by step helps on multi-step problems. It costs output tokens and delay, and does little for look-ups, extraction or rewriting.

- **Reasoning models already do this.** An explicit "think step by step" adds little, and a prescribed sequence can hurt. State the goal, the limits and how the result will be checked; set effort through the provider's parameter.
- The visible reasoning is generated text. It isn't a reliable account of why the model answered as it did, so don't use it as an audit record.
- Arithmetic, dates and counting belong in a tool.
- If code reads the answer, keep reasoning in a separate field or before a clear marker.

## Tool-use rules in the prompt

"You have a search tool, use it to answer" gives no rule for when to search, how to judge a result, or when to give up. The [prompt guide](https://newsletter.systemdesign.one/p/prompt-engineering-guide) fixes a looping assistant by adding all three. The same idea for an order-status assistant:

```
Tool: find_order(query)
Use it only when the customer asks about a specific order.
Before calling, name the fact you need.
After each result, decide: does it contain that fact?
  yes -> answer, quoting the order id
  no  -> change the query (other id, email, date range); never repeat one
At most 3 calls. Then say what you could not find and offer a person.
```

A prompt makes this likely, not certain. Put the cap of three and the repeat check in the loop's code as well ([stopping](ai-agents.md#stopping)).

## Sampling settings

Temperature changes how often less likely tokens are picked. It doesn't change what the model knows. [Part 3 of a concept series](https://newsletter.systemdesign.one/p/advanced-ai-concepts-software-engineers) (2026) warns against using it as a quality dial: low isn't more accurate, and high isn't more original.

| Task | Start with |
|---|---|
| Extraction, classification, SQL, tool arguments | Lowest setting |
| Conversation, drafting | Provider default |
| Names, ideas | Higher, ask for many, then filter |

- Change temperature or top-p, not both.
- Some reasoning models fix or ignore these settings. Check the model's documentation.
- **Temperature 0 isn't a promise of identical output**, although [a widely read glossary](https://newsletter.systemdesign.one/p/llm-concepts) (2025) says so. Batching and version changes can still alter the text ([internals](llm-internals.md)). Test for meaning, not for equal strings.

## Structured output

Constrained decoding makes output fit a schema. It says nothing about whether the values are right.

- Give the schema a legal way to be unsure: a nullable field, or an `unknown` class. Without one, the model must choose a wrong value.
- Keep enums short and describe each value.
- Handle refusal and cut-off output separately. A response stopped by the token limit can be invalid or incomplete.
- Then check in code: does the id exist, do line items add up to the total, is the date in range?
- If strict format lowers quality on hard questions, let the model answer freely first and convert in a second, cheap call.

## What fills the window

| Part | Grows with | Usual defect |
|---|---|---|
| System rules | Every incident someone patched | Contradictions, dead rules |
| Tool definitions | Each connected server | Many tools never used here |
| Examples | Good intentions | Near-duplicates |
| History | Turns | Settled topics still present |
| Documents | Top-k setting | Same passage three times, old version |
| Tool results | Each step | Raw API response |
| Output and reasoning | Task | No room reserved |

Input and output share the window in most systems, so reserve space for the answer first.

[Context engineering 101](https://newsletter.systemdesign.one/p/what-is-context-engineering) (2025) uses the name **context rot** for what happens over a long run: earlier results stay, the current step no longer needs them, and useful facts are harder to pick out. The aim is the smallest set of tokens that still contains what the step needs. A bigger window delays the hard limit but not this effect.

**Source correction.** [An introduction to AI concepts](https://newsletter.systemdesign.one/p/ai-concepts) (2026) calls an LLM a kind of non-deterministic database. The picture misleads design: a database returns stored rows or nothing, while a model always returns something plausible. The article's other picture, context as RAM that is empty at the start of each session, is the useful one. It leads to the right question: what must be loaded now, and where is it kept the rest of the time?

## Assembling context at run time

Build the context in code for each call from four sources: **memory** (recent turns, stored facts about the user), **retrieved documents**, **state** (where the process stands) and **tool results**. Example for a shop's returns assistant:

```
[rules]      Decide on returns using POLICY and ORDER only. If they
             conflict or a field is missing, ask one question.
[tools]      get_order, create_return_draft
[policy]     id=RET-7 v12 valid_from=2026-05-01: 30 days, unopened; ...
[user facts] country=DE; prefers email
[history]    older: "customer reports a dent"; last 3 turns verbatim
[state]      phase=checking  have=[order_id]  need=[item_condition]
[order]      9912, delivered 2026-11-20, 1 kettle, EUR 49   (tool, untrusted text fields)
[question]   "can I still send it back?"
```

- Give each block a source, version and date, so that conflicts can be resolved and answers traced.
- State should come from your database, not from the model's reading of the chat.
- **State in the prompt informs; it doesn't enforce.** The travel article says that a state block prevents the agent from booking too early. It only makes that less likely. The booking tool itself must reject a call without a recorded approval, and must check the price limit. Likewise, a policy excerpt in the prompt doesn't enforce a spending cap.
- Say what the assistant should do when a source fails. In that article's example the look-up is retried twice, then the user is asked. That is better than going on without the fact.
- **Bad retrieval can be worse than none**: you pay for tokens that mislead. Send nothing when nothing passes the relevance threshold.

## Keep, cut, place

Two different orders are often mixed up.

**Order of keeping, when space is short.** The travel article ranks: rules, current state, latest tool results, governing documents, user facts, older history, examples. The reasoning is by damage: a lost example shifts the format, a lost policy allows a forbidden booking. Two adjustments:

- Rank by damage *in your system*. For an extraction job without history, examples may matter most.
- Never cut a governing document in the middle. Keep the whole clause or fetch a smaller one.

**Order of placing, for cache and attention.** Prefix caches match from the start, so stable text goes first even if it is the first to be cut:

1. Rules, tools, examples (same for all users)
2. Per-tenant or per-session documents
3. History, append only
4. State, fresh tool results, the question, and a one-line reminder of hard limits

The sample prompt in that article puts live state near the top. This works, but breaks the cache for everything after it. Move it to the end.

```python
def assemble(parts, window, reserve_out):
    """parts: dicts with name, text, keep (1 = never cut), place, shrink"""
    room = window - reserve_out
    used = sum(tokens(p["text"]) for p in parts)
    for p in sorted(parts, key=lambda p: -p["keep"]):    # cut the least important first
        if used <= room:
            break
        if p["keep"] == 1:
            continue
        smaller = p["shrink"](p["text"])                 # summary, top-n or ""
        used -= tokens(p["text"]) - tokens(smaller)
        p["text"] = smaller
    if used > room:
        raise ContextTooLarge(used, room)                # never truncate rules silently
    return "\n\n".join(p["text"] for p in sorted(parts, key=lambda p: p["place"]) if p["text"])
```

Log the size of each part per call. The part that grows without limit is your next incident.

## Loading up front or on demand

| | Up front | On demand |
|---|---|---|
| How | Fetch once, then answer | The model asks for more while it works |
| Good for | Clear questions, one round, tight latency | Research, code, investigation |
| Weakness | Commits to one early guess | More rounds; must know when to stop |
| Injection exposure | Your chosen sources | Whatever it decides to open |

Most systems do both: a small fixed base (rules, profile, table of contents), then tools for the rest.

**Progressive disclosure** keeps on-demand loading cheap: list titles and ids, then summaries, then full text. Example: 50 search hits at 40 tokens each are 2,000 tokens. Opening three at 1,500 adds 4,500. Loading all 50 in full would be 75,000. Design tools for this: `search` returns ids and one line each, `open(id, section)` returns text.

## Long tasks

When a task produces more text than fits, [the 101 article](https://newsletter.systemdesign.one/p/what-is-context-engineering) names three techniques:

| Technique | Use when | What you can lose |
|---|---|---|
| **Compaction**: summarise and go on | One long conversation | A detail that seemed minor |
| **Notes outside the window**, updated as it works | Checkpoints, several sessions | Whatever wasn't written down; stale notes |
| **Sub-agents** that return short summaries | Independent parts that need deep reading | Detail and nuance; coordination cost |

Start with the first two. Splitting is covered in [ai-agents.md](ai-agents.md#one-agent-or-many).

**Compaction rules**

- Keep word for word: goal, hard limits, decisions with reasons, ids and paths, open questions, the latest few turns.
- Drop: tool output already used, repeated attempts, settled side topics. Keep failed approaches as one line each, or they are tried again.
- Save the full transcript under an id before compacting, so that a lost detail can be fetched.
- Clear old tool results first. That is often enough, and safer than a summary.
- Trigger early (for example at 70% of the window), since the summary needs room too.
- Avoid summaries of summaries. If each pass keeps 90% of what matters, four passes keep 0.9⁴ = 66%. Rebuild from the notes and the saved transcript.
- Compaction rewrites the prefix, so the next call misses the cache. Do it rarely and in one go.

Test it: ask ten factual questions about the session before and after, and compare.

## Cost and latency of context

Input tokens are paid on every call. At an assumed 10 dollars per million, a 10,000-token context over 100,000 calls is 1 billion tokens, or 10,000 dollars. Filling a 128,000-token window once costs 1.28 dollars, and 20 turns like that 25.60. Caching lowers this for the stable part only.

More input also means a longer wait for the first token. So a part of the context must earn its place: remove it, run the evaluation set, and keep it out if nothing changes.

## Testing

- **Ablation**: drop each part in turn. Parts without effect go.
- **Position test for long context**: put the same needed fact near the start, middle and end, at two or three lengths. A document that fits isn't a document that is used.
- **Distractor test**: add a passage that looks relevant but is wrong, such as last year's policy.
- **Missing-fact test**: remove the needed fact. The right answer is now a question or "not found".
- **Long-session test**: state a limit in turn 1, and check it in turn 40, after compaction.
- Store prompt version, context parts and token counts with every trace.

Run changes of wording against the whole evaluation set. With 200 cases, a 3-point gain is noise ([evaluation](llm-applications.md#evaluation)).

## Failures

| Symptom | Cause | Fix |
|---|---|---|
| Fluent answer about the wrong thing | Ambiguous request, no look-up | Fetch the deciding fact, or ask |
| Follows an outdated rule | Two versions in context | Validity filter, one owner per rule |
| Ignores a limit late in the session | Buried or compacted away | Restate near the end; enforce in code |
| Repeats the same search | No rule for judging results | Decision rules plus code cap |
| Copies wording or length of an example | Examples too alike | Vary them |
| Invents a value for a required field | Schema has no way out | Nullable or `unknown` |
| Cache hit rate falls after a release | Changing text moved to the front | Stable first; test the prefix in CI |
| Quality drops as features are added | Tools and rules pile up | Ablation, load on demand |
| Acts before approval | State only in the prompt | Check in the tool |
