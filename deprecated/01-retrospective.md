# Retrospective — Releasing Blocked E2E Coverage with an Agent Loop

**Campaign:** CSI-2389, "Nightly E2E failure cleanup" · **Repo:** `cloudastructure/web-services`
**Window:** 2026-08-23 → 2026-08-24 (qa end state) · **Author's role:** loop designer / orchestration owner

---

## TL;DR

Our nightly Playwright end-to-end suite was red most mornings, and the failures posted straight to a Slack alerts channel. Because the suite runs in `@mode:serial`, a single red scenario skips every scenario after it in the same file — so the real problem was never "fix the failures," it was **release the coverage those failures were holding hostage**, and that target list reshaped after every single fix. We solved it by writing the procedure down once as a declarative, canonical loop, then running that loop with one AI orchestrator that judges but never implements, a small cast of specialist workers priced to the job, three independent quality gates before anything merged, and a human for the consequential calls. Blocked scenarios went **33 → 16 → 9 → 8 → 5 → 0** over six measured cycles; 15 tickets merged; the suite finished at **148 passing, 0 failed, 0 blocked**.

---

## 1. The problem

### The surface symptom

Every morning the nightly E2E run finished and dropped its result into Slack. Most mornings it was red. The baseline snapshot the campaign started from:

| Env | Passed | Failed | Flaky | Skipped |
| --- | --- | --- | --- | --- |
| QA | 133 | 1 | 2 | 79 |
| demo | 101 | 1 | 2 | 111 |

At a glance that reads as "one failure, mostly fine, a lot skipped." That reading is wrong, and the wrongness is the whole problem.

### The trap: serial mode turns one failure into a wall

The suite runs scenarios in `@mode:serial`. Playwright's own documentation is blunt about what that means: group tests to run in order, and **if one of them fails, all subsequent tests are skipped**. So that "79 skipped" on QA is not 79 things anyone chose to skip. It is a mix of deliberate `test.skip()` calls and scenarios that never got to run because a scenario *earlier in their file* went red and slammed the door behind it. The failure isn't a failure — it's a lock on everything downstream of it.

That reframes the entire objective. The number to move is not "failures fixed." It is **blocked scenarios released** — coverage that comes back online the moment you clear the failure standing in front of it. One well-chosen fix can release a dozen scenarios; a different fix might release one.

### The second trap: the target list won't hold still

Because releasing one blocker exposes whatever is behind it, the failure list **reshapes after every fix**. Clear the red at the top of a serial file and the next scenario finally runs — and it might be red too, a failure that was completely invisible while it sat behind the first one. You cannot plan the march up front. There is no fixed backlog to burn down; there is a board that rearranges itself every time you touch it. This is a non-stationary problem, and non-stationary problems are exactly the kind humans are worst at grinding through by hand, night after night.

### The problem in one sentence

> A nightly, serial-blocked E2E suite where the real goal is releasing hostage coverage, the target reshapes after every fix, and nobody wants to run that reshaping loop by hand every night.

---

## 2. The solution

The solution is not a script and not a framework. It is a **written loop** — one canonical document that says what to do at any step — executed by a small orchestrated cast of AI agents with a human holding the consequential decisions.

### 2.1 Pick the metric that matches the problem

The primary metric is **blocked-scenarios-released**; failures-fixed is reported only as a secondary number. This single choice drives everything downstream: it decides what "done" means, and it decides ordering (see §2.4). Getting the metric wrong here would have had the loop optimizing for the visible-but-irrelevant "failures fixed" while real coverage stayed dark.

### 2.2 One orchestrator that judges but never implements

A single orchestrator agent (internally, our "Fable" session) does the thinking: pick the next target, classify why it fails, review worker output, judge each measurement snapshot, and — with authority granted mid-campaign — merge gated ticket PRs into the epic branch. It never writes a fix, never runs a measurement itself, and never babysits a long-running job. Those are all delegated. Keeping the judge's hands clean keeps its context uncluttered and its judgment consistent.

### 2.3 A cast priced to the job

