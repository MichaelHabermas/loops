# The March to Green — Friday AI Meeting (outline v1)

**Scope:** the CSI-2389 campaign — getting the nightly Playwright E2E regression suite to stop failing. Nothing else. Loop/graph engineering is the meta lesson drawn from how the campaign was designed and run.
**Audience:** mostly engineers, some internal mix.

## Thesis

> We didn't plan the fixes. We couldn't — the failure list reshaped after every fix. So we designed a loop, and the loop did the march. Loop engineering is the lesson; the campaign is the proof.

## Act 1 — A problem you cannot plan (3 slides)

- The nightly: Playwright E2E, qa + demo, red. Baseline: QA 133 passed / 1 failed / 79 "skipped"; demo 101 / 1 / 111.
- The twist that matters: `@mode:serial`. One red scenario blocks every scenario behind it in its file. Most of that "skipped" column is coverage nobody is getting.
- Fix one failure and the list *reshapes* — scenarios behind it wake up and fail in new ways. A static task list is dead on arrival. This is the slide that motivates everything: **when the work reshapes itself, you cannot plan the march — you can only engineer the loop that marches.**

## Act 2 — Design before the first fix (3-4 slides)

The design doc came first, and it is the campaign's real artifact.

- **The metric reframe:** the goal is not failures-fixed, it is **blocked-scenarios-released**. Wrong metric → you fix one red test and call it a day; right metric → you hunt the failure with the most coverage trapped behind it.
- **Seven questions closed before cycle one:** metric, quarantine policy, branch topology, re-measurement mechanism, verification split, ordering heuristic, snapshot home. Show the actual table from the doc.
- **The graph:** the loop's mermaid flowchart, shown as-is. PICK → CLASSIFY → FIX / QUARANTINE → VERIFY → REVIEW → gates → MERGE → RE-MEASURE → SNAPSHOT → repeat, with an END condition defined *before the first run*. Every failure mode has a node, not a vibe.
- **Roles as graph edges:** the orchestrator judges and merges, never implements. Implementation, review, investigation, and babysitting are separate agents with separate context. Maker never holds the red pen. Merge authority is itself split: ticket→epic inside the loop, epic→main stays human.

## Act 3 — Step 0: build the measurement (2 slides)

- The report's "skipped" bucket mixed deliberate skips with serial-blocked scenarios — the campaign's target was invisible in the data. So the first ticket was not a fix: it was the **splitter** that told them apart and counted blocked-scenarios-behind-each-failure.
- No special case: the splitter went through the same ticket → branch → verify → review → merge path as every fix. Its merge produced the first snapshot, and the first snapshot produced the first ranked pick. **No metric, no ordering, no loop.**
- The engine trick: a draft PR (epic→main, #3899) whose preview deploy always serves the epic branch's latest code — so the loop re-measures continuously, minutes after every merge, never waiting on qa/demo deploy cadence.

## Act 4 — The march (3 slides, receipts on screen)

- **The trajectory:** blocked 33 → 16 → 9 → 8 → 5 → 0 over six measured cycles. First green qa run: 148 passed / 0 failed / 2 quarantined (tagged, owned by product tickets).
- **The tempo** (git receipts): first ticket merged 08-23 ~20:00, qa end state 08-24 morning — 15 tickets in roughly 36 hours. Squash-commit timeline slide: 8 merges on 08-24 alone.
- **The loop outlived its victory condition:** 29 PRs merged into the epic branch by 08-27, two more in flight. After qa-zero it kept pulling threads: demo parity, and finds no one would have planned for — CSI-2436 (the video E2E surface moved to Firefox because bundled Chromium cannot decode the QA cameras' HEVC), CSI-2437 (per-worker rolling auth state). The reshaping-list property means the loop, not the plan, decides when you're done.

## Act 5 — What only running the loop teaches (2 slides)

Every one measured, none hypothetical:

- The `ref`-default trap: a workflow dispatch that silently tests `main` while displaying your branch name (cost PR #3891 several rounds).
- A watcher that has never matched proves nothing by staying silent — prove it against a known-positive line first (the review bot changed its progress-line wording between first score and re-score).
- Fresh preview hostnames sit in your resolver's negative DNS cache; never build a liveness check on the default resolver.
- Quarantine needs a machine-readable tag (`test.fixme(true, 'blocked by CSI-NNNN')`) and a count in every snapshot, or debt grows silently.

## Act 6 — The meta lesson: loop and graph engineering (2-3 slides)

Now name what the audience just watched, with the field's words (receipts only — the discourse is full of fabricated quotes, which is worth one wry aside):

- "Loop engineering is replacing yourself as the person who prompts the agent. You design the system that does it instead." (Osmani, 2026-06)
- Loops vs graphs, resolved: "a graph is a map of loops and checkpoints." You draw the routes and gates; the agent owns the path inside a node. The campaign flowchart *is* graph engineering; each node's inner work *is* a loop.
- The 1:1 map, one slide: verification inside the loop / checks the agent can't grade itself / maker ≠ checker / state on disk (snapshots) / stop condition defined first / re-rank from measurement — each matched to where it appears in the campaign graph.

## Act 7 — Close (1-2 slides)

- Where it stands today: epic→main (#3899) pending, the loop still finding.
- The takeaway shaped as a recipe: pick the real metric → build the measurement → draw the graph → name the gates → define done → let it march.

---

## Format notes (not yet designed)

~16-19 slides ≈ 20-25 min + questions. Heavy on real artifacts as screenshots: the design doc's decision table, the mermaid graph, the snapshot trajectory, the git log.

## Open questions

1. Act order OK? (Notably: meta lesson *after* the story, not before.)
2. Length target right?
3. Title: "The March to Green" / "33 to Zero" / "Engineer the Loop, Not the Plan".
