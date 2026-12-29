---
name: system-design-workflow
description: "Guided, step-by-step system design that ends in a saved design document. Works through requirements, numbers, a simple first design, data and APIs, weak points, deep dives, review and a build plan, loading the right sd-* skills at each step and stopping for the user's decisions. Use when someone wants to be walked through a design, asks for a design doc, architecture document or RFC, wants a full review of an existing system, or wants to continue a saved design. For a quick answer use system-design; for one topic use its sd-* skill."
---

# System design workflow

Eight steps, one document. The document is the memory: write to it at every stop, and before any long stretch of reading, so that work survives a closed session and the user can read along.

`system-design` holds the map of all skills. This skill decides the order, what each step must produce, and when to stop and ask.

## Start

1. **Look for a saved design.** If the user names a file, or `docs/design/` in the project has one that matches, read it and continue from its `Next step` line. Don't repeat finished steps.
2. **Pick the mode** from what the user said. Ask only if you can't tell.

| Mode | When | Changes to the steps |
|---|---|---|
| New | The system itself is not built yet, even if it replaces a tool or a spreadsheet | All steps |
| Review | A system or design exists | Step 1 records what it must do and step 3 what is there now, from code, configs, diagrams or the user. Findings come before proposals. Never call a missing part a fault without a requirement it breaks |
| Grow | It works but will not cope | Step 2 uses measured numbers, not guesses. Step 3 is the current system. Step 8 is a migration without downtime |
| Practice | Interview preparation | Use `sd-interview`, `method.md`, instead of this workflow, unless the user wants a written document |

3. **Pick the depth.** Default is standard.

| Depth | Steps | Stops | Deep dives |
|---|---|---|---|
| Quick | 1 to 5 in one go, then the checks of step 7 | None; assumptions are listed on top | 1, short |
| Standard | All | After steps 1, 3 and 7 | 2 or 3 |
| Deep | All | After every step | 3 to 5, down to configuration, failure tests and primary sources |

4. **Create the document** from `references/design-doc-template.md`. Default place: `docs/design/<short-name>.md` in the user's project. Say where it is.

## How to stop and ask

At a stop, show in the chat only what the user needs for the decision: the result in a few lines, up to four assumptions the user can correct, and one question: the one whose answer changes the design most. Then wait.

If the user says to keep going, or nobody can answer, continue like this:

- **A choice:** take your recommended option and mark it **Assumed**.
- **A fact you can't know** (country, budget, an existing contract): put it under Open questions with the person who can answer, and design for the likeliest case.

Ask a question only when different answers lead to different designs. Otherwise assume, write it down and move on.

## The steps

Each step has an exit test. If it fails, fix the step before going on: later steps build on it.

### Step 1. Frame

Who uses it, the three to five operations that matter, what must never go wrong, what is out of scope. Limits that already exist: team, budget, deadline, current stack, law.

Ask what people use **today**: which system or paper process, whether it must stay, and which data has to move. This is often the largest risk in a "new" system, because it can turn a build into an integration project.

Number the requirements (R1, R2, ...) so that later choices can point to them.

**Exit:** every requirement can be tested, or has a number. "Fast" has become "p99 under 300 ms for R1". **Stop here:** a wrong frame spoils everything after it.

### Step 2. Numbers

Consider average and peak request rate, read to write ratio, data size now and in two years, bandwidth, open connections, and rough monthly cost including outside services such as SMS or card fees. Show the sums, and keep only those that decide something.

**Exit:** each number rules something in or out. Write that consequence next to it, for example "40 writes/s at peak: one database is enough".

**Small system?** With one team and a peak under roughly 100 requests/s, one application and one database will usually do. Say so, skip the reading for step 3, and spend the time on correctness, security and rollout instead. The hard part of a small system is rarely its load.

### Step 3. Simplest design that meets the numbers

Start with one service, one relational database and a load balancer. Add a part only if a requirement or a number forces it, and write which one. Draw it (Mermaid). Follow the main read and the main write through it in words.

