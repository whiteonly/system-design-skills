# System design skills for Claude

23 skills that help Claude design, review and explain large software systems: 21 topic skills, a `system-design` router that picks the right ones, and a `system-design-workflow` that guides you through a whole design.

They were built from nine well-known system design repositories, then extended by reading more than 900 of the articles and papers those repositories link to.

## The skills

Start with [system-design](system-design/SKILL.md). It holds the overall design process and a map of the rest. To be guided step by step and end with a design document, use [system-design-workflow](system-design-workflow/SKILL.md).

| Skill | What it covers |
|---|---|
| **Basics** | |
| [sd-core-principles](sd-core-principles/SKILL.md) | Scaling, estimates, latency, performance tuning, trade-offs |
| [sd-networking](sd-networking/SKILL.md) | DNS, TCP, UDP, QUIC, HTTP, connection problems |
| [sd-traffic-management](sd-traffic-management/SKILL.md) | Load balancers, proxies, CDNs, global routing |
| [sd-api-design](sd-api-design/SKILL.md) | REST, GraphQL, gRPC, gateways, webhooks, versioning |
| **Data** | |
| [sd-databases](sd-databases/SKILL.md) | Choosing a database, schemas, indexes, slow queries |
| [sd-data-scaling](sd-data-scaling/SKILL.md) | Replication, sharding, ID generation, change data capture |
| [sd-consistency-transactions](sd-consistency-transactions/SKILL.md) | CAP, isolation levels, locks, sagas, consensus |
| [sd-caching](sd-caching/SKILL.md) | Redis, Memcached, invalidation, eviction, stampedes |
| [sd-storage](sd-storage/SKILL.md) | Files, blocks, objects, S3, HDFS, durability |
| [sd-messaging-events](sd-messaging-events/SKILL.md) | Queues, Kafka, event sourcing, stream processing |
| **Building and running** | |
| [sd-architecture-microservices](sd-architecture-microservices/SKILL.md) | Monoliths, service boundaries, discovery, design patterns |
| [sd-reliability](sd-reliability/SKILL.md) | Retries, circuit breakers, rate limits, disaster recovery |
| [sd-security-identity](sd-security-identity/SKILL.md) | Login, OAuth, permissions, TLS, encryption, secrets |
| [sd-observability](sd-observability/SKILL.md) | Logs, metrics, traces, alerts, incidents |
| [sd-cloud-devops](sd-cloud-devops/SKILL.md) | Containers, Kubernetes, CI/CD, autoscaling, cost |
| **Special topics** | |
| [sd-search-geo-bigdata](sd-search-geo-bigdata/SKILL.md) | Search, maps, crawling, warehouses, analytics |
| [sd-ml-systems](sd-ml-systems/SKILL.md) | Training and serving models, recommendations, RAG, AI agents, MCP, prompts, LLM evaluation, fine-tuning, AI coding tools |
| [sd-payments-fintech](sd-payments-fintech/SKILL.md) | Payments, ledgers, billing, reconciliation |
| **Practice and examples** | |
| [sd-interview](sd-interview/SKILL.md) | Interview method, practice, classic design questions, mobile, front-end and behavioural rounds |
| [sd-case-studies](sd-case-studies/SKILL.md) | How real companies built their systems, and the key papers |
| [sd-engineering-practice](sd-engineering-practice/SKILL.md) | Operating systems, concurrency, code review, teams |

Each topic skill has a short `SKILL.md` that Claude reads first, detailed files in `references/` that it opens when needed, and the original links in `references/sources.md`.

## The guided workflow

`/system-design-workflow` takes a system from idea to a saved design document in eight steps:

```mermaid
flowchart LR
  A[1 Frame] --> B[2 Numbers] --> C[3 Simplest design] --> D[4 Data and API]
  D --> E[5 What breaks] --> F[6 Deep dives] --> G[7 Challenge] --> H[8 Plan]
```

It stops for your decisions after steps 1, 3 and 7, and saves to `docs/design/` in your project so you can continue later. It can also review an existing system or plan for growth, and has quick, standard and deep versions.

## Install in Claude Code

Skills go in the `.claude/skills` folder in your home folder. These commands replace any skill there with the same name.

**Windows (PowerShell)**

```powershell
git clone https://github.com/whiteonly/system-design-skills.git
cd system-design-skills
New-Item -ItemType Directory -Force "$HOME\.claude\skills" | Out-Null
Copy-Item -Recurse -Force .\sd-*, .\system-design* "$HOME\.claude\skills\"
```

**macOS or Linux**

```bash
git clone https://github.com/whiteonly/system-design-skills.git
cd system-design-skills
mkdir -p ~/.claude/skills
cp -R sd-* system-design* ~/.claude/skills/
```

Then start a new Claude Code session. To use the skills in one project only, copy the folders into that project's `.claude/skills` instead.

You can install only some of them. The router copes with missing skills.

## Use

Ask in plain words, and Claude should pick a matching skill:

- "Walk me through designing a booking system and write a design document."
- "Design a chat app for 5 million users."
- "Review this architecture and tell me what breaks first."
- "Should I shard this Postgres database yet?"
- "Give me a mock system design interview."
- "My AI agent loops and forgets things. How should I redesign it?"

Or call one directly, for example `/system-design-workflow` or `/sd-caching`.

## Accuracy and limits

- **Written by AI.** Claude agents wrote these files in December 2026. Automatic checks covered structure, links between files and copied text, but no person has reviewed everything.
- **Barely tested in use.** The workflow was tried once on a sample problem and then improved. How reliably Claude picks each skill, and how good the answers are, has not been measured.
- **Some facts are from memory.** Many are marked "recalled", but not all. Check versions, limits and prices against current documentation.
- **Many links could not be read.** Some sites block automated reading, including most Medium blogs, and other pages are gone or are videos. Videos were not watched: some interview designs were written from general knowledge instead, and say so. Charts and diagrams were not read.
- **Some articles are only partly free.** 120 of the 225 newsletter articles from system-design-academy sit behind a sign-up or paywall. Only their public part was used, and they are marked "public part only" in the source lists.
- **"Source correction" notes** mark places where an article looks wrong or out of date. Many rest on general knowledge and were not looked up.

## Sources and credits

The topics and links come from these repositories. Thank you to their authors and contributors.

| Repository | Licence stated there |
|---|---|
| [donnemartin/system-design-primer](https://github.com/donnemartin/system-design-primer) | CC BY 4.0 |
| [ByteByteGoHq/system-design-101](https://github.com/ByteByteGoHq/system-design-101) | CC BY-NC-ND 4.0 |
| [karanpratapsingh/system-design](https://github.com/karanpratapsingh/system-design) | CC BY-NC-ND 4.0 |
| [InterviewReady/system-design-resources](https://github.com/InterviewReady/system-design-resources) | GPL-3.0 |
| [binhnguyennus/awesome-scalability](https://github.com/binhnguyennus/awesome-scalability) | MIT |
| [ashishps1/awesome-system-design-resources](https://github.com/ashishps1/awesome-system-design-resources) | GPL-3.0 |
| [systemdesign42/system-design-academy](https://github.com/systemdesign42/system-design-academy) | CC BY-NC-ND 4.0 |
| [checkcheckzz/system-design-interview](https://github.com/checkcheckzz/system-design-interview) | None found |
| [chiphuyen/machine-learning-systems-design](https://github.com/chiphuyen/machine-learning-systems-design) | None found |

The text here was written fresh rather than copied. Articles and papers belong to their authors and are linked in each skill's `references/sources.md`. This project is not affiliated with or endorsed by any of the authors or companies mentioned.

No licence has been chosen for this repository yet.
