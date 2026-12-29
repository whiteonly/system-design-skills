# Review checklist

Read the document from the start as if someone else wrote it. Answer each question from the text, with the place where the answer stands. "Probably" is a finding. Skip a group that does not apply, and say so.

A finding needs three things: the condition that triggers it, what the user or the business would notice, and the smallest fix. Without a trigger it is an opinion.

## Fit

- Does each requirement point to something in the design that satisfies it?
- Does each part point to a requirement or number? If not, what happens when it is removed?
- Do the sums hold? Recalculate the two that matter most. Is peak used, not average?
- Which assumption, if wrong, breaks the design? Can it be tested cheaply before building?
- Could the present team run this at three in the morning?
- Can this team build it by the date? What is cut first if not?
- What happens to the system, data and habits it replaces?

## Correctness

- Is every write safe if it arrives twice, or if the client gives up and tries again?
- What happens if the process dies between any two steps of the main write?
- Where can two requests race? What decides the winner?
- Does each fact have one owner? How are the copies corrected when they drift?
- Where can a user read old data, and does it matter there?

## Failure

- For each dependency: timeout, retry limit, and what the user sees when it is slow and when it is gone.
- Can retries turn a small fault into a large one?
- What is the single worst thing to lose? How is it restored, how long does that take, and who has tried it?
- What happens just after recovery, with cold caches and full queues?

## Growth and cost

- What fills up first at ten times the load? How long would that change take?
- Is there a hot key, a hot tenant or a time of day when everybody arrives?
- Which line of the bill grows fastest? What does one unit of use cost?

## Safety

- Who can read or change each kind of record, and where is that enforced? Try to reach another tenant's data on paper.
- What personal or regulated data is stored, for how long, and how is it deleted?
- What does an attacker gain from the most exposed part? Where are the secrets?
- Can one user or script use up everybody's capacity?

## Running it

- Which signal shows that users are hurting, before they write in?
- Can each release be undone, including changes to the data?
- Do old and new versions work side by side during a release?

## Judging

| Class | Meaning |
|---|---|
| Must fix | Breaks a requirement or a "must never happen", or is expensive to correct after launch |
| Should fix | A real weakness that can safely wait. Give it a trigger or a date |
| Accepted risk | Known, cheap enough to live with. Name who accepted it |

Also write down two or three things that are right and why, so that nobody "improves" them later.
