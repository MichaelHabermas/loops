I'll sweep X for how people actually use "loop engineering" and "graph engineering" — posts, threads, and the accounts driving the terms — then turn that into a sourced report.A lot of the hits so far look like engagement-farm remixes. Next I’ll go after the original voices and earliest dated posts, not the viral recaps.High-signal names are showing up: Cherny, Steinberger, Ng, Osmani. Next I’ll fetch those original posts and the graph/context-graph thread, not the recap accounts.Thariq’s article and the context-graph paper look like the source texts. I’ll pull those next, plus LangGraph and the “just write a while loop” camp.# Loop engineering & graph engineering
## X discourse report for a conference talk (as of 2026-08-25)

**Scope.** Live X sweep, 2025–2026, plus a few official posts that X is citing. Primary sources first. Engagement-farm recaps called out.

**How to read this.** Two different conversations share the word “graph.” Loop engineering is mostly a *coding-agent* practice. Graph engineering splits into (a) **orchestration topology** (LangGraph / DAGs / workflows) and (b) **context graphs** (enterprise decision traces). Mixing those on one slide will confuse the room.

**Method caveat.** X in mid-2026 is flooded with cloned “Anthropic engineer just dropped…” videos that invent quotes, timestamps, and 90%/300-agent stats. Those are marked **UNVERIFIED**. If a quote is not from the named account or an official blog, do not put it on a slide.

---

## 1. What people mean by “loop engineering”

The term names a shift of *who* drives the next step.

**Prompt engineering:** you write the instruction.
**Loop engineering:** you design the machine that re-prompts, checks, and restarts until a stop condition.

