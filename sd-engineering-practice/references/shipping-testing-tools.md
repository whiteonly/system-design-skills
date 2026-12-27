# Shipping process, API testing, developer tools and standards

Pipelines, deployment strategies and infrastructure are in sd-cloud-devops. This file covers the people-and-process side, test types and tool selection.

## How companies ship code to production

The classic enterprise flow: product owner writes stories → sprint backlog, two weeks → commit → CI build with unit tests, coverage and static analysis (Jenkins, SonarQube) → artifact repository → dev environment → separate QA environments per feature → regression and performance tests → UAT → release candidate → scheduled production release → monitoring.

The faster flow used by continuous-delivery teams: small PR → automated checks in ~10 minutes → merge queue → same artifact promoted → canary behind a flag → automatic analysis → full rollout, many times per day.

| Classic step | Problem it creates | Modern form |
|---|---|---|
| QA team after dev | Late feedback, hand-offs | Developers own tests; QA specialists do exploratory and risk work |
| QA1, QA2, UAT environments | Contention, drift from production | Ephemeral preview environments; test in production behind flags |
| Coverage gate | Tests without assertions | Coverage on changed lines, mutation testing in key modules |
| Scheduled release | Big risky batches | Decouple *deploy* from *release* |

**Source correction**: the source gives production monitoring to the SRE team. Teams that build a service should watch it too; SRE provides the platform, standards and help on critical services.

Keep the classic gates where they are truly needed: regulated change approval, medical or vehicle software, on-premises releases. Even there, automate the evidence.

## Tooling by company size

| Stage | Constraint | Do | Don't yet |
|---|---|---|---|
| 1-10 people | Finding product fit | Monolith, managed platform, hosted CI, error tracker, one-command deploy and rollback, backups that you have restored | Kubernetes, microservices, custom tooling |
| 10-100 | Coordination begins | On-call, flags, staging, structured logs, infrastructure as code, scheduled upgrades, support process | A platform team larger than one squad |
| 100-1,000 | Variation costs more than tools | Paved road, service catalogue, SSO, cost attribution, SLOs, commercial tools where they save people | A different stack in each team |
| 1,000-10,000+ | Efficiency and safety at scale | Internal platform as a product, experiment platform, progressive delivery, large-scale code change tools | Copying a big company's tool without its problem |

Company size is a proxy. The real triggers are deploys queuing behind each other, repeated incident types, and onboarding time. Netflix-style experimentation in production needs strong isolation, observability and automatic rollback first.

## DevOps and NoOps

- **Traditional**: development hands over to operations; incentives conflict (change versus stability).
- **DevOps**: shared responsibility across build and run, automation, feedback. It is a way of working, not a job title.
- **NoOps**: managed and serverless platforms take on servers, patching and scaling.

NoOps moves operations, it does not remove them. You still own SLOs, IAM, quotas, cost, cold starts, data recovery, vendor incidents and debugging without host access. It is excellent for small teams and spiky loads; at steady high volume compare cost (sd-cloud-devops). *Platform engineering* is the usual large-company answer: an internal team supplies a NoOps-like experience.

## Types of API testing

| Type | Question | When | Tools |
|---|---|---|---|
| Smoke | Is it alive and wired up? | After *every* deploy | curl, synthetic checks |
| Functional | Does each operation meet its spec? | Each PR | REST client, Postman/Newman, pytest |
| Integration | Do several calls and real dependencies work together? | Each PR or merge | Testcontainers |
| Regression | Did old behaviour break? | Each PR | The accumulated suite |
| Load | Does it meet latency at expected peak? | Before launches, regularly | k6, Gatling, Locust |
| Stress | Where does it break, and does it recover? | Capacity planning | Same, past the limit |
| Security | Can authorisation be bypassed, input injected? | CI and periodic | ZAP, Burp, custom authz tests |
| UI | Does the interface show API results correctly? | Few critical journeys | Playwright, Cypress |
| Fuzz | Does strange input crash it? | Nightly | Schemathesis, RESTler, AFL++ |

