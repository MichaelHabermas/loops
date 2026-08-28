# Presenter Script — Releasing Blocked Coverage

*Slide-by-slide talk track for the 45-minute deck (`03-slides.html`), plus Q&A prep. Written for a room of senior engineers, PMs, and CTOs — people who've shipped for a decade. Assume expertise; explain the one thing that's new (the loop), not the things they already know (CI, tests, agents).*

---

## Before you start

- **Total budget:** ~44 minutes of talk, leaving 11–16 for questions. Times are per-slide targets; the running total is in the margin.
- **Navigate:** `→` / click to advance, `←` back, `F` for fullscreen. The loop slide (23) animates on its own — let it run while you talk.
- **Register:** conversational, not a reading. These notes are a strong guide, not a teleprompter. Land the bolded lines; improvise the connective tissue.
- **The one risk to manage:** going down a rabbit hole on gotchas. Every gotcha lives in the retrospective doc. On stage, stay at the concept level and say "there's a war story here, happy to go into it in Q&A." That's your tangent-guard.
- **Your spine:** Problem → Why → What → How. If you lose your place, ask yourself which act you're in and the next line writes itself.

---

## ACT 0 — Title

### Slide 1 · Title *(0:45 — running 0:45)*
> "This is a talk about a nightly test suite that was red every morning — and how we got it to zero. But it's really a talk about a *way of working* I'll call loop engineering, because the interesting part isn't the tests. It's the method, and the method travels. I'll take you Problem, Why, What, How — and by the end you'll have a template you could point at something in your own world. Quick color key that runs through the whole deck: green is passing, amber is blocked, red is failed, violet is quarantined. Those aren't decoration — they're the actual states we were moving between."

**Transition:** "Let's start where everyone's been."

---

## ACT 1 — Problem *(target ~11 min)*

### Slide 2 · Every morning, red *(1:15 — 2:00)*
> "You know this feeling. The nightly run finishes, drops its result in a Slack channel, and most mornings it's bad news. Someone opens the thread, sighs, starts triaging. Nothing here is exotic yet — I'm sure several of you have this exact channel. The question that makes it interesting isn't 'why did it fail.' It's **why does it stay red.**"

### Slide 3 · The setup is ordinary *(1:15 — 3:15)*
> "The setup is deliberately boring: a Playwright end-to-end suite, run nightly against two environments, results posted to an alerts channel. Big pass count, small fail count, and a large 'skipped' bucket. Left alone, reds accumulate, nobody has a spare week, and the suite quietly stops meaning anything — it becomes a light nobody trusts. The trap is hiding in that skipped bucket, so hold onto it."

### Slide 4 · Read the baseline *(1:30 — 4:45)*
> "Here's our real baseline. QA: 133 passing, 1 failing, a couple flaky, 79 skipped. Everyone in this room reads that the same way — 'one failure, mostly fine, a lot skipped, no big deal.' **That reading is wrong, and the wrongness is the whole problem.** Let me show you why."

### Slide 5 · Serial mode *(1:45 — 6:30)*
> "The suite runs in serial mode — scenarios execute in order, because they depend on each other. Playwright's own docs are blunt about what that means: if one test fails, *every* test after it in the group is skipped. Look at the little stack: login passes, dashboard-loads fails — and create-report, share-report, export-CSV never even run. They're not broken. They never got a turn. **One red doesn't cost you one scenario. It costs you everything behind it in the file.**"

### Slide 6 · "Skipped" is a lie *(1:30 — 8:00)*
> "So that 79 'skipped' isn't 79 choices. Most of it is coverage held hostage behind a handful of reds. And that flips the whole objective. The number to move was never 'failures fixed.' It's **blocked scenarios released.** Clear the right failure and a dozen scenarios light back up. Clear the wrong one and you free up exactly one. Same effort, wildly different value."

