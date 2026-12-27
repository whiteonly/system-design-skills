# Git, versioning and code review

Contents: Git's model · The four locations · Commands · Merge or rebase · Branching · Stacked changes · Recovery · Git at scale · Git and GitHub · Version numbers · Code review · Ownership

## How Git works inside

Git is a content-addressed object store with movable names on top.

| Object | Contains |
|---|---|
| blob | File bytes, no name |
| tree | Names, modes → blobs and trees |
| commit | One tree, zero or more parents, author, message |
| annotated tag | Pointer, message, signature |

A commit is a **snapshot**, not a diff; diffs are computed. A branch is a file holding a commit id; `HEAD` names the current branch. Objects are immutable, so "rewriting history" writes new commits and moves a name. That is why almost anything committed can be recovered. Storage stays small because packfiles delta-compress similar objects.

IDs are SHA-1 by default (with collision detection); SHA-256 repositories exist and are planned to become the default for new repos in Git 3.0. Check hosting support first.

## The four locations

Working directory → (`add`) → staging area, also called the index → (`commit`) → local repository → (`push`) → remote. Back: `fetch` updates remote-tracking branches only, `pull` is fetch plus merge or rebase, `restore` copies back into the working directory. Being distributed means every clone has full history (unless shallow or partial) and commits work offline.

The stash is a fifth place people forget, and it is a poor home for work older than a day.

## Command reference

| Goal | Command |
|---|---|
| Start | `git init`, `git clone URL` |
| Inspect | `git status -sb`, `git log --oneline --graph --all`, `git show SHA` |
| See changes | `git diff` (unstaged only), `git diff --staged` (staged only), `git diff HEAD` (both) |
| Stage part of a file | `git add -p` |
| Stage everything, from any folder | `git add -A` or `git add :/` |
| Park work, new files included | `git stash -u`; `git stash apply` keeps the stash, `pop` drops it |
| Mark a release | `git tag -a v1.4.0`, then `git push origin v1.4.0` |
| Commit | `git commit`, `git commit --amend` (unpushed only) |
| Branch | `git switch -c name`, `git branch -d name` |
| Combine | `git merge name`, `git rebase main`, `git cherry-pick SHA` |
| Remote | `git remote add origin URL`, `git fetch --prune`, `git push -u origin name` |
| Unstage, discard | `git restore --staged FILE`, `git restore FILE` (discard is permanent) |
| Undo a published commit | `git revert SHA` |
| Who and why | `git blame -w -C`, `git log -S 'text'`, `git log -L :func:file` |
| Find a breaking commit | `git bisect run ./test.sh`: 1,000 commits need about 10 steps |

`switch` and `restore` (2.23+) split the overloaded `checkout`.

