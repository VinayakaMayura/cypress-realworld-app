---
feature_name: Reports & Insights
feature_slug: AI-75-reports-insights
source_prd: ba/prds/AI-75-reports-insights/prd.md
confluence_index_page_id: null
confluence_index_url: null
tech_spec_common_confluence_page_id: null
tech_spec_common_confluence_url: null
tests_common_confluence_page_id: null
tests_common_confluence_url: null
team: firstAlt team
status: draft
finalized_at: 2026-12-21T11:57:23Z
spec_generated_summary: "Spec package generated: 2 specs from PRD, 12 product decisions and 4 technical points pending review."
review:
  ba:
    status: reviewed
    reviewed_by: Vinayaka G G
    reviewed_at: 2026-12-21T12:29:00Z
    tokens_used: 16731547
    jira_pushed: false
  tech_lead:
    status: reviewed
    reviewed_by: Vinayaka G G
    reviewed_at: 2026-12-21T13:32:32Z
    tokens_used: 25112064
    pr_raised: false
  architect:
    status: not_applicable
    reviewed_by: null
    reviewed_at: null
    tokens_used: null
  qa:
    status: reviewed
    reviewed_by: Vinayaka G G
    reviewed_at: 2026-12-21T13:23:47Z
    tokens_used: 10191859
  repo_classification:
    status: reviewed
    reviewed_by: Vinayaka G G
    reviewed_at: 2026-12-21T13:06:02Z
---

# Specification Index: Reports & Insights

## 1. Purpose & Scope Summary

Give signed-in users one Reports page. It shows how much money they sent and received in a date range, the five people they paid most, and a CSV download of their transactions.

The package has two specs. SPEC-001 delivers the page, the totals and the top payees. SPEC-002 delivers the CSV export and builds on SPEC-001.

## 2. Decomposition Rationale (3-Agent Consensus)

- Number of generated specs: 2 (dynamic 1..N specs)
- 3-Agent Debate Outcome: Resolved by `aifsd-buildability` veto (Step 0). The other two reviewers proposed one spec and did not show the buildability claim was factually wrong.
- Rationale: One spec would make one code-plan build two independently-new backend capabilities, a JSON aggregation endpoint and a CSV file response. A code search found no CSV or file-download code in `backend/` or `src/`. The CSV work adds a new response type, a serializer that quotes text and file-content tests. Totals and top payees stay together, because they share one counting selector. All three reviewers agreed they must not be split.
- BA Decomposition Nudge: Diverged — the debate adopted two specs and the BA's nudge stated one. The BA was asked after Round 2, accepted the debate's boundary and gave no rebuttal, so no re-run happened. See `decisions.json` (`DEC-RI-001`) for the Round 2 concede and oppose positions.
- Dissent: `review-burden-minimizer` and `evidence-conservative` both argued for one spec. They conceded the code facts and argued only review burden and the absence of stated independent delivery. They named the same fallback cut that was adopted. `evidence-conservative` called that cut grounded.
- Size balance: SPEC-001 carries 16 of this package's 20 requirements (80%), and SPEC-002 carries the other 4. This is the mechanical size flag. The imbalance is deliberate. The debate split off only the independently-new CSV capability and kept Summary and Top Payees together, because they share one counting rule.

## 3. Specification Map

| ID | Spec Title | File Link | Scope Boundary | Depends On | Relationship Type | Deliverable Independently? | Branch / PR |
|---|---|---|---|---|---|---|---|
| SPEC-001 | Reports Page, Spending Summary and Top Payees | [01-reports-summary-top-payees.spec.md](./01-reports-summary-top-payees.spec.md) | Nav item, page, date range, totals, counting rules, top payees | None | — | Yes | — |
| SPEC-002 | Transaction CSV Export | [02-transaction-csv-export.spec.md](./02-transaction-csv-export.spec.md) | CSV download of the user's counted transactions | SPEC-001 | `sequential-dependency` | No — needs SPEC-001's page, date range and counting rule | — |

`sequential-dependency`: SPEC-002 cannot work until SPEC-001's page, date range and counting selector exist. The same classification appears in each spec's §8 and in `tech-spec-prd.md` §1.

## 4. Completeness & Duplication Check

- Backfilled: 0 requirements. Escalated: 0 requirements. Every requirement already had a positive acceptance criterion.
- Duplicates merged: 1. BR-RSP-03 (net change) only restated RSP-007, so its one new qualifier moved into the requirement row and the rule was dropped.
- AC coverage before → after correction: 100% → 100%.
- Precision backfills: 0. Escalations: 3 (OP-RSP-002 which date an accepted request uses, OP-RSP-004 how to order equal totals, OP-RSP-008 day boundaries against the feeds).
- Branch and boundary AC backfills: 0. Overreaching ACs trimmed: 0. Three statements were added so existing ACs rest on stated text (sign-in rule on RSP-001 and EXP-001, header-only file rule on BR-EXP-02).
- In Scope citations backfilled: 0. Bullets promoted to a new requirement: 0. Out of Scope contradictions: 0.
- Context-store gaps found: 1. There is no `context/analysis/` folder, so there is no repo manifest, capability map or engineering profile. Flagged for the owning process. Nothing was patched here.

