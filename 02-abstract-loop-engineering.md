# Loop Engineering — A Reusable Pattern

*An abstract template, generalized from a concrete campaign. No product, repo, ticket, or model names — just the shape.*

---

## What it is

**Loop engineering** is the practice of solving a repetitive, high-context problem by writing the procedure down once — as a declarative, canonical document that states *what to do at any step* — and then running that document as a loop with a small orchestrated cast of agents, most of them cheap, one of them in charge, and a human at the consequential edges.

The document is not a description of the process. It **is** the process. When the loop changes, the document changes first. Everything else — the orchestrator's judgment, the workers' tasks, the human's approvals — reads from it.

---

## When to use it

Reach for this pattern when the problem is:

- **Repetitive** — the same shape of step, over and over.
- **High-context** — each step needs real understanding, not just a rule table.
- **Reshaping** — the backlog rearranges itself every time you act on it, so you can't plan the whole march up front. (This is the strongest signal. A fixed checklist doesn't need a loop; a moving target does.)
- **Gate-able** — you can state, concretely, what "good enough to commit" means.
- **Nobody wants to do it by hand** — it's the night-shift grind that burns senior time and erodes trust.

## When *not* to use it

- The task is a **fixed, plannable list** — just do the list.
- You **can't define "done"** or "good enough" — fix that first; an ungated loop optimizes for the wrong thing at speed.
- The work is **mostly novel judgment**, not procedure — keep a human driving.
- A single well-prompted agent already clears it — don't add orchestration you don't need. Complexity is a cost; pay it only when a simpler solution has actually fallen short.

---

## The five moving parts

### 1. A metric that matches the *real* goal

Before anything else, name the number that actually represents success — which is often **not** the obvious surface number. Choose the metric that reflects the outcome you care about, then let it drive both the definition of "done" and the ordering of work. If the metric is wrong, the loop will efficiently produce the wrong thing.

### 2. An orchestrator that judges but never implements

One agent owns the decisions: what to work on next, how to classify it, whether worker output meets the bar, and whether the loop is finished. It does not write the fix, run the measurement, or watch the long-running job. Keeping its hands clean keeps its context uncluttered and its judgment stable across cycles.

### 3. A cast priced to the job

Delegate by cost-to-capability fit, not prestige. Most of the labor in a loop is *cheap* labor. Typical archetypes:

| Archetype | What it does | Cost profile |
| --- | --- | --- |
| **Orchestrator / judge** | Picks targets, classifies, judges output, decides done | Strong reasoning |
| **Mechanical worker** | The bulk of the routine implementation | Cheap, competent |
| **Reviewer** | Adversarial critique of every change; root-cause when cause is unclear | Mid |
| **Escalation / taste** | The changes that need judgment or that the mechanical worker can't clear | Expensive, used sparingly |
| **Watcher** | Polling, downloading, status-checking — high volume, low value | Cheapest |
| **Tool gateway** | Identity/permission gate to reach systems others can't | Whatever the gate requires |
| **Human** | Consequential decisions; the final irreversible commit | — |

The two failure modes to avoid: spending an expensive reasoning model on watching (waste), and spending a cheap model on taste (failure).

### 4. Independent gates before any commit

Nothing merges until it clears **more than one** independent check, where each check catches a *different* class of problem. A useful minimum:

- **Verification** — prove the change does what it claims, against a realistic target.
- **Adversarial review** — a reviewer that actively tries to break it, separate from the author.
- **Automated bar** — an objective score or check the change must pass.

Independence is the point. More rounds of the *same* check is not the same as one round of a *different* check. Gates that look differently catch different things.

### 5. A human at the consequential edges

The loop runs itself but stops itself for anything it shouldn't decide alone: irreversible commits, behavior changes beyond its remit, structural migrations, and closure. Autonomy inside the guardrails; a human at the guardrails.

---

## The canonical loop

```mermaid
flowchart TD
    S0[Step 0: does the instrument exist?<br/>Build measurement before measuring] -->|no| B0[Build it as the first unit of work,<br/>through the same gates as any change]
    B0 --> P
    S0 -->|yes| P
    P[PICK — rank open items by the metric;<br/>take the highest-value target] --> C{CLASSIFY — why does it fail?}
    C -->|unclear| I[Investigate root cause] --> C
    C -->|blocked by external cause| Q[CONTAIN — quarantine with a<br/>tracked, tagged marker; file the blocker]
    C -->|fixable now| F[FIX — the right worker<br/>implements on an isolated branch]
    Q --> V
    F --> V[VERIFY — prove it against a realistic<br/>target; re-classify on every change]
    V --> R1[REVIEW — adversarial critique]
    R1 --> J{Judge: meets the bar?}
    J -->|no| E[Revise or escalate, then re-verify] --> R1
    J -->|yes| G{Automated bar passed?}
    G -->|no| E
    G -->|yes| M[COMMIT — merge the isolated change<br/>into the integration branch]
    M --> RM[RE-MEASURE — fresh snapshot<br/>immediately after every commit]
    RM --> SN[SNAPSHOT — record numbers in one place,<br/>same fields, same order, every cycle]
    SN --> U[RECLAIM — any contained item whose<br/>blocker cleared? Re-enter it as a pick]
    U --> D{Done? Metric at target,<br/>excluding tracked debt}
    D -->|no| P
    D -->|yes| END[END — final human commit,<br/>closing measurement confirms the target]
```

The loop **re-ranks from every fresh snapshot**. That is what lets it chase a moving target instead of executing a stale plan: each commit changes the board, and the next pick is drawn from the new board.

---

## Two non-obvious principles

**Build the instrument first.** You cannot manage what you cannot measure, and the raw signal usually can't see the thing that matters — it buries the real target inside a mixed bucket. Building the measurement that separates signal from noise is not setup; it is the first unit of work, and it goes through the same gates as everything after it. Without it, neither the metric nor the ordering exists.

**The document is living, and its rules are earned.** Don't expect the loop to be correct on paper. Run it, let it draw blood, and write each scar back into the document as a rule tied to the specific failure that motivated it. Over time the document accumulates a changelog of hard-won rules. Two that recur across domains:

- *Classification is per-state, not per-label.* An item's category can change the instant its contents change; re-classify on every change and verify what the run actually targeted, not what the command said.
- *Read the note first.* A written procedure only helps if someone opens it. The cheapest improvement to any loop is to open the canonical document at the start.

---

## The one-paragraph version

Pick the metric that matches the real goal. Write the procedure down once as the canonical loop. Run it with an orchestrator that judges but never implements, a cast of workers priced to their tasks, and independent gates on every change. Build the measurement instrument before you measure. Keep a human on the consequential decisions. Treat the document as living, and turn every scar into a rule. That is loop engineering.
