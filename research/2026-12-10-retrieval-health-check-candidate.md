# Retrieval health check — candidate, 2026-12-10

Scope: exploratory evidence from a child-project retrieval pilot. Detailed provenance is maintained by the project owner.

Observed in the pilot: search and source enumeration disagreed on known-existing material, and path-only matching missed expected results for language-specific queries. No human-reviewed held-out evidence or causal attribution.

Candidate A — independent retrieval health probes: choose a small versioned set of known-existing objects, verify against the authoritative store, then compare search responses. Distinguish empty response, unavailable service, incomplete or stale index and genuine no-match. Record status and source revision; do not let a passing probe certify all retrieval quality.

Candidate B — independent inventory recovery: where a deterministic enumerator exists, use it to establish coverage and detect mismatches, not as a substitute for semantic search. Compare stable IDs and content hashes. Validate that enumeration is not truncated and does not bypass access control.

Candidate C — language-aware negative control: test a deliberately limited retrieval method on identical development examples to expose representation gaps before adding complex tooling. Separate implementation parity, ranking performance and end-to-end judgment.

Existing [retrieval evaluation](../docs/patterns/retrieval-evaluation.md) and [evidence-led harness](../docs/patterns/evidence-led-harness.md) already cover failure semantics. Do not duplicate these as new global instructions.

Decision: retain candidates for further trials; do not promote. Consider other child agents only if a measured retrieval gap exists. Owner: Agent Factory maintainer, with evidence supplied by child pilot. Next: verify Python implementation, repeat on full text and reviewed held-out labels; test a second independent project before considering promotion. Reject or revise if probes provide misleading assurance, inventory coverage is incomplete or maintenance costs outweigh benefit. No automatic migration.

Initial audit: child proposal has concise always-on instructions, separates workflow, project handoff, evaluation fixtures and deterministic scripts; authority remains read-only for original article content. Open checks are listed in child handoff. No claims of deployed retrieval, validated semantic improvements or selected storage/MCP.

## Follow-up: CI evidence reviewed, 2026-12-10

Pilot CI confirmed pinned inventory and implementation parity. Lexical variants improved retrieval on the same provisional queries; exclusions still needed classification. No held-out or independent-project validation.

Candidate D — distinguish execution success, evidence accessibility and quality acceptance. A green workflow can establish execution, not semantic quality or completeness. Persist compact metric summaries, corpus accounting, run/source identifiers, artifact expiry, unresolved coverage and next owner in the child handoff. Prefer small reviewable evidence over duplicating raw domain data in the factory. Here the artifact contained the metrics but the log did not; the previous handoff still described execution as pending. Review whether a machine-generated summary improves future handoffs before promoting this candidate. Candidate C gains implementation-parity evidence only; retain A–D as candidates, no global rule or template change. Independent validation and reviewed held-out labels remain required.

## Follow-up: deterministic coverage audit, 2026-12-10

An inventory audit and bounded sample exposed an unsupported URL representation. A narrow parser fix and regression checks resolved the remaining structural exceptions on the same inventory. This does not demonstrate live redirects, semantic relevance or labor savings.

Candidate E — batch deterministic verification followed by bounded exception review. Reuse a verified inventory, classify with explicit evidence, retain unresolved cases, sample the failures to diagnose representation gaps, make a narrow parser change with regression tests, rerun the identical inventory, and reconcile all counts. Do not assume an unrecognized representation indicates missing content. Prefer this to repeated individual retrieval when a batch runtime is available. Child owns parser and fixtures; factory keeps candidate only. Potential second trials: analytics export validation or article audit. No global instruction changes; independent validation remains pending.

## Follow-up: composition and dense retrieval, 2026-12-11

The strongest lexical baseline outperformed the tested fixed fusion and metadata-only dense variant on provisional queries. Dense search returned candidates for synthetic negative probes. Different input representations and the absence of blind, human-reviewed labels limit the finding.

Candidate F — compare added complexity against the strongest constituent and control information representation as well as corpus/query revision. Report resource costs and failed candidate results; do not equate successful execution with better retrieval or high cosine with calibrated relevance. Distinguish raw ranking from an abstention decision; test negative probes without using them as proven no-match labels. Child owns model/configuration and subsequent chunk comparison. Retain as candidate; independent-project validation and fresh reviewed labels remain required. No global rule or template changes.

## Follow-up: complementary retrieval and staged escalation, 2026-12-11

