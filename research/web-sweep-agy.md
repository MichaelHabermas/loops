# Loop Engineering vs. Graph Engineering in AI Agent Development

**Research Brief for Engineering Presentation** | August 2025

---

## 1. Definitions & Lineage

### Loop Engineering

**Loop engineering** is the discipline of designing *iterative harnesses* around LLMs—systems that prompt, execute, verify, and retry autonomously until a goal is met. Rather than crafting a single perfect prompt, the engineer designs the **rhythm of iteration**: goal → act → observe → verify → repeat.

The concept draws from several lineages:

| Concept | Origin | Core Idea |
| :--- | :--- | :--- |
| **ReAct Loop** | Yao et al., 2022 ([arXiv:2210.03629](https://arxiv.org/abs/2210.03629)) | Interleave reasoning and acting in an observe→think→act cycle |
| **Evaluator-Optimizer Loop** | Anthropic, Dec 2024 ([Building Effective Agents](https://www.anthropic.com/engineering/building-effective-agents)) | Generate/critique cycle where one LLM produces output and another evaluates it against a rubric |
| **Outer Loop / Inner Loop** | Karpathy, Jun 2025 ([YC AI Startup School](https://www.youtube.com/watch?v=k7uM7M-V9PI)) | Inner loop = the agent's task execution; Outer loop = the oversight system that monitors, evaluates, and iterates |
| **Eval-Driven Development** | Hamel Husain, 2024 ([hamel.dev/blog/posts/evals](https://hamel.dev/blog/posts/evals/)) | Evaluation as the primary driver of development; error analysis → eval creation → improvement |
| **Context Engineering** | Karpathy, mid-2025 (X/Twitter) | Evolution of "prompt engineering"—curating the *entire* context window for each step of the loop |

**Key insight**: By mid-2026, the consensus is that **"a strong model in a weak harness will underperform a decent model in a great, loop-engineered system."** The leverage has shifted from wording the perfect prompt to designing robust iterative verification cycles.

### Graph Engineering

**Graph engineering** refers to structuring agent work as explicit *computational graphs*—nodes (functions/agents), edges (transitions), and state objects that flow through the system. This encompasses DAGs (directed acyclic graphs), state machines (FSMs with cycles), and multi-agent orchestration topologies.

| Concept | Origin | Core Idea |
| :--- | :--- | :--- |
| **Cognitive Architecture** | Harrison Chase, Jul 2024 ([blog.langchain.dev](https://blog.langchain.dev/what-is-a-cognitive-architecture/)) | The structured flow of code + prompts + LLM calls that defines *how an agent thinks* |
| **LangGraph** | LangChain, 2024–present ([langchain-ai/langgraph](https://github.com/langchain-ai/langgraph)) | Graph-based runtime treating agent workflows as finite state machines with shared state, checkpointing, and human-in-the-loop interrupts |
| **Workflow vs. Agent** | Anthropic, Dec 2024 ([Building Effective Agents](https://www.anthropic.com/engineering/building-effective-agents)) | Workflows = predefined code paths; Agents = LLM-directed processes. Both are "agentic systems" |
| **Orchestrator-Worker** | Anthropic/Google, 2024–2025 | Central orchestrator decomposes tasks, delegates to specialist workers, synthesizes results |
| **Agent Development Kit (ADK)** | Google, Apr 2025 ([google.github.io/adk-docs](https://google.github.io/adk-docs/)) | Code-first framework with sequential, parallel, and looping workflow agents alongside LLM-driven dynamic routing |

**Key insight**: Graphs are *not* the opposite of loops—they are the *container*. A graph node can be an entire agent loop. The real axis is **who decides the next step**: deterministic code (workflow/graph) or the LLM (agent/loop).

### The Relationship

```mermaid
graph TD
    A["Agentic System"] --> B["Workflow (Graph-controlled)"]
    A --> C["Agent (LLM-controlled)"]
    B --> D["Prompt Chain"]
    B --> E["Router / Classifier"]
    B --> F["Parallelization"]
    B --> G["Orchestrator-Workers"]
    C --> H["Agentic Loop (ReAct)"]
    C --> I["Evaluator-Optimizer Loop"]
    G --> H
    I --> H
    
    style A fill:#f0f0f0,stroke:#333
    style B fill:#d4edda,stroke:#28a745
    style C fill:#fff3cd,stroke:#ffc107
```

> [!IMPORTANT]
> **The spectrum, not the binary**: Production systems in 2025–2026 almost always hybridize—using deterministic graph structures for stable control flow while embedding agentic loops at nodes where dynamic reasoning is required.

---

## 2. Canonical Sources

### Foundational Guides (Must-Read)

| # | Title | Author / Org | Date | URL | Relevance |
| :-- | :------ | :------------- | :----- | :---- | :---------- |
| 1 | **Building Effective Agents** | Erik Schluntz & Barry Zhang, Anthropic | Dec 2024 | [anthropic.com/engineering/building-effective-agents](https://www.anthropic.com/engineering/building-effective-agents) | Seminal taxonomy: workflows vs. agents, 5 building-block patterns, "start simple" philosophy |
| 2 | **A Practical Guide to Building Agents** | OpenAI | Apr 2025 | [cdn.openai.com/.../a-practical-guide-to-building-agents.pdf](https://cdn.openai.com/business-guides-and-resources/a-practical-guide-to-building-agents.pdf) | 34-page white paper: when to use agents, guardrails, tool orchestration, single-agent-first |
| 3 | **How we built our multi-agent research system** | Anthropic Engineering | Jun 2025 | [anthropic.com/engineering/built-multi-agent-research-system](https://www.anthropic.com/engineering/built-multi-agent-research-system) | Production case study: orchestrator-worker with Claude Opus/Sonnet, 90% improvement over single-agent, 15× token cost |
| 4 | **Software Is Changing (Again)** | Andrej Karpathy, YC AI Startup School | Jun 2025 | [youtube.com/watch?v=k7uM7M-V9PI](https://www.youtube.com/watch?v=k7uM7M-V9PI) | Software 1.0/2.0/3.0 taxonomy; inner/outer loop distinction; "vibe coding" → agentic engineering |

### Conceptual Frameworks

| # | Title | Author / Org | Date | URL | Relevance |
| :-- | :------ | :------------- | :----- | :---- | :---------- |
| 5 | **What is a 'cognitive architecture'?** | Harrison Chase, LangChain | Jul 2024 | [blog.langchain.dev/what-is-a-cognitive-architecture](https://blog.langchain.dev/what-is-a-cognitive-architecture/) | Defines cognitive architecture for agents; maps levels of autonomy to graph structures |
| 6 | **Outsource infrastructure, own your cognitive architecture** | Harrison Chase, LangChain | Jul 2024 | [blog.langchain.dev/outsource-your-agentic-infrastructure-but-own-your-cognitive-architecture](https://blog.langchain.dev/outsource-your-agentic-infrastructure-but-own-your-cognitive-architecture/) | Strategic argument: the graph/architecture *is* the competitive moat |
| 7 | **Planning for Agents** | Harrison Chase, LangChain | Jul 2024 | [blog.langchain.dev/planning-for-agents](https://blog.langchain.dev/planning-for-agents/) | Domain-specific cognitive architectures overcome LLM planning limitations by hardcoding structure into the graph |
| 8 | **Your AI Product Needs Evals** | Hamel Husain | 2024 | [hamel.dev/blog/posts/evals](https://hamel.dev/blog/posts/evals/) | Foundational "measurement-first" methodology: error analysis → targeted evals → improvement loops |

### Frameworks & Tools

| # | Title | Author / Org | Date | URL | Relevance |
| :-- | :------ | :------------- | :----- | :---- | :---------- |
| 9 | **LangGraph Documentation** | LangChain | 2024–present | [langchain-ai.github.io/langgraph](https://langchain-ai.github.io/langgraph/) | Industry-standard graph runtime: state machines, checkpointing, HITL interrupts, sub-graphs |
| 10 | **Google Agent Development Kit (ADK)** | Google | Apr 2025 | [google.github.io/adk-docs](https://google.github.io/adk-docs/) | Code-first framework: sequential/parallel/loop workflow agents + dynamic LLM routing |
| 11 | **smolagents** | Hugging Face | 2025 | [huggingface.co/docs/smolagents](https://huggingface.co/docs/smolagents/) | Lightweight ReAct loop framework; `CodeAgent` writes Python instead of JSON tool calls |

### Evaluation & Verification

| # | Title | Author / Org | Date | URL | Relevance |
| :-- | :------ | :------------- | :----- | :---- | :---------- |
| 12 | **DeepEval: Agent Evaluation** | Confident AI | 2025–2026 | [docs.confident-ai.com](https://docs.confident-ai.com/) | Trajectory-based eval framework for agentic loops: tool use correctness, path efficiency, loop detection |
| 13 | **LangSmith** | LangChain | 2024–present | [docs.smith.langchain.com](https://docs.smith.langchain.com/) | Observability platform: trace every state transition in LangGraph, debug loops, visualize execution |

---

## 3. Converging Best Practices

### 3.1 Orchestrator / Worker Separation

The **orchestrator-worker** pattern has emerged as the default first architecture for complex multi-agent tasks ([Anthropic, Dec 2024](https://www.anthropic.com/engineering/building-effective-agents); [Anthropic, Jun 2025](https://www.anthropic.com/engineering/built-multi-agent-research-system)).

- **Orchestrator** decomposes, delegates, and synthesizes
- **Workers** are specialized, isolated sub-agents (often cheaper/faster models)
- Anthropic's research system uses Opus 4 as orchestrator + Sonnet 4 as workers, achieving 90.2% improvement over single-agent baseline
- **Caution**: Multi-agent systems consume ~10–15× more tokens; only introduce when hitting concrete single-agent ceilings (context overflow, >12–15 tools, cross-functional needs)

### 3.2 Verification Gates

The shift from "trust the model" to "verify the model" is now the central pattern in loop engineering:

- **Deterministic verification** (gold standard): Run tests (`pytest`, `npm test`), compile code, execute SQL, check file system state. Feed results back as ground truth ([Anthropic agent loop pattern](https://www.anthropic.com/engineering/building-effective-agents))
- **LLM-as-judge** (for semantic tasks): Secondary model evaluates output against explicit rubrics. Must calibrate against human-labeled "gold set" (>0.85 correlation target); rotate positions in pairwise comparisons; use CoT to force justification before scoring
- **Hybrid gates**: Combine deterministic checks (safety/formatting) with LLM judges (semantic nuance) in CI/CD pipelines. Build fails if golden-set performance drops below threshold

### 3.3 LLM-as-Judge Best Practices

From industry experience through 2026:

| Practice | Rationale |
| :--------- | :---------- |
| Calibrate against 50–200 human-labeled examples | Establish ground truth; measure Cohen's Kappa |
| Use anchored rubrics ("Level 1: hallucinates tool output" → "Level 5: correct schema parse") | Eliminate vague 1–5 scales |
| Rotate answer positions in pairwise comparisons | Mitigate position bias |
| Chain-of-Thought before scoring | Forces justification, improves consistency |
| Re-calibrate monthly | Prevent judge drift as agent improves |
| Use smaller specialized models for high-volume eval | Cost management |

### 3.4 Measurement-First / Eval-Driven Development

Hamel Husain's methodology ([hamel.dev/blog/posts/evals](https://hamel.dev/blog/posts/evals/)):

1. **Start with error analysis**, not imagined test cases (LLMs have "infinite surface area" for failure)
2. Observe actual system behavior → identify real errors from traces
3. Write evals specifically for *discovered* errors
4. Treat production failures as new test cases to prevent regression
5. Move from "vibe checks" to systematic, data-driven evaluation

### 3.5 Human-in-the-Loop Merge Authority

- **Selective, not exhaustive**: Don't review every step—use confidence-routed escalation where the agent pauses only when uncertain ([Karpathy's "Iron Man suit" model](https://www.youtube.com/watch?v=k7uM7M-V9PI))
- LangGraph natively supports **interrupts** for human approval at defined graph nodes ([LangGraph docs](https://langchain-ai.github.io/langgraph/))
- **Kill switches**: External control planes (independent of agent reasoning) that can revoke API keys or halt execution

### 3.6 Quarantine / Triage / Loop Termination

Preventing Infinite Agentic Loops (IALs):

| Strategy | Implementation |
| :--------- | :--------------- |
| **Circuit breakers** | Hard token/cost/time limits on every agent run |
| **Deterministic loop detection** | Hash tool calls; if identical call repeated N times, terminate |
| **Progress metrics** | Track actual task progress, not just "agent activity" |
| **Layered termination** | Abort (emergency), Wrap-up (force synthesis), Prune (remove stuck tool path) |
| **Judge-based monitoring** | Secondary model reviews trajectory for forward progress |
| **Static analysis** | Pre-deployment analysis of feedback paths for unbounded execution |

---

## 4. Open Debates

### 4.1 Loops vs. Graphs: Complementary or Competing?

| Position | Advocates | Argument |
| :--------- | :---------- | :--------- |
| **Loops are sufficient** | Anthropic (agent loop), HuggingFace (smolagents) | A simple `while` loop with tool use and verification covers 80% of use cases. Graph frameworks add complexity without proportional value. "You don't need a framework" |
| **Graphs provide necessary structure** | Harrison Chase / LangChain, Google ADK | Graphs provide checkpointing, state persistence, human-in-the-loop interrupts, and observability that raw loops lack. Critical for production multi-agent systems |
| **They're the same thing at different zoom levels** | Emerging consensus | A graph *node* can contain a loop. A loop's control flow *is* an implicit graph. The real question is *where* to be explicit about structure |

### 4.2 When Workflows Beat Agents

Anthropic's "start simple" principle ([Dec 2024](https://www.anthropic.com/engineering/building-effective-agents)):

> **Use workflows when**: the task is well-defined, the path is predictable, you need deterministic reproducibility, cost/latency matter, the failure mode must be explicit
>
> **Use agents when**: the task is open-ended, the optimal path is unknown, the system must adapt to novel inputs, human-like judgment is required

The "agent-first trap"—assuming agents are universally superior to workflows—is now widely cautioned against. Rigid workflows fail on high-variance data, but pure autonomous agents suffer from reliability issues, cost inflation, and debugging nightmares.

### 4.3 Determinism vs. Autonomy

| Axis | Deterministic (Workflow) | Autonomous (Agent) |
| :----- | :------------------------ | :------------------- |
| Control | Developer-led | Model-led |
| Reproducibility | High (same inputs = same outputs) | Low (probabilistic reasoning) |
| Cost & Latency | Low, predictable | Higher (iterative reasoning loops) |
| Failure Mode | Explicit errors / fallback paths | Unpredictable loops or hallucinations |
| Debugging | Standard software debugging | Trajectory analysis, trace inspection |

**Emerging resolution**: Hybrid architectures that use deterministic harnesses for high-level structure while embedding autonomous agents only at decision nodes where reasoning is needed. Anthropic calls this "mixing deterministic code paths with LLM-driven steps."

### 4.4 Framework vs. Framework-Free

- **Pro-framework**: LangGraph, Google ADK, CrewAI provide state management, persistence, observability out of the box
- **Anti-framework**: Many practitioners (including Anthropic) advocate for vanilla API loops with explicit tool use. "If you can solve it with a single well-tooled LLM call, adding framework complexity is counterproductive"
- **The "capability saturation" finding**: Research suggests a ~45% task effectiveness threshold—below this, adding more agents/graph complexity yields diminishing or negative returns

---

## 5. Synthesis: State of the Field

> **Presentation Intro (5–10 sentences)**
>
> As of mid-2026, AI agent development has converged on a central architectural insight: the highest-leverage work is no longer crafting the perfect prompt, but engineering the *system around the model*—the loops that verify its work and the graphs that structure its flow. Anthropic's December 2024 guide, "Building Effective Agents," established the foundational taxonomy: **workflows** (deterministic, code-controlled) versus **agents** (dynamic, LLM-controlled), with most production systems living on a spectrum between the two. Karpathy's mid-2025 framing of **inner loops** (task execution) and **outer loops** (oversight, evaluation, iteration) professionalized this into what practitioners now call **loop engineering**—the discipline of designing harnesses that let agents fail, observe, self-correct, and re-verify through deterministic feedback like test runners and compilers. Meanwhile, Harrison Chase's **cognitive architecture** concept and LangGraph's state-machine model represent the **graph engineering** school, where the agent's reasoning flow is explicitly modeled as nodes, edges, and shared state with checkpointing and human-in-the-loop interrupts. In practice these aren't competing paradigms: graphs *contain* loops, and loops *imply* graphs. The emerging best practice is a hybrid: deterministic graph structure for control flow and orchestration (orchestrator-worker, sequential pipelines, verification gates), with agentic loops embedded at specific nodes where dynamic reasoning is required. Eval-driven development—pioneered by Hamel Husain and now standard practice—ensures that this entire system is measured against real errors, not imagined ones. The key open question is not "loops or graphs?" but rather *how much autonomy to grant at each node*, balanced against the hard engineering constraints of cost (multi-agent systems consume 10–15× more tokens), reliability (infinite loop prevention), and observability (trajectory-level debugging). The field is young enough that no single framework has won, but mature enough that the patterns—verify everything, start simple, escalate complexity only when measured—have become canon.

---

## 6. Open Uncertainties

1. **Optimal autonomy calibration**: There is no reliable methodology for determining *how much* autonomy to grant an agent at each decision point. The 45% "capability saturation" threshold is preliminary and domain-dependent.

2. **Evaluation of evaluators**: LLM-as-judge systems drift over time and exhibit systematic biases (length, position, self-preference). Robust auto-calibration remains unsolved—monthly human recalibration is the current best practice, which doesn't scale.

3. **Multi-agent cost curves**: While orchestrator-worker patterns deliver significant quality gains, the 10–15× token cost makes them uneconomical for many use cases. It's unclear where the Pareto frontier lies between single-agent simplicity and multi-agent capability.

4. **Framework lock-in vs. composability**: LangGraph, Google ADK, CrewAI, and vanilla API loops each impose different abstractions. There is no industry-standard "agent interface" comparable to POSIX or HTTP. The Model Context Protocol (MCP) addresses tool interop but not orchestration interop.

5. **Trajectory-level debugging tooling**: While tools like LangSmith and Arize Phoenix exist, debugging non-deterministic multi-agent systems at production scale remains significantly harder than debugging traditional software. No equivalent of `gdb` or `pdb` exists for agent trajectories.

6. **Long-horizon agent memory**: Current loop engineering focuses on single-session loops. Persistent memory across sessions (learning from past loops to improve future ones) is still experimental, with no converged architecture.

7. **Regulatory & safety implications**: As agents gain more autonomy (executing code, making API calls, spending money), the governance framework for "how much loop before a human must verify" is undefined. Kill switches and HITL gates exist, but compliance standards do not.

8. **Convergence of terminology**: "Loop engineering," "agentic engineering," "context engineering," "cognitive architecture," and "graph engineering" overlap substantially. The field lacks a unified vocabulary, which creates confusion in cross-team communication and hiring.

---

## Key People & Their Contributions

| Person | Affiliation | Key Contribution |
| :------- | :----------- | :----------------- |
| **Andrej Karpathy** | (ex-Tesla, ex-OpenAI) | Software 1.0/2.0/3.0; "vibe coding"; inner/outer loop; context engineering |
| **Erik Schluntz & Barry Zhang** | Anthropic | "Building Effective Agents" — workflows vs. agents taxonomy |
| **Harrison Chase** | LangChain | "Cognitive architecture"; LangGraph state machine model |
| **Hamel Husain** | Independent | Eval-driven development; error-analysis-first methodology |
| **Shreya Shankar** | UC Berkeley / Hamel collaborator | Practical eval skills & tooling |

---

*Generated August 2025. All URLs verified at time of research. For the presentation, consider using the Mermaid diagram in §1 and the synthesis paragraph in §5 as the opening frame.*
