# Loop Engineering → Graph Engineering → The March to Green (outline v2, skeleton)

**Shape:** teach the ideas first as an evolution (loops → graphs), then apply them to the thing we did (the nightly Playwright E2E campaign). Three parts. High level — each bullet is a slide candidate, with the research/asset it would draw on so we can say "belongs / cut".

**Assets:** `research/images/` (33 diagrams, MANIFEST.md) · `research/x-deep-dive-2.md` (sourced quotes/examples) · `research/x-sweep-grok.md` (discourse + timeline) · `research/web-sweep-agy.md` (canon).

---

## Part I — Loop engineering

### 1. The problem: you are the loop

- Today's default: you prompt, read, re-prompt. You are the outer loop, and you are the bottleneck. The failing-test story: paste error, read fix, run tests, paste next error — every turn goes through you.
- Quote candidates: Steinberger "You shouldn't be prompting coding agents anymore. You should be designing loops that prompt your agents." / Cherny "My job is to write loops."
- Asset: open-loop vs closed-loop before/after pair (Liquid AI), or `rvaniaaaa-open-vs-closed.jpg`.

### 2. What it is

- A loop = a cycle with a stop condition: act → verify → repeat until done. Two states: looping, done.
- The joke that became the architecture: Ralph — `while :; do cat PROMPT.md | claude-code; done`. Asset: `ralph-process.png`.
- Inner loop (the agent's own tool cycle) vs outer loop (trigger, fresh context, verification, state on disk, stop condition) — the engineering lives in the outer one. Assets: `anthropic-autonomous-agent.png`, `langchain-loop1-agent.png` → `langchain-loop2-grader.png` (agent, then agent + grader).

### 3. When you'd use one — real examples

- Babysit PRs every 5 min; CI-failure-until-green; morning Slack/issue intake; stale-PR pruning; post-merge sweeps; overnight greenfield. (All sourced, mostly Cherny's own list.)
- Asset: `langchain-event-loop.png` (webhook/cron/Slack fires the agent).

### 4. When you wouldn't

- No checker + no stop condition = runaway (the agent takes its own word the work is done; cost compounds every turn).
- Judgment-heavy or one-shot work — direct prompting is still right.
- Comprehension debt: take yourself out of the loop, keep ownership, lose understanding.
- Color candidate: the model noticing it's in a loop and killing the bash driver (Huntley, this week).

### 5. Best practices (the converging list)

- Stop condition set BEFORE the run · maker ≠ checker · gates deterministic wherever possible (tests, lint, types — things the agent can't grade itself on) · state on disk, not in the context window · one item per loop · watch the loop, then encode each failure so it can't recur.
- Assets: `ralph-backpressure.png` (tests/build as the reject gate), `anthropic-evaluator-optimizer.png` (maker/checker ancestor, Dec 2024).

## Part II — Graph engineering (loops of loops)

### 6. The loop's ceiling

- A loop makes ONE unit of work better. It doesn't decide which units should exist, what order, what can run in parallel, or what to skip. "A very capable agent executing the wrong three steps, in the wrong order, one at a time."
- Retry is global: one bad stage re-runs everything.

### 7. What it is

- A graph = a map of loops and checkpoints. Nodes do work (code, one LLM call, or a WHOLE agent with its own inner loop). Edges decide where next — some conditional, some mechanical. State flows through.
- Not a decision tree: cycles are the point (retry, revise, re-measure). Not a DAG either.
- The evolution line, one slide: a loop IS the simplest graph — two states. Add states, labeled edges, and inner loops on the nodes, and you have graph engineering.
- Assets: `langchain-fanout-synthesize.svg` (classify → parallel specialists → merge), `hwchase-agents-for-loops.jpg`, `arize-loopcraft-rings.png` (loops of loops, concentric).

### 8. When you'd use one

- The work has known stages; gates the work must not skip (approval, verification); fan-out/merge; you need failure to have an address ("you see the exact step something broke on"); recurring pipelines rather than one-offs.
- Assets: `langchain-classify-act.svg` (mixed deterministic/LLM/agent nodes), `anthropic-orchestrator-workers.png`.

### 9. When you wouldn't

- Premature structure: "multi-agent is microservices where the services are non-deterministic — a red hot mess." Start with one loop; escalate when the problem stops being one job.
- A graph where every node and edge is another model call "pays rent on its own orchestration" — merges, dedup, validation belong in code.
- Even LangChain moved deep research OFF the graph when the task turned out to be agentic by nature.

### 10. Best practices

- Encode the KNOWN structure in the graph; leave the unknown to agent nodes · edges are code when the verdict is deterministic · return the failed unit, not the batch · cycles allowed, checkpoints named · two feedback paths (fix this run; make the next run start smarter) · visualize the topology so a human can read the path.

## Part III — Applied: the nightly E2E march

### 11. Our problem — and why it demanded exactly this

- Nightly Playwright suite red; `@mode:serial` means one failure blocks everything behind it in its file; fix one and the list RESHAPES. Unplannable by construction — the textbook case for engineering the loop instead of the plan.

### 12. The design (before the first fix)

- The metric reframe: blocked-scenarios-RELEASED, not failures-fixed.
- Seven decisions closed before cycle one (metric, quarantine, branches, re-measure, verification split, ordering, snapshots) — the design doc as the canonical artifact.
- The graph, drawn first: PICK → CLASSIFY → FIX/QUARANTINE → VERIFY → REVIEW → gates → MERGE → RE-MEASURE → SNAPSHOT → back to PICK, END condition defined up front. Asset: our own mermaid flowchart.
- Part I/II practices, visible in the drawing: maker ≠ checker (implementer / reviewer / judge are different agents), mechanical gates (bot 5/5 score, zero-blocked count), state on disk (identical-format snapshots), stop condition first (the end-state definition).

### 13. Step 0: build the measurement

- The target (serial-blocked scenarios) was invisible inside the "skipped" bucket — so the first ticket was the splitter that made the metric exist. No metric, no ordering, no loop.
- The continuous-re-measure engine: the campaign PR's preview deploy always serves the epic branch's latest code — re-measure minutes after every merge, never waiting on deploy cadence.

### 14. The march (receipts)

- Blocked: 33 → 16 → 9 → 8 → 5 → 0 over six measured cycles; 15 tickets in ~36 hours; first green qa run 148/0 with 2 tagged quarantines.
- The loop outlived its victory condition: 29 PRs merged into the epic branch by 08-27, two in flight; post-zero finds no plan would have contained (video E2E moved to Firefox — Chromium can't decode the QA cameras' HEVC; per-worker rolling auth).

### 15. What only running it teaches

- Measured gotchas: the `ref`-default trap (dispatch silently tests `main` under your branch's name) · a watcher that has never matched proves nothing — prove it on a known positive first · fresh preview hostnames vs negative DNS cache · quarantine needs a machine-readable tag and a count in every snapshot or debt grows silently.

### 16. Close

- The recipe: real metric → build the measurement → draw the graph → make the gates mechanical → define done → let it march.
- Where it stands: epic→main pending, the loop still finding.

---

## Parked (from v1, not deleted): case-study-first ordering, field-timeline slide, fabricated-quotes aside, title candidates.