**Exit:** every box has a reason, every core operation can be traced end to end. List the parts you left out on purpose and what would bring them in. **Stop here:** show the diagram and the one or two choices that are expensive to change later.

### Step 4. Data and interfaces

Entities, the owner of each fact, access patterns, keys and indexes, then the API: operations, errors, idempotency, paging. For each call: who may make it, and where is that checked? Decide sign-in and access to records here, because they change the API and sometimes the cost.

**Exit:** each core operation maps to an API call and to a query that an index can serve. For each fact it is clear who may write it, and for each call who may make it.

### Step 5. Find what breaks

Look from three sides:

- **Load:** follow the main read and the main write at peak and at ten times peak. Which part reaches its limit first?
- **Failure:** for each part, what happens when it is slow, and when it is gone? Which is the worst single point of failure?
- **Correctness and abuse:** where can two requests race, a write arrive twice, or a stranger see a record?

If the product resembles a classic question (booking, chat, feed, payments, ride hailing), open the matching design from the problem index in `sd-interview`, and use it as a list of known hard parts. It is an exercise, not evidence, and it assumes a far larger scale than most systems have.

**Exit:** a ranked list of risks, by damage times likelihood. The top two or three become the deep dives.

### Step 6. Deep dives

One at a time. For each: the question, two or three real options, the choice, why it wins *for these numbers*, what it costs, and what would flip it. Use `references/step-guide.md` to find the file for that kind of problem, and read it instead of guessing from its title. Search `lessons-index.md` in `sd-case-studies` once for a comparable real case. If there is one, say how its scale differs. If not, write "none found" and move on.

**Exit:** each choice names the requirement or number it serves, and its failure behaviour. If a deep dive changes the design, update steps 3 and 4 in the document too.

### Step 7. Challenge it

Now read the document as a reviewer who wants to reject it. Use the checklist in `references/review-checklist.md`. If the design is large or costly to undo, and the user agrees to the extra time, give the document alone to a fresh subagent with that checklist: it does not share your assumptions.

Sort findings into **must fix**, **should fix** and **accepted risk**. Fix the first group in the document.

**Exit:** no open "must fix". Every requirement from step 1 points to the part that satisfies it. **Stop here:** show the findings and the risks you propose to accept.

### Step 8. Plan

First release: the smallest version that proves the riskiest assumption. Then the order of work, how each step is released and rolled back, moving existing data in, what to measure from day one, and the numbers at which the design should be revisited. With several sites or customer groups, start with one as a pilot and say who trains the staff and what they do when the system is down. If there is a deadline, say what is cut first.

**Exit:** somebody who was not in the conversation could start on Monday. Set `Next step` to "None" and the status to `Ready for review`. If an open question could still overturn the design, use `Draft, waiting for: <question>` instead.

## Rules that keep it honest

- **Read little, but the right thing.** Open the reference file named in the step guide directly. Read a skill's `SKILL.md` only when the guide has no row for your problem. One or two files per step is normal; each costs time and context. Two deep dives with evidence beat ten shallow ones.
- **Mark where facts come from.** Given by the user, measured, calculated, or assumed. Check limits, prices and product features against current documentation before a decision rests on them; if you can't check, say so.
- **Overbuilding is a defect.** If a part has no requirement or number behind it, remove it.
- **Change your mind in public.** If a later step proves an earlier one wrong, correct the document and tell the user what changed.
- **Design only.** Don't create infrastructure or write the application unless the user asks.
- If an `sd-*` skill is not installed, continue from general knowledge and say so in the document.

## References

| Read | When |
|---|---|
| `references/design-doc-template.md` | At the start, to create the document |
| `references/step-guide.md` | Steps 2 to 8, to pick the one or two files worth opening |
| `references/review-checklist.md` | Step 7, and the review mode |

At the end give the user: the path of the document, the three decisions that matter most, the biggest remaining risk, and what they need to decide or check themselves.
