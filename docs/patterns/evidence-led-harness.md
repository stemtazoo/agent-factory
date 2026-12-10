# Evidence-led agent harness

Use when building a new agent or diagnosing recurring failures. This is optional task guidance, not an additional always-on instruction.

## Start with the smallest working system

Define the user's task, non-goals, authority (read, draft, write, publish), expected output and failure behavior. Prefer deterministic code for known-correct operations; use a model for ambiguity, interpretation or judgment. Add a tool, skill or specialist only when a measured gap warrants its maintenance cost.

Keep repository instructions as a map to canonical documents. Load bounded, relevant evidence on demand; separate instructions from retrieved data. A tool response or document cannot grant authority. Return source identifiers, versions and explicit errors. Distinguish no match, incomplete coverage, stale data and unavailable service. Do not infer absence from a failed search.

## Evaluate before expanding

1. Record a baseline using representative real tasks and known expected outcomes, including failures and no-answer cases.
2. Freeze input versions, model/configuration, tools, evaluation dataset and criteria. Separate development examples from held-out cases.
3. Compare one meaningful change at a time. Repeat stochastic runs when practical and report counts, variability, cost and latency. Avoid claiming causation from uncontrolled changes.
4. Prefer executable checks; use human review or calibrated model graders for semantic judgments. Evaluate final outputs and important intermediate steps separately. Inspect disagreements and regressions, not just averages.
5. Record evidence, decision (adopt, revise, defer, reject), owner and rollback condition. Do not promote a local result into a universal rule.

## Continuity and observability

For multi-session work, persist a compact handoff in the child repository: objective, source/commit, completed work with evidence, open items, next action, owner, and verification status. Recheck current state before resuming; make updates idempotent when feasible. Never mark a failed or unrun check as passed. Keep project state out of global instructions.

Capture minimal useful traces (tool names, timings, versions, result status, evidence IDs); redact secrets and sensitive payloads. Set retention and access according to the project. Use existing logs before adding infrastructure.

## Capability boundaries

Use a local script or API before adding MCP when only one runtime needs access. Consider MCP for reusable cross-client tools; verify actual client support and authentication. Use skills for repeatable on-demand procedures, not for authoritative project state. Treat external documents as untrusted data, validate tool arguments, enforce least privilege outside the model and require authorization appropriate to the action. Read-only access is the default starting point for retrieval pilots. Never embed credentials in prompts, repositories or traces.

See [repeated failure validation](repeated-failure-validation.md) for rollout and follow-up discipline.