**Traps that cost people work** (several from a [21-command overview](https://newsletter.systemdesign.one/p/commands-in-git), 2025):
- A plain `git stash` leaves untracked files behind; a later `git clean` then deletes the only copy.
- `git add .` covers the current folder downwards, not the whole repository. `git add *` is expanded by the shell, so it normally misses dotfiles.
- Tags are not part of a normal push. A release job triggered by a tag stays silent until you push the tag.
- `git bisect` leaves you on a detached `HEAD`; finish with `git bisect reset`. A commit made there belongs to no branch.
- Cherry-picking copies a commit under a new id, so later merges can meet the same change twice. `git cherry-pick -x` records the origin.
- `blame` shows who touched the line last, often a formatter. Read the commit behind it before asking anyone.

**Source corrections**: the overview recommends `git add :` to stage from the repository root. Tried on Git 2.54 from a subfolder, that staged only the subfolder; the form that works is `:/`. It also warns that `pull` may overwrite uncommitted edits. Git normally refuses such a merge and stops; `reset --hard` and `restore` are the commands that discard silently.

`reset` in one line each: `--soft` moves the branch; `--mixed` (default) also resets the index; `--hard` also overwrites files, and uncommitted work there is gone.

## Merge or rebase

- **Merge** does a three-way comparison of both tips and their common ancestor and records a commit with two parents. If the target has not moved, it can fast-forward with no merge commit.
- **Rebase** replays your commits on a new base, creating new ids and a straight line.

| Situation | Do |
|---|---|
| Your private branch is behind main | Rebase |
| Shared or public branch | Merge; never rebase |
| Landing a PR of messy commits | Squash merge |
| Landing curated commits | Rebase-merge or merge commit |
| Need to revert a whole feature at once | Squash, or a merge commit reverted with `-m 1` |

Why the golden rule exists: colleagues still hold the old commits, so their next pull reintroduces them as duplicates. If you must force-push your own branch, use `--force-with-lease`, which refuses if someone else pushed.

**Source correction**: merging is described as leaving both branches unchanged. Existing *commits* are untouched, but the target branch name does move.

A clean merge is not a correct one: two PRs can each pass CI and break together (one renames a function, the other calls it). A **merge queue** tests the combined result.

## Branching model

Default to **trunk-based**: branches live a day or two, unfinished work hides behind flags, main is always releasable. Git-flow with long-lived `develop` and release branches fits shipped, versioned products supporting several releases. Delayed integration grows conflicts faster than linearly, and it hurts lead time.

## Stacked changes

A stack is a chain of small changes, each based on the one below and each reviewed separately. It answers one problem: the next step depends on work still waiting for review. The [stacked-diffs explainer](https://newsletter.systemdesign.one/p/stacked-diffs) (2025, sponsored by the vendor of a stacking tool) splits a 1,000-line feature into 500 lines of scaffolding, 350 of logic and 150 of edge cases, all in review at once.

The unit differs by tool. Gerrit and Phabricator-style review treat one commit as one review. GitHub reviews a branch, so each layer is a branch whose pull request targets the branch below it.

```bash
git switch -c api main          # layer 1; commit, open PR into main
git switch -c logic api         # layer 2; PR into api
git switch -c edges logic       # layer 3; PR into logic
# main moved: from the top branch, rebase everything and move the lower branch names too (Git 2.38+)
git rebase --update-refs main
# 'api' was squash-merged: from the top, replay only what is above its old tip
git rebase --update-refs --onto main api
```

Rules:
- Every layer builds and passes tests alone, because main may stop at any of them. Hide unfinished behaviour behind a flag.
- Land from the bottom up. A layer that is approved early still waits for everything beneath it.
- Squash merging is the usual surprise: main gets a new commit id, so the next layer still carries the old commits and shows them again or conflicts. Use `--onto` as above, or a tool that does it.
- Pushing a rebased layer rewrites it. Use `--force-with-lease` and do not share those branches.
- Order layers so the riskiest *decision* (schema, interface) sits at the bottom, reviewed first. A redesign there forces rework of all layers above.
- Keep tests with the behaviour they prove. The explainer suggests tests may go in a separate change; that leaves a layer that merges unproven.

Use it for dependent work, wide renames by component, and large generated changes. Skip it when changes are independent (open separate PRs from main) or when reviews already come back within hours. A stack over about five layers usually means that review is too slow or the design is unsettled.

## Recovery recipes

| Accident | Fix |
|---|---|
| Lost commit after reset or rebase | `git reflog`, then `git branch rescue SHA` (unreachable entries kept 30 days by default) |
| Committed to the wrong branch | `git switch -c right`, then move the old branch back |
| Bad commit already on main | `git revert`, not reset |
| **Secret pushed** | Rotate it immediately; treat as leaked. Then clean history with `git filter-repo` if needed. Forks and caches keep it |
| Huge file committed | `filter-repo`, then Git LFS and a pre-receive size limit |
| Same conflict again and again | `git config rerere.enabled true` |
| Broken state mid-rebase | `git rebase --abort` |

## Git at scale

Symptoms in a large repo: slow `status`, slow clone, CI fetching gigabytes. Remedies: `git clone --filter=blob:none` (partial), `git sparse-checkout`, `git maintenance start` (commit-graph, prefetch), `core.fsmonitor`, `scalar`; shallow clones for throwaway CI only (they break `blame`, `bisect` and merge bases).

**Monorepo or many repos?** Monorepo gives atomic cross-project change and one version of dependencies but demands affected-only builds (Bazel, Nx, Turborepo), remote cache and code owners. Many repos give autonomy and clear access but make cross-cutting change slow and versions drift. Choose by how often changes span projects.

## Git and GitHub

Git is the tool, free (GPLv2) and local. GitHub, GitLab and Bitbucket are hosting services around it: pull requests, access control, issues, CI, packages. Git works without them.

**Source correction**: Git is not maintained by the Linux Foundation. Linus Torvalds started it in 2005; Junio Hamano has long maintained it with a volunteer and corporate community, and the project is a member of the Software Freedom Conservancy. GitHub is owned by Microsoft and has a substantial free tier, so it is not simply pay-for-use.

Baseline protection for main: required review and checks, no force push, signed or verified commits where provenance matters, CI tokens with least privilege, actions pinned by commit SHA.

## Version numbers

Semantic Versioning, `MAJOR.MINOR.PATCH`: breaking / compatible feature / compatible fix. From 1.4.2: fix → 1.4.3, feature → 1.5.0, break → 2.0.0 (lower parts reset).

- `0.y.z` promises nothing. Move to 1.0.0 once others depend on it.
- Pre-releases sort before the release: `2.0.0-alpha < 2.0.0-beta < 2.0.0-rc.1 < 2.0.0`. Build metadata (`+sha.5114f85`) does not affect order.
- npm ranges: `^1.4.2` allows `<2.0.0`; `~1.4.2` allows `<1.5.0`; `^0.4.2` allows only `<0.5.0`.
- **Hyrum's law**: with enough users, any observable behaviour is depended on by somebody. A "patch" can break them, so commit lockfiles, and let a bot raise tested upgrades.
- SemVer fits libraries. For services use a build id or date; for HTTP APIs see sd-api-design; calendar versions (`24.04`) suit products with support windows.
- Never re-publish a version with different content.

## Code review

### What it is for
Shared understanding, maintainability and design, then defects. Studies collected by [LinkedIn](https://engineering.linkedin.com/blog/2018/06/scaling-collective-code-ownership-with-code-reviews) (2018) found that most review comments concern how maintainable the code is, not defects, so review spreads knowledge and does not replace testing. The same post cites work linking code without a clear main owner to more bugs, a correlation that is weaker in open source. Automate formatting, types and known patterns first.

Google's published case study ([Modern Code Review](https://ai.google/research/pubs/pub47025), Sadowski et al., 2018) describes a light process: small changes (median 24 lines), usually a single reviewer, and a median turnaround under 4 hours. The lesson to copy is *small and fast*.

### How much a reviewer can absorb
The figures usually quoted come from one study at Cisco, repeated by [LINE](https://engineering.linecorp.com/en/blog/effective-code-review/) (2018) and LinkedIn:

| Limit | Value | Meaning for planning |
|---|---|---|
| Change size | ~200 lines, at most 400 | Beyond 400 the ability to find defects falls |
| Reading speed | Under 300 lines an hour | A 400-line change is over an hour of work |
| One session | ~60 minutes, at most 90 | Larger changes need two sessions, or a split |

LINE quotes 70-90% of defects found inside these limits. Treat that as one company's result and the *shape* as the lesson. Surveys cited by LinkedIn put reviewing at 6-10 hours per engineer a week, so put it in the capacity plan: a team of 8 spends 48-80 hours on it, more than one full-time person.

Lines are a proxy. [Medium](https://medium.engineering/code-reviews-at-medium-bed2c0dce13a) (2019) counts *concepts*: a rename across 40 files is one small change, while 80 lines mixing a refactor with new behaviour are two.

### Author
- Keep under ~200-400 changed lines. Split refactor from behaviour. Stack dependent changes (see "Stacked changes").
- Ask for review only once build and tests are green, and tag as few people as possible. If you need several, say what each should check, or each waits for the others.
- Description: problem, approach, alternatives rejected, risk and rollback, how tested, screenshots.
- Review your own diff first and leave comments where a reviewer would ask "why?". Netlify reckons one round trip can cost up to two working days in a remote team, so this is the cheapest speed-up. If the comment would help future readers, put it in the code.
- Ask for a look at the approach *before* the details are built; a design flaw found in the final diff gets patched around.
- Getting the review is the author's job. At Medium one approval from any engineer is enough, the target is a first response within 4 working hours, and a `ptal` ("please take another look") comment pings all reviewers. If that fails, ask in the channel. Pick people working on the same project, else recent authors from `git blame`.

### Reviewer, in this order
1. Should this change exist, and is it in the right place?
2. Correctness at the edges: null, empty, concurrency, retries, partial failure, time zones.
3. Data and compatibility: migrations, old clients, rollback in mid-deploy.
4. Security: authorisation on each path, injection, secrets, logging personal data.
5. Operability: metrics, timeouts, flags.
6. Tests that would fail if the code were wrong.
7. Names and clarity. Style belongs to the formatter.

Approve once it clearly improves the codebase, even if imperfect. Critique code, not people: assume there was a reason and ask an open question. After two rounds of disagreement, talk. Write the outcome back into the thread, and if it settles a general point, into the style guide so it is not argued twice.

Working habits worth adopting from two newsletter round-ups ([scaling reviews](https://newsletter.systemdesign.one/p/how-to-do-code-review) and [42 review tips](https://newsletter.systemdesign.one/p/code-review-best-practices), both 2025 and both sponsored by an AI review vendor, so weigh their tool advice accordingly):
- **Go in layers**: design first, details second. Line comments on code that should not exist waste both sides.
- **Compare with the requirement**, not only with the diff: missing acceptance criteria do not show up in changed lines.
- **Stay in scope.** An old problem you notice nearby becomes a ticket, not a condition for this merge.
- **Give reviewing a fixed slot each day.** They use 24 hours as the outer limit for a reply; treat that as the ceiling and hours as the goal.
- **Scale approvals to risk**: one approval normally, two for critical paths, and an agreed third person (tech lead, architect) to break a tie.
- Run complex or critical changes locally; say what is good as well as what is wrong; check whether docs changed with the API.

**Label severity**, because "nit" alone leaves everything else ambiguous. [Netlify's feedback ladder](https://www.netlify.com/blog/2020/03/05/feedback-ladders-how-we-encode-code-reviews-at-netlify/) (2020) prefixes each comment with one of five levels. The useful part is that each level states *who must do what*:

| Label | Blocks merge? | Follow-up | Example |
|---|---|---|---|
| `[mountain]` | Yes, and stops related work now | Raise openly, never in a private message | The task itself is wrong or not feasible |
| `[boulder]` | Yes | Fix before approval | Wrong endpoint, so wrong data shown |
| `[pebble]` | No | Must be done later: file it | Status colour is unclear |
| `[sand]` | No | Do it if one more teammate agrees | Refactor for readability |
| `[dust]` | No | Author decides | Another variable name |

Plain words (`blocking:`, `later:`, `suggestion:`, `nit:`) work as well. Two levels are the ones teams usually lack: *stop, this is the wrong problem*, and *not now, but really later*, which needs a ticket or it is lost.

### Failure modes

| Symptom | Cause | Fix |
|---|---|---|
| PRs wait days | No expectation, giant diffs | First response within a working day (aim for hours), size warning, rotation |
| "LGTM" on 2,000 lines | Too large to review | Split |
| One person reviews everything | Hero ownership | Spread through CODEOWNERS teams, pair |
| Endless nits | Missing automation | Formatter; non-blocking label |
| Bugs still slip | Review used in place of tests | Tests, staged rollout |
| AI-written PR flood | Author did not read it | Author must explain every line; same size limits |

Track time to first review, time to merge, PR size and share merged without comment. Use for team trends, never individual ranking. Slow spots often point past the process: an understaffed team, an architecture that sends every change to one group, or a conflict between two people (LinkedIn).

**Making it stick.** Review competes with everyone's own deadline, so reward it. LinkedIn made taking part mandatory and weighs both authoring and reviewing in promotions; that is a judgement on quality of participation, not a count. The 42-tips article argues the opposite: keep reviews out of performance evaluation, because people review honestly only when they feel safe. The two fit together if you credit *taking part and helping* and never score the comments or defects found in someone's code. LINE taught unit testing and refactoring in workshops first, then showed trends for coverage and for pull request size against time to merge, and had a bot comment on each commit with new violations and coverage. Its coverage rule is a sound one: a drop is allowed if the author explains it and the team agrees. Skip LINE's side-by-side comparison of teams on a public screen, which invites gaming.

Automated reviewers are useful for a first pass; keep a human accountable for design and risk.

More company practice (not opened): [Palantir](https://medium.com/@palantir/code-review-best-practices-19e02780015f), [Disney Streaming](https://medium.com/disney-streaming/the-secret-to-better-code-reviews-c14c7884b9ac).

## Ownership in the repository

```
# .github/CODEOWNERS: the last matching line wins
*                      @org/platform
/services/billing/     @org/billing
/services/billing/db/  @org/billing @org/dba
```

**Notify or gate?** An owners entry can ask for approval or merely tell people. LinkedIn accepts changes to any repository from any contributor and uses tooling to find the owners who must review. Medium's automatic tagging is only for visibility, and any engineer can approve. Gate where a mistake is costly (billing, auth, schemas, shared libraries), notify elsewhere; gating everything creates the queue.

Own by team, not person. Every path needs an owner that exists; check in CI for orphaned teams. Record service owner, on-call and tier in a catalogue (Backstage or a YAML file). Keep only the team name in the repository and look up members elsewhere, or the file goes stale with each reorganisation. Organisational side, with Yelp's ownership service as the worked case: `engineering-organisation.md`.

## Level 5

*Pro Git* chapter 10 (internals, free online); Git's `Documentation/technical`; rebuild `git commit` by hand with `hash-object`, `write-tree`, `commit-tree`. For history models beyond Git see Jujutsu and Pijul. Research: Sadowski et al. 2018; Bacchelli and Bird, *Expectations, Outcomes, and Challenges of Modern Code Review* (2013).
