# Rendered-output integrity pilot (2026-12-12 JST)

Status: observed child-project result; reusable improvement candidate, not a new global rule.

## Existing method and evidence

The [repeated-failure validation pattern](../docs/patterns/repeated-failure-validation.md) already covers actual-output checks, staged adoption and explicit verification limits. The [evidence-led harness](../docs/patterns/evidence-led-harness.md) covers baseline, deterministic checks and continuity. No additional always-on instruction is warranted.

The study-site child project introduced a deterministic audit on the generated artifact rather than inferring correctness from source files. Baseline and follow-up logs: [36 findings](https://github.com/stemtazoo/stemtazoo.github.io/actions/runs/48966454209), [15](https://github.com/stemtazoo/stemtazoo.github.io/actions/runs/48968311897), [1](https://github.com/stemtazoo/stemtazoo.github.io/actions/runs/48972711695). The final [PR preview run 48981056623](https://github.com/stemtazoo/stemtazoo.github.io/actions/runs/48981056623) was directly rechecked: 2,283 study pages, zero candidates, six fixture tests passed, preview job 150653773392 success. Earlier figures are carried forward from recorded logs. Child PR [#1301](https://github.com/stemtazoo/stemtazoo.github.io/pull/1301), head 78a7bedc5e19bb3b4d10d00f457b00d9ebde1c06, merge e4c21e6d3c17a3f9b34433ce8f747f994ed4bae6. Final deployment and independent HTTP/indexing checks remain separate and unverified in this record.

## Candidate pattern

- Detect invariant violations in the actual generated deliverable; retain source and deployment evidence separately.
- Begin with a report-only baseline. Review findings and repair root causes without broad unrelated changes. Keep intentional exceptions and human judgment explicit.
- After a measured clean preview, add a pre-delivery gate for well-defined high-confidence violations; keep ambiguous candidates as warnings. Preserve an independent delivery-stage check.
- Persist diagnostics before the gate fails. Distinguish empty findings, missing report and failed execution. A green delivery job can coexist with a failed nonblocking audit.
- Measure build overhead and coverage before expanding. Path filters, cancellation and artifact retention are project-specific tradeoffs, not universal defaults.
- Use authoritative identifiers, inventory and metadata rather than guessing file paths from public names. Failed lookup is not proof of absence.

## Decision and next validation

Adopt locally as the child workflow; retain as research evidence at Factory level. Other agents that generate search indexes, reports or educational assets may evaluate output invariants using their own domain criteria. Do not automatically migrate them or claim transfer effectiveness. Owner: relevant child maintainer; record a second independent pilot, false positives, runtime/cost and rollback criteria before promoting a new reusable rule. No branch protection changes are implied. The study-site PR preview took approximately 6m41s between fixture completion and audit output; this interval includes build/resource preparation, not scanner-only time. Measure incremental CI cost separately.

Domain-specific code and results remain in the child projects. No vendor research or universal reliability claim is made here.
