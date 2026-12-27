# MCP and tool integration: servers, chat apps, embedded assistants

Contents: Choosing a connection · What MCP solves · Architecture · Tools, resources, prompts · Designing a server · Security · Apps inside a chat product · Your own chat assistant · Failures

General advice on tools, memory and injection is in [llm-applications.md](llm-applications.md). This file covers the connection between a model application and outside systems.

**Dates.** Protocol revisions, SDK names, field names and store rules change quickly. Everything product-specific below is dated by its article; read the current specification and SDK documentation before writing code.

## Choosing a connection

| Situation | Use | Why |
|---|---|---|
| Your own app, a few functions | Plain function calls in process | No protocol, process or network to run |
| One system, many AI clients | MCP server | Write it once |
| Coding agent with a shell, mature command-line tool | The CLI | Already documented and authenticated; output can be filtered before the model sees it |
| Users without a shell, or per-user sign-in | Remote MCP server with OAuth | Central control, no installation |
| Fixed steps, no judgement | Ordinary code or a workflow | A model adds cost and variance |
| No API at all | Browser automation | Last resort: slow, fragile, and acts with the person's session |

[An article on Claude Code's connections](https://newsletter.systemdesign.one/p/claude-code-mcp-vs-cli) (September 2026) lists four ways out: MCP servers, CLIs, plugins and slash commands. The last two are mostly packaging and triggers for the others. It leans towards a CLI for some jobs, because MCP servers can use more tokens and take more setup.

**When that holds.** Each connected server adds tool names, descriptions and schemas to the context. As an illustration, fifty tools at 300 tokens is 15,000 tokens before any work. Clients that load tool definitions on demand remove most of this, so measure in yours. The CLI's cost lies elsewhere: a shell can do anything the user can, which is far wider than a few typed operations. For a sensitive system, the narrow server is the better choice even when it costs more tokens.

**Unofficial tools.** The article drives NotebookLM through a community CLI that signs in by browser and saves the session to a JSON file. Such a file is as good as a password. Read the code, pin the version, use a separate account, and don't build a business process on it.

## What MCP solves

The Model Context Protocol was released by Anthropic in November 2024 and has since been adopted by others, including OpenAI. [A December 2025 deep dive](https://newsletter.systemdesign.one/p/how-mcp-works) states the problem as multiplication: N applications and M data sources need N × M custom integrations, while a shared protocol needs N clients and M servers. With 5 applications and 20 sources that is 100 against 25.

**What it standardises**: how to connect, list capabilities, call a tool, and read data. **What it doesn't**: what a tool means, whether its result is good, business permissions, rate limits, or the quality of descriptions. You still do that work, but once, on the server.

If there is one application and one source, N × M is 1. An MCP server then adds a moving part for nothing, unless a second client is realistic.

**Source correction.** The article suggests that changes in a data source no longer break the AI application, since capabilities are discovered at run time. Discovery handles *added* tools. Renaming a parameter, changing units or altering a result can still break prompts, saved workflows and evaluations. Version tools, add before removing, and run the evaluation set when a server changes.

**Automatic discovery is also a risk.** The article's example is a new "refund user" tool that agents find on their next connection. Nobody approved that. Pin or allow-list the tools an agent may use, and treat a new tool or an altered description as a change to review.

## Architecture

```
Host (chat app, IDE, your agent): owns model, conversation, consent
 |- Client A --- Server A --- Postgres
 |- Client B --- Server B --- issue tracker
```

- **Host**: decides what the model sees and which calls run. Consent and policy belong here.
- **Client**: a connector inside the host, one per server. It negotiates capabilities and handles the session.
- **Server**: translates protocol messages into native operations, such as a resource read into a SQL query. It runs locally as a child process or remotely over HTTP.

Servers don't see each other or the whole conversation, only what the host sends. The model is the path between them: text returned by server A can persuade it to call server B.

**Local or remote?**

| | Local process | Remote service |
|---|---|---|
| Good for | Files, developer tools, one user | Many users, central updates |
| Identity | The user's machine account | OAuth token per user |
| Main risk | Runs as you, with your files | Token theft, tenant mix-ups |
| Operate | Versions on every laptop | Like any public API |

**A detail the article merges.** Capability negotiation says *that* a server offers tools; separate list requests return them. Servers can also announce that the list changed. Specification revisions are dated and have changed the transport before, so check which revision your SDK speaks.

## Tools, resources, prompts

| Primitive | Who chooses it | For |
|---|---|---|
| Tool | The model | Actions and parameterised queries |
| Resource | The application | Readable context: files, records, documentation |
| Prompt | The user or application | Reusable templates with variables |

The article's free part covers resources and prompts and stops at tools. Client support is uneven: tools are the most widely supported, resources and prompts less so. If the model itself must fetch something, offer it as a tool.

## Designing a server

1. **Start from tasks.** "Find overdue invoices for a customer" beats five wrappers around REST endpoints.
2. **Write the description as a routing rule**: what it does, when to use it, when not to, units, limits.
3. **Tight schemas**: enums, ranges, required fields. Validate again on the server; the model's arguments are untrusted.
4. **Small results**: the needed fields, ids, a cursor, and a note when something was cut.
5. **Errors that teach**: "date must be YYYY-MM-DD, got 3/4/26", not "400".
6. **Separate reading from writing**, so the host can approve them differently. For writes, take an idempotency key and offer a preview.
7. **Take identity from the token**, never from a parameter.
8. **Log** caller, tool, arguments (redacted), result size, latency.

```json
{
  "name": "find_overdue_invoices",
  "description": "List unpaid invoices past their due date for one customer. Read-only. For payment history use list_payments. Amounts are in minor units.",
  "inputSchema": {
    "type": "object",
    "properties": {
      "customer_id": {"type": "string"},
      "min_days_overdue": {"type": "integer", "minimum": 1, "default": 1},
      "cursor": {"type": "string"}
    },
    "required": ["customer_id"]
  }
}
```

**Test it with a model.** Take 30 or more realistic requests, including some where no tool should be called. Record whether the right tool was picked, whether the arguments were right, and whether the task finished. Tools with similar descriptions are a common reason for wrong picks.

## Security

Installing a server means trusting its code, its descriptions and everything it returns.

| Threat | Control |
|---|---|
| Hidden instructions in returned pages or records | Treat results as data; don't combine private data and an outbound channel in that session without a person between |
| Malicious or later altered tool description | Allow-list, pin versions, compare definitions on update |
| Server acts with its own broad rights for any caller | Per-user tokens, authorisation on each call |
| Token meant for another service is accepted | Check audience, issuer and expiry; don't pass client tokens on to upstream APIs |
| Local server reads the disk | Sandbox, minimal environment variables |
| Approval fatigue | Auto-allow reads that are safe, ask on writes, show exact arguments |

Read-only isn't harmless: a read tool plus any way to send data out is enough for a leak. The connections article advises installing only servers you trust and reading each approval. That is necessary but not sufficient, because a trusted server can return hostile content.

## Apps inside a chat product

[ChatGPT apps](https://newsletter.systemdesign.one/p/apps-in-chatgpt) (January 2026) let a third party show an interactive widget in the conversation. OpenAI opened submissions on 17 December 2025. The earlier Plugins (March 2023 to April 2024) called an API and gave text back, with no interface of their own.

**Three parts**: your MCP server (tools and interface templates), your widget (HTML in a sandboxed frame), and ChatGPT as host, which picks tools and draws the widget.

```
user text -> host picks tool -> your server -> result + template reference
 -> host loads widget, passes data -> user clicks
     |- direct tool call: server answers, model not involved
     |- follow-up message: model decides the next step
```

**Choosing between the two click paths.** Use the direct call for predictable work such as opening details, paging or filtering: it is faster and costs no model turn. Use the follow-up message when the next step needs interpretation or the conversation must know about it. After direct calls the model may not know what the user is looking at, so pass back the state that matters.

**Fits**: short tasks that need live data or an action, such as search, choose, book. **Doesn't fit**: porting a whole web application. At that date one message could show one widget, either inline, full screen or floating (picture in picture).

**The widget's limits**, as listed in the article: no access to the host page, cookies or browser storage; network requests only to domains you declare; external links through the host. Keep secrets and business rules on the server.

**Source corrections** (from general knowledge of the Apps SDK and MCP; verify in the current reference):

- The article says the `structuredContent` field is for the widget and `content` for the model. **The model can read `structuredContent` too.** Data meant only for the widget goes in the result's `_meta`. Even that reaches the user's browser, so never put secrets in any of them.
- Its sample attaches the template reference to the tool *result*. It belongs on the tool's definition, as the article's own description of tools implies, so that the host knows the template beforehand. The content security policy likewise belongs to the template resource.
- The `window.openai` interface is specific to ChatGPT. An MCP extension for interactive apps now standardises this bridge. For more than one host, use the standard and treat vendor functions as optional extras.
- Validating that requests come from ChatGPT, as the article advises, isn't enough. The endpoint is public. Authenticate the *user* with OAuth and authorise each call.

**Platform risk.** The host decides when your app appears, and rules can change. Keep the logic in your own service so that the chat app is one more client. Measure how often the app is opened and how often the task is completed. For payments and bookings, show the exact terms for confirmation and make the action idempotent.

## Your own chat assistant

[A May 2026 design](https://newsletter.systemdesign.one/p/ai-chat-assistant) covers an assistant built on a model API (free part: motives, requirements, tokens, how models are trained).

**Buy or build?** Use an off-the-shelf product for personal use and prototypes. Build when the assistant is part of your product and needs its login, interface, user context, own guardrails or routing between models.

**The path of a message** (my outline; the article names context assembly, generation, memory and streaming as its layers)

```
browser -> your API (auth, rate limit, quota)
 -> assemble: rules, saved preferences, summary, recent turns, new message
 -> input checks -> model (stream) -> output checks -> browser over SSE
 -> store turn, tokens, cost, version -> update summary and memory
```

**Decisions to make**

| Decision | Default |
|---|---|
| Where history lives | Your database, keyed by user and conversation. Treat the model API call as stateless |
| Long conversations | Recent turns verbatim, older ones summarised; keep ids, amounts and commitments exact |
| Memory across sessions | Few typed facts that the user can see and delete |
| Randomness | Low for extraction; higher for ideas, if the model still exposes the setting. Low doesn't mean correct |
| Streaming | Server-sent events. Decide what happens to a partial answer on disconnect or when an output check fails halfway |
| Two messages at once | Queue or cancel per conversation; an idempotency key per message |
| Model choice | Small by default, escalate on measured need |

**Streaming conflicts with output checks.** Text already shown can't be recalled. Buffer by sentence for moderate risk, and check the whole answer before display when a wrong statement is costly.

**Tokens drive cost and delay.** The article's rule of thumb is 13-15 tokens for a 10-word English sentence. Code and many other languages use more, so test limits with your users' languages. Because models see tokens and not letters, use code for counting characters or reversing strings.

**Source corrections**

- *Privacy.* The article says that with your own assistant conversations stay on your infrastructure, then builds on a hosted model API. In that design each prompt goes to the provider. You control storage and logs; the provider's retention, region and training terms still apply. Only self-hosted inference keeps the text inside.
- *Scope.* It argues for building because the assistant must know your product, policies and customers, yet the system it specifies has no retrieval and no tools. Such an assistant knows only what fits in its prompt and memory. For customer support, add [retrieval](llm-applications.md#rag-query-path) and read-only account tools first.
- *Vocabulary.* It gives 30,000-100,000 tokens as typical. Several recent model families use well over 100,000, so count with the tokeniser of the model you call.

**Before customers use it**: sign-in tied to every data lookup, a hand-over to a person that carries the transcript, a visible statement that it is AI, a spend limit per user, an evaluation set, and a tested answer for when the provider is down.

## Failures

| Symptom | Cause | Fix |
|---|---|---|
| Wrong tool chosen | Overlapping or vague descriptions | State when not to use it, merge tools |
| Quality fell after connecting servers | Too many definitions in context | Fewer servers, load on demand |
| Agent used a tool nobody approved | New tool discovered automatically | Allow-list, review definition changes |
| User sees another tenant's data | Identity taken from a parameter, shared cache | Token identity, tenant in cache key |
| Duplicate booking | Retry after a time-out | Idempotency key, look up before retry |
| Widget and conversation disagree | Direct calls the model never saw | Send state back to the model |
| Private field quoted in chat | Placed in model-readable output | Return less; widget-only data in `_meta` |
| Assistant invents policy | No retrieval behind it | Ground it, allow "I don't know", hand over |
