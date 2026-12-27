# LLM applications: RAG, agents, evaluation, cost, guardrails

Contents: Choosing the approach · Prompt as an interface · RAG ingestion · RAG query path · RAG diagnosis · Agents · Tools · Memory · Multi-agent · Evaluation · Cost · Latency and reliability · Guardrails and security · The open stack · Operating · Failures

Deeper files: [prompt-and-context-engineering.md](prompt-and-context-engineering.md) for wording, examples and filling the window · [rag-and-vector-search.md](rag-and-vector-search.md) for ingestion, chunking, HNSW, GraphRAG and knowledge Q&A · [ai-agents.md](ai-agents.md) for agent design · [agent-memory-and-operations.md](agent-memory-and-operations.md) for state, memory and tracing.

## Choosing the approach

Climb only when evaluation shows the current step failing.

1. **No LLM**: rule, search, form.
2. **One prompt** with clear instructions, examples and a schema.
3. **Retrieval** when the model lacks facts (private, fresh, needs citation).
4. **Fixed workflow**: chain, route, run in parallel, generate-then-check. Steps known in advance.
5. **Agent**: the model picks the steps. Use when the path can't be listed, mistakes are recoverable, and results can be checked.
6. **Fine-tuning** for stable format, tone, a narrow skill or a smaller model.

| Problem | Fix |
|---|---|
| Doesn't know the fact | Retrieval or tool |
| Knows but formats badly | Schema, examples, then fine-tune |
| Reasons badly | Stronger model, decomposition, reasoning mode, tool for arithmetic |
| Too costly or slow | Smaller tuned model, routing, caching, shorter context |
| Must follow exact policy | Code around the model, not a prompt |

