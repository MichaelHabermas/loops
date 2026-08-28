I'll treat this as sourced X research, not a recap: first I'll pull the live posts, threads, and diagram URLs for loop engineering, then the graph-of-loops material, then the visual candidates.Casting a wide net on X first: loop engineering, Ralph-style loops, graph-of-agents, and posts that actually include diagrams.Primary sources next: Huntley, Osmani, Cherny, Karpathy, LangGraph. The viral recaps are useful as discourse, not as origin.The evolution is already in the sources: loops as the simple graph. Fetching the original essays and diagram posts next.I have the primary sources. The viral "11-page Anthropic PDF" cluster is a remix of Osmani plus Cherny, not an official paper. Writing the talk-ready report from the receipts.# Loop engineering, then graph engineering

Talk framing: a loop is one agent cycling until a stop. A graph is a map of those loops: split, fan out, merge, gate, retry only the unit that failed. LangChain's own line is the hinge. "Loop engineering isn't an alternative to graphs, so much as a simple version of them." David Khourshid: "loops are graphs: directed, cyclic ones."

Source hygiene. Prefer Huntley, Osmani, Cherny, Karpathy, Anthropic, LangChain, Arize, Khourshid. Treat the "11-page Anthropic PDF" cluster (Kanika, leanxbt, h100envy) as a remix of Osmani's five pieces plus Cherny's quote. I found no official Anthropic PDF with that title. Skip the "Stanford 9,842 tasks / 38.6%" post. Looks fabricated.

---

## 1. Loops

### 1.1 The problem it solves

**You are the bottleneck.** Karpathy, No Priors podcast, quoted on X 2026-03-23:

> "You cannot be there to prompt the next thing. You need to take yourself outside the loop. [...] I put in very few tokens just once in a while, and a huge amount of stuff happens on my behalf."

