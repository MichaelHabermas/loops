# Slide Asset Manifest

All images verified visually on 2026-08-27. Every file is a real PNG downloaded from the source article's CDN at original resolution.

| Filename | Source article | What it shows | Why it might earn a slide |
|---|---|---|---|
| anthropic-augmented-llm.png | https://www.anthropic.com/engineering/building-effective-agents | The augmented LLM: one LLM call wired to Retrieval, Tools, and Memory | The atomic building block every loop is made of; natural first slide of the patterns section |
| anthropic-prompt-chaining.png | https://www.anthropic.com/engineering/building-effective-agents | Prompt chaining workflow: sequential LLM calls with a gate that can exit on failure | Simplest workflow pattern; anchors the "workflow vs agent" progression |
| anthropic-routing.png | https://www.anthropic.com/engineering/building-effective-agents | Routing workflow: a router LLM dispatches input to one of several specialized calls | Shows classification as control flow; maps to model routing discussions |
| anthropic-parallelization.png | https://www.anthropic.com/engineering/building-effective-agents | Parallelization workflow: fan-out to parallel LLM calls, aggregator fans in | The fan-out/fan-in shape; parallelism as the default plan shape |
| anthropic-orchestrator-workers.png | https://www.anthropic.com/engineering/building-effective-agents | Orchestrator-workers: central orchestrator delegates to workers, synthesizer merges | The delegation pattern; closest to how multi-agent Claude Code sessions run |
| anthropic-evaluator-optimizer.png | https://www.anthropic.com/engineering/building-effective-agents | Evaluator-optimizer: generator and evaluator in a rejected+feedback cycle | The canonical inner quality loop; direct bridge to verification-driven loops |
| anthropic-autonomous-agent.png | https://www.anthropic.com/engineering/building-effective-agents | Autonomous agent loop: LLM acts on environment, gets feedback, human at the edge, stop node | THE agent loop diagram; the centerpiece of loop engineering |
| anthropic-coding-agent-flow.png | https://www.anthropic.com/engineering/building-effective-agents | Sequence diagram of a coding agent: clarify until clear, then iterate until tests pass | Concrete agent example with two nested "until" loops; great for showing loops inside loops |
| claude-agentic-loop.png | https://claude.com/blog/getting-started-with-loops | The per-turn agentic loop: prompt, gather context, take action, verify, response | The turn-based loop primitive; matches how every Claude Code turn works |
| claude-goal-loop.png | https://claude.com/blog/getting-started-with-loops | Goal-based loop: /goal with an evaluator model checking the exit condition and a turn cap | Shows explicit exit criteria and turn budgets; the "define done" slide |
| claude-routine-loop.png | https://claude.com/blog/getting-started-with-loops | Routine loop: /schedule trigger, main agent loops until verification passes, second agent reviews, human merges | Time-based/proactive loops running in the cloud; the long-running-work slide |
| langchain-levels-of-autonomy.png | https://blog.langchain.dev/what-is-a-cognitive-architecture/ | Levels of autonomy table: code, LLM call, chain, router, state machine, autonomous; who decides what at each level | The single best framing of the workflow-to-agent spectrum; pairs with the Anthropic patterns |
| langgraph-agent-loop.png | https://docs.langchain.com/oss/python/langgraph/workflows-agents (canonical home of langchain-ai.github.io/langgraph content) | Minimal agent loop: LLM call, action to tool, feedback back to LLM | Cleanest possible loop drawing; good as a whiteboard-style intro visual |
| langgraph-workflows-vs-agent.png | https://docs.langchain.com/oss/python/langgraph/workflows-agents | One panel comparing all five workflow patterns against the agent loop, with the control-flow distinction spelled out | Whole taxonomy on one slide; useful as a summary or section divider |
| liquid-agent-loop-hero.png | https://www.liquid.ai/blog/agent-loops | High-res untitled version of the closing-the-loop diagram: sandbox agents, external verification, feedback edge | Cleaner no-title variant of the loop diagram, better for slides needing custom titles |
| liquid-experiment-setup.png | https://www.liquid.ai/blog/agent-loops | Experiment setup: spec plus corpus into sandboxed agents (Codex, Claude Code), artifact out to external verifiers | Shows the open-loop starting point before feedback is wired in |
| liquid-closing-the-loop.png | https://www.liquid.ai/blog/agent-loops | Same system with the feedback edge added from verification back to the agents | Before/after pair with experiment-setup; makes "close the loop" literal |
| liquid-goal-spec-comparison.png | https://www.liquid.ai/blog/agent-loops | Side-by-side spec text: detailed spec for multiple domain experts vs a thin spec for one multi-domain expert | Not a loop diagram but a strong "how to write goals for loops" exhibit; optional |

## Sources with no usable diagram

- https://addyosmani.com/blog/loop-engineering/ came up empty. The article contains no figures at all: the only images are the og title card (typography only), the author headshot, and a book cover. No inline SVGs, no ASCII diagrams.
- https://langchain-ai.github.io/langgraph/ is now a redirect to docs.langchain.com/oss/python/langgraph/overview, which has no diagram images (mermaid is rendered client side). The two langgraph files above came from the workflows-agents concepts page on the same docs site.
- The langchain blog og image "What-is-an-agent.png" turned out to be a title card, not the autonomy chart; the chart is the file named langchain-levels-of-autonomy.png (served by the article as Screenshot-2024-06-28).
