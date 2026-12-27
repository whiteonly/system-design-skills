# LLM product designs

One design so far: a chat assistant like ChatGPT. It is a normal chat product with one abnormal dependency: each request occupies expensive hardware for many seconds. For what happens inside the model server, retrieval, agents and evaluation, go to `sd-ml-systems` (`llm-internals.md`, `serving.md`, `llm-applications.md`).

## Design a chat assistant like ChatGPT

**The one hard thing.** Matching unpredictable demand to a fixed, costly pool of accelerators while tokens keep flowing to the user. Storage and connections are large but ordinary.

**Scope.** Accounts, conversations with history, send a message and see the answer appear as it is written, stop, regenerate, limits by plan, moderation. Out at first: files, images, voice, tools, web search, training the model.

Ask first: **do we run the model or call somebody's API?** It decides half of the design. Then: scale, free and paid plans, how long history is kept, whether answers may be used for training, and languages.

### Estimates

Inputs from the [ChatGPT design article](https://newsletter.systemdesign.one/p/chatgpt-system-design) (Simonyan, February 2026), rounded for the exercise: 1 billion weekly and 200M daily users, 2.5 billion prompts a day, 20% of them within the two busiest hours.

| Quantity | Sum | Decides |
|---|---|---|
| Prompts/s, average | 2.5B / 86,400 = 29k/s | |
| Prompts/s, peak | 500M / 7,200 s = 69k/s | Everything below |
| Streams open at peak | 69k/s x 20 s per answer = 1.4M | Gateway fleet: about 14 servers at 100k streams each, so 30-50 with headroom and regions |
| Message rows at peak | 2 per prompt = 139k/s | Too much for one relational primary |
| Text stored | 200M users x 12.5 exchanges x 600 B = 1.5 TB/day, 548 TB/year, before copies and indexes | Partitioned store, old conversations to object storage |
| Tokens generated at peak | 69k/s x 125 tokens (500 characters) = 8.7M/s | Accelerators, and so the budget |

> Source corrections. (1) The article sizes for 20M simultaneous connections, by assuming that 10% of daily users are chatting. That is the number of *open conversations*. A stream exists only while an answer is being written, so Little's law gives 1.4M from the article's own rate and duration. People reading or typing hold no stream. Its introduction gives a third figure, 11.4M. (2) Its bandwidth sum (6 Gbps) uses the 20M and counts only the letters. With an event wrapper of roughly 150 B per token, an answer is 125 x 150 = 19 KB, so at 69k/s about 1.3 GB/s or 10 Gbps. Still small. (3) 500 characters per answer is low for today's assistants. Triple it, and tokens, stream time and cost triple too, so ask for this number or measure it.

### API and data

```
POST /v1/conversations/{id}/messages   {client_message_id, parent_id, text}
   -> 200 text/event-stream:  started{message_id} · delta{seq, text} ... · done{finish_reason, usage}
GET  /v1/messages/{message_id}/stream?after_seq=212     resume a broken stream
POST /v1/messages/{message_id}/cancel
GET  /v1/conversations?before=   ·   GET /v1/conversations/{id}/messages?before=
```

- `conversations`: partition `user_id`, sort `updated_at`.
- `messages`: partition `conversation_id`, sort `message_id`; columns `parent_id, role, text, state (streaming | complete | stopped | failed), model, tokens_in, tokens_out`. The parent link turns edits and "regenerate" into branches of a tree, so nothing is overwritten.
- `usage`: an append-only ledger per user and model, separate from the fast counters used for limits.

All access is by user or by conversation, so partitioning is natural and no query crosses partitions.

### High-level design

```
client --POST, SSE back--> edge / LB --> gateway (auth, limits) --> chat orchestrator --> model router --> queue per model and class --> model servers
                                                                     |      |                                                      (continuous batching)
                                                                     |      +--> token buffer (short-lived, by message_id)
                                                                     +--> messages store (partitioned) · moderation · usage ledger
```

**One message, traced.**

1. The gateway checks the session and reserves an estimated token budget.
2. The orchestrator saves the user's message *before* anything else, keyed by `client_message_id`. A retry finds it and does not start a second generation.
3. It builds the prompt: fixed instructions, then a summary of older turns, then recent turns that fit the budget.
4. The input is moderated, in parallel with the start of generation if the first token must be quick; hold the output until the verdict arrives.
5. The router picks a model pool and queues the request.
6. Tokens go into the buffer with a sequence number, and from there to the client.
7. At the end the full answer and the real token count are stored, and the reservation is settled.

### Deep dive 1: the stream

One-way streaming over HTTP is enough: the client sends a prompt as a normal request and the answer comes back as server-sent events on the same response. WebSocket earns its price with voice or live collaboration.

> Source correction: the article gives the browser's `EventSource` as the client, with automatic reconnection. `EventSource` can send only `GET` and no request body or custom header, so it cannot post a prompt. Use `fetch` and read the response stream, or post first and open a `GET` stream by message ID. Reconnection is then your code. That is wanted here anyway, since a blind reconnect that repeats the request would generate, and bill, a second answer.

- **Separate the generation from the connection.** The model keeps writing into the buffer when a phone changes network, and the client resumes after the last sequence number. Keep the buffer for a few minutes, then rely on the stored message.
- **But cancel when nobody wants it.** Pressing stop must reach the model server and free its slot. For a lost connection wait, say, 30-60 s, then decide by product: finish for a paid user, cancel for a free one.
- **Buffering proxies** collect small chunks and destroy the effect. Switch buffering and compression off on this route, send a comment line every 15 s, and raise idle timeouts.
- **Group tokens** for 30-50 ms. The eye sees no difference, and the number of events and their overhead fall by a large factor.
- **Deploys** cut long responses. Drain gateways for longer than the longest answer.

### Deep dive 2: capacity and fairness

- **Admission.** A pool sustains a known number of tokens per second at the promised speed. Beyond that, queue briefly, then answer honestly "busy, try again" or offer a smaller model. Accepting everything makes every stream slow, and users who give up and retry add load.
- **Priority classes**: paid interactive, free interactive, background (titles, summaries). Weighted sharing, so free traffic slows first but never stops completely.
- **Limit by tokens as well as requests.** One prompt can cost a thousand times another. The output length is unknown at the start, so reserve the maximum allowed, then return what was not used.
- **Route by prefix.** Turns of one conversation share a long beginning. Sending them to a server that still has it in memory saves the reading phase; combine that with queue length, or one server becomes hot. (`llm-internals.md`)
- **Route by difficulty.** A small model for simple prompts is the largest saving in most designs, and needs evaluation so quality does not fall unnoticed.
- **Regions.** Keep the gateway and history near the user. The model may be far away: 100-150 ms more before the first token is minor against a target of 2 s, so pool accelerators in a few places and overflow between them.

### Deep dive 3: where conversations live

The article gives OpenAI's own setup as one PostgreSQL primary with 20 or more read replicas and no sharding, serving 800M users, on the argument that nine in ten operations are reads. As an interview answer this needs care:

> Source correction: the article calls 554 TB a year too much for a single PostgreSQL, and later stores users, conversations *and messages* behind a single primary. Both cannot hold. Replicas multiply reads, not writes, and every replica must also apply all writes. At this design's own rate the messages alone are 139k rows/s at peak. As far as we recall from OpenAI's engineering post of January 2026, the single primary is real, but write-heavy data that can be partitioned was moved to other, sharded stores. Check that post before quoting it.

The lesson that does transfer: *split by write pattern*. Accounts, plans and settings are small and read-heavy, so one primary with replicas and a cache lasts surprisingly long. Messages are append-heavy and always read by one key, so they go to a partitioned store from the beginning. The cache holds the recent turns of active conversations, because every prompt needs them.

### Deep dive 4: buy or run

The article's comparison at 2.5 billion messages a day: 159M USD a month through an API, against 52.4M USD to run 17,500 H100-class GPUs, with 525M USD of purchase cost. (Its introduction says 145M for the API.) These are its estimates, not OpenAI's figures. Check what they imply:

- API: 159M / 75 billion messages = 0.21 cents each.
- Own: 52.4M / 17,500 = about 3,000 USD per GPU and month, or 4.1 USD an hour.
- Load: 69k/s / 17,500 = 4 messages/s per GPU at peak, about 500 output tokens/s. Possible for a small or medium model with good batching, too optimistic for a very large one. Measure before believing any fleet size.
- The purchase alone takes 525 / (159 - 52.4) = 4.9 months of savings, if the 52.4M does not already include it. The article's free part does not say.

At a thousandth of this volume the API costs 159,000 USD a month, while a team to run GPUs around the clock costs a similar amount. So start with an API behind your own thin gateway, and move the steady base load first.

### Security and safety

> Source correction: the article lists end-to-end encryption as a requirement. The server must read the prompt to answer it, so this cannot be end-to-end in the usual meaning. Promise what you can keep: TLS, encryption at rest with keys per tenant, strict and logged staff access, retention limits, real deletion that reaches backups and caches, and a clear training opt-out. Confidential-computing hardware narrows the gap but does not close it.

Never cache answers across users unless the question is public and carries no history. Moderate the output too, in small windows as it streams, with a way to withdraw a message that is already visible. Treat pasted text and web pages as untrusted once the assistant has tools (`llm-applications.md`).

### Failures

| Failure | What the user sees | Design answer |
|---|---|---|
| Model server dies in mid-answer | A pause | Restart on another server with the text so far as a prefix, or mark as failed and offer "retry" at no charge |
| Accelerators full | A short wait, then a clear message | Admission, priorities, smaller model |
| Message store slow | History loads late; new chats still work | Do not lose the user's message: queue it durably |
| Limit counters down | Nothing | Fail open with rough local limits for paid users; keep a hard global cap, because each request costs money |
| Moderation down | Refusals or delay | Decide in advance; fail closed for risky categories |
| A whole region | Reconnect, last seconds lost | Conversations replicated; streams are not |

**Measure.** Time to first token (target under 2 s at p95), time between tokens, completed answers as a share of started ones, queue time by class, tokens per second per device, cost per conversation, prefix reuse. Availability of 99.9% allows 43 minutes a month, but count a stream that stops halfway as a failure, or the figure means nothing.

### Follow-ups

- **10x users**: the model fleet grows with tokens; the rest partitions. Look at routing and answer length before buying.
- **Long conversations**: the input grows with each turn, so cost per conversation grows roughly with the square of its length unless old turns are summarised or reused from the prefix cache.
- **Files and search**: retrieval beside the prompt builder. **Tools**: one message becomes several model calls, so make the run a stored state machine.
- **Memory across chats**: a separate store that the user can see and delete.
- **Voice**: now WebSocket or WebRTC, and a delay budget below a second.

**Level check.** Mid: streaming, storage, limits. Senior: finds that accelerators are the bottleneck, corrects the concurrency estimate, handles cancel and resume. Staff: decides buy or run with a break-even, sets priorities between plans, and plans the evaluation that makes cheaper routing safe.

The free part of the article stops before its message flow, cost section and growth to a billion users. The trace, deep dives, failures and follow-ups above are ours.