Work is delegated to specialists chosen by *cost-to-capability fit*, not prestige:

- a **mechanical worker** for test fixes and tooling (the cheap, competent hands),
- a **reviewer** that runs an adversarial code review on every fix and investigates root cause when a failure's cause is unclear,
- an **escalation / taste worker** for user-facing product fixes and anything the mechanical worker can't clear the bar on,
- a **watcher** — the lowest-value, highest-volume work: poll dispatched runs, download result shards, check deploy catch-up, verify PR scores,
- a **tool-gateway** seat that exists purely as an identity gate to reach company Jira/Slack/Confluence (no other agent could reach them),
- and the **human**, who merges anything touching `main` and rules on consequential decisions.

The point is that most of the labor in a loop like this is *cheap* labor — watching, polling, downloading, re-running. Spending an expensive reasoning model on that is waste. Spending a cheap model on taste is failure. The roster matches each to its work.

### 2.4 Ordering falls out of the metric

Targets are picked **greedily by most-scenarios-unblocked**, re-ranked from every fresh snapshot. Because the metric is released coverage, the ranking is "which single failure is blocking the most scenarios behind it, right now." Re-ranking every cycle is what lets the loop chase a moving target instead of a stale plan.

### 2.5 Three gates before anything merges

Nothing reaches the epic branch until it clears three independent checks:

1. **Verification** — the fix is dispatched against real environments and proven to do what it claims (with a critical wrinkle; see §5).
2. **Adversarial review** — a reviewer agent actively tries to break the change, separate from the fix's author.
3. **PR-bot 5/5** — the repo's own automated PR review bot must score the change 5 out of 5; below that, its findings feed back into the revise loop.

Three gates, three different failure modes caught. The reviewer and the PR bot do not substitute for each other — both must pass.

### 2.6 The human holds the consequential decisions

The loop runs itself but stops itself for anything it shouldn't decide alone: product-behavior changes beyond test hooks, schema migrations, unanticipated quarantines, and campaign closure. The human also owns the final `epic → main` merge. Autonomy inside the guardrails; a human at the guardrails.

---

## 3. The path to the solution

### Step 0 — build the instrument before you measure

You cannot manage what you cannot see, and the raw report couldn't see the thing that mattered: its `skipped` bucket mixed deliberate skips with serial-blocked scenarios, and only the second kind was the target. So the campaign's *first ticket* was to build a **splitter** that tells them apart.

The discriminator was found by validating against real result artifacts, and it corrected an earlier wrong guess. An initial hypothesis that blocked scenarios could be spotted by `duration == 0` turned out to be **false**. The correct tell: a serial-blocked scenario has status `skipped` with an *expected* status of `passed` and no skip annotation, sitting after a failed spec earlier in the same file; a deliberate skip has an expected status of `skipped` plus a skip annotation. The splitter extended the repo's own report library to count **blocked** and **deliberate-skip** separately, plus the blocked-count sitting behind each failure — which is exactly the number the ordering heuristic needs.

Crucially, Step 0 was not special-cased. It went through the same ticket-branch → verify → review → merge path as every fix that followed. Its merge produced the campaign's first real measured snapshot, and that snapshot became the first ranked list the loop drew from.

### Then: run the loop until the board is clear

With the instrument built, each cycle was: rank from the latest snapshot, pick the failure blocking the most scenarios, file a ticket, classify why it fails, fix it or quarantine it, verify, review, pass the gates, merge to epic, re-measure, snapshot, check whether anything can be un-quarantined, and ask "are we done?" If not, loop. The trajectory of blocked scenarios across the six measured cycles:

**33 → 16 → 9 → 8 → 5 → 0**

Fifteen tickets merged. The first cycle alone more than halved the blocked count, because the greedy ordering spent the first pick on the failure holding back the most coverage.

---

## 4. Loop engineering — the method that was used

"Loop engineering" is the practice this campaign was an instance of. Its claims are simple:

**The procedure is the artifact.** Instead of encoding the process in orchestration code or in an operator's head, you write it down once as declarative prose: *this is what to do at any step.* That document is the control plane. When the loop changes, you change the document first — it is the single source of truth, not a description of one.