Missing from the source and valuable: **contract tests** (Pact, or schema diff with `buf breaking` / `oasdiff`) to stop a provider breaking consumers without a shared environment; **soak tests** (hours at normal load) for leaks; **property-based tests**; **chaos tests**, covered in sd-reliability.

**Balance**: many fast unit and component tests, a solid middle of integration tests against real databases in containers, few end-to-end. Flakiness compounds: 200 end-to-end tests each 99.5% reliable all pass only 0.995^200 = 37% of the time. Quarantine and fix flakes, or people learn to ignore red.

**Load test honestly**: use an *open* model (fixed arrival rate). A closed model with fixed users slows when the server slows and hides the problem (coordinated omission). Use production-size data and a realistic cache state.

```js
export const options = { scenarios: { peak: {
  executor: 'constant-arrival-rate', rate: 2000, timeUnit: '1s',
  duration: '10m', preAllocatedVUs: 500, maxVUs: 3000 } },
  thresholds: { http_req_duration: ['p(99)<300'], http_req_failed: ['rate<0.001'] } };
```

The highest-value security test: for each endpoint call it as user A with user B's object id and expect 403/404. Broken object-level authorisation tops the OWASP API list, and scanners rarely find it.

## Developer tools worth standardising

| Area | Options | Choose by |
|---|---|---|
| Editor/IDE | VS Code, IntelliJ, PyCharm, Vim, Jupyter for exploration | Personal choice; standardise formatter and config, not the editor |
| Diagramming | draw.io, Excalidraw, Mermaid, PlantUML, Miro, Visio | See `diagrams.md` |
| Code quality | Jest, ESLint, Checkstyle, SonarQube, SpotBugs, Selenium/Playwright | Fast, few false positives, runs locally |
| Security | Password manager, Snyk/Dependabot, secret scanning, OWASP guidance, Nmap on hosts you own | Coverage in CI |
| Hosting | AWS, Cloudflare, Fly.io, Heroku-style platforms, DigitalOcean | Team size, exit cost |
| Notes and docs | Notion, Obsidian, Logseq, Markdown in the repo | Searchable, owned, near the code |
| Design | Figma, Sketch, Adobe tools, Canva | Shared tokens with code |

**Source correction**: FindBugs has been abandoned; SpotBugs is its successor. Check breach history before choosing a password manager.

**Local environment is a force multiplier.** Target: clone to running tests in under 30 minutes, one command, pinned versions (dev containers, Nix, mise). Measure inner loop (edit to result) and CI wait. For 50 engineers running CI 8 times a day, cutting 10 minutes saves 4,000 minutes, or about 67 hours of waiting each day.

## AI tools for engineers and teams

The source's list spans general assistants (Claude, ChatGPT, Gemini, Perplexity, Grok), coding (Cursor, GitHub Copilot, Replit, Windsurf, Tabnine), productivity (note takers, dictation, slide and PDF tools), content (voice, avatar and video tools), images and music (Midjourney, Suno, Krea, Photoroom) and learning (NotebookLM). Names change quarterly, so evaluate by criteria:

1. **Data**: is input used for training, where is it stored, for how long, is there an enterprise agreement?
2. **Access**: least privilege for agents; no production credentials; human approval for irreversible actions.
3. **Quality**: test on 10-20 of *your* real tasks, and count review and rework time, not only generation speed.
4. **Untrusted input**: pages, issues and documents can carry prompt injection. An agent with private data, untrusted content and outbound network access can be made to leak.
5. **Licence and provenance** rules for generated code.
6. **Exit**: export and substitution.

Where coding assistants help most: tests, migrations with a clear pattern, unfamiliar APIs, explaining code. Generation shifts the bottleneck to review and verification, so invest in fast tests and small changes.

## Open source: influential projects and how to adopt one

**Influential**: Linux, Git, Docker, Kubernetes (platforms); PostgreSQL, Redis, Elasticsearch, Kafka, Spark (data); Apache HTTP Server, Node.js, React (web); VS Code, Jupyter (tools); TensorFlow (ML).

**Born in companies**: Google: Kubernetes, Go, TensorFlow, Angular. Meta: React, PyTorch, GraphQL, Cassandra. Microsoft: TypeScript, VS Code, Playwright. Netflix: Chaos Monkey, Zuul, Hystrix (now in maintenance; use resilience4j or a mesh). LinkedIn: Kafka, Samza, Pinot. Red Hat: OpenShift.