Anthropic’s own definition, published after the X buzz got noisy ([@Delba / @Michael Segner, 2026-06-30](https://claude.com/blog/getting-started-with-loops)):

> “If you spend some time on X trying to pin down what a loop actually is, you'll come across multiple different answers. On the Claude Code team, we define **loops as agents repeating cycles of work until a stop condition is met**.”

They then split four kinds:

| Kind | Trigger | Stop | Primitive |
|---|---|---|---|
| Turn-based | your prompt | model thinks it’s done | ordinary chat / agentic loop |
| Goal-based | you, in real time | goal met **or** turn cap | `/goal` |
| Time-based | interval | you cancel, or the work completes | `/loop`, `/schedule` |
| Proactive | event or schedule, no human in the room | each task exits on its goal; the routine keeps running | compose the above |

The inner cycle they keep repeating (from the Claude Agent SDK writeup, cited across X): **gather context → take action → verify work → repeat.**

That is the product-shaped claim. The model is commodity. The loop is the artifact.

### 1.1 Seminal / high-signal posts

**The practice lands before the phrase.**

[@bcherny, 2026-03-07](https://x.com/bcherny/status/2030193932404150413) — ships `/loop` in Claude Code (12.7k likes, 2.1M views):

> “Released today: /loop. /loop is a powerful new way to schedule recurring tasks, for up to 3 days at a time.”
>
> Examples: “/loop babysit all my PRs. Auto-fix build issues…” and “/loop every morning use the Slack MCP to give me a summary…”

[@bcherny, 2026-03-30](https://x.com/bcherny/status/2038454341884154269) — `/loop` + `/schedule` as the two most powerful features:

> “I have a bunch of loops running locally: /loop 5m /babysit … /loop 30m /slack-feedback … /loop /post-merge-sweeper … /loop 1h /pr-pruner … Experiment with turning workflows into skills + loops. It's powerful.”

[@karpathy, 2026-03-11](https://x.com/karpathy/status/2031621392609980754) — the other polarity: models *stop*:

> “sadly the agents do not want to loop forever. My current solution is to set up ‘watcher’ scripts that get the tmux panes and look for e.g. ‘esc to interrupt’, and send keys to whip if not present.”

Same day: [@karpathy, 2026-03-11](https://x.com/karpathy/status/2031767720933634100) — “Expectation: the age of the IDE is over / Reality: we’re going to need a bigger IDE … the basic unit of interest is not one file but one agent.”

[@steipete, 2026-06-11](https://x.com/steipete/status/2064998499780084154) — the other origin Andrew Ng later names (6.2k likes):

> “Here's a simple loop: Tell codex to maintain your repos, wake up every 5 minutes and direct work to threads. That makes it easy to parallelize+steer work as needed.”

**The phrase “loop engineering” goes public.**

[Addy Osmani, 2026-06-07](https://addyosmani.com/blog/loop-engineering/) — earliest dated essay I found that *names* the practice:

> “Loop engineering is replacing yourself as the person who prompts the agent. You design the system that does it instead.”

Pieces he lists: scheduled automations, worktrees, skills, verification, persistence. That five-piece list is what later X recaps clone (often without citing him).

[@akshay_pachaar, 2026-06-24](https://x.com/akshay_pachaar/status/2069769689560187027) — 2.6k likes, 451k views. The post that turns Cherny/Karpathy into a meme diagram. Quotes Karpathy (“Remove yourself as the bottleneck…”) then:

> “in a hand-run session you do two things. you decide what the agent runs next, and you check its output before the next step. both are manual, and both are the ceiling… loop engineering moves both steps into the system.”

Operating structure in that post: **trigger → maker loop → separate checker → state on disk.** Exit condition set *before* the run. “the model is becoming a commodity. the loop around it is where the real engineering lives now.”

[@AndrewYNg, 2026-06-30](https://x.com/AndrewYNg/status/2071988145667928442) — 8.5k likes. The academic/product stamp:

> “‘Loop engineering’ is a hot buzzphrase after mentions of it by Boris Cherny (Claude Code’s creator) and Peter Steinberger (OpenClaw's creator) went viral on social media.”

Ng’s three nested loops for 0-to-1 products:

1. **Agentic coding loop** (minutes): agent writes, tests, iterates until spec/evals pass.
2. **Developer feedback loop** (tens of minutes–hours): you steer features/UI, not QA.
3. **External feedback loop** (hours–weeks): friends, alpha, A/B.

His load-bearing claim: humans still have a **context advantage**, not “taste.” So long as that gap exists, HITL is required.

[@swyx, 2026-06-12](https://x.com/swyx/status/2065307558198567206) — “Loopcraft” / the Salty Lesson:

> “One might argue the entire game of the next century is to be able to stack loops as effectively as possible… it will probably be more valuable to know how to go **UP** a loop as models improve (for leverage).”

[@latentspacepod, 2026-06-12](https://x.com/latentspacepod/status/2065307204836905461) (quoted there): Sutton has the Bitter Lesson for models; agents get the **Salty Lesson**: don’t fix things yourself; build systems that scale with more agents (goals + orchestration).

[@helloiamleonie / Liquid AI, 2026-08-18](https://x.com/helloiamleonie/status/2089790080428724654) — production writeup: [Designing Loops for Production-Grade Work](https://www.liquid.ai/blog/agent-loops). Zero-shot toy trainer in 30 minutes; production data needed the loop. Operator never read the code. Verification was *external* (`tiktoken` + Hugging Face tokenizers the agent could not edit). Closing line of the blog: “Every line of it was written by an agent, and none of it has been read by us.”

[@aiDotEngineer, 2026-07-25](https://x.com/aiDotEngineer/status/2081120900821500088) — [@0xblacklight](https://x.com/0xblacklight) talk *Loop Engineering from First Principles*. Control theory, not bash `while`: setpoint, sensor, error, controller, actuator. Talk: https://www.youtube.com/watch?v=xIt_mTQp6mY

[@simonw, 2026-07-23](https://x.com/simonw/status/2080221430462259583) — the skeptic’s useful sentence:

> “I didn't think the basic agent loop we've all been exploring since the ‘ReAct’ paper in 2022 was what people meant when they got excited about ‘loops’ but now I'm getting suspicious that it might be one of the current meanings.”

[@trq212, 2026-07-23](https://x.com/trq212/status/2080106290072920466) — Anthropic Claude Code, splitting the word:

> “I think people mean different things when they say loops, the ralph loop is too narrow and I agree is on its way out. But loops that do things on a schedule or in response to something are big, eg Claude Tag is mostly loops.”

### 1.2 Older substrate (not yet called “loop engineering”)

These are the ideas the 2026 phrase sits on. They are **not** the same as the 2026 product term.

- **ReAct (2022):** think → act → observe. Simon is right that this *is* a loop.
- **Anthropic, “Building effective agents,” 2024-12-19** — [anthropic.com/research/building-effective-agents](https://www.anthropic.com/research/building-effective-agents): “They are typically just LLMs using tools based on environmental feedback in a loop.” Workflows (you draw the path) vs agents (the model directs the path). Evaluator–optimizer as an explicit two-model loop. **Do the simplest thing that works.**
- **Anthropic, “Effective harnesses for long-running agents,” 2025-11-26** — initializer agent + coding agent; `claude-progress.txt` + git as the bridge across context windows. Incremental progress, one feature at a time.
- **Ralph / Ralph Wiggum loop** (community, 2025–26): bash `while true`, feed errors back, walk away. Still cited; Thariq says it is “too narrow” and fading ([2026-07-23](https://x.com/trq212/status/2080106290072920466)). [@emerginghope_, 2026-08-21](https://x.com/emerginghope_/status/2090796313197633805): “the Ralph Wiggum loop going viral is the funniest and most honest thing… Persistence beat cleverness, again.” Then the upgrade: “Ralph with a diary.”

### 1.3 What the viral recaps added (treat as folklore unless sourced)

A huge cluster of posts from June–August 2026 recites the same five moves — **Discovery / Handoff (worktrees) / Verification / Persistence / Scheduling** — and attributes them to “an 11-page PDF by a senior Anthropic engineer.” Examples: [@DataChaz, 2026-06-26](https://x.com/DataChaz/status/2070415564510785812), [@h100envy, 2026-06-24](https://x.com/h100envy/status/2069864261203988901), [@KanikaBK, 2026-08-24](https://x.com/KanikaBK/status/2091760670857687080).

**UNVERIFIED:** I did not find that PDF, or an Anthropic author claiming those five headings. The *ideas* match Osmani (2026-06-07), Cherny’s `/loop` examples, and the Agent SDK gather→act→verify cycle. The “11-page PDF” packaging looks like content-mill canonization.

Same cluster invents workshop quotes: “30%+ of our code is already written by loops,” “90% of engineers… heading to 100%,” “300+ self-improving agents.” **UNVERIFIED.** Do not put those numbers on a slide.

---

## 2. What people mean by “graph engineering”

Three overlapping uses. Separate them on the slide.

### A. Orchestration graphs (DAGs / state machines of agents)

This is the LangGraph lineage, relabeled in 2026 as “graph engineering.”

[@hwchase17, 2026-07-20](https://x.com/hwchase17/status/2079219804951683380) — the most honest high-signal line in this whole category:

> “So i didn’t really know what graph engineering is, and i still don’t really… but it’s basically just langgraph?”

He is quoting [@shannholmberg, 2026-07-20](https://x.com/shannholmberg/status/2079096565344739643), whose marketing-edition distinction is actually useful:

> “both are ways to run an agent, the difference is who decides the path, the agent or you.”
>
> A **loop**: you set the goal and the bar; the agent owns the path.
>
> A **graph**: you draw the steps and routes ahead of time. “a graph is a map of loops and checkpoints.”

When a graph earns the extra setup (same post): validation gates the work cannot skip; a fixed set of routes; a clear failure point (“you see the exact step something broke on”). Loops for one-off unknown paths. Graphs for weekly pipelines.

That is the same split Anthropic drew in Dec 2024 as **workflows vs agents**. 2026 just renamed the workflow side “graph engineering.”

[@elune0x, 2026-07-30](https://x.com/elune0x/status/2082856278724874427) — clean three-layer taxonomy (219 likes). Treat as a *practitioner mnemonic*, not an Anthropic doc:

| Layer | Question | Failure mode |
|---|---|---|
| **Loop engineering** | should this run repeat? | run never stops |
| **Graph engineering** | where should it go next? | wrong step |
| **Harness engineering** | what is it allowed to touch? | wrong action |

> “the loop decides if the run continues / the graph decides where it continues / the harness decides what continuing can change / the model only proposes the next move”

[@LangChain, 2025-07-06](https://x.com/LangChain/status/1941889880256106978) — “Context Engineering Guide”; LangGraph as “precise control over LLM execution and context.” This is the 2025 product language that 2026 “graph engineering” is standing on.

[@omarsar0, 2025-05-30](https://x.com/omarsar0/status/1928492639906607297) — “Building Production-Grade Conversational Agents with Workflow Graphs / Uses DAG to design robust and complex agentic systems.”

[@SuhaSelcuk, 2026-08-21](https://x.com/SuhaSelcuk/status/2090914716298125321):

> “Prompt Engineering → Context Engineering → and now the hottest job is → Graph Engineering… Why should a complex problem be treated as one conversation with one agent? … A graph of agents becomes a graph of smaller intelligent systems.”

[@hwchase17, 2026-08-13](https://x.com/hwchase17/status/2087950696457162837) — Sequoia talk, three parts of an agent: **harness, model, context.** “owning your intelligence means… open agent system (harness) + compounding loop (evals) + governed runtime.” Cognitive architectures still needed *sometimes*; default is the loop with middleware.

### B. Context graphs (enterprise decision traces)

This is a *different* object. Not a DAG of agents. A system of record for **why a decision was allowed**.

Canonical source: [@JayaGup10, 2025-12-23](https://x.com/JayaGup10/status/2003525933534179480) (7.6k likes, 5.3M views), with [@ashugarg](https://x.com/ashugarg). Official essay: [AI’s trillion-dollar opportunity: Context graphs](https://foundationcapital.com) (Foundation Capital; published 2025-12-22).

Core claim:

> “Rules tell an agent what should happen in general… Decision traces capture what happened in this specific case… We call the accumulated structure formed by those traces a **context graph**: not ‘the model’s chain-of-thought,’ but a living record of decision traces stitched across entities and time so precedent becomes searchable.”

What systems of record miss: exception logic in people’s heads, precedent, cross-system synthesis, approvals that happened on Zoom/Slack. Agents sitting in the *execution path* can persist those traces at commit time. Incumbents (CRM current-state, warehouse after-the-fact ETL) structurally cannot.

Follow-ups that keep the term honest:

- [@akoratana, 2025-12-31](https://x.com/akoratana/status/2006177902333714939) (quoted by Gupta): “context graphs aren't a graph database or structured memory… I'm seeing teams reach for familiar tools (Neo4j, vector stores, knowledge graphs) and wonder why their agents aren't getting smarter. The primitives are wrong.”
- [@JayaGup10, 2026-03-10](https://x.com/JayaGup10/status/2031425251733856702): “Can’t think of an AI startup I’ve spoken to in the past 3 months that hasn’t had context graph and decision traces in their pitch.”
- [@TheYotg, 2026-08-25](https://x.com/TheYotg/status/2092199339292504345) — useful three-role split: **knowledge graph** (governed meaning) / **memory graph** (retained experience) / **context graph** (task-time projection, usually temporary). “Three roles in one architecture do not require three graph platforms.”
- [@parcadei, 2026-08-25](https://x.com/parcadei/status/2092254264827752510), quoting [@garrytan](https://x.com/garrytan): “we're back in context graphs discourse in just 8 months already” — warning not to collapse systems of record into the agent harness.

### C. Knowledge graphs as agent memory (GraphRAG / entity graphs)

Third, older, still live: extract triples, resolve entities, query a subgraph, write facts back. Example of the 2026 packaging: [@0xMorlex, 2026-07-27](https://x.com/0xMorlex/status/2081711765763588237) — “Extract → Resolve → Assemble → Query → Repeat.” Attributes this to “a senior Anthropic engineer.” **UNVERIFIED as an Anthropic playbook.** The pattern itself is GraphRAG-era (2024–25).

### Viral “graph engineering” to ignore

Late-August 2026 X is full of “Jensen Huang: nobody is just writing prompts / the new job is building agent graphs” and “Anthropic: 85% of engineers running hundreds of agents / the key is graph engineering.” Examples: [@kaorixbt, 2026-08-25](https://x.com/kaorixbt/status/2092273699818701122), [@polydao, 2026-08-25](https://x.com/polydao/status/2092262723480686688), [@NicoLoter, 2026-08-25](https://x.com/NicoLoter/status/2092231961779597545).

**UNVERIFIED.** I did not find those quotes on [@nvidia](https://x.com/nvidia), [@JensenHuang](https://x.com/nvidia), or [@bcherny](https://x.com/bcherny) / [@trq212](https://x.com/trq212). Harrison Chase’s “it’s basically just langgraph?” is the adult version of the same idea.

---

## 3. Key voices (8, not 10 — the rest is echo)

| Account | Role | Core claim (as they actually posted it) |
|---|---|---|
| **[@bcherny](https://x.com/bcherny)** | Claude Code | Recurring `/loop` + `/schedule` turns workflows into unattended skills. The agent finds work (CI, review, Slack) on a timer. [2026-03-07](https://x.com/bcherny/status/2030193932404150413), [2026-03-30](https://x.com/bcherny/status/2038454341884154269). Also: runaway loops are a real cost failure mode ([2026-08-19](https://x.com/bcherny/status/2089924701691015577)). |
| **[@karpathy](https://x.com/karpathy)** | Independent | Agents *are* the new process; they still refuse to loop forever; you need a command center / watcher; “LLM = CPU … Agent = operating system kernel” ([2026-03-31](https://x.com/karpathy/status/2039054981719089202)). Autoresearch: one file, one metric, a time box — later nicknamed “the Karpathy Loop” in secondary press (**nickname is secondary**, not his). |
| **[@steipete](https://x.com/steipete)** | OpenClaw / Codex | A simple 5-minute wake-up loop + orchestrator skill is enough to parallelize. Gaslight-the-reviewer: “tell it there is a bug and it will LOOP AND LOOP and will find issues” ([2026-05-30](https://x.com/steipete/status/2060672154727825718)). |
| **[@AndrewYNg](https://x.com/AndrewYNg)** | Coursera / Landing AI | Names the buzzphrase, then puts three nested loops around product-building. Humans stay in because of context advantage, not taste. [2026-06-30](https://x.com/AndrewYNg/status/2071988145667928442). |
| **[@swyx](https://x.com/swyx)** | Latent Space / AI Engineer | Stack loops. Go *up* a loop as models improve. Still using `/loop` and `/goal` in Aug 2026 when “AI leaders” have dropped them ([2026-08-01](https://x.com/swyx/status/2083439562437673053)): “the right mix of steerability and autonomy” and “loop that generates loops.” Satya on “loops as IP” ([2026-06-14](https://x.com/swyx/status/2066235625695850526)). |
| **[@trq212](https://x.com/trq212)** | Claude Code | Harness/action-space designer, not slogan-maker. Tools must match model skill; progressive disclosure; revisit tools as models improve ([2026-02-27](https://x.com/trq212/status/2027463795355095314), 4.0M views). Distinguishes scheduled/event loops from Ralph. |
| **[@hwchase17](https://x.com/hwchase17)** | LangChain | Graph ≈ LangGraph. Agent = harness + model + context. Close the *eval* loop (traces → evals → fixes), not just the task loop. [2026-07-20](https://x.com/hwchase17/status/2079219804951683380), [2026-08-13](https://x.com/hwchase17/status/2087950696457162837). |
| **[@JayaGup10](https://x.com/JayaGup10) + [@ashugarg](https://x.com/ashugarg)** | Foundation Capital | Context graph = searchable decision traces. Next SoR is for *decisions*, not objects. [2025-12-23](https://x.com/JayaGup10/status/2003525933534179480). |

**Honorable, not quite “shaping the term”:**

- **[@HamelHusain](https://x.com/HamelHusain)** — evals as the real loop. “Too much loop engineering for you sir” ([2026-07-25](https://x.com/HamelHusain/status/2081006417981693994)). Error-discovery from traces ([2026-08-17](https://x.com/HamelHusain/status/2089438973714440196)).
- **[@0xblacklight](https://x.com/0xblacklight) / HumanLayer** — control-theory loops; small reviewable PRs; one-open-PR flow control. Talk via [@aiDotEngineer, 2026-07-25](https://x.com/aiDotEngineer/status/2081120900821500088).
- **[@dexhorthy](https://x.com/dexhorthy)** — software-factory / harness. “Wanted a harness built on control loops instead of imperative loops” ([2026-07-26](https://x.com/dexhorthy/status/2081226818548650030)). Co-hosted the Jerry Liu dinner on loop engineering ([@jerryjliu0, 2026-07-30](https://x.com/jerryjliu0/status/2082673383255216356)).
- **[@simonw](https://x.com/simonw)** — definition hygiene. Agent = tools in a loop since ReAct. Designing the loop is permissions/staging, not prompting ([2025-10-01](https://x.com/simonw/status/1973321451685159028)).
- **[@helloiamleonie](https://x.com/helloiamleonie) / Liquid AI** — production loop with *external* verification and unread code.
- **Satya Nadella** (via [@swyx, 2026-06-14](https://x.com/swyx/status/2066235625695850526)): “the real opportunity is not in picking the best model but instead in building a learning loop on top of models where human capital and token capital compound.” **Quote is Satya’s; I did not independently fetch the source article.** Mark as **second-hand** if you use it.

Karpathy and swyx are in this list because people *expect* them. Karpathy did **not** coin “loop engineering.” He supplied the OS metaphor, the “agents won’t loop forever” problem, and the autoresearch pattern. swyx coined **Loopcraft** / Salty Lesson, not the engineering term.

---

## 4. Points of disagreement

### Loops vs graphs vs pipelines

| Camp | Claim | Who |
|---|---|---|
| **Just a while loop** | Agents are LLMs + tools + env feedback. Frameworks are usually premature. | Anthropic *Building effective agents* (2024-12-19); Simon Willison (ReAct, 2022→2026); Ralph-loop people |
| **Scheduled loops are the new unit** | The interesting loop is not ReAct; it is `/loop` / cron / event that runs without you. | Cherny, Steinberger, Anthropic *Getting started with loops* (2026-06-30), Thariq (scheduled ≠ Ralph) |
| **Graphs are maps of loops** | Draw the routes for recurring work; leave the path inside a node to the agent. | Shann Holmberg, LangGraph, elune’s three-layer split |
| **“Graph engineering” is a rename** | “it’s basically just langgraph” | Harrison Chase, 2026-07-20 |
| **Context graphs are not orchestration graphs** | Decision traces ≠ DAG of agents ≠ Neo4j | Gupta/Garg, Koratana, Year of the Graph |

[@jerryjliu0, 2026-07-30](https://x.com/jerryjliu0/status/2082673383255216356) dinner notes (with Dex Horthy): most of the group was **not** actively using `/loop`; long-running autonomy was “multi-agent handoffs, event triggers, or….just stacks of cron jobs.” That last clause is the whole fight: is this a new discipline, or cron with a smarter worker?

### “Just write a while loop” vs “the loop is the product”

Both can be true at different altitudes:

- **Inner loop (ReAct):** still a while loop. Anthropic said so in 2024. Simon still thinks that’s what a lot of 2026 excitement *is*.
- **Outer loop (2026):** trigger, isolation, verifier, disk state, budget, schedule. That is software. Osmani/Akshay/Ng are talking about this layer.

If your slide collapses them, you will get the “this is just DSA with extra words” heckle — already happening: [@RachitG13035994, 2026-08-20](https://x.com/RachitG13035994/status/2090405085839081641): “Loop engineering and graph engineering are just vibe coders discovering Data Structures and Algorithms from first principles.”

### Workflow vs agent (the 2024 fight, still live)

Anthropic 2024: use a **workflow** (predefined path) until the task *earns* an agent. 2026 graph-engineering talk is the same advice in new clothes. Chase: cognitive architectures “when you still need them”; otherwise customize the core loop with middleware.

Cost argument, circulating but **UNVERIFIED as Anthropic data**: [@Blum_OG, 2026-08-18](https://x.com/Blum_OG/status/2089815348434665642) “solo: 20 min, $9 / full setup: 6 hours, $200 — start with a simple agent loop, add a graph when you need human approval, pause/resume, checkpoint recovery, routing rules in code.” Use the *decision rule*, not the numbers, unless you can source the experiment.

### Ralph vs scheduled loops

Thariq: Ralph is too narrow and on the way out; scheduled/event loops are the real thing. Blacklight: Ralph is a sharp tool when you’re solo and off critical systems; blind loops produce PRs nobody reviews. Karpathy: he *dislikes* headless Ralph-style sessions; he wants to see and supervise ([2026-03-11](https://x.com/karpathy/status/2031626487401771219)).

### Who reviews the code?

Jerry Liu dinner: “Almost everyone believes that no one will be reviewing code in 1–2 years.” Liquid AI actually shipped unread agent code, but only because **third-party libraries** were the judge. Blacklight / Dex: production with SLAs still wants small PRs a human can review. Ng: developer loop moves *up* from QA to product, not out of the building.

### Maker grading itself

Near-consensus, including the spam: **never let the same agent hold pen and red pen.** High-signal versions:

- Akshay: “a model grading its own work justifies what it already did”
- Anthropic official: “Use a second agent for code reviews: A reviewer with fresh context is less biased”
- Liquid AI: agent’s own unit tests were a false green; toy data hid production failure
- [@buildwithgagan, 2026-08-25](https://x.com/buildwithgagan/status/2092049543080657270): “letting the same agent hold both the pen and the red pen… We solved this by treating transport (the loop) strictly as an unopinionated conveyor belt, while judgment lives in isolated reviewer agents”

### Term inflation / “engineering” as a suffix

X itself is tired of the sequence prompt → context → harness → loop → graph. [@junisbuilding, 2026-08-25](https://x.com/junisbuilding/status/2092112155319664958): “We've seen prompt/loop engineering come and go… orchestration layer absorbed into plain-text LLM instruction.” [_cmd8, 2026-08-18](https://x.com/_cmd8/status/2089562055552729350) jokes the next one is “invariant engineering.” Hamel’s “too much loop engineering for you sir” is the same eye-roll from the evals camp.

### Context graph vs Palantir / knowledge graph

After Gupta’s post, F500 CIOs mapped it onto Palantir ([@JayaGup10, 2026-01-14](https://x.com/JayaGup10/status/2011480884461949115)). Koratana and Ishan Chhabra both had to say: **this is not Neo4j.** If you put “graph engineering” on a slide next to “context graphs,” someone will hear “buy a graph database.”

---

## 5. Concrete practices people actually cite

Only practices with a primary receipt. Folklore five-moves listed after, as folklore.

**Verification gates (strongest consensus)**

- Put verification *inside* the loop, not after it. Anthropic Agent SDK: gather → act → **verify** → repeat.
- Prefer **deterministic / third-party** checks the agent cannot edit: tests, linters, Lighthouse, `tiktoken`, browser screenshot, CI. Anthropic: “The more quantitative the checks are, the easier it is for Claude to self-verify.” Liquid AI: interoperability with libraries the agent didn’t write.
- `/goal get the homepage Lighthouse score to 90 or above, stop after 5 tries` — official example, 2026-06-30.
- Encode the human review as a skill (`SKILL.md` that says “never report a UI change complete based on a successful edit alone”).
- Lada Kesseler’s “centrifuge” (via [@ainativedev, 2026-08-25](https://x.com/ainativedev/status/2092236017197547575)): one step at a time, write result to a file, read the file back, judge it. She trusts AI-written tests *less* than AI-written code.

**Judge / orchestrator separation**

- Separate maker and checker, different context windows. Official Anthropic: second agent for code review.
- Blacklight: sensor can be fully deterministic (ast-grep), out of band from ESLint that agents disable with comments.
- Dynamic workflows example from Anthropic: “explore three solutions in parallel worktrees and have a judge adversarially review them.”

**Re-measurement / evals as the outer loop**

- Hamel: cluster traces → annotation app → failure modes. Don’t start from generic metrics.
- Chase: “lots of observability & evals platforms / not a lot of platforms that help close the loop and have an agent that suggests fixes, adds evals itself” ([2026-08-20](https://x.com/hwchase17/status/2090233856192569500)).
- Akshay: checker only catches in-run failures; harness drift needs traces turned into regression tests (he plugs Opik — that’s a product, not a principle).
- Liquid AI: iterate against **production data at scale**; toy tests were a false green.

**Greedy / incremental ordering**

- Blacklight: pick the *smallest* violation; one iteration per GitHub Actions run; at most one open PR per loop (flow control so work doesn’t pile up). Then batch once the controller is tuned.
- Anthropic long-running harness (2025-11): one feature per session; leave artifacts for the next window.
- Dex: break 20k-line agent dumps into 3–9 stacked PRs, then polish 1–3k at a time ([2026-08-25](https://x.com/dexhorthy/status/2092244659057909765)).

**Isolation / quarantine**

- Worktrees so parallel agents don’t collide — Cherny, Osmani, Anthropic dynamic-workflows docs.
- Simon: the real loop-design work is “an API key that lets them try things out in a staging environment but not in production” ([2025-10-01](https://x.com/simonw/status/1973321451685159028)).
- elune: harness owns permissions, sandboxes, human gates.

**State on disk, not in the window**

- Anthropic 2025-11: `claude-progress.txt` + git history as the bridge across windows.
- Akshay: “state lives on disk, not in context… an MD file or a knowledge graph holds what’s done and what’s still open.”
- Thariq: Tasks (shared, with dependencies) replaced Todos that the model was getting stuck on ([2026-02-27](https://x.com/trq212/status/2027463795355095314)).
- Blacklight: feedback file in version control; `/iterate` comments on the PR write back into it.

**Stop conditions, budgets, no-progress detection**

- Set the exit *before* the run. Akshay: “all tests pass and lint is clean, stop after two passes.”
- Anthropic: turn caps on `/goal`; `/usage` to catch runaway loops (Cherny, Aug 2026: most overages are “extreme parallelism, or a runaway loop, or a very inefficient skill/plugin”).
- Karpathy: watcher that re-injects “you must continue” — an anti-stop, which is the dual of a stop condition.
- Pilot before spawning “hundreds of agents” (official Anthropic token-usage section).

**Snapshot / telemetry**

- Blacklight: enrich the control signal with telemetry so a migration also closes instrumentation gaps.
- Chase / Sequoia: traces → curation → experiments is the data flywheel; observability failures are usually *context*, not the model.
- Gupta: persist the decision trace at commit time, not via ETL after.

**Folklore five-moves** (Discovery, Handoff, Verification, Persistence, Scheduling) — useful as a teaching list; **do not attribute to an Anthropic PDF**. Closest authored versions: Osmani 2026-06-07 and Anthropic 2026-06-30 (turn / goal / time / proactive).

---

## 6. Timeline

| When | What | Evidence |
|---|---|---|
| **2022** | ReAct: think–act–observe loop | Simon [2026-07-23](https://x.com/simonw/status/2080221430462259583) pointing back |
| **early 2024** | LangGraph: graphs as agent runtime | product history; Chase still points here in 2026 |
| **2024-12-19** | Anthropic *Building effective agents*: while-loop agents, workflows vs agents, evaluator–optimizer | [anthropic.com](https://www.anthropic.com/research/building-effective-agents) |
| **2025 H1–H2** | “Context engineering” peak; GraphRAG; cognitive architectures | LangChain [2025-07-06](https://x.com/LangChain/status/1941889880256106978); Karpathy LLM↔OS |
| **2025-11-26** | Anthropic *Effective harnesses for long-running agents* | official blog |
| **2025-12-22/23** | **Context graph** coined / spikes. Gupta+Garg essay. 5.3M views on X | [2025-12-23](https://x.com/JayaGup10/status/2003525933534179480) |
| **2026-01** | Every AI startup pitch has “context graph”; Palantir mapping; “Mom and Dad: WTF IS A CONTEXT GRAPH” | Gupta [2026-01-06](https://x.com/JayaGup10/status/2008334135035580584) |
| **2026-02-27** | Thariq harness/action-space article, 4.0M views | [2026-02-27](https://x.com/trq212/status/2027463795355095314) |
| **2026-03-07** | **`/loop` ships** in Claude Code | [Cherny](https://x.com/bcherny/status/2030193932404150413) |
| **2026-03-11** | Karpathy: agents won’t loop forever; bigger IDE; watcher scripts | [2031621392609980754](https://x.com/karpathy/status/2031621392609980754) |
| **2026-03-17** | Secondary press names “the Karpathy Loop” (autoresearch) | Yahoo/New Stack — **not Karpathy’s coinage** |
| **2026-03-30** | Cherny `/loop` + `/schedule` mega-thread | [2038454341884154269](https://x.com/bcherny/status/2038454341884154269) |
| **2026-05-30** | Steinberger: gaslight Codex into looping on bugs | [2060672154727825718](https://x.com/steipete/status/2060672154727825718) |
| **2026-06-07** | Osmani names **Loop Engineering** | [addyosmani.com](https://addyosmani.com/blog/loop-engineering/) |
| **2026-06-11** | Steinberger “simple loop… wake up every 5 minutes” | [2064998499780084154](https://x.com/steipete/status/2064998499780084154) |
| **2026-06-12** | swyx Loopcraft / Salty Lesson | [2065307558198567206](https://x.com/swyx/status/2065307558198567206) |
| **2026-06-24–26** | First big X meme wave (“11-page PDF”) | Akshay, DataChaz, h100envy |
| **2026-06-30** | **Official Anthropic blog uses the phrase.** Ng’s Batch letter. Same day. | [claude.com/blog/getting-started-with-loops](https://claude.com/blog/getting-started-with-loops); [Ng](https://x.com/AndrewYNg/status/2071988145667928442) |
| **2026-07-20** | Chase: graph engineering ≈ LangGraph | [2079219804951683380](https://x.com/hwchase17/status/2079219804951683380) |
| **2026-07-23** | Simon: maybe they just mean ReAct; Thariq: Ralph too narrow | both linked above |
| **2026-07-25** | AI Engineer: *Loop Engineering from First Principles* (Blacklight) | [2081120900821500088](https://x.com/aiDotEngineer/status/2081120900821500088) |
| **2026-07-30** | elune loop/graph/harness split; Jerry Liu dinner | both linked above |
| **2026-08-18** | Liquid AI production loops blog | [helloiamleonie](https://x.com/helloiamleonie/status/2089790080428724654) |
| **2026-08-25** | Second meme wave: “graph engineering” workshops; arXiv *Loop Engineering: Building Blocks…* (`2608.21884`) and *LoopsBench* (`2608.00267`) show up in paper bots | [@ComputerPapers](https://x.com/ComputerPapers/status/2092238394814267818), [@ENM1989](https://x.com/ENM1989/status/2092270159851331638) |

**Spike shape.** “Context graph” spiked **Dec 2025–Jan 2026** off one VC essay. “Loop engineering” spiked **June 2026** off `/loop` going mainstream + Osmani + Ng, with a second, sloppier spike in **Aug 2026**. “Graph engineering” as a *phrase* is the sloppiest: it is mostly LangGraph 2024–25 practice, renamed in July–August 2026 by people who needed a sequel to “loop engineering.” Chase noticed.

---

## 7. What I could not verify

- Any Anthropic-authored PDF titled “Loop Engineering.” **UNVERIFIED.**
- Quotes of the form “at Anthropic, 30%/80%/85%/90% of engineers run N agents / write code with loops/graphs.” **UNVERIFIED.**
- Jensen Huang saying “the new job is building and running agent graphs.” **UNVERIFIED.**
- A Google “2-hour Context Graph engineering course” as described in Aug 2026 farm posts. **UNVERIFIED.**
- Karpathy personally using the phrase “loop engineering.” He talks about loops; the label is later.
- Exact first *tweet* of the two-word phrase “loop engineering.” Earliest *dated authored essay* I found is Osmani, 2026-06-07. Earlier X uses may exist; I did not exhaust 2025.

---

## Top 10 quotable moments (slide-ready)

1. **“Loops as agents repeating cycles of work until a stop condition is met.”**  
   Anthropic Claude Code team, 2026-06-30. [claude.com/blog/getting-started-with-loops](https://claude.com/blog/getting-started-with-loops)

2. **“Loop engineering is replacing yourself as the person who prompts the agent. You design the system that does it instead.”**  
   Addy Osmani, 2026-06-07. [addyosmani.com/blog/loop-engineering](https://addyosmani.com/blog/loop-engineering/)

3. **“the model is becoming a commodity. the loop around it is where the real engineering lives now.”**  
   [@akshay_pachaar, 2026-06-24](https://x.com/akshay_pachaar/status/2069769689560187027)

4. **“sadly the agents do not want to loop forever.”**  
   [@karpathy, 2026-03-11](https://x.com/karpathy/status/2031621392609980754)

5. **“Expectation: the age of the IDE is over / Reality: we’re going to need a bigger IDE … the basic unit of interest is not one file but one agent.”**  
   [@karpathy, 2026-03-11](https://x.com/karpathy/status/2031767720933634100)

6. **“LLM = CPU … Agent = operating system kernel”**  
   [@karpathy, 2026-03-31](https://x.com/karpathy/status/2039054981719089202)

7. **“the entire game of the next century is to be able to stack loops as effectively as possible … more valuable to know how to go UP a loop as models improve.”**  
   [@swyx, 2026-06-12](https://x.com/swyx/status/2065307558198567206)

8. **“So i didn’t really know what graph engineering is, and i still don’t really… but it’s basically just langgraph?”**  
   [@hwchase17, 2026-07-20](https://x.com/hwchase17/status/2079219804951683380)

9. **“the loop decides if the run continues / the graph decides where it continues / the harness decides what continuing can change / the model only proposes the next move.”**  
   [@elune0x, 2026-07-30](https://x.com/elune0x/status/2082856278724874427)

10. **Context graph, not chain-of-thought:** “a living record of decision traces stitched across entities and time so precedent becomes searchable… the real source of truth for autonomy – because it explains not just what happened, but why it was allowed to happen.”  
    [@JayaGup10, 2025-12-23](https://x.com/JayaGup10/status/2003525933534179480)

**Bonus, if you want a laugh that also teaches:**  
“the Ralph Wiggum loop going viral is the funniest and most honest thing to happen to agents: put Claude in a bash while-true, feed its errors back in, walk away. Dumb, relentless, effective.” — [@emerginghope_, 2026-08-21](https://x.com/emerginghope_/status/2090796313197633805)

**Bonus, if you want Ng’s product frame:**  
“Many people describe this human contribution as ‘taste,’ but I prefer to think of it as humans having a **context advantage**.” — [@AndrewYNg, 2026-06-30](https://x.com/AndrewYNg/status/2071988145667928442)

---

### One-slide synthesis (if you need it)

**2024:** an agent is a while loop with tools.  
**2025:** the hard part is context (and, for enterprises, the missing *decision* record).  
**2026:** the hard part is the *outer* loop — trigger, isolate, verify with something the agent cannot grade, persist to disk, stop on purpose — and, when the work repeats, drawing a graph of those loops so failure has a node, not a vibe.

Do not let the August clip farms merge “loop,” “LangGraph,” and “context graph” into one job title. They are three different objects.