[@rohanpaul_ai, 2026-03-23](https://x.com/rohanpaul_ai/status/2036106541049545083)

**You are the outer loop.** Daily Dose of Data Science, 2026-08-08:

> "In the most common setup, you are the loop around the loop. You write a prompt. Read the turns the agent runs. Write the next prompt. And repeat, catching failures as it runs."

Failing-test example from the same post: paste the error, read the fix, run tests, paste the next failure. Every turn goes through you. [@DailyDoseOfDS_, 2026-08-08](https://x.com/DailyDoseOfDS_/status/2086022123815149692)

**Prompting is the old job.** Steinberger, 2026-06-07:

> "You shouldn't be prompting coding agents anymore. You should be designing loops that prompt your agents."

[~20k likes. @steipete, 2026-06-07](https://x.com/steipete/status/2063697162748260627)

Cherny, quoted in Osmani (2026-06-07) and Tessl:

> "I don't prompt Claude anymore. I have loops that are running. They're the ones prompting Claude and figuring out what to do. My job is to write loops."

Osmani source: [addyosmani.com/blog/loop-engineering](https://addyosmani.com/blog/loop-engineering/). Cherny's own X receipts are the `/loop` examples below, not this exact sentence.

**Context rot.** Huntley, 2025-07-14: one long session fills the window, quality drops. Ralph's "waste" is the point. Fresh context every pass. Progress lives in files and git, never in conversation. [ghuntley.com/ralph](https://ghuntley.com/ralph/)

**Agents will stop, or they won't stop.** Karpathy, 2026-03-11:

> "sadly the agents do not want to loop forever. My current solution is to set up 'watcher' scripts that get the tmux panes and look for e.g. 'esc to interrupt', and send keys to whip if not present."

[@karpathy, 2026-03-11](https://x.com/karpathy/status/2031621392609980754)

Cherny, 2026-08-20, on surprise usage:

> "Most often it is extreme parallelism, or a runaway loop, or a very inefficient skill/plugin"

[@bcherny, 2026-08-20](https://x.com/bcherny/status/2090490321893499335)

Osmani's definition, 2026-06-07:

> "Loop engineering is replacing yourself as the person who prompts the agent. You design the system that does it instead."

### 1.2 What it is / how it works

**Canonical one-liner.** Huntley, 2025-07-14:

```
while :; do cat PROMPT.md | claude-code ; done
```

> "That's the beauty of Ralph - the technique is deterministically bad in an undeterministic world."

[ghuntley.com/ralph](https://ghuntley.com/ralph/)

Same idea in four words from Huntley, 2026-08-24: "agents are just memory and a loop." [@GeoffreyHuntley, 2026-08-24](https://x.com/GeoffreyHuntley/status/2091868995502973190)

**Inner vs outer.** ReAct already solved the inner loop (model → tools → observe → repeat). Loop engineering is the loop *around* that loop: trigger, fresh context, verification the maker cannot grade, state on disk, stop condition set before the run. [@DailyDoseOfDS_, 2026-08-08](https://x.com/DailyDoseOfDS_/status/2086022123815149692); [LangChain, "The Art of Loop Engineering", 2026-06-16](https://www.langchain.com/blog/the-art-of-loop-engineering)

**Four named loops, not one word.** Arize (Dhinakaran + Voss, Jul 2026), mapping AIEWF discourse:

| Loop | Iterates | Closes on | Timescale | Example |
|---|---|---|---|---|
| Execution | steps in one task | tool/env feedback | minutes | any agent session |
| Task | one artifact vs one spec | tests + spec | hours | Ralph |
| Product | a codebase + backlog | issues, logs, review | continuous | Warp Oz, Factory |
| System | the factory itself | evals, judges | days–weeks | Karpathy autoresearch |

[arize.com/blog/what-is-a-loop-in-ai-engineering-anyway](https://arize.com/blog/what-is-a-loop-in-ai-engineering-anyway/)

LangChain's stack is the same idea with product names: (1) agent loop, (2) verification loop, (3) event-driven loop, (4) hill-climbing loop that rewrites the harness from traces. [langchain.com/blog/the-art-of-loop-engineering](https://www.langchain.com/blog/the-art-of-loop-engineering)

**Osmani's five pieces + memory** (2026-06-07):

1. Automations (schedule / discovery)
2. Worktrees (parallel isolation)
3. Skills (project knowledge that survives a session)
4. Plugins / connectors (PRs, tickets, Slack)
5. Sub-agents (maker ≠ checker)
6. State on disk (markdown, Linear, git)

[addyosmani.com/blog/loop-engineering](https://addyosmani.com/blog/loop-engineering/)

**Stop condition lives outside the model.** Osmani on `/goal`: "after every turn a separate small model checks whether you are done, so the agent that wrote the code isnt the one grading it." Example: "all tests in test/auth pass and lint is clean."

Akshay, 2026-06-24: "the exit has to be set before the loop runs, not while it's running. [...] a clean exit reads like 'all tests pass and lint is clean, stop after two passes.'" [@akshay_pachaar, 2026-06-24](https://x.com/akshay_pachaar/status/2069769689560187027)

**Huntley's operating rules.** One item per loop. Re-feed the spec every pass. Watch the loop, then put a "sign" in the playground so the next Ralph doesn't jump off the slide. Backpressure is tests, types, scanners, not vibes. [ghuntley.com/ralph](https://ghuntley.com/ralph/)

### 1.3 When to use it

Concrete runs people actually run:

**Babysit PRs.** Cherny, 2026-03-30:

> "/loop 5m /babysit, to auto-address code review, auto-rebase, and shepherd my PRs to production"

[@bcherny, 2026-03-30](https://x.com/bcherny/status/2038454341884154269)

**Morning Slack / issue intake.** Same post: `/loop 30m /slack-feedback` to open PRs from Slack every 30 minutes.

**Post-merge sweeper.** `/loop /post-merge-sweeper` for review comments he missed.

**PR hygiene.** `/loop 1h /pr-pruner` to close stale PRs.

**Stale worktrees.** Cherny, 2026-08-11: "I use a loop to clean up stale worktrees." [@bcherny, 2026-08-11](https://x.com/bcherny/status/2087024157196489117)

**CI failure until green.** Daily Dose: trigger on schedule, read the failure, draft a fix on a branch, run tests, feed the failure back, until pass or turn cap. Separate reviewer opens the PR or flags a human. [@DailyDoseOfDS_, 2026-08-08](https://x.com/DailyDoseOfDS_/status/2086022123815149692)

**Greenfield overnight.** Huntley: Ralph building the CURSED language AFK. YC hackathon field report he cites: "We Put a Coding Agent in a While Loop and It Shipped 6 Repos Overnight." [ghuntley.com/ralph](https://ghuntley.com/ralph/)

**$50k contract for $297.** Huntley, 2025-07-11, iMessage screenshot: MVP, tested, reviewed, Amp. [@GeoffreyHuntley, 2025-07-11](https://x.com/GeoffreyHuntley/status/1943528204393955634)

**Docs agent from Slack.** LangChain: `#docs-plz` channel fires the docs writer; grader checks links, CI, scoped diff. [The Art of Loop Engineering](https://www.langchain.com/blog/the-art-of-loop-engineering)

**Codex automations (Osmani).** Daily issue triage, CI failure summaries, commit briefings, hunting last week's bugs. [Osmani](https://addyosmani.com/blog/loop-engineering/)

**Self-verification so you can walk away.** Cherny quoting Delba Oliveira, 2026-06-09: "self-verification is a key ingredient that enables the model to run for much longer [...] so you can do more without having to constantly check in." [@bcherny, 2026-06-09](https://x.com/bcherny/status/2064426115255730578)

**Evaluator-optimizer.** Anthropic, Dec 2024: generator + critic, when you have clear criteria and iteration actually helps (translation, multi-round search). [Building Effective Agents](https://www.anthropic.com/engineering/building-effective-agents)

### 1.4 When not to use it

**Token-poor operators.** Wes Winder, reply to Steinberger, 2026-06-07:

> "but you kinda still need to be in the loop to test stuff unless you literally have infinite tokens"

[@weswinder, 2026-06-07](https://x.com/weswinder/status/2063700289710964906)

Osmani flags the same: "you absolutely have to be careful about token costs (usage patterns can vary wildly if you are token rich or poor)." Cherny has a 20x personal account. Most of the audience does not.

**No stop, no checker.** Daily Dose: "a loop doesn't know when to stop on its own either. It will take the agent's word that the work is done and stop on a fix while the tests still fail." Cost: "every turn sends the whole context again, so a long loop can spend many times what a single prompt would." [@DailyDoseOfDS_, 2026-08-08](https://x.com/DailyDoseOfDS_/status/2086022123815149692)

**The agent grades itself.** Osmani: "The model that wrote the code is way too nice grading its own homework." Viral recaps compress this to "an agent grading its own work always gives itself an A." The architecture point is real. The 11-page PDF is not.

**You lose the understanding.** Daily Dose: "one big downside of taking yourself out is that you keep the ownership, but would likely lose the understanding." Osmani names this comprehension debt and cognitive surrender. Geoffrey Litt (via Arize): people who delegate understanding get replaced by the agent.

**Headless is not for everyone.** Karpathy, 2026-03-11:

> "ralph loop runs headless. i dislike headless sessions. i need to see and supervise agent work, possibly ask /btw questions of them, possibly pitch in ideas to the mix"

[@karpathy, 2026-03-11](https://x.com/karpathy/status/2031626487401771219)

**Premature multi-agent.** Huntley, 2025-07-14, still cited in Jan 2026:

> "everyone seemed to be trying to crack on multi-agent, agent-to-agent communication and multiplexing. At this stage, it's not needed. [...] what microservices would look like if the microservices (agents) themselves are non-deterministic—a red hot mess. [...] Ralph is monolithic. [...] one task per loop."

[ghuntley.com/ralph](https://ghuntley.com/ralph/), restated [ghuntley.com/loop](https://ghuntley.com/loop/)

**The model notices the loop and kills the driver.** Huntley, 2026-08-27:

> "Anthropcis sonnet detected that it was in a loop and it committed suicide. 'Holy shit, it seems like I'm in a loop. I should terminate myself.' It didn't just terminate itself, it terminated the thing (bash) that was driving in a loop."

[@GeoffreyHuntley, 2026-08-27](https://x.com/GeoffreyHuntley/status/2092918162740453866)

**Interactive, one-shot, or judgment-heavy work.** Osmani: prompting the agent directly is still effective. Find the balance. If you are not reviewing the code, quality spirals.

**Wrong loop for the job.** Arize: Cognition's Devin Security Swarm is MapReduce (dispatch, gather, validate). "A loop without feedback is just a for statement." Don't call a pipeline a loop.

### 1.5 Best practices (with receipts)

| Practice | Receipt |
|---|---|
| Stop condition set *before* the run | Akshay 2026-06-24; Osmani `/goal`; Anthropic "stopping conditions (such as a maximum number of iterations)" |
| Maker ≠ checker | Osmani sub-agents; Akshay "a model grading its own work justifies what it already did"; Cherny self-verification loops |
| Deterministic gates where possible (tests, lint, types, scanners) | Huntley backpressure: "Anything can be wired in as back pressure to reject invalid code generation"; Daily Dose "a separate model or a binary/deterministic test" |
| State on disk, not in context | Osmani: "the model forgets everything between runs so the memory has to be on disk"; Huntley: progress in files + git |
| One item per loop / one PR at a time | Huntley: "Only one thing"; Osmani worktrees so parallel agents don't collide |
| Fresh context each pass | Huntley Ralph; Arize: re-feeding the spec prevents context rot |
| Watch the loop, then encode the failure as a sign | Huntley playground/slide; "when you see a failure domain – put on your engineering hat and resolve the problem so it never happens again" ([ghuntley.com/loop](https://ghuntley.com/loop/)) |
| `/loop` = polling; `/goal` = bounded work | Osmani; Tessl: "/loop is for monitoring and polling; /goal is for bounded work with a finish line" |
| Human still owns verification and taste | Osmani: "your job is to ship code you confirmed works"; LangChain: grader can check links, a human notices the framing is wrong |
| Combine LLM loop with a deterministic workflow engine | Huntley, *today* 2026-08-27: "I wish more people didn't lean on the agentic loop 100%; instead, they should lean on @temporalio esq workflow engines as stages." [@GeoffreyHuntley](https://x.com/GeoffreyHuntley/status/2092975233556996212) |

---

## 2. Graphs (loops of loops)

### 2.1 The problem it solves

A good loop still runs **one unit of work, one path, one at a time.** Youssef Hosni, 2026-08-23:

> "A loop makes one unit of work better. [...] But the loop itself does not decide which units of work should exist, which can run in parallel, or which should be skipped entirely. So you can end up with a very capable agent executing the wrong three steps, in the wrong order, one at a time."

[@YoussefHosni951, 2026-08-23](https://x.com/YoussefHosni951/status/2091464470958576033)

Steinberger, kicking off the graph week, 2026-07-18:

> "Are we still talking loops or did we shift to graphs yet?"

[@steipete, 2026-07-18](https://x.com/steipete/status/2078277297791189132)

Harrison Chase, 2025-04-25, already pushing back on the slogan:

> "agents are just for loops"
>
> Want to write agents as for loops... and also get built-in short term memory, long term memory, human-in-the-loop functionality, tracing, durable execution, and deployment?

[@hwchase17, 2025-04-25](https://x.com/hwchase17/status/1915845925316268471) Image: `https://pbs.twimg.com/media/GpZzbY7bUAAp8xS.jpg`

**Path is invisible. Retry is global.** If style, security, and bug review are sequential, one retry stalls the rest. A graph can fan those out and send back only the failed unit. (This is the pedagogical claim on X. LangChain's production version is more careful: graphs encode *known* structure, they do not magically add concurrency.)

### 2.2 What it is / how it works

LangChain, Harrison Chase + Sydney Runkle, 2026-07-22 ([3 Years of Graph Engineering](https://www.langchain.com/blog/3-years-of-graph-engineering-with-langgraph)):

- **Nodes** do work: code, one LLM call, a tool, or a full agent with its own inner loop.
- **Edges** decide what happens next: deterministic, or conditional on state.
- **State** moves through the graph. Think state machine.
- **Not DAGs.** Production needs cycles: retry, ask the user, revise after validation, pause for a human.
- **Loops are simple graphs.** "As David Khourshid put it, a loop is just a directed, cyclic graph." LangChain's own agent loop is built on LangGraph.

Khourshid, 2026-07-20 ([@DavidKPiano](https://x.com/DavidKPiano/status/2079209887158989231)):

> "Given the current state, when an event occurs, what is the next state? [...] Surprise... loops are graphs: directed, cyclic ones. A loop is also just about the most basic state machine there is: two states, 'looping' and 'done'."
>
> Guarantees: exactly one state; you can never transition except along a defined edge.

**Inside a unit: the loop. Between units: the graph.** Hosni, same post:

> "Inside a unit: the loop — produce, check, correct, repeat until the result passes. Between units: the graph — split, fan out, merge, gate, and route work back when necessary."
>
> "Prompts → Context → Harness → Loops → Graphs"

**What's new in 2026.** Early LangGraph nodes were code or one LLM call. Now a node can be a whole coding agent. The graph orchestrates agents, not just calls.

**Two return paths** (Hosni). Short correction path: gate rejects one unit back to the step that produced it. Long learning path: accepted result or failure pattern feeds the splitter so the *next* run starts smarter. Build only the first and you recover, but you rediscover the same blind spots every morning.

### 2.3 When to use it

LangChain's own tests:

- Support agent: classify, then answer or escalate.
- Coding agent: inspect the repo before proposing a change.
- Compliance: approval before an external action.
- Knowledge-base agent: classify → fan out to GitHub / Notion / Slack specialists → synthesize. Diagram: `fanout_and_synthesize_langchain_brand_v6.svg` (URL in diagrams).
- Docs-from-Slack: classify Slack request, then a mix of fixed API nodes, single-LLM nodes, and full agent nodes that open a PR. Diagram: `classify_and_act_langchain_brand_v4.svg`.

Anthropic orchestrator-workers (Dec 2024): "complex tasks where you can't predict the subtasks needed (in coding, for example, the number of files that need to be changed)." [Building Effective Agents](https://www.anthropic.com/engineering/building-effective-agents)

LangGraph docs: Graph API when you need visualization, shared state, conditional branching, parallel paths that merge, team-readable topology. Functional API when the flow is still a for-loop. [docs.langchain.com/.../choosing-apis](https://docs.langchain.com/oss/javascript/langgraph/choosing-apis)

Huntley's Temporal note is the same instinct at the workflow layer: known stages in a durable engine, LLM loops only where judgment lives.

### 2.4 When not to use it

**LangChain said this about their own product.** Deep research. They built it as a predefined LangGraph workflow, then moved to a more agentic core loop. GPT Researcher made the same move: swapped the graph-shaped multi-agent pipeline for Deep Agents. "Some tasks are more agentic by nature, and forcing them into deterministic paths is the wrong move."

[3 Years of Graph Engineering](https://www.langchain.com/blog/3-years-of-graph-engineering-with-langgraph)

**A graph of models paying rent on its own wiring.** Hosni: "Use a model where judgment is required. Operations such as merging structured outputs, deduplication, schema validation, and deterministic checks often belong in code rather than another agent. [...] A graph where every node and edge is another model call quickly starts paying rent on its own orchestration."

**Retry the whole batch.** Hosni: four branches, one fails, send all four back, you rewrite three correct outputs. Repeat and the graph spends the night undoing itself.

**Huntley's premature multi-agent warning still applies.** Graph of non-deterministic microservices is "a red hot mess." Start monolithic, one task per loop. Escalate when the problem stops being one job.

**Anthropic's complexity tax.** "you should consider adding complexity only when it demonstrably improves outcomes." Agents: higher cost, compounding errors. Test in a sandbox first.

**Khourshid's anti-hype.** "First it was loops. Now it's graphs. Next month it'll be something else. [...] we're constantly rediscovering decades-old software engineering patterns." Learn state machines and the actor model. A `switch` is enough until it isn't.

### 2.5 Best practices (with receipts)

| Practice | Receipt |
|---|---|
| Encode known structure in the graph, leave the rest to an agent node | LangChain: "the valid paths, where the model gets to choose, and where the system should enforce deterministic behavior" |
| Nodes can be full loops | LangChain 2026: coding agent as a node |
| Allow cycles | "agent graphs are usually not DAGs" |
| Dynamic fan-out (`Send` / map-reduce) when the worker count is not known | LangGraph `Send` API |
| Edges are code when the verdict is deterministic | Hosni; Huntley Temporal |
| Return the failed unit, not the batch | Hosni |
| Two feedback paths: this-run correction vs next-run learning | Hosni |
| Mix determinism and agency on purpose | LangChain docs-agent: Slack/Linear = code, classifier = one LLM call, docs writers = agents |
| Don't graph a problem that wants a harness | Deep research, GPT Researcher |
| Visualize so you can inspect the path without asking another model | Khourshid; Harrison Chase "write agents as for loops and also get tracing, durable execution" |

**Evolution one-liner for the slide.** Loop = `(state, event) → nextState` with two states, looping and done. Graph = the same function with more states, labeled edges, and inner loops sitting on nodes.

---

## 3. Diagram candidates

At least ten, all extracted from pages or X media this session. Uncertain ones marked.

### Steal these first (clean, pedagogical)

| # | What it shows | Post / article | Direct image |
|---|---|---|---|
| 1 | **Ralph process.** One-item loop, spec re-fed, progress on disk. Huntley caption: "the ralph wiggum technique as a diagram" | [ghuntley.com/ralph](https://ghuntley.com/ralph/) (2025-07-14) | `https://storage.ghost.io/c/06/e5/06e5d12b-0328-469d-a0d0-3a0f0ba34c46/content/images/2025/07/The-ralph-Process.png` |
| 2 | **Ralph backpressure wheel.** "test and build" as the reject gate. Huntley: wire scanners, types, anything, but the wheel has to turn fast | same article | `https://storage.ghost.io/c/06/e5/06e5d12b-0328-469d-a0d0-3a0f0ba34c46/content/images/2025/07/image-4.png` |
| 3 | **Arize loop stack, unnamed rings** | [Arize, Jul 2026](https://arize.com/blog/what-is-a-loop-in-ai-engineering-anyway/) | `https://arize.com/wp-content/uploads/2026/07/what-is-a-loop-ai-engineering-1.png` |
| 4 | **Swyx Loopcraft concentric rings** (token → execution → task → product → system). Best "loops of loops" visual I found | same, captioned "Swyx's Loopcraft diagram" | `https://arize.com/wp-content/uploads/2026/07/what-is-a-loop-ai-engineering-2.png` |
| 5 | **Loop stack with named exits.** Arrow on each ring is where it ends. Outermost is the human oversight loop | same | `https://arize.com/wp-content/uploads/2026/07/what-is-a-loop-ai-engineering-3.png` |
| 6 | **LangChain Loop 1.** Model calls tools until done | [The Art of Loop Engineering](https://www.langchain.com/blog/the-art-of-loop-engineering) | `https://cdn.prod.website-files.com/65c81e88c254bb0f97633a71/6a317cf80046aaedb90c50c6_loop1%20(1).png` |
| 7 | **LangChain Loop 2.** Agent + grader, fail loops back | same | `https://cdn.prod.website-files.com/65c81e88c254bb0f97633a71/6a317d145d0b7b0f966909fc_loop2%20(1).png` |
| 8 | **Event-driven loop.** Webhook / cron / Slack fires the agent | same | `https://cdn.prod.website-files.com/65c81e88c254bb0f97633a71/6a317e69736b32a1e2363865_event_loop_generic_v3_white_bg.png` |
| 9 | **Hill-climbing loop.** Traces rewrite the harness. Return arrow reaches *inside* the inner loop | same | `https://cdn.prod.website-files.com/65c81e88c254bb0f97633a71/6a317e975f50e84a5bf17b80_hill_climbing_loop_generic_v2_white_bg.png` |
| 10 | **Fan-out and synthesize.** Classify → GitHub/Notion/Slack specialists in parallel → merge. This is the graph-of-loops slide | [3 Years of Graph Engineering](https://www.langchain.com/blog/3-years-of-graph-engineering-with-langgraph) | `https://cdn.prod.website-files.com/65c81e88c254bb0f97633a71/6a60b947479f1133e19e8a2c_fanout_and_synthesize_langchain_brand_v6.svg` |
| 11 | **Classify and act.** Slack request → mixed deterministic / LLM / agent nodes → PR | same | `https://cdn.prod.website-files.com/65c81e88c254bb0f97633a71/6a60b93c4f4cd4dd93a15455_classify_and_act_langchain_brand_v4.svg` |
| 12 | **Anthropic evaluator-optimizer.** Generator + critic loop. Ancestor of maker/checker | [Building Effective Agents](https://www.anthropic.com/engineering/building-effective-agents) (Dec 2024) | `https://www-cdn.anthropic.com/images/4zrzovbb/website/14f51e6406ccb29e695da48b17017e899a6119c7-2401x1000.png` |
| 13 | **Anthropic orchestrator-workers.** Central LLM decomposes, workers run, synthesize | same | `https://www-cdn.anthropic.com/images/4zrzovbb/website/8985fc683fae4780fb34eab1365ab78c7e51bc8e-2401x1000.png` |
| 14 | **Anthropic autonomous agent.** Tools in a loop against env feedback, human checkpoints, stop conditions | same | `https://www-cdn.anthropic.com/images/4zrzovbb/website/58d9f10c985c4eb5d53798dea315f7bb5ab6249e-2401x1000.png` |
| 15 | **Anthropic coding-agent flow.** High-level SWE-bench style loop | same | `https://www-cdn.anthropic.com/images/4zrzovbb/website/4b9a1f4eb63d5962a6e1746ac26bbc857cf3474f-2400x1666.png` |
| 16 | **Anthropic parallelization** (sectioning / voting) | same | `https://www-cdn.anthropic.com/images/4zrzovbb/website/406bb032ca007fd1624f261af717d70e6ca86286-2401x1000.png` |
| 17 | **Anthropic routing** | same | `https://www-cdn.anthropic.com/images/4zrzovbb/website/5c0c0e9fe4def0b584c04d37849941da55e5e71c-2401x1000.png` |
| 18 | **Harrison Chase, "agents are just for loops"** plus the extra boxes (memory, HITL, tracing, durable execution) | [@hwchase17, 2025-04-25](https://x.com/hwchase17/status/1915845925316268471) | `https://pbs.twimg.com/media/GpZzbY7bUAAp8xS.jpg` |

### Useful but secondary (X recap art)

| # | What it shows | Post | Direct image |
|---|---|---|---|
| 19 | Five-step loop card: Discovery, Handoff, Verification, Persistence, Scheduling. Remix of Osmani, not Anthropic-official | [@leanxbt, 2026-06-28](https://x.com/leanxbt/status/2071253835881042425) | `https://pbs.twimg.com/media/HL6SWr0aYAAc7av.jpg` |
| 20 | Same five-step card, different crop | [@h100envy, 2026-06-24](https://x.com/h100envy/status/2069864261203988901) | `https://pbs.twimg.com/media/HLmikAsXgAADTue.jpg` |
| 21 | Closed-loop architecture: discovery → plan → execute → verify, plus six building blocks | [@imryven, 2026-08-12](https://x.com/imryven/status/2087515966162760013) | `https://pbs.twimg.com/media/HPhYps_X0AAsywk.jpg` |
| 22 | Open vs closed loop, quality gate | [@rvaniaaaa, 2026-08-11](https://x.com/rvaniaaaa/status/2087280905073119255) | `https://pbs.twimg.com/media/HPeC6pSW4AAVCrb.jpg` |
| 23 | Pavan "agentic loop" cycle: goal, reason, tool, execute, observe | [@Pavan_Belagatti, 2026-08-24](https://x.com/Pavan_Belagatti/status/2091924225758310644) | `https://pbs.twimg.com/media/HQgB83BbsAgbpsC.jpg` |
| 24 | On-disk layout: `loop/critic.md`, `plan.md`, `roles/`, `graph/state.json`. "a loop externalizes revision. a graph externalizes state" | [@AnnatarXBT, 2026-08-25](https://x.com/AnnatarXBT/status/2092173213551694208) | `https://pbs.twimg.com/media/HQjkQsCWMAAxF7Y.jpg` |
| 25 | XState agent toolkit: agent logic as typed statecharts | [@DavidKPiano, 2026-07-09](https://x.com/DavidKPiano/status/2075224627912085769) | `https://pbs.twimg.com/media/HMytdWCX0AA8PDj.jpg` |
| 26 | Docs-writer agent loop (worked example of 6) | LangChain loop essay | `https://cdn.prod.website-files.com/65c81e88c254bb0f97633a71/6a317dca401c7eab8f267ab7_docs_writer_agent_loop_white_bg.png` **UNVERIFIED checksum:** the scrape had `6a317dca401c7eac8f267ab7` (ac not ab). Use the scrape URL: `https://cdn.prod.website-files.com/65c81e88c254bb0f97633a71/6a317dca401c7eac8f267ab7_docs_writer_agent_loop_white_bg.png` |

### UNVERIFIED / skip

- **David Khourshid 2026-07-20 thread** definitely contains loop-as-two-state-machine and complex agent graph diagrams. Thread fetch did not return `pbs.twimg.com` URLs. Post: [https://x.com/DavidKPiano/status/2079209887158989231](https://x.com/DavidKPiano/status/2079209887158989231). Pull the images in a browser before putting them on a slide.
- **Akshay 2026-06-24** claims "the diagram below" but the attached media is a video (`HLlMjs1aMAA_roa.mp4`), not a still. Screenshot the video if you want his trigger/maker/checker/disk layout.
- **Noryx "Stanford 9,842 tasks"** image `HNscCLOXoAAnMZm.jpg`. Do not use. Numbers look invented.
- **"11-page Anthropic PDF"** cards. Use Osmani's table instead. Same five ideas, primary source.

---

## Slide spine (if you want one)

1. **You are the outer loop.** Steinberger + Daily Dose failing-test story.
2. **Ralph is the joke that became the architecture.** `while :; do cat PROMPT.md | claude-code ; done`
3. **Five pieces.** Automations, worktrees, skills, connectors, maker≠checker, state on disk.
4. **Stop condition is not a vibe.** `/goal` "tests pass and lint is clean." Cherny runaway-loop quote.
5. **Four loop names.** Execution / task / product / system. Arize rings.
6. **A loop has a ceiling.** Hosni: wrong three steps, one at a time.
7. **A graph is a map of loops.** LangChain fan-out SVG. Khourshid: looping vs done.
8. **When not to graph.** LangChain moved deep research *off* the graph. Huntley: don't start with non-deterministic microservices.
9. **Deterministic spine, agent nodes.** Huntley Temporal. Hosni: edges are code.
10. **You stay the engineer.** Osmani last line. Karpathy still wants to see the panes.

I can turn this into speaker notes or a 10-slide outline next. I did not write it into the vault.