**Source correction**: Ansible and Ceph did not start at Red Hat. It acquired Ansible in 2015, and Inktank, the company behind Ceph (which began as Sage Weil's doctoral work), in 2014.

Adoption checklist: does it solve *our* problem at *our* scale; licence (and history: Elasticsearch, Redis and HashiCorp tools all changed licences, producing forks such as OpenSearch, Valkey and OpenTofu); governance (foundation or a single vendor); contributors beyond one company; release and CVE response; upgrade path; who will run it; how we leave. A tool from a giant was built for a giant's constraints and staff.

Supply chain: pin and lock versions, generate an SBOM, scan, verify signatures, delay brand-new releases by a few days, mirror critical packages.

### Publishing your own project

Tumblr's 2016 guidelines, [retold here](https://newsletter.systemdesign.one/p/open-source-guidelines) (2023), still hold: few dependencies, tested code, a small public API, a modest first release, attention to users, and documentation, a demo, legal and security clearance before launch. Turned into a sequence:

1. **Decide why** (hiring, shared maintenance, a standard) and who has time for it. With no named maintainer, publish an article instead.
2. **Separate it first.** Move the code to its own repository or module and use it from there internally. That exposes hidden links to private services and libraries.
3. **Keep the surface small.** Everything public becomes a promise; mark the rest internal. Follow SemVer (`git-and-code-review.md`).
4. **Clear it**: right to publish, licence, patents, trademark, licences of dependencies. Scan the *whole history* for secrets and customer data, or start with a clean history.
5. **Launch with** a README that gets a stranger to a result in five minutes, a runnable demo, CONTRIBUTING, a private channel for security reports, and CI for outside contributions without access to secrets.
6. **Serve two audiences**: people who want it to work as it is need defaults and docs; people who want to extend it need extension points.
7. **Run it as a product**: triage time, release rhythm, and an honest "archived" label when you stop.

Internal and public versions drift apart unless the company itself runs the public one. The same list, read backwards, is a quick test of a project you want to adopt.

## Standards worth knowing

| Standard | Body | What to know in practice |
|---|---|---|
| TCP/IP | IETF | Reliability, congestion, handshake cost |
| HTTP | IETF (RFC 9110 semantics, 9113 HTTP/2, 9114 HTTP/3) | Method safety, caching, status codes |
| SQL | ISO/IEC 9075 | Dialects differ widely; isolation names are not uniform |
| OAuth 2.0 | IETF (RFC 6749, security BCP 9700) | Delegated *authorisation*; login needs OpenID Connect. Use PKCE |
| HTML / CSS | WHATWG / W3C | Living standards; check support tables |
| ECMAScript | Ecma TC39 (ECMA-262) | Yearly editions; proposal stages |
| Date and time | ISO 8601; RFC 3339 is the stricter API profile | `2026-03-04T10:00:00Z`; the offset is not a zone |
| OpenAPI | OpenAPI Initiative | Describes HTTP APIs, not only REST; generate clients, mocks and tests |

Also worth a place: JSON Schema, Unicode/UTF-8, TLS, SemVer, OpenTelemetry, POSIX. When behaviour is disputed, open the specification, then check what implementations do.

## Failure modes

| Symptom | Cause | Fix |
|---|---|---|
| Releases need a weekend | Batch size | Smaller, flags, automation |
| Green pipeline, broken production | Tests mock the risky part | Contract and integration tests, canary |
| Three tools per job | No owner of tooling | Paved road with a named owner and retirement dates |
| Tool mandated, nobody uses it | No user research | Treat developers as customers |

Skyscanner's post on [mistakes when creating an internal product](https://medium.com/@SkyscannerEng/9-mistakes-to-avoid-while-creating-an-internal-product-63d579b00b1a) fits the last row.

## Level 5

Forsgren, Humble and Kim, *Accelerate*, and DORA's yearly reports; Humble and Farley, *Continuous Delivery*; *Software Engineering at Google* (free online) for testing and tooling at scale; Tene's talks on coordinated omission.
