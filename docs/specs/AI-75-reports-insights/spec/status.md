---
id: AI-75-reports-insights
created_at: 2026-12-21T11:57:23Z
comments: []
history:
  - from: null
    to: SPEC_GENERATED
    cycle: 1
    trigger: PRD_TO_SPEC_RUN
    produced_by: gs:prd-to-spec
    skill_version: "gatestream 0.10.2"
    timestamp: 2026-12-21T11:57:23Z
    tokens_used: 29726141
    duration_seconds: 1364
    pipeline_metadata:
      decomposition_outcome: "resolved by aifsd-buildability veto on N=2; BA accepted after Nudge-Conflict Escalation"
      regeneration_mode: initial
  - from: SPEC_GENERATED
    to: TECH_SPEC_GENERATED
    cycle: 1
    trigger: TECH_SPEC_AUTHORED
    produced_by: gs:prd-to-spec
    skill_version: "gatestream 0.10.2"
    timestamp: 2026-12-21T11:57:23Z
    tokens_used: null
    cost_used_usd: null
    duration_seconds: null
    pipeline_metadata:
      buildability_reverification: "no mismatch — one repository and no cross-repo edge, so Phase 3's estimate held"
  - from: TECH_SPEC_GENERATED
    to: PENDING_REVIEW
    cycle: 1
    trigger: PACKAGE_FINALIZED
    produced_by: gs:prd-to-spec
    skill_version: "gatestream 0.10.2"
    timestamp: 2026-12-21T11:57:23Z
    tokens_used: null
    cost_used_usd: null
    duration_seconds: null
  - from: PENDING_REVIEW
    to: BA_REVIEWED
    cycle: 1
    trigger: BA_REVIEW_COMPLETE
    produced_by: gs:spec-review-assistant
    skill_version: "gatestream 0.10.2"
    timestamp: 2026-12-21T12:29:00Z
    tokens_used: 16731547
    duration_seconds: 937
  - from: BA_REVIEWED
    to: TECH_REVIEWED
    cycle: 1
    trigger: TECH_REVIEW_COMPLETE
    produced_by: gs:tech-spec-review-assistant
    skill_version: "gatestream 0.10.2"
    timestamp: 2026-12-21T13:32:32Z
    tokens_used: 25112064
    duration_seconds: 2242
---

# Status — Reports & Insights spec package (AI-75)

Pre-ticket ledger for this spec package. Its own history is separate from the PRD's ledger.

## References

| Artifact | Path | Produced by | Status |
|---|---|---|---|
| Source PRD | ../../../../ba/prds/AI-75-reports-insights/prd.md | BA | source of truth |
| Upstream PRD Ledger | ../../../../ba/prds/AI-75-reports-insights/status.md | prd-drafting/prd-review | tracks PRD authoring/review — not duplicated here |
| Spec Index | spec-index.md | gs:prd-to-spec | draft |
| Feature Spec(s) | 01-reports-summary-top-payees.spec.md, 02-transaction-csv-export.spec.md | gs:prd-to-spec | Pending BA Review |
| Shared Technical Specification | tech-spec-prd.md | gs:prd-to-spec | Pending Tech Lead Review |
| Per-Spec Technical Specification(s) | 01-reports-summary-top-payees.tech-spec.md, 02-transaction-csv-export.tech-spec.md | gs:prd-to-spec | Pending Tech Lead Review |
| Repository Classification | impacted-repositories.md | gs:prd-to-spec | draft |
| Test Cases | test-plan-prd.md, 01-reports-summary-top-payees.test-plan.md, 02-transaction-csv-export.test-plan.md | gs:prd-to-spec | draft |
