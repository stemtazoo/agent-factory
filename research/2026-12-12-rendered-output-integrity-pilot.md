# Rendered-output integrity pilot (2026-12-12 JST)

Status: observed child-project result; reusable improvement candidate, not a new global rule.

## Existing method and evidence

The [repeated-failure validation pattern](../docs/patterns/repeated-failure-validation.md) already covers actual-output checks, staged adoption and explicit verification limits. The [evidence-led harness](../docs/patterns/evidence-led-harness.md) covers baseline, deterministic checks and continuity. No additional always-on instruction is warranted.

A child project audited generated output rather than inferring correctness from source. Iterative checks and fixes produced a clean preview on the observed corpus. Preview evidence does not establish deployment, live HTTP behavior or indexing.

## Candidate pattern

- Detect invariant violations in the actual generated deliverable; retain source and deployment evidence separately.
- Begin with a report-only baseline. Review findings and repair root causes without broad unrelated changes. Keep intentional exceptions and human judgment explicit.
- After a measured clean preview, add a pre-delivery gate for well-defined high-confidence violations; keep ambiguous candidates as warnings. Preserve an independent delivery-stage check.
- Persist diagnostics before the gate fails. Distinguish empty findings, missing report and failed execution. A green delivery job can coexist with a failed nonblocking audit.
- Measure build overhead and coverage before expanding. Path filters, cancellation and artifact retention are project-specific tradeoffs, not universal defaults.
- Use authoritative identifiers, inventory and metadata rather than guessing file paths from public names. Failed lookup is not proof of absence.

## Decision and next validation

Adopt locally as the child workflow; retain as research evidence at Factory level. Other agents that generate search indexes, reports or educational assets may evaluate output invariants using their own domain criteria. Do not automatically migrate them or claim transfer effectiveness. Owner: relevant child maintainer; record a second independent pilot, false positives, runtime/cost and rollback criteria before promoting a new reusable rule. No branch protection changes are implied. Preview timing included build and resource preparation. Measure incremental audit cost separately.

Domain-specific code and results remain in the child projects. No vendor research or universal reliability claim is made here.
