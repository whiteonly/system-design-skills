# Design document template

Copy the block below. Fill in "Satisfied by" in step 7. Write in plain sentences; a reader should finish in ten to fifteen minutes. Drop a section that does not apply and say why in one line, instead of filling it with text. Remove the hints in angle brackets.

In review and grow mode, call section 3 "Current system", put findings after it, and add the proposed design below.

````markdown
# <System name>: design

- **Status:** Draft <later: Ready for review, Accepted>
- **Mode and depth:** <New, Review or Grow; Quick, Standard or Deep>
- **Last updated:** <date>
- **Next step:** <number and name of the next workflow step; "None" when finished>

## Summary

<Five lines at most, written last: what it is, the shape of the design, the main trade-off, the biggest risk.>

## 1. Requirements

| ID | Requirement | Target | Source | Satisfied by |
|---|---|---|---|---|
| R1 | <what a user can do> | <number or test> | <user, assumed> | <part or decision> |

**In use today:** <system or process, whether it stays, data that must move>

**Must never happen:** <lost payment, leaked record, ...>

**Out of scope:** <...>

**Limits:** <team, budget, deadline, stack, law>

**Assumptions that would change the design:** <A1, A2, ...>

## 2. Numbers

| Quantity | Value | How | What it decides |
|---|---|---|---|
| Peak writes | <n/s> | <the sum> | <consequence> |
| Monthly cost | <amount, largest line first> | <the sum, date of the prices> | <consequence> |

## 3. Design

```mermaid
flowchart LR
  client[Client] --> lb[Load balancer] --> app[Service] --> db[(Database)]
```

| Part | Why it is here |
|---|---|
| <part> | <R1, or a number> |

**Main read:** <step by step>

**Main write:** <step by step>

**Left out on purpose:** <part, and what would bring it in>

## 4. Data and API

<Entities with keys and indexes; who owns each fact.>

| Operation | Call | Who may call it, checked where | Query and index | Errors, retries |
|---|---|---|---|---|

## 5. What breaks first

| Rank | Risk | Trigger | What users notice | Likelihood and damage | Dealt with in |
|---|---|---|---|---|---|

**First limit under load:** <part, its limit, load at peak and at ten times peak>

## 6. Decisions

### D1. <question>

- **Options:** <A, B, C, one line each>
- **Choice:** <...>
- **Why, for these numbers:** <...>
- **Cost and failure behaviour:** <...>
- **Would change if:** <measurable condition>
- **Evidence:** <skill file, link, measurement; mark what was not checked>

## 7. Review

| Finding | Class | Result |
|---|---|---|
| <...> | must fix, should fix, accepted risk | <...> |

## 8. Plan

1. <First release: proves which assumption? Which site or group is the pilot? How is it released and rolled back?>

**Moving existing data and people:** <what is imported, checked how; training; what staff do when the system is down>

**Cut first if time runs out:** <...>

**Measure from day one:** <signal, target, who is told>

**Revisit the design when:** <numbers>

## Open questions

| Question | Who decides | Needed by |
|---|---|---|
````