### Slide 7 · The target won't hold still *(1:30 — 9:30)*
> "It gets one turn harder. Release a blocker and the scenario behind it finally runs — and it might be red too. A failure that was *completely invisible* while it sat in the queue. So you fix one thing, the board shifts, new reds appear you couldn't have known about, and this morning's plan is already stale. **There is no fixed backlog to burn down. There's a board that rearranges itself every time you touch it.**"

### Slide 8 · Problem in one sentence *(1:00 — 10:30)*
> *(Let this slide sit. Read it, then pause.)* "That's the whole problem on one line. A nightly, serial-blocked suite; the real goal is releasing hostage coverage; the target reshapes after every fix; and nobody wants to run that reshaping loop by hand every night. Everything after this is a response to that sentence."

**Transition:** "Before the how — why should anyone spend real effort on this?"

---

## ACT 2 — Why *(target ~8 min)*

### Slide 9 · An expensive kind of red *(1:45 — 12:15)*
> "This is not a cosmetic problem. Spotify's engineering survey put flaky and false-failing tests at six to eight hours per developer per week. Google found 84% of their CI pass-to-fail transitions were flaky tests, not real bugs — most red is *lying*. Roll it up and the industry estimate for a 100-engineer team is around two and a half million a year. It's a quiet seven-figure tax, and almost nobody has it on a slide. Now you do."

### Slide 10 · The real cost is trust *(1:30 — 13:45)*
> "The dollars are the visible cost. The one that compounds is trust, and it's a loop of its own: tests are unreliable, so people stop trusting them; untrusted tests don't get written, so coverage decays; thinner coverage catches less, so trust drops further — and around again. The endpoint is a suite that's pure decoration. That's the thing we were actually fighting."

### Slide 11 · Why here specifically *(1:45 — 15:30)*
> "Here's why this particular problem resists the normal playbook. A normal bug list is a checklist — fixed set, knowable size, you burn it down, progress is linear. A serial-blocked suite is a hostage negotiation: every release exposes hostages you couldn't see, so the set is unknowable until you act. In the jargon, it's **non-stationary** — the problem changes as you work it. And non-stationary problems don't yield to a plan. They yield to a loop. Hold that word."

### Slide 12 · The shape humans are worst at *(1:15 — 16:45)*
> "Stack up the properties: repetitive, high-context, reshaping, and nightly. That's the precise shape human attention is worst at sustaining. It's too repetitive to stay sharp on, too high-context to hand to a dumb script, it changes constantly so you never get to rest, and it never ends. It's the night-shift grind that quietly burns your most senior people."

### Slide 13 · Why now *(1:30 — 18:15)*
> "So why is this a talk in 2026 and not 2022? Because agents can finally run a bounded, well-specified loop like this. But — and this is the honest part — capability alone fails. Something like 40% of multi-agent pilots don't make it. The difference between the ones that work and the ones that turn into a demo graveyard is **structure.** That structure is the rest of the talk."

**Transition:** "So here's the idea."

---

## ACT 3 — What *(target ~12 min)*

### Slide 14 · Loop engineering *(1:30 — 19:45)*
> "Loop engineering: you solve a repetitive, high-context problem by writing the procedure down *once* — a plain document that says what to do at any step — and then you run that document as a loop. The line that matters: **the document isn't a description of the process. It is the process.** When the loop changes, you change the document first, and everything else reads from it. It's the single source of truth, not a summary of one."

### Slide 15 · Document beats framework *(1:45 — 21:30)*
> "You might reach for an orchestration framework here — LangGraph, a graph of nodes, the usual. We didn't, on purpose. A framework splits intent across two places: the code and your head, and they drift; changing one step means spelunking through layers. A document-in-context hands the orchestrator the *whole* procedure — nothing to traverse, nothing to keep in sync, and the entire loop is legible to anyone who opens the file, human or agent. The broader field is converging on this for procedural work: put the procedure in context, not in scaffolding. Start simple; add machinery only when simple has actually failed."

