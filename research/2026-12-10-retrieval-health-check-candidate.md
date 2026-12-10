# Retrieval health check — candidate, 2026-12-10

Evidence: [child pilot PR 1](https://github.com/stemtazoo/study-site-search/pull/1), not yet merged. Domain-specific query labels, ranked results and inventory remain in that child repository. Source revision deaac18376f3df433b6d1a1aac65a9b2e892c9b0.

Observed: connector searches for six known existing articles returned zero results; direct source reads succeeded. An independent nontruncated Git tree inventory was available. A path-only token-overlap diagnostic over 2,265 Markdown paths hit 2/10 provisional development targets at rank one; eight Japanese-containing queries missed. The latter was executed in JavaScript; Python parity and timing are not verified. No human-reviewed held-out dataset, full-text baseline or causal attribution yet.

Candidate A — independent retrieval health probes: choose a small versioned set of known-existing objects, verify against the authoritative store, then compare search responses. Distinguish empty response, unavailable service, incomplete or stale index and genuine no-match. Record status and source revision; do not let a passing probe certify all retrieval quality.

Candidate B — independent inventory recovery: where a deterministic enumerator exists, use it to establish coverage and detect mismatches, not as a substitute for semantic search. Compare stable IDs and content hashes. Validate that enumeration is not truncated and does not bypass access control.

Candidate C — language-aware negative control: test a deliberately limited retrieval method on identical development examples to expose representation gaps before adding complex tooling. Separate implementation parity, ranking performance and end-to-end judgment.

Existing [retrieval evaluation](../docs/patterns/retrieval-evaluation.md) and [evidence-led harness](../docs/patterns/evidence-led-harness.md) already cover failure semantics. Do not duplicate these as new global instructions.

Decision: retain candidates for further trials; do not promote. Potential consumers: study-site-audit and study-site-analytics when they retrieve repositories or reports; other child agents only if a measured retrieval gap exists. Owner: Agent Factory maintainer, with evidence supplied by child pilot. Next: verify Python implementation, repeat on full text and reviewed held-out labels; test a second independent project before considering promotion. Reject or revise if probes provide misleading assurance, inventory coverage is incomplete or maintenance costs outweigh benefit. No automatic migration.

Initial audit: child proposal has concise always-on instructions, separates workflow, project handoff, evaluation fixtures and deterministic scripts; authority remains read-only for original article content. Open checks are listed in child handoff. No claims of deployed retrieval, validated semantic improvements or selected storage/MCP.
