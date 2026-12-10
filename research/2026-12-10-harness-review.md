# Evidence review — 2026-12-10

Scope: targeted primary-source and research review for the next child-agent pilot, not an exhaustive literature review. Official engineering reports are implementation experience, not universal causal proof. Paper findings below are based on public abstracts/source summaries, not a full replication.

| Source (checked 2026-12-10) | Finding | Decision |
|---|---|---|
| [OpenAI Harness engineering](https://openai.com/index/harness-engineering/) (2026-02-11) | Repository knowledge, executable constraints and feedback loops support agent work. | Keep concise routing; document harness pattern. |
| [OpenAI Agent Improvement Loop](https://developers.openai.com/cookbook/examples/agents_sdk/agent_improvement_loop) | Connect traces, feedback and evaluations to implementation changes. | Baseline and regression checks; no autonomous prompt rewriting by default. |
| [Anthropic Context Engineering](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents) (2025-09-29) | Select relevant context and economical tools. | On-demand retrieval with bounded evidence. |
| [Anthropic Long-running Harnesses](https://www.anthropic.com/research/effective-harnesses-for-long-running-agents) (2025-11-26) and [Harness design](https://www.anthropic.com/research/harness-design-long-running-apps) (2026-03-24) | Incremental work and structured handoffs between sessions. | Optional persisted checkpoint. |
| [Anthropic Agent Memory](https://www.anthropic.com/research/components-of-agent-memory) (2026-11-06) | Persistent experience and retrieval can be evaluated separately from conversational context. | Distinguish memory from authoritative content; defer automated memory consolidation. |
| [Google ADK Evaluation](https://adk.dev/evaluate/) | Evaluation criteria and execution observability are lifecycle concerns. | Record outcomes and intermediate evidence; no ADK dependency. |
| [Microsoft Agent Framework](https://learn.microsoft.com/en-us/agent-framework/overview/) and [Evaluation](https://learn.microsoft.com/en-us/agent-framework/agents/evaluation) | Agent/workflow distinctions and tool-aware evaluation. | Deterministic operations and separate judgment. |
| [Microsoft Agent Safety](https://learn.microsoft.com/en-us/agent-framework/concepts/agents/safety) | Application developers share responsibility for security. | Least privilege and external enforcement. |
| [GitHub customization comparison](https://docs.github.com/en/copilot/concepts/customizations/comparing-customizations) | Instructions, skills, custom agents and hooks serve different roles; support varies. | Select by need and verify runtime support. |
| [MCP 2026-07-28 revision](https://blog.modelcontextprotocol.io/posts/2026-07-28/) | Protocol authorization evolves. | Verify client/server compatibility and security when implementing; do not mandate MCP. |

## Research evidence

- [On the Impact of AGENTS.md Files on the Efficiency of AI Coding Agents](https://arxiv.org/abs/2601.20404): 10 repositories and 124 PRs; measures runtime and token usage. Efficiency findings are not direct evidence of higher task success.
- [Evaluating AGENTS.md](https://arxiv.org/abs/2602.11988): contrasts no context, generated context and developer-provided context on coding tasks; suggests context files do not consistently improve success and can increase cost.
- [Do Context Files Help Coding Agents?](https://arxiv.org/abs/2607.27250): two agents, 17 real tasks from three repositories, 288 runs; highlights implementation failures that additional context does not necessarily solve. Small corpus limits generalization.
- [BEIR](https://arxiv.org/abs/2104.08663): heterogeneous retrieval evaluation motivates comparing lexical and dense methods on task-relevant data. It does not establish a winner for Japanese learning articles.

## Decision

Adopt optional [harness guidance](../docs/patterns/evidence-led-harness.md) as an operational method, and introduce [retrieval evaluation](../docs/patterns/retrieval-evaluation.md) as a candidate pilot pattern. Keep AGENTS.md and durable principles unchanged. Update discovery links and audit/template checklists only. Defer broad migration, automated memory, multi-agent orchestration and specific storage/model/transport decisions. No child-agent benchmark has run; no performance gains claimed. Revisit after the article-search pilot with versioned baseline and results.
