---
type: decision
date: 2026-08-23
tags:
  - cloudastructure
  - e2e
  - loop-engineering
  - csi-2389
  - agent-orchestration
ai-first: true
source: mcp
updated: 2026-08-27
---

# CSI-2389 Loop Design — Nightly E2E Cleanup

**Decided:** 2026-08-23 · **Repo:** `cloudastructure/web-services` · **Epic:** [CSI-2389](https://cloudastructure.atlassian.net/browse/CSI-2389)
**Status:** approved by Michael. This is the canonical "what to do at any step" reference for the campaign. When the loop changes, change this note first.

## Purpose

Repeatable agent loop for clearing nightly Playwright E2E failures. The campaign's real objective is **releasing blocked coverage**, not fixing failures — `@mode:serial` means one red scenario blocks every scenario after it in its file, so the failure list reshapes after every fix and the march cannot be planned up front.

## Decisions (all seven open questions, closed)

| # | Question | Decision |
| --- | --- | --- |
| 1 | Metric / done | **Blocked-scenarios-released is primary**; failures-fixed reported secondary. |
| 2 | Product-bug-blocked scenarios | **Quarantine with ticket-tag**: `test.fixme()` annotated with the Jira key. Releasing the file IS the cycle's fix. |
| 3 | Branch topology | **Keep the epic branch** (`epic/CSI-2389_nightly_e2e_failure_cleanup`). Ticket branches cut from epic, PR back to epic; epic→main at campaign end. Epic merges `main` in only when drift causes conflicts. |
| 4 | Re-measure | **Per-ticket dispatch with `ref`=epic and `base_url`= the campaign PR's preview** (amended 2026-08-23: the loop runs continuously, never waits on qa/demo deploys). |
| 5 | Verification split | **Explicit, two named procedures** (below). Ticket records which kind it is. |
| 6 | Ordering | **Greedy most-scenarios-unblocked**, re-ranked from every snapshot. |
| 7 | Snapshot home | **Jira comments only**, one per cycle on CSI-2389, same fields in the same order. |

## Agent roster — who does what

Fable is **orchestrator and judge only**. Fable never implements, measures, or babysits. Everything else is subagents.

**Merge authority (amended 2026-08-23, granted by Michael):** Fable merges **ticket PRs into the epic branch** — only PRs belonging to this epic, and only after all three gates pass (verification, Sol review, PR bot 5/5). The campaign PR (epic→main) and anything else touching `main` remain **Michael's merge**. Fable stops the loop only for genuine questions or consequential decisions it is unsure of (product behavior changes beyond test hooks, schema migrations — always Michael, unanticipated quarantines, campaign closure).

| Agent | Effort | Role in the loop |
| --- | --- | --- |
| **Michael** | — | Merges the campaign PR (epic→main) and anything touching `main`; rules on consequential decisions the loop surfaces. |
| **Fable 5** (main session, the only Fable) | — | Pick next target, rule test-bug vs product-bug, review worker output, judge snapshots, **merge gated ticket PRs into the epic branch** (authority granted 2026-08-23), maintain this note. |
| **grok-4.6** | medium | Mechanical implementation: test fixes, the Step-0 splitter tooling, measurement script runs. |
| **gpt-5.6-sol** | medium | Code review of every fix before merge (`/codex:adversarial-review`); root-cause investigation when a failure's cause is unclear. |
| **opus-5** | high | Escalation when Grok output misses the bar; product-side (user-facing) fixes; harness-internal subagent work needing taste. |
| **gpt-5.6-luna** | xhigh | All low-outcome watcher/babysitter work: poll dispatched runs, download result shards, check qa/demo deploy catch-up, un-quarantine eligibility checks, PR status checks. |
| **claude-work seat** (sonnet-5) | medium | **Named exception.** Company-tool gateway (Jira/Slack/Confluence identity gate); this loop uses it only for Jira — file tickets, post snapshot comments, read-backs. Identity gate, not a model choice: no other agent can reach Cloudastructure Jira. Accepted 2026-08-23 over bumping the seat's model. |

## Step 0 — build the splitter (once, first ticket)

The report's `skipped` bucket mixes deliberate `test.skip()` with serial-blocked scenarios. Only the second is the campaign's target. Discriminator (validated against real 2026-08-22/23 shard artifacts, CSI-2392 — the earlier `duration == 0` hypothesis was **false**): a serial-blocked spec has every test `status: 'skipped'` with `expectedStatus: 'passed'` and no `skip` annotation, after a failed spec earlier in the same file; a deliberate `test.skip()` has `expectedStatus: 'skipped'` plus a `skip` annotation. Extend the measurement flow (repo's `nightly-report.lib.mjs` summariser) to report **blocked** and **deliberate-skip** separately, plus blocked-count-behind-each-failure per serial file (feeds the ordering heuristic). Builder: Grok. Reviewer: Sol. Without this, neither the metric nor the ordering exists.

Step 0 is not special-cased: it is filed as the campaign's first ticket under CSI-2389 and goes through the same ticket-branch → verify → review → merge-to-epic path as any fix. Its merge is followed by the campaign's first measured snapshot, which becomes the ranked list the first PICK draws from.

## The loop

```mermaid
flowchart TD
    S0[Step 0: splitter tooling exists?] -->|no| B0[Splitter is the campaign's first ticket —<br/>Grok builds on ticket branch, same<br/>verify→review→merge path as any fix]
    B0 --> P
    S0 -->|yes| P
    P[PICK — Fable ranks failing scenarios<br/>by blocked-count behind them; takes top] --> T[Jira seat files ticket<br/>under CSI-2389, reads it back]
    T --> C{CLASSIFY — Fable rules:<br/>why does it fail?}
    C -->|unclear| I[Sol investigates root cause] --> C
    C -->|blocked by product bug| Q[QUARANTINE — Grok adds tagged<br/>test.fixme on ticket branch;<br/>Jira seat files/links product bug]
    C -->|test bug| F[FIX — Grok implements on<br/>ticket branch cut from epic]
    C -->|product bug worth fixing now| PF[FIX — Opus implements<br/>product change on ticket branch]
    Q --> V1
    F --> V1[VERIFY test-only — Luna dispatches E2E<br/>ref=ticket-branch vs qa+demo<br/>never leave ref on default]
    PF --> V2[VERIFY product — PR preview<br/>pr-N.qa.cloudastructure.net<br/>+ dispatch with base_url]
    V1 --> RV[Sol adversarial review]
    V2 --> RV
    RV --> J{Fable: meets bar?}
    J -->|no| E[Worker revises or escalates<br/>per model table, then re-runs<br/>the applicable VERIFY step] --> RV
    J -->|yes| G{PR review bot: 5/5 stars?<br/>Luna babysits the score}
    G -->|no| E
    G -->|yes| M[MERGE — Fable merges ticket PR<br/>to epic branch — epic-scoped only;<br/>epic→main stays MICHAEL's]
    M --> R[RE-MEASURE — dispatch ref=epic +<br/>base_url=campaign-PR preview;<br/>download shards, run report library]
    R --> SN[SNAPSHOT — Fable judges numbers;<br/>Jira seat posts CSI-2389 comment<br/>same fields, naming the ticket]
    SN --> U[Luna: quarantined scenario whose product<br/>ticket closed AND fix confirmed deployed?<br/>→ file un-quarantine ticket, enters loop as a pick]
    U --> D{Fable: zero blocked and zero<br/>non-quarantined failures, both envs,<br/>excluding expected-red pending deploy?}
    D -->|no| P
    D -->|yes| END[END — epic→main, external redeploy,<br/>closing nightly on main shows zero failed +<br/>zero blocked outside quarantine]
```

## Verification procedures (the split is explicit)

**Test-only change** — dispatch `.github/workflows/github-actions-e2e.yml` with `ref` = ticket branch against qa/demo. Trap: leaving `ref` on its default silently tests `main` while displaying your branch name (cost PR #3891 several rounds).

**Product change** — every PR gets a preview at `pr-<N>.qa.cloudastructure.net`; verify by dispatching with `base_url` = the preview URL (must start `https://`; runs one pass, ignores `environment`). A PR targeting the epic branch getting a preview is **unobserved** — the trigger is `pull_request` with no base filter; confirm on first use.

## Re-measurement rules (amended 2026-08-23 — continuous mode)

- **The campaign PR** (draft, epic→main, currently #3899) is the loop's engine: its preview deploy (`pr-<N>.qa.cloudastructure.net`, created by build→deploy on `pull_request` — `web-services-deploy.yml:81` — torn down only when the PR closes — `web-services-pr-cleanup.yml:9`) always serves the **epic branch's product code**, rebuilt on every merge to epic. Re-measure = dispatch E2E with `ref` = epic AND `base_url` = the campaign preview, immediately after every ticket merge. The loop never waits on qa/demo deploy cadence.
- If the campaign PR is ever closed accidentally, its preview dies — reopen it (or open a fresh draft) before the next measurement.
- `base_url` runs one pass with QA-derived config, so continuous measurements are qa-flavored; demo-specific divergence surfaces only via the deployed-demo nightly. The 10:00 UTC nightly's remaining jobs: demo parity, and detecting when qa/demo redeploys pick up merged product changes (retires expected-red entries).
- Dispatch against deployed qa/demo (no `base_url`) still measures *deployed* product code and keeps an **expected-red (pending deploy)** list so undelivered product fixes never read as regressions.
- The fixture-reclaim job is skipped on `base_url` runs — periodically run `npm run e2e:cleanup:qa -- --dry-run` and sweep if fixtures accumulate.
- Numbers come from the repo's own report library (`web-ui/e2e/scripts/nightly-report.lib.mjs`), never from the Slack post. Measurement recipe: download all 8 shard artifacts (qa/demo × 4), summarise with `loadSpecsFromFiles`/`buildEnvironmentSummary`/`classifySpec`.
- RTK truncates silently — plain `gh` or `rtk proxy` for anything parsed or counted.

## Snapshot format (every cycle, same order)

Per env (qa, demo): totals · byTag · FAIL list · FLAKY list · **blocked count** · **deliberate-skip count** · **quarantined count + list** · **expected-red list** · scenarios released this cycle · ticket credited. `totals` and `byTag` are the objects `buildEnvironmentSummary` returns, pasted verbatim — no reformatting, so every snapshot is comparable. Baseline (passed / failed / flaky / skipped): QA 133/1/2/79, demo 101/1/2/111 (CSI-2389 comment `46193`).

Quarantine marker convention: `test.fixme(true, 'blocked by CSI-NNNN')` — the ticket key in the reason string is the machine-readable tag the un-quarantine check greps for.

## Standing rules

- **A PR reaches Michael only at ⭐ 5/5 from the PR review bot** (the `github-actions`/`claude` review on the PR). Below 5/5, the bot's findings enter the worker-revise loop like any review findings; after pushing fixes, comment `@claude` to re-score. Luna babysits the score. Watcher gotcha (measured 2026-08-23, PR #3898): the bot's progress line reads `Review #N complete` on the first pass but `Re-score #N complete` on re-scores — match on the `N/5` score token, not the prefix, and prove any watcher fires against a known-positive line before trusting it (a watcher that has never matched proves nothing by staying silent). Sol's adversarial review does not substitute for the bot's score — both gates must pass.
- Un-quarantine when the tagged product ticket closes **and the fix is confirmed on the deployed sites** (ticket closure alone doesn't prove qa/demo redeployed — see re-measurement rules). Luna checks eligibility every cycle; an eligible scenario becomes an un-quarantine ticket that enters the loop as a normal pick (remove the fixme on a ticket branch, verify, review, merge). Quarantined count in every snapshot so debt cannot silently grow.
- Every created/updated Jira issue is read back before reporting success.
- All Jira/Slack/Confluence goes through the claude-work seat (`claude-work` / `claude-cas`); non-interactive `-p` needs `--allowedTools "mcp__claude_ai_Atlassian__*,ToolSearch"`.
- **Any agent continuing this campaign needs the claude-work seat to read snapshot history** — snapshots live only as CSI-2389 comments.
- Read `~/.claude/workers.md` before the first delegation of a session.

## Pending confirmations (update this note when settled)

- [x] **Preview deploys, confirmed 2026-08-23.** PRs targeting the epic branch trigger build+deploy (observed on #3898), and the campaign PR #3899 (epic→main) got a working preview: `https://pr-3899.qa.cloudastructure.net` returned 200 and the deploy bot appended the URL to the PR description. Gotcha: a freshly created preview hostname can sit in a workstation resolver's negative DNS cache — verify with `dig @8.8.8.8` or `curl --resolve`, and never build a liveness watcher on the seat's default resolver.

## End state

> **Status 2026-08-24: qa-side end state REACHED** — run 32732108199 (epic `7fb19c74a`, first green run): 148 passed / 0 failed / 0 blocked / 0 flaky-blocked / 0 unknown / 2 quarantined (CSI-2396, CSI-2405). Trajectory: blocked 33 → 16 → 9 → 8 → 5 → 0 over six measured cycles, 15 tickets merged. Awaiting Michael's epic→main merge; then external redeploy, demo parity via the first post-merge nightly, closing snapshot, and CSI-2406 un-quarantine.

Campaign done when a `ref`=epic run shows, on both envs: **zero blocked scenarios (per the CSI-2392 classifier) and zero failed scenarios, excluding quarantined scenarios and the expected-red list** (product fixes that cannot go green until deployed — without this exclusion the done-check deadlocks: those fixes only deploy *after* epic→main, which this check gates). Then: epic→main PR, wait for external redeploy (the 10:00 UTC nightly detects it), and the closing snapshot is a nightly on `main` showing zero failed and zero blocked outside quarantine — expected-red entries must now be green, or they reopen as tickets. Flaky scenarios don't block closure; they're recorded. Quarantined scenarios remain as tagged debt owned by their product tickets, not by this campaign.

## Related

- Baseline: CSI-2389 comment `46193` · Product bug: CSI-2390 · Test bug: CSI-2391 · Pattern source: CSI-2384 comment `46192` · Merged PR: [#3891](https://github.com/cloudastructure/web-services/pull/3891)
- **2026-08-26 session record:** [[Dev Logs/2026-08-26 - CSI-2389 Firefox decodes HEVC on the Linux runners (spike proven)]]: the Firefox/HEVC spike proven on the Linux runners (CSI-2436 filed, then rewritten as explanation), a test-harness auth bug filed as CSI-2437 under this epic, and a codec canary now living on the epic branch (`web-ui/e2e/codec-canary.e2e.ts`, commit `7a948a155`) that is red by design and gates nothing. That dev log also records, as a failure, that this note existed and was not opened when the loop began; the cross-substrate reading is [[Knowledge/Synthesis - The Convention Was One Lookup Away (two substrates, one day)]].

## ## Log

**2026-08-27 — loop change: direct Atlassian connector in the driver session.** The driving Claude Code session now carries a company Atlassian connector directly (server id `76de78b1`, cloudId `cloudastructure.atlassian.net`, identity verified via issue creation: CSI-2438, CSI-2439). Jira reads/writes and CSI-2389 snapshot comments no longer need the `claude-work -p` detour for THIS session; the `claude-work` route (with the `--allowedTools "mcp__claude_ai_Atlassian__*,ToolSearch"` flag) remains the documented path for sessions without the connector. Everything else in the loop is unchanged. Same day, for the record: the loop ran to completion on PR #3942 (18 bot rounds + Sol adversarial gate → merged to epic as 733dba031), with one new gate step proven useful — the Sol adversarial pass caught a render-tree error (guard on the wrong testid) and a cross-PR interaction (window.stop() vs #3943's token rotation, now CSI-2439) that eighteen same-reviewer rounds missed.

## ## Log

**2026-08-27 — loop change: the verification split is per-HEAD, not per-ticket (measured, expensive).** PR #3944 (CSI-2438) started test-only and mutated into a product change mid-loop (a `data-testid` moved into `web-ui/src`). The loop kept dispatching `ref`-only runs against deployed qa — which runs the DEPLOYED app, so the branch's src change was never under test: four dispatches, one misdiagnosis, and one wrong fix (reverted) before the PR bot caught it. The rule as amended:

- **Re-classify on every commit.** The moment any `web-ui/src/**` file enters the PR's diff, every later dispatch MUST use `base_url: https://pr-<N>.qa.cloudastructure.net` (+ `ref`). A `ref`-only qa dispatch on a product-carrying branch produces misleading reds and cannot be acceptance evidence.
- **Verify what the run actually targeted, not what the dispatch command said.** Tell: the `Reclaim E2E fixtures (qa)` job is gated `if: always() && !inputs.base_url` — its presence in the run's job list means NO base_url was passed; its absence means base_url was. Read the tell before citing a run as evidence.
- **Treat a dispatched run as pinned to its dispatch-time SHA.** Do not assume a queued run will pick up later pushes to the branch (observed both ways; the safe assumption is pinned — cancel-and-redispatch when the head moves and the delta is behavioral).
- **Know what each target can observe.** Preview runs: product changes YES, download scenarios NO (`skipOnPreviewHost`, CSI-2398 — no download backend on previews). Deployed-qa runs: the inverse. A PR whose evidence needs both may need one run of each, each cited for what it can actually show.