**A written procedure in context beats a framework.** For a procedural task like this, handing the orchestrator the whole procedure as context outperforms wiring it into a graph of framework nodes. There is nothing to traverse, nothing to keep in sync between code and intent, and the whole loop is legible to anyone — human or agent — who opens the document. This is the same lesson the broader field has been converging on: for procedural work, in-context procedure is simpler and more robust than orchestration scaffolding.

**The loop is composed from known patterns.** None of the shape is exotic. It is an **orchestrator-workers** loop (a central agent decomposes and delegates), wrapped around an **evaluator-optimizer** loop (a reviewer critiques, the worker revises, repeat until the bar is met), with **human-in-the-loop** checkpoints for consequential calls. Naming the patterns is what makes the design reviewable.

**The document is living, and it earns its rules through scars.** The loop was not designed correct on paper and then run. It was run, it drew blood, and each scar was written back into the document as a rule (see §5). By the end, the document carried a changelog of loop changes, each tied to the specific failure that motivated it. A retrospective like this one is the natural companion to that: the document says *what to do*; the retrospective says *why, and what it cost to learn.*

---

## 5. Lessons learned

**Verification is per-HEAD, not per-ticket — and this one was expensive.** A ticket that starts as a test-only change can mutate into a product change mid-loop the moment a source file enters its diff. That happened: the loop kept verifying against the *deployed* app while the branch's source change was never actually under test — four dispatches, one misdiagnosis, and one wrong fix that had to be reverted before the PR bot caught it. The rule now: re-classify on every commit; the instant any product-source file enters the diff, every later verification must run against the PR's own preview, not the deployed environment. And: verify what the run *actually targeted*, not what the dispatch command said — read the tell in the run's job list, don't trust the label.

**Adversarial review earns its place by catching what repetition can't.** On one PR, the adversarial reviewer caught a render-tree error and a cross-PR interaction that **eighteen rounds of the same-reviewer PR bot had missed**. Same reviewer, more rounds, is not the same as a different reviewer once. The two gates catch different things precisely because they look differently. This is the single clearest justification for keeping both gates rather than collapsing them.

**The convention was one lookup away.** For the record, and as a genuine failure: the canonical loop document existed *before* the loop began, and it was not opened at the start. Work proceeded on reconstructed intent when the answer was one file away. The cheapest possible improvement to any loop like this is: read the note first. A written procedure only helps if someone opens it.

**Smaller but real:** a prove-it discipline for watchers (a watcher that has never matched a known-positive line proves nothing by staying silent); measurement always from the repo's own report library, never from the Slack post; every created ticket read back before reporting success; and snapshots kept in one place, same fields in the same order, so every cycle is comparable.

---

## 6. Results

- **End state reached** on the qa side on the first fully green run: **148 passed, 0 failed, 0 blocked, 0 flaky-blocked, 0 unknown, 2 quarantined.**
- **Blocked-scenario trajectory:** 33 → 16 → 9 → 8 → 5 → 0 across six measured cycles.
- **15 tickets merged** through the full verify → review → gate → merge path.
- The two remaining scenarios were **quarantined, not lost** — tagged with the product tickets that own them, counted in every snapshot so the debt can't silently grow, and eligible to rejoin the suite the moment their product fix ships.

The quarantine detail matters: "done" did not mean "everything green." It meant "every failure is either fixed or is a named, tracked, tagged piece of debt owned by a specific product ticket." Nothing was swept under the rug; the rug was itemized.

---

## 7. What's reusable

The specific campaign was about E2E tests. The **shape** is not. Any engineering problem that is repetitive, high-context, and reshaping — where the backlog rearranges itself every time you act on it — is a candidate for the same treatment: pick the metric that matches the real goal, write the procedure down as the canonical loop, run it with an orchestrator that judges but never implements, staff it with workers priced to their tasks, gate every change through independent checks, and keep a human on the consequential decisions. The abstract version of this loop is written up separately as a reusable template.
