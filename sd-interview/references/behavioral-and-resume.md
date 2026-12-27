# Behavioural rounds and the resume

The parts of a hiring loop around the design round: getting the interview, introducing yourself, and proving judgement with real stories. Method for the design round itself is in `method.md`; growth inside a job is in `sd-engineering-practice` (`career-growth.md`).

**A rule for Claude in this file.** Work only from facts that the user gives. Never invent a metric, a title, a team size or an outcome, not even as a "sample" that could be pasted unnoticed. If a bullet needs a number, ask for it, or leave a visible gap such as `[p99 before?]`. The user must be able to defend each line for ten minutes.

## Behavioural rounds

### What is being decided

Past behaviour in a similar situation is the best evidence a company can get in an hour, so the questions ask for one. The [behavioural playbook](https://newsletter.systemdesign.one/p/common-behavioral-interview-questions) by Prasad Rao (2026) makes a second point that engineers miss: this round sets the **level**. The question is the same for everybody and the bar moves. Good code with small stories leads to an offer one level down.

What the same story shows at each level (our table):

| Level | Scope of the problem | Your part | Result |
|---|---|---|---|
| Mid | A feature or a fix | Did it, asked for help in time | It worked; what you learned |
| Senior | A system or a project with unclear parts | Chose the approach, handled disagreement | A measured change for users or the team |
| Staff | Several teams, no clear owner | Framed the problem, brought people along without authority | The organisation works differently; others reuse it |

### Three places where it is judged

1. **The opening.** "Tell me about yourself" comes from the recruiter and then again at the start of most rounds.
2. **Inside technical rounds.** "Why this structure?" and "I don't think that works" test how you reason and how you take a challenge. In a design round this is the communication row of the rubric in `mock-and-study.md`.
3. **The dedicated round.** Depth, with follow-up questions on one or two stories.

### The introduction

Aim for one minute, two at the most. The playbook's order: who you are professionally in about 20 seconds, then 45-90 seconds on why you fit *this* role, with the most relevant recent project first, then optionally one short personal line. End by offering to go deeper.

Whatever you mention, you will be asked about, so mention what you want to discuss. Prepare versions by listener: technology for an engineer with your background, design choices for one from another stack, outcomes and stakeholders for a manager. The author's own example is an AWS interview in 2019: without cloud experience, Rao led with ten years on the Microsoft stack and with customer-facing work, which is what the role needed. The questions followed the introduction.

### Adding experience to a technical answer

Answer the question first, completely. Then one or two sentences from your own work, with the reason it mattered: "We needed idempotent submission because a duplicate trade report goes to the regulator." Many candidates know the definition; few can say why it mattered on a given Tuesday. If you have no such experience, say so and describe how you would find out. Do not turn a two-minute question into a six-minute story, and stop if the interviewer moves on.

> Source correction: the playbook's sample answer on SQL and NoSQL says that a system can have only two of consistency, availability and partition tolerance. An interviewer may pull on that. Partitions are not optional; the choice between consistency and availability arises only while one lasts (`sd-consistency-transactions`). The same sample leans on "NoSQL scales more easily and can be faster". Name the access pattern instead.

### STAR, done properly

| Part | Share of the time | Contains | Weak version |
|---|---|---|---|
| Situation | 10-15% | Role, date, what was at stake, one number | "We had to move to the cloud" |
| Task | 10% | *Your* responsibility, the constraint, the deadline | The team's goal only |
| Action | 55-60% | What you did, what you rejected and why, whom you had to convince | "We looked at options and then did it" |
| Result | 15-20% | Before and after, what remained unsolved, what you changed afterwards | "It went well" |

The shares are ours; the playbook says only that Action deserves the most. Say "I" for your own work and "we" for the team's, and keep them honest: a follow-up such as "who wrote that part?" takes ten seconds.

**A made-up example of the shape**, not to be copied: "In March, checkout on our shop timed out about twice a week at peak (*situation*). I was on call and owned the payment client; we had a sale in five weeks (*task*). Traces showed that retries tripled the load on the provider when it slowed down. A colleague wanted a second provider. I argued for a retry budget and a breaker first, because a second contract would take two months, and wrote down what would prove me wrong. I shipped it behind a flag to 5% of traffic, then to all (*action*). In the sale the provider slowed down twice and checkout stayed up, with 2% of payments delayed. The second provider was still the right long-term step, and I passed on the case for it (*result*)."

It contains a disagreement, a rejected option, a limit and a loose end. Those are what follow-ups look for.

### A story bank

The playbook suggests 8 to 15 stories over eight themes, one or two for each. One story can serve several themes. Fill a grid:

| Theme | What the listener wants to learn | Trap |
|---|---|---|
| Customer or user | Did you find out what they needed, or only what they asked for? | The customer as the enemy |
| Success beyond the goal | How did you know it was a success? | A list of tasks |
| Failure | Do you own it, and what did you change? | A disguised strength ("I cared too much") |
| Conflict | Can you state the other side fairly? | Winning; or "I never have conflicts" |
| Hard problem | How did you narrow it down? | Technology with no reasoning |
| Learning | How do you learn when it matters? | A course certificate as the result |
| Leading | Whom did you move, with what? | Title in place of influence |
| Priorities and deadlines | What did you *not* do, and who agreed? | Working every night |

For each story write five lines: situation, your decision, the option rejected, the numbers, what you would do differently. Then map them to the company's published values. Refresh the numbers from your own notes *before* you leave a job, and leave out confidential figures: "cut by about a third" is enough.

**Preparing with Claude.** Ask for a mock with one question at a time and two follow-ups for each answer. Good follow-ups: "What did the other person think?", "What would have happened if you had done nothing?", "How do you know it was your change?", "What would you do now?" Score each answer 1-4 on scope, own contribution, reasoning, result and reflection, and quote the sentence that earned the score.

**Beyond this source.** The free part of the playbook ends before its real sample answer. For company-specific guidance use the material that the recruiter sends.

## The resume

Mostly from [an article by Austen McDonald](https://newsletter.systemdesign.one/p/software-engineer-resume) (2026), who chaired a hiring committee at Meta. It is one experienced person's view of large US technology companies. Conventions differ by country (length, photo, dates), so check local practice.

### Four readers

| Reader | Time spent | Needs |
|---|---|---|
| Tracking software | Parsing | Plain text order, usual section titles, technologies by name, minimum qualifications easy to find |
| Recruiter | 5-7 seconds for the first decision, by McDonald's account | Years, titles, degree if required, one thing that excites |
| Interviewer | Minutes before the round | Something to ask about, with technical detail |
| Hiring manager | The most careful, for a few finalists | Work like theirs, impact at the right scope, ownership |

The first two decide whether the last two ever see it. So the top third of the page must answer "does this person meet the requirements?"

### Structure

Contact, summary, experience, education, projects, skills, on **one page**. New graduates move education and projects up. People changing field move the relevant projects up, even above experience.

- **Summary**: two or three sentences for this role: what you are, how long, which kind of product, what you are unusually good at. Test: if another candidate could use the same text, delete it. "Results-driven", "passionate" and "cross-functional" carry nothing, and generated summaries tend to sound alike.
- **Experience**: most space for the recent and most relevant work. Order bullets by relevance, not by date. Old jobs shrink to one line.
- **Projects**: matter for new graduates and career changers, little for others. Link a GitHub profile only if it helps.
- **Skills**: a ranked list of what you can discuss. Put the technologies in the bullets too.
- **Leave out**: photo, age and full address (in the US), "references on request", unrelated hobbies and old jobs, hidden keywords in white text.
- **File**: a PDF whose text can be extracted in the right order. Test by copying all text into a plain editor.

> Two pieces of the article's advice need care. (1) It warns that some multi-column layouts break parsing, and later offers a two-column template to save space. If you apply through a web form, use one column; keep two columns for a resume that you hand to a person. (2) It suggests leaving months out to hide a gap, and not adding an end date for 6-12 months after losing a job. We don't recommend this: application forms ask for exact dates, background checks compare them, and a false date is a reason to withdraw an offer. Give true dates and one neutral line ("team closed in a company-wide layoff").

### Bullets

Result first, then how, with scope. The shape: *changed [measure] from A to B by [decision or technique], for [scale]*.

| Weak | What is missing | Questions to ask the user |
|---|---|---|
| "Responsible for the search service" | Any change at all | What was different after you? What broke less? |
| "Improved performance of the API" | Measure, size, cause | Which percentile, from what to what, at what traffic? What was the cause? |
| "Used Kafka, Redis and Kubernetes" | Purpose | What did each solve? What would have happened without it? |
| "Worked with several teams on a migration" | Your part, risk | How many teams and rows? What did you decide? Any downtime? |

No number available? Use scope ("used by all 12 teams"), frequency ("weekly releases instead of monthly") or a before and after in words. Do not estimate a percentage that you never measured.

Your design-round stories should come from these bullets. For each, be ready to draw the system, name the bottleneck, and say what you would change. A strong bullet that you cannot draw is a liability.

### Tailoring without rewriting

Keep two or three versions by role type, and tailor by hand only for the few companies that matter most. In the job description, look for what is repeated, what stands at the top, and which problem they are hiring for: "own our pipeline" asks for reliability and ownership, "10x users" for performance and design. Then change the summary, the order of bullets and the order of skills. Not the facts.

Claude can compare a resume with a job description: list the requirements, mark each as shown, implied or missing with the line that proves it, and ask about the missing ones. It should not fill them in.

### Review loop

Read it for five seconds and write down what you remember. Ask somebody who hires engineers. Expect three or four rounds. If interviewers keep asking about something that is not on the page, add it. If a line led to an answer you could not defend, cut it.
