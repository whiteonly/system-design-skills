# Micro frontends

Contents: what and when · where to cut · ways to compose · the shell · shared code · communication · styles · performance · delivery and tests · failure modes.

## What it is and when it pays

One user interface is built from parts that different teams develop, test and release on their own. The goal is organisational: a team owns a feature from the database to the screen and does not queue for a shared frontend release ([overview, 2023](https://newsletter.systemdesign.one/p/micro-frontends)).

| Situation | Do this |
|---|---|
| One to three teams, or one product area | One modular frontend: folders per domain, import rules, code owners, lazy routes |
| Several teams, but releases are not the pain | The same, in a monorepo with affected-only builds |
| Many teams blocked by one release train, clear domains, good automation | Micro frontends, cut by route |
| Old framework to be replaced step by step | Micro frontends as a strangler; remove the machinery afterwards |
| Third parties add screens | iframe or a sandboxed plugin interface |

Do not start if no domain boundaries exist, if pipelines are manual, or if nobody will own the shared shell and design system.

Source corrections to the overview: (1) it lists a low initial load time as an advantage. Loading on demand comes from code splitting, which a single application can do as well. Micro frontends usually add bytes and requests, and the same article lists duplicated dependencies as a drawback. (2) It lists high reliability because modules are independent. That holds only if the shell isolates failures: parts share a page, a main thread and often a global scope, so one endless loop freezes all. (3) Its framework list and its remark on early adoption date from 2023; check that a project is still maintained before choosing it.

## Where to cut

Cut by business domain, not by component type. A "header team" and a "button team" are the frontend version of entity services.

- **By route** (`/search`, `/checkout`): one team per page. Few contracts, easy ownership, natural lazy loading. Default.
- **By fragment on a page** (recommendations inside a product page): needed when one page mixes domains. It costs layout, loading and version contracts. Keep the count per page low.

Test a cut with the last 20 UI tickets: if many touch two parts, the line is wrong ([same test for services](boundaries-and-ddd.md)).

## Ways to compose

| Method | How | Independent release | Isolation | Notes |
|---|---|---|---|---|
| Build time (npm packages) | Shell depends on each part's package | **No**: each change needs a shell release | None | A modular monolith with extra steps; use a monorepo instead |
| Links between applications | Each route set is its own app behind one domain | Yes | Full | Simplest. Full page load at the border |
| Server or edge side | A server, or edge includes, assembles HTML fragments | Yes | Good | Fast first paint, good for content sites; needs a time limit and a fallback per fragment |
| Browser, JavaScript | Shell loads a script and calls its `mount` | Yes | Weak: shared globals | Common for app-like products; Module Federation or import maps automate it |
| Web components | Part registers a custom element | Yes | Styles, with shadow DOM | Interface through attributes and events; server rendering takes more work |
| iframe | Separate document | Yes | Strong | Good for untrusted or legacy parts; sizing, deep links, history and accessibility are awkward |

The overview prefers script composition in the browser for its flexibility. That is reasonable for a logged-in application. For public pages where first paint and search ranking matter, look at server-side composition first.

A browser contract small enough to keep stable:

```ts
// what each part exports
export interface Part {
  mount(el: HTMLElement, ctx: { basePath: string; locale: string;
        getToken(): Promise<string>; emit(e: AppEvent): void }): () => void;  // returns unmount
}

// shell
async function show(name: string, el: HTMLElement) {
  try {
    const url = manifest[name];                       // name -> immutable, hashed URL
    const part: Part = await withTimeout(import(url), 5000);
    return part.mount(el, ctx);
  } catch (err) {
    report(name, err);
    el.replaceChildren(fallbackFor(name));            // the rest of the page stays up
  }
}
```

The **manifest** (name → version URL) is the release mechanism: a part publishes immutable files and then changes one line. Rollback is the previous line, and a canary is a different manifest for a share of users. Serve it with a very short cache time and the files with a long one. Validate it, since a wrong line breaks a page for everybody.

## The shell

It holds the page frame, top-level routing, login, error boundaries, telemetry and loading. Nothing else: if feature logic enters it, all teams queue again.

**Login.** The overview's design has the shell obtain a token and hand it to each part, which sends it with its calls. Prefer an HTTP-only session cookie with a backend-for-frontend (sd-api-design): then no script holds a token. If tokens must be in the browser, pass a function that returns the current one, as above, not the value, or parts will use expired tokens. All scripts on a page can reach what the page can reach, so parts from teams or vendors with a different trust level belong in an iframe on another origin.

## Shared code

- Share a **design system** (tokens, basic components), owned by one team and open to contributions. Consistency does not come by itself once teams are separate.
- Let teams duplicate at first. Extract after the same thing has appeared a few times.
- Do not share business rules. They tie releases together ([coupling](coupling-and-distributed-monolith.md)).
- Load one copy of large libraries (framework, date, charts). Agree on a supported version range and an upgrade deadline. Two copies of React on one page cost bytes, and hooks or context break when a component meets the wrong copy.
- Arithmetic: 5 parts each with their own 45 KB framework copy = 225 KB instead of 45 KB, compressed, before any feature code. The 45 KB is an assumption; measure your bundle.

"Any team, any framework" is useful during a migration and expensive as a permanent state.

## Communication between parts

Least coupling first:
1. **The URL.** It survives reload and can be shared. Use it for selection, filters and navigation.
2. **The backend.** Both parts read the same source.
3. **Events** through the shell (`cart.item_added`), named as facts, versioned and typed.
4. **Callbacks or properties** from parent to child fragment.

No shared mutable store across parts: it is a shared database in the browser. If two parts talk all the time, merge them.

## Styles

CSS is global, so a rule in one part can restyle another. Use generated scopes (CSS modules, CSS-in-JS), shadow DOM or a strict prefix per part. Ban bare element selectors (`button { … }`) and global resets outside the shell with a lint rule.

## Performance

Set a budget per part (compressed JavaScript, main-thread time) and check it in CI. Preload the likely next route. Reserve space for late fragments to prevent layout jumps. Collect real-user metrics with a `part` label, so a slow page has an owner.

## Delivery and tests

- One pipeline per part, to production, without a joint release.
- A part must run alone against a stub shell.
- Contract tests for `mount`, context and events, against the shell's current *and* next version ([testing-and-contracts.md](testing-and-contracts.md)).
- Few full-page tests: login, the main journey, one check that a missing part shows its fallback.
- One repository or many both work. A monorepo makes shared upgrades simpler and accidental imports easier, so add import rules.

## Failure modes

| Symptom | Cause | Fix |
|---|---|---|
| Parts must release together | Build-time packages, or shared domain code | Runtime composition; compatible contract changes |
| Page weight grows each quarter | Duplicate libraries, no budgets | Shared versions, budgets in CI |
| UI looks like five products | No design system owner | Tokens and components with an owning team |
| Blank page after a deploy | Manifest points at a missing file | Upload files first, then the manifest |
| Error when a tab stays open over a deploy | Old shell asks for a removed chunk | Keep old files for days; on load failure offer a reload |
| One part breaks all | No error boundary or time limit | Mount in try/catch with fallback; watch long tasks |
| Memory grows while navigating | `unmount` leaves listeners and timers | Test mount and unmount in a loop |

Go deeper: Cam Jackson's article on martinfowler.com, and the documentation of single-spa and Module Federation (recalled, not opened for this file). Backends per client: sd-api-design.