Chunk-based hybrid retrieval recovered a missed target but also regressed some ranks and exceeded the proposed latency budget. Synthetic negative probes still returned candidates. No acceptance or generalization claim.

Candidate G — distinguish default low-cost retrieval from explicitly requested higher-recall investigation when complementary methods trade rank quality, coverage and latency. Return stage and unresolved-candidate status; never use uncalibrated scores as proof of absence. Preserve the stronger baseline, measure escalation benefit and cost, and separately verify freshness and incremental reuse. The pilot added explicit routing and proposed immutable index snapshots; automatic escalation and delta execution are unvalidated. Candidate only; independent-project evidence and human-reviewed blind evaluation remain required. No global rule promotion.

## Follow-up: persistent deterministic work reuse, 2026-12-11

A verified snapshot reused same-revision intermediate outputs and matched the original outputs and development rankings. Update-only timing excluded ingestion, model loading and transfer; it does not demonstrate changed-input correctness or end-to-end speedup. Expiring CI artifacts are not production storage.

Candidate H — persist expensive deterministic intermediate outputs with a compatibility fingerprint that binds input identity, implementation and resolved dependencies; verify source coverage and payload hashes before reuse, preserve previous valid generation on failure, compare reused outputs against a clean rebuild. Distinguish same-input reuse from changed-input equivalence, component timings from end-to-end costs, and accidental corruption detection from authenticity. For a two-revision comparison, compare a restored-and-updated artifact with an independent clean rebuild of the second revision. Actual changed-input results, fresh human-reviewed search evaluation, operational durability and independent-project validation remain pending. Research candidate only; no global rule or template change.

## Follow-up: portable deterministic execution across sessions, 2026-12-12

Pilot observations distinguished verified cross-session artifact selection and read-back from executing the original implementation. This is bounded child evidence, not an independent replication or proof of unattended publication.

Candidate I — portable verified deterministic runtime. Separate persistent data, trusted executable implementation, reviewed generation registry and orchestration. Resolve code at one trusted revision; verify transferred bytes against independently obtained expected identities; select a unique registered generation before materialization; verify outer and inner data digests and compatibility before execution. Prefer original deterministic functions over an assistant's reconstruction. If exact bytes, dependencies, storage access or compatibility cannot be established, stop and report the failed stage rather than silently substituting code or falling back to older data. Record separately connector discovery, materialization, byte verification, original execution, freshness, semantic quality, timing and scheduled capabilities. Digest checks establish identity against trusted evidence, not authenticity by themselves. Storage/connector support is runtime-specific, not a universal product guarantee. Compare same-revision outputs; do not require ranking equality across different corpora. Preserve old verified data on failed publication, avoid unapproved deletion and keep registry promotion reviewed. Candidate only: test in another child project before promotion into shared patterns or global instructions. No global/template changes.

## Follow-up: shared relevance pool and archived evaluation replay, 2026-12-15

The pilot reconciled pooled judgments and replayed metrics from archived ranked outputs without regenerating embeddings. Small development samples and provisional labels do not establish held-out quality.

Candidate J — pool and reconcile judgments across competing methods. Keep query/document identity and source version fixed, deduplicate across method rankings, hide method and rank in review queue where feasible, preserve unknown relevance rather than assigning zero, and check exact membership, duplicate/missing keys and source hashes before scoring. Separate semantic relevance from explicit scope compliance; a relevant document outside requested scope can be useful for a separate cross-scope investigation. Recompute all methods on the same pooled denominator when new candidates are reviewed; do not compare nDCG from different pools as a ranking regression. Preserve label revisions and reviewer provenance. Human-independent assessment still required. Reference-text confounding is a hypothesis, not proven causation.

Candidate K — separate expensive retrieval execution from judgment and metric replay. Preserve immutable ranked outputs, configuration and source identities; bind archived replay to verified digest and validate schema, membership and unchanged baseline rankings. Reuse original deterministic scoring functions. This child CI replay successfully avoided a fresh embedding build; no measured end-to-end speedup claimed. Archive retention/access must be explicit; fail closed if unavailable, and retain durable compact summaries. Replay is appropriate for label-only changes, not changed retrieval configuration or source. Complement candidates D/H/I rather than adding global rules.

Potential second trial: an independent project with comparable labeled evaluation. Keep project-specific metrics and thresholds with their owner. Retain J/K as research candidates rather than adopted rules.