### Slide 16 · Pick the right metric *(1:30 — 23:00)*
> "First real decision, and it's the one people skip: pick the number that matches the *real* goal. The obvious number is failures-fixed — visible, satisfying, and wrong; you can drive it up while real coverage stays dark. The right number is blocked-scenarios-released. And here's the leverage: that one choice defines 'done' *and* it drives ordering, which I'll show you in the how. Get the metric wrong and the loop will efficiently produce the wrong thing. It's the first decision, not a footnote."

### Slide 17 · Orchestrator that judges *(1:30 — 24:30)*
> "The shape has one agent in charge — the orchestrator — and it does exactly one kind of thing: it *judges.* What to work on next, how to classify it, whether the work is good enough, whether we're done. It never writes a fix, never runs a measurement, never babysits a job. Why so strict? Because keeping the judge's hands clean keeps its context uncluttered and its judgment consistent cycle after cycle. It's single responsibility — the principle you already apply to classes — applied to an agent."

### Slide 18 · A cast priced to the job *(2:00 — 26:30)*
> "Everything else is delegated to a cast, chosen by cost-to-capability fit — not by prestige. Orchestrator up top does the reasoning. A cheap, competent mechanical worker does the bulk of the fixes. A reviewer runs adversarial critique on everything. An expensive 'taste' worker gets used *sparingly*, for the fiddly user-facing changes. The cheapest tier is a watcher that just polls runs and downloads results — pure grunt work. And a human for the consequential calls. The insight most teams miss: **most of the labor in a loop like this is cheap labor.** Two failure modes to avoid — an expensive model on watching is waste; a cheap model on taste is failure."

### Slide 19 · Three gates *(1:30 — 28:00)*
> "Nothing merges until it clears three independent gates. One: verify — prove the change does what it claims against a realistic target. Two: adversarial review — a reviewer that actively tries to break it, separate from whoever wrote it. Three: an objective automated score, five out of five, no exceptions; below that the findings feed straight back into the revise loop. Three gates, three different classes of failure. And critically — the reviewer and the bot don't substitute for each other. **Both must pass.** I'll show you later exactly what that bought us."

### Slide 20 · A human at the edges *(1:15 — 29:15)*
> "The loop is autonomous, but it *stops itself* for anything it shouldn't own alone: product behavior beyond test hooks, schema migrations, a quarantine it didn't anticipate, and closing the campaign — plus the final merge to main. The frame I'd give you: autonomy *inside* the guardrails, a human *at* the guardrails. Nobody's asleep at the wheel, and the wheel isn't turning itself onto the motorway."

### Slide 21 · Known patterns, composed *(1:30 — 30:45)*
> "And to be clear — none of this is exotic. It's three well-known patterns composed: orchestrator-workers, a central agent delegating to specialists; evaluator-optimizer, a reviewer and a worker looping until the bar is met; and human-in-the-loop for the consequential calls. The engineering isn't inventing a new pattern — it's composing these around the right metric. Naming them out loud is also what makes the design reviewable; your architects can critique 'orchestrator-workers plus a gate' far more easily than 'a clever AI thing.'"

**Transition:** "That's the what. Now watch it actually run."

---

## ACT 4 — How *(target ~11 min)*

### Slide 22 · Step zero *(1:30 — 32:15)*
> "Before the loop can pick anything, it has to *see* correctly — and the raw report couldn't. Its skipped bucket mixed deliberate skips with serial-blocked scenarios, and only the second kind is our target. So the campaign's very first ticket built a splitter to tell them apart — and, importantly, that ticket went through the exact same verify-review-merge path as every fix after it. No special-casing. Its merge produced the first real snapshot, which became the first ranked list. The principle: **you cannot manage what you cannot measure, so building the measurement isn't setup — it's the first unit of work.**"