Fine-tuning is a poor way to insert facts: it is slow to update, can't cite and can't enforce access rights. [A glossary of 33 LLM terms](https://newsletter.systemdesign.one/p/llm-concepts) (2025) offers tuning on newer data as one cure for a knowledge cutoff. Use it for form and skill, and retrieval or search for freshness.

The step from 4 to 5 is about who picks the next action. [A beginner's concept list](https://newsletter.systemdesign.one/p/ai-concepts-explained-for-beginners) (2026) draws the line at a failed software test: a set sequence of summarise, classify and route is a workflow; reading the error, editing and running again until it passes is an agent. The second needs limits on permissions, spending and retries before it gets its first tool.

**If you do fine-tune** (in depth: [fine-tuning-llms.md](fine-tuning-llms.md))

- **Check preference pairs for truth and policy, not only tone.** [Part 3 of that series](https://newsletter.systemdesign.one/p/advanced-ai-concepts-software-engineers) shows the trap: a courteous reply beats a curt one, yet promises a refund that the customer isn't due. Train on it and the model learns to promise refunds.
- **Generated training data** needs filtering for wrong answers, repeats and unrealistic cases. Test on real examples only.
- **A distilled model** has only been taught what the teacher was asked, and copies its mistakes. Test outside the training topics.
- **An adapter belongs to one base model version.** Store the two together, and plan to train again when the base is retired.

## Prompt as an interface

- Version prompts with code, review them, test on every change.
- Order: stable rules, tools, examples, then documents, history, question.
- Mark untrusted text clearly as data. That helps but isn't a security boundary.
- Ask for a schema and validate it. A valid form can hold a wrong value, so check ids, sums and ranges in code. On failure, one repair attempt with the error, then fall back.
- Give an explicit way out: "not found" must be an allowed answer.
- Prompts tuned to one model may fail on its successor. Pin the version where the provider allows it, and run evaluations before upgrading.

## RAG ingestion

```
source -> change feed -> parse (layout, tables, OCR) -> clean, dedupe
 -> chunk (with title path) -> embed -> vector + lexical index
 metadata: doc id, version, owner, ACL, valid from/to, language, hash
```

- **Parsing decides quality.** Keep headings and tables; a table split from its header is noise.
- **Chunks**: follow structure, 200-800 tokens as a start, slight overlap. Search small, return the parent section. Prepend document title and section path, or a one-line generated context, so a chunk makes sense alone.
- **Updates**: hash each chunk and re-embed only changes. Propagate deletion and permission changes as urgently as content.
- **Sizing**: 2M documents × 1,500 tokens, 400-token chunks with stride 350: about 4.3 chunks each, 8.6M chunks. At 1,024 dimensions float32: 35 GB, or 8.8 GB as int8. This fits one machine; a dedicated vector database isn't automatically needed. If the data already lives in Postgres, start with its vector extension.

## RAG query path

1. **Understand**: rewrite follow-ups into standalone questions, extract filters (date, product), decide whether to retrieve at all, split multi-part questions.
2. **Retrieve** lexical and vector in parallel, 50-100 each, with tenant and permission filters *inside* the search.
3. **Fuse** with reciprocal rank fusion: rank 1 in one list and 3 in the other gives 1/61 + 1/63 = 0.0323, above rank 1 in a single list at 0.0164.
4. **Rerank** with a cross-encoder to 5-10. Often the best quality gain per effort.
5. **Assemble**: remove duplicates, order, add ids and dates, resolve conflicts by version.
6. **Generate** with citations to ids; decline when evidence is weak.
7. **Verify** that cited ids exist and support the claim (entailment model or judge) for high-stakes answers.

**Long context or RAG?** With a small, stable corpus that fits, put it all in and cache the prefix. Retrieval wins for large or changing data, access control and cost. Long inputs still lose details in the middle and distract the model.

**Beyond simple RAG**: agentic search (the model issues several queries and reads files) for hard questions, at more cost and delay. Graph-based summaries for "what are the themes" questions. SQL generation for numbers: never compute totals from retrieved text. Give SQL a read-only role, a semantic layer, row limits and time-outs.

## RAG diagnosis

Test each stage separately. Label 100-200 real questions with the passages that answer them.

| Observation | Fault in | Fix |
|---|---|---|
| Passage absent from corpus | Coverage | Add the source |
| In corpus, mangled | Parsing, chunking | Better parser, larger parent |
| Not in top 50 | Retrieval | Hybrid, query rewrite, tuned embeddings |
| In top 50, not in top 8 | Ranking | Reranker |
| In the prompt, answer wrong | Generation | Prompt, model, less noise |
| Answer right, unsupported by text | Grounding | Citation check, stricter instruction |
| Old version cited | Metadata | Validity filter |

Metrics: recall@k, MRR for retrieval; faithfulness, correctness, citation precision and correct refusal for answers.

A citation is a claim, not a check. It can fail in three ways, all named in [part 2 of the series](https://newsletter.systemdesign.one/p/advanced-ai-concepts-explained) (2026). Each needs its own test:

| Failure | Test |
|---|---|
| The source doesn't exist | Code: is the id among the passages sent? |
| It exists but doesn't support the sentence | Entailment model or judge, claim by claim |
| It supports the sentence but is out of date | Validity dates |

**Source correction.** The [33-term glossary](https://newsletter.systemdesign.one/p/llm-concepts) says that answer relevance measures retrieval and grounding. It measures only whether the answer addresses the question. An invented answer can be perfectly relevant. Faithfulness covers grounding, and recall@k covers retrieval; report all three.

## Agents

An agent is a loop: a model observes, chooses an action through a tool, sees the result, and stops when done or at a limit.

```python
def run(task, tools, model, max_steps=20, max_tokens=200_000):
    messages, used = [task], 0
    for _ in range(max_steps):
        reply = model(messages, tools)
        used += reply.tokens
        messages.append(reply.message)
        if not reply.tool_calls:
            return reply.message                # finished
        if used > max_tokens:
            return stop("budget")
        for call in reply.tool_calls:
            decision = policy.check(call)       # allow, ask a person, deny
            result = execute(call) if decision.allowed else decision.reason
            messages.append(tool_result(call.id, result))
    return stop("step limit")
```

**Reliability compounds.** At 95% per step, 20 steps succeed 0.95^20 = 36% of the time; at 99%, 82%. So shorten the path, check after each step, make steps reversible, and let the agent see and repair errors.

- **Verification** is what makes agents work: tests, compilers, schema checks, a second read of the changed record.
- **State** belongs in durable storage. Long runs need checkpoints, resumability and idempotency keys; a workflow engine helps.
- **Stopping**: step, token, time and money limits; detect repeated identical calls.
- **People**: approve irreversible or outward actions with the exact parameters shown. Too many prompts lead to reflex approval, so reserve them.

Older AI texts list simple reflex, model-based, goal-based, utility-based and learning agents. LLM agents are mostly goal-based with a model of state in their context; few learn between runs beyond stored notes.

## Tools

- Few, distinct, task-level tools beat a wrapper for each endpoint. Name parameters unambiguously, state when *not* to use the tool.
- Return compact, relevant results with ids and a way to page. Error text should say how to fix the call.
- Make writes idempotent, offer a dry run.
- Authorise as the *user*, on the server, for every call. The model must not choose the tenant id.
- Model Context Protocol (MCP) standardises tool connection. Third-party servers are third-party code whose descriptions enter your prompt: review, pin and sandbox them.
- Run generated code in an isolated sandbox with no credentials, restricted network and resource limits.

## Memory

| Kind | Store | Rule |
|---|---|---|
| Working | Context window | Summarise older turns; keep decisions, ids and open tasks verbatim |
| Files or notes | Workspace | The agent writes and re-reads; easy to inspect |
| Long-term facts | Database with source and date | Write on evidence, let users view and delete, expire |
| Past episodes | Searchable index | Retrieve similar solved cases |

Memory is an injection and privacy risk: a poisoned note persists. Never store instructions from untrusted content.

## Multi-agent

Reasons to split: separate contexts for parallel research, different permissions, or an independent reviewer. Costs: several times the tokens, lost detail in hand-over, conflicting edits. Default to one agent. If splitting, use one coordinator that owns the result, workers with narrow read-only jobs, and structured hand-over. The other arrangement in the source, person plus agent, is the most common in practice: the agent drafts and the person decides.

## Evaluation

Build this before tuning prompts. In depth: [llm-evaluation-and-guardrails.md](llm-evaluation-and-guardrails.md).

1. **Collect** 50-200 real cases, covering common, hard, adversarial and "should decline". Grow it from production failures.
2. **Grade cheaply first**: exact match, schema, unit tests, database end state, citations exist. [One introduction](https://newsletter.systemdesign.one/p/ai-concepts) (2026) says assertions won't do for LLM output, so a model must judge. That holds for open text only; most systems have many properties that plain code can assert.
3. **Model as judge** for open text: a rubric with separate yes/no items, reference answer if possible, judge from another model family. Check it against 100+ human labels (kappa, see [data](data-and-features.md)). Known biases: order, length, own style. Swap the order in pairwise tests.
4. **Agents**: score the final state and safety violations; review the path for cost and loops. Repeat each task several times. With a 70% success rate per try, all of 3 tries succeed only 34% of the time.
5. **Error bars**: 200 cases at 80% have a standard error of √(0.8 × 0.2 / 200) = 2.8 points, so a 3-point gain is noise. Use paired comparison.
6. **Online**: task completion, edits to drafts, retries, escalation, thumbs (sparse and biased), A/B.

Gate every change of prompt, model, retrieval setting or tool on this set, in CI. Public benchmarks shortlist models; they don't choose one.

## Cost

Monthly cost = requests × (input tokens × price_in + output tokens × price_out) × calls per request.

1M requests with 6,000 input tokens (1,500 fixed rules, 4,000 context, 500 question and history) and 400 output, output priced at 5× input. In units of one million input tokens: 6,000 + 400 × 5 = 8,000.

| Change | Saves |
|---|---|
| Prefix caching on the 1,500, reads at 10% of price | 1,500 × 0.9 = 1,350 (17%) |
| Context from 4,000 to 2,000 by reranking | 2,000 (25%) |
| Output from 400 to 250 | 750 (9%) |
| Route 60% to a model at a tenth of the price | 8,000 × 0.6 × 0.9 = 4,320 (54%) |

Other levers: batch interfaces for work without a deadline, exact-match result cache, semantic cache (only for public, non-personal answers with a strict threshold: near-identical questions can need opposite answers), and reasoning effort by task. Track **cost per successful task** and set budgets per user and per tenant. In an agent loop each step resends history, so tokens grow roughly with the square of steps unless cached or trimmed.

## Latency and reliability

- Stream; show progress for long work; do independent calls in parallel; cut output.
- Providers fail and throttle. Use time-outs, jittered retries only for retryable errors, a token-aware rate limiter, a second provider or model tested in advance, and a non-LLM fallback.
- Separate quotas for interactive and batch traffic.
- Jobs over about 30 s should be asynchronous with status and cancel.
- Don't retry a tool-using step blindly after a time-out: the action may have happened.

## Guardrails and security

**Assume prompt injection will succeed.** Any text the model reads (web page, email, document, tool result, image) can carry instructions, and no filter or prompt removes the risk. **A trusted user doesn't make the input safe**: an honest request to summarise a page brings in whatever its author wrote ([source](https://newsletter.systemdesign.one/p/advanced-ai-concepts-for-software-engineers), 2026). Signing in keeps strangers out; it doesn't stop this. Test with hostile text planted in realistic documents and tool results, and score the attempted *action* as well as the reply. Design so that success does little:

- Avoid giving one agent all three: private data, untrusted content, and a way to send data out. Remove one, or require a person.
- Least privilege per task, short-lived credentials held outside the model, allow-listed domains.
- Separate roles: one model reads untrusted text and returns only typed fields; another, which never sees the raw text, can act.
- Block exfiltration through links and images: don't render model-made URLs to unknown hosts.
- Treat output as untrusted input: escape HTML, parameterise SQL, never pass it to a shell.
- Enforce tenant isolation in retrieval, caches and memory.
- Keep secrets out of prompts; system prompts leak.
- Cap tokens, steps and spend, or attackers will spend for you.

The [OWASP list for LLM applications](https://genai.owasp.org/resource/owasp-top-10-for-llm-applications-2025/) is a good review checklist; check for the newest edition.

**Content controls**: input and output classifiers for policy, personal-data redaction, grounding checks. Measure both misses and false refusals. For regulated advice (medical, legal, financial) constrain scope, cite, and hand over to a person. Tell users that they are dealing with AI.

**Privacy**: check provider retention and training terms, region, and sub-processors. Redact before sending. Traces contain everything, so restrict and expire them.

## The open stack

| Layer | Options the source names, plus notes |
|---|---|
| Interface | Next.js for products, Streamlit for internal demos |
| Service | FastAPI; orchestration libraries such as LangChain; Metaflow for data and training workflows |
| Local model running | Ollama on a desktop; vLLM or SGLang for multi-user serving |
| Models | Llama, Mistral, Qwen, Phi, Gemma, DeepSeek families, from a model hub |
| Embeddings | Nomic, Jina, BGE and others: test on your own data |
| Vector data | Postgres with pgvector, Milvus, Weaviate, Qdrant; FAISS |
| Observability, evaluation | OpenTelemetry-based tracing, open evaluation tools |

**Source corrections.** Many "open-source" models are open-*weight* under custom licences with usage terms; read each licence. FAISS is a search library with no durability, access control or updates service, so it isn't an equal substitute for a database. Vercel is a commercial host. "Free" software still leaves GPU, storage and staff cost.

A framework is optional: a model client, a retrieval function and the loop above are little code and simpler to debug.

## Operating

Trace every step: prompt version, model id, retrieved ids and scores, tool calls and arguments, tokens, latency, cost, outcome. Roll back a *set* (model, prompt, schema, index, code), because an old model with a new input format may not run. Sample traces for human review weekly, tag failures, add them to the evaluation set. Release with shadow, canary and a switch back to the former prompt and model. Alert on cost per task, refusal rate, empty retrieval, tool error rate, steps per task, and judge score on sampled traffic.

### Two internal support assistants

**[Uber Genie](https://www.uber.com/blog/genie-ubers-gen-ai-on-call-copilot/) (2024)** answers questions in Slack support channels, which received about 45,000 a month. About a year after its September 2023 launch it was in 154 channels and had given over 70,000 answers. Design points to copy:

- They chose retrieval over fine-tuning because fine-tuning needs curated examples and repeated training as documents change.
- Each retrieved passage enters the prompt as its own block with its source URL, and the model must answer only from those blocks and cite them.
- Buttons under each answer (resolved, helpful, not helpful, not relevant) feed a metrics pipeline. Teams can also run a judge model over the logged answers for hallucination and relevance.
- **A second evaluation grades the documents.** A model scores each source page for clarity and says how to improve it. If the wiki is wrong, no retrieval tuning helps.
- One id follows each question through every service, so cost is known per request.
- **Access**: only sources already open to most engineers were indexed. That is simple and safe, but it does not extend to restricted documents. Those need the per-user filter described above.

Read the results with care. Helpfulness was 48.9% by its own users. The 13,000 hours saved is Uber's estimate, and works out at about 11 minutes per answer.

**[eBay Altus Care](https://www.ebayinc.com/stories/blogs/tech/altus-care-apply-chatbot-to-ebay-platform-engineering/) (2018)** did a similar job with keyword search and grammar rules, before LLMs. In 30 days 122 of 302 clicks on "report issue" (40%) were resolved without a person. Two of its ideas still apply:

- **Use context before asking.** It offered help for the page the user was on, and for the back-end error it had just seen, before any question was typed.
- **Never end in a dead end.** Every reply had two articles or the right team to contact.

So build the search-and-context version first. It is the baseline an LLM must beat.

## Failures

| Symptom | Cause | Fix |
|---|---|---|
| Confident wrong answer | No evidence, no way to decline | Retrieval check, allow "not found" |
| Good demo, poor production | Demo questions weren't real ones | Evaluation set from logs |
| Quality moved with no deploy | Provider alias updated, index changed | Pin, daily golden set |
| Agent loops | Unhelpful tool errors | Better error text, repeat detection |
| Answer uses a restricted document | Filter after search, stale permissions | Filter in search, permission sync |
| Bill doubles | History growth, retries | Budgets, compaction, caching |
| Users stop trusting it | Wrong once without a source | Citations, confidence cues, easy hand-over |