## 5. Technical Context Reference & Decisions Summary

- Shared Technical Specification: [tech-spec-prd.md](./tech-spec-prd.md)
- Per-Spec Technical Specifications: [01-reports-summary-top-payees.tech-spec.md](./01-reports-summary-top-payees.tech-spec.md), [02-transaction-csv-export.tech-spec.md](./02-transaction-csv-export.tech-spec.md)
- Repository Classification: [impacted-repositories.md](./impacted-repositories.md)
- Test Cases: [test-plan-prd.md](./test-plan-prd.md), [01-reports-summary-top-payees.test-plan.md](./01-reports-summary-top-payees.test-plan.md), [02-transaction-csv-export.test-plan.md](./02-transaction-csv-export.test-plan.md)

**Technical Decisions Summary**

- **Bottom Line:** Nothing here is architecturally novel. The one first for this codebase is a file-download response, which `GET /reports/export` introduces.
- **System Shape:** New services: None. New service-to-service dependency: None. New event boundaries: None. New data-store changes: None, every figure is derived. New frontend surfaces: one Reports page.
- **Decisions That Need Architect-Level Input:** Nothing in this package carries architectural weight beyond Tech-Lead-level detail.
- **Risk Carried Forward:** Rejecting a request may move money in the current app. This package does not change it. See OP-TECH-001.
- **Rollout Blast Radius:** One repository and no feature flag. SPEC-002 builds on files SPEC-001 creates, so SPEC-001 ships first.

## 6. Derivation & Rationale Reference

- Decomposition, per-requirement content and corrections: [spec-derivation-notes.md](./spec-derivation-notes.md)
- Technical decisions and repository classification: [tech-spec-derivation-notes.md](./tech-spec-derivation-notes.md)
- Test scoring, tiering and fixtures: [test-plan-derivation-notes.md](./test-plan-derivation-notes.md)

## 7. Parallel Review Status

| Artifact | Primary Reviewer | Review Focus | Status |
|---|---|---|---|
| 01-reports-summary-top-payees.spec.md, 02-transaction-csv-export.spec.md | BA / Product Owner | Business Rules and Acceptance Criteria | Reviewed by Vinayaka G G (2026-12-21) — Jira push pending. ⚠ AC-EXP-012 was added during Tech Lead review (decision DEC-RI-021) and confirmed by Vinayaka G G for the BA on 2026-12-21. |
| tech-spec-prd.md, 01-reports-summary-top-payees.tech-spec.md, 02-transaction-csv-export.tech-spec.md | Tech Lead / Architect | API Contracts, Latency, Security & Repos | Reviewed by Vinayaka G G (2026-12-21) — PR pending |
| §5's Technical Decisions Summary subsection (above) | Senior Architect | ADR-flagged decisions only | Not Applicable — see `review.architect.status` |
| test-plan-prd.md, 01-reports-summary-top-payees.test-plan.md, 02-transaction-csv-export.test-plan.md | QA | Test Coverage Ambiguity | Reviewed by Vinayaka G G (2026-12-21). `test-plan-prd.md` §4 still lists the four resolved technical points as open. |
| impacted-repositories.md | Tech Lead | Repository Classification Accuracy | Reviewed by Vinayaka G G (2026-12-21) |

## 8. Open Points

Pointer rows only. The full row lives in the owning file.

| ID | Category | Owning Doc | Priority | Status |
|---|---|---|---|---|
| OP-RSP-004 | Business Rule | [01-reports-summary-top-payees.spec.md §9](./01-reports-summary-top-payees.spec.md#9-open-product-decisions-ba--po-decisions-only) | Can resolve during dev | Open |
| OP-RSP-007 | UX Behavior | [01-reports-summary-top-payees.spec.md §9](./01-reports-summary-top-payees.spec.md#9-open-product-decisions-ba--po-decisions-only) | Can resolve during dev | Open |
| OP-EXP-004 | Scope Clarification | [02-transaction-csv-export.spec.md §9](./02-transaction-csv-export.spec.md#9-open-product-decisions-ba--po-decisions-only) | Can resolve during dev | Open |

**Cross-Artifact Drift:** None open. Three rows were raised and resolved during Tech Lead review on 2026-12-21 (DEC-RI-021, DEC-RI-024, DEC-RI-033).
**ADR Candidates:** None yet. No decision in this package is tagged `ADR candidate: Yes`.

## 9. Suggested Jira Structure

- **Epic (PRD-level):** Reports & Insights — **Epic Jira Key:** AI-75
- **Spec work items:**
  - SPEC-001 (Reports Page, Spending Summary and Top Payees) → `01-reports-summary-top-payees.spec.md` — Jira: AI-76
  - SPEC-002 (Transaction CSV Export) → `02-transaction-csv-export.spec.md` — Jira: AI-77
- **Technical Review Handoff** → `tech-spec-prd.md` + both `tech-spec.md` files (Assigned to Tech Lead)
- **QA Review Handoff** → `test-plan-prd.md` + both `test-plan.md` files (Assigned to QA)