### Slide 23 · The loop, whole *(2:00 — 34:15)*
> *(Let the animation run. Trace it with your hand as you talk.)* "Here's the whole thing. Pick the failure blocking the most scenarios. Classify why it fails. Fix it — or quarantine what's blocked by a product bug. Verify. Review, adversarially. Gate at five-out-of-five. Merge to the epic branch. Re-measure, snapshot, ask 'are we done?' — and if not, the loop draws the next pick from the fresh board. The label in the middle is the point: **re-ranked every cycle.** It's not a pipeline that runs once. It's a cycle that reshapes itself, deliberately."

### Slide 24 · Pick, then classify *(1:15 — 35:30)*
> "Two steps worth slowing down on. Pick: rank every open failure by how many scenarios are blocked behind it, take the top — that's the single fix that releases the most coverage *right now*. Notice ordering just *falls out* of the metric; there's no separate prioritization meeting. Then classify: test bug, fix it; product bug, contain it; unclear, investigate root cause first and *then* decide. The judge rules — it doesn't guess."

### Slide 25 · Fix vs quarantine *(1:30 — 37:00)*
> "When something's blocked by a real product bug you're not fixing this cycle, you don't leave it red and blocking the file. You quarantine it: tag it with the product ticket that owns it, which lets the rest of the file run again — releasing it *is* this cycle's fix — and it shows up in every snapshot as a quarantined count, so the debt can't grow in the dark. This is why 'done' never meant 'all green.' It meant every failure is either *fixed* or a *named, tracked, owned* piece of debt. Nothing swept under the rug — the rug is itemized."

### Slide 26 · Verify what actually ran *(1:30 — 38:30)*
> "The most expensive lesson, and I'll tell it straight because it's the honest part. A ticket that starts as test-only can *mutate* into a product change the moment a source file lands in its diff. That happened, and the loop kept verifying against the deployed app while the branch's actual change was never under test. Cost: four dispatches, a misdiagnosis, and a wrong fix we had to revert — before a gate finally caught it. The rule we wrote that day: re-classify on every commit, and **verify what the run actually targeted, not what the command said.** That scar is now a line in the document."

### Slide 27 · Re-rank every snapshot *(1:15 — 39:45)*
> "This is the move that makes the whole thing work. Every merge triggers a fresh measurement, and the next pick comes from the *new* board — never the plan from an hour ago. That's how the loop chases a moving target instead of executing a stale plan. And notice the reframe: the reshaping we complained about in the problem section stops being the enemy. Feed it back in, and **the reshaping becomes the mechanism.**"

### Slide 28 · Scars become rules *(1:15 — 41:00)*
> "How was it *built*? Not correct-on-paper then run. It was run, it drew blood, and each scar got written back into the document as a rule tied to the failure that earned it. Two examples. The costly one you just heard: classification is per-change, not per-label. The cheapest one, and my favorite: 'read the note first' — because the canonical document existed *before* the loop began and nobody opened it. A written procedure only helps if someone opens it. The doc says what to do; the retrospective says why, and what it cost to learn."

### Slide 29 · Results *(1:15 — 42:15)*
> *(Let the chart land.)* "And the results. Blocked scenarios: 33, 16, 9, 8, 5, 0 — over six measured cycles. Fifteen tickets merged through the full path. Final suite: 148 passing, zero failed, zero blocked, with two scenarios quarantined and tracked, not lost. That first cycle drop — 33 to 16 — is the greedy ordering earning its keep: the very first pick was the failure holding back the most coverage."

### Slide 30 · What the gate bought *(1:15 — 43:30)*
> "Did the extra gate actually earn its cost? On one PR, the adversarial reviewer caught a render-tree error and a cross-PR interaction that eighteen rounds of the same automated reviewer had missed. Read that twice. **Same reviewer, more rounds, is not the same as a different reviewer once.** That's the entire argument for keeping more than one independent gate, and it's why I'd never collapse them to save time."

**Transition:** "So what do you take home?"

---

## Close *(target ~2 min)*

### Slide 31 · A template, not a one-off *(1:15 — 44:45)*
> "The campaign was about E2E tests. The *shape* isn't. Use this when the backlog rearranges itself as you act on it, when you can define 'good enough,' and when nobody wants to run it by hand. *Don't* use it when the list is fixed and plannable, when you can't define done, when the work is mostly novel judgment, or when one well-prompted agent already clears it — don't buy orchestration you don't need. The recipe on the bottom is the whole talk in one line: right metric, procedure written once, an orchestrator that judges and never implements, workers priced to the job, independent gates, a human at the edges, and every scar turned into a rule."

### Slide 32 · Questions *(0:15 — 45:00)*
> "The suite is green, and the loop is reusable. And all of this is *written down* — the honest record, the reusable pattern, this deck, and a slide-by-slide script — so the next loop doesn't start from a blank page. I'd love your questions, and especially: where in your world does this shape show up?"

---

## Q&A prep

Short, honest answers. When you don't have a number, say so.

**"Isn't this just letting AI merge code into your repo?"**
It merges only into an isolated *epic* branch, only after three independent gates, and never into main — a human owns that. The design *assumes* workers will be wrong sometimes; the gates are the answer. Our best evidence they work is that a wrong fix got caught and reverted before merge.

**"What did it cost in compute/tokens?"**
The lever is cost-to-capability matching. The high volume — watching, polling, downloading — runs on the cheapest tier; the expensive reasoning is a small minority of calls. I don't have a clean dollar figure to quote, but the whole roster design is a cost-control decision, not just a quality one.

**"Why not just fix the flaky tests, or drop serial mode?"**
Different problem. Flakiness is non-determinism; this campaign was about clearing *blocked* coverage, which is deterministic. And serial mode is often there because the scenarios genuinely depend on each other — you can't always just parallelize it away. This clears the debt regardless of that decision.

**"How is this different from Dependabot / existing CI auto-fixers?"**
Those handle fixed, low-context, plannable tasks. This handles a reshaping, high-context loop that requires classification and judgment at each step. The judgment and the re-ranking are the difference.

**"Doesn't the human become the bottleneck?"**
The human only touches consequential decisions and the final main merge. Everything else runs continuously. The loop is designed so the human is an *approver at the edges*, not a step in every cycle.

**"What breaks first if you scale this up?"**
Two known failure modes from the field: the orchestrator's context overflows when you fan out to many workers, and cost explodes because the orchestrator calls on top of every worker call. Mitigations are baked in — a single orchestrator, cheap workers, and bounded budgets — but if I were scaling to many parallel loops, that's where I'd watch.

**"How do you know quarantines aren't just hiding problems?"**
Every quarantine is tagged to the product ticket that owns it, counted in every snapshot, and eligible to rejoin the moment its fix ships. The debt is itemized and visible, not swept away. 'Done' explicitly means 'fixed or tracked,' never 'hidden.'

**"How long did it take?"**
The qa-side end state landed in about two days, across six measured cycles. Your mileage varies with suite size and how gnarly the blockers are.

**"Who owns the document, and what stops it drifting from reality?"**
One canonical document, and a hard discipline: when the loop changes, change the document *first*. The retrospective is its companion so the reasoning doesn't get lost. Drift is exactly the failure the 'change the doc first' rule exists to prevent.

**(PM-flavored) "How do we show this is releasing value, not busywork?"**
The primary metric is released coverage, and every cycle posts a comparable snapshot — same fields, same order. You can watch the number move in real time. That snapshot *is* the value report.

**(CTO-flavored) "What's the smallest place we could try this?"**
Pick something repetitive, high-context, and reshaping where you can define 'good enough' — a flaky-suite cleanup, a lint-debt burn-down, a dependency-migration sweep. Write the procedure down first, run it with a cheap worker and one gate, and add roles only when a cycle proves you need them.
