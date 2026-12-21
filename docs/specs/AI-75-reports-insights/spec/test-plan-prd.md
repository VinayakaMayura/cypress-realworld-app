---
feature_name: Reports & Insights
feature_slug: AI-75-reports-insights
artifact_type: tests-common
status: draft
---

# Test Cases — Shared Fixtures & Package-Level Scope: Reports & Insights

*Package-level test content shared by SPEC-001 and SPEC-002.*

## 1. Master Requirement Traceability (enrichment over `traceability-matrix.md`)

See `traceability-matrix.md` directly. Nothing to enrich beyond what it states. Each PRD requirement maps to one spec requirement, and each spec requirement has a Test Cases block in its own `test-plan.md`.

## 2. Cross-Spec Integrated Scenarios

SPEC-002 depends on SPEC-001 (`sequential-dependency`). One scenario only makes sense across both.

| Scenario | SPEC-001 Test ID | SPEC-002 Test ID | Repo(s) |
|---|---|---|---|
| The page and the file agree. The same user and range give totals that equal the sum of the file's rows. | SPEC-001-TC10 | SPEC-002-TC08 | cypress-realworld-app |
| An accepted request counts the same way on both. The payer sees it as sent in both places. | SPEC-001-TC15 | SPEC-002-TC06 | cypress-realworld-app |
| A rejected request is left out of both. | SPEC-001-TC12 | SPEC-002-TC07 | cypress-realworld-app |

**Example data for the first scenario.** Ted has a completed payment of 5000 and an accepted request of 2500 in March 2026. The page shows total sent $75.00. The file holds two rows whose amounts are 50.00 and 25.00, and they add to 75.00.

## 3. System Regression Scope

No indirectly impacted repository carries regression risk beyond its own existing coverage. This is a single-repo package. The existing transaction feeds are in the same repo and are not changed. They share `getTransactionsForUserByObj` and `transactionsWithinDateRange`, which this package reuses without editing. Run the existing feed specs (`cypress/tests/ui/transaction-feeds.spec.ts`, `cypress/tests/api/api-transactions.spec.ts`) as a regression check.

## 4. Open Technical Points Carried Forward

| OP-TECH ID | Spec | Test coverage blocked |
|---|---|---|
| OP-TECH-001 | SPEC-001 | None directly. The result decides whether "money that moved" matches balances. |
| OP-TECH-002 | SPEC-001 | SPEC-001-TC25 has no pass or fail target until the baseline is set. |
| OP-TECH-003 | SPEC-002 | SPEC-002-TC09 and SPEC-002-TC10 depend on the encoding choice. |
| OP-TECH-004 | SPEC-002 | SPEC-002-TC05 depends on how the date column learns the time zone. |

## 5. Existing-Feature Regression Scenarios

None — this package touches no previously-documented existing feature. No `context/<domain>/<feature>.md` register exists in this deployment.

## 6. Shared Fixtures

One fixture is reused by both specs: a seeded user with a mix of transactions in one month.

| Fixture | Contents | Used by |
|---|---|---|
| `reports-month-mix` | User Ted. A completed payment of 5000 to Ana. An accepted request of 2500 from Eli, accepted by Ted. A pending request of 3000. A rejected request of 2000, stored as complete. One payment of 4000, status pending. All dated in March 2026. | SPEC-001-TC10 to TC13, SPEC-001-TC22, SPEC-002-TC03, SPEC-002-TC07, SPEC-002-TC08 |

Define the fixture once and cite it from each spec's own Test Cases.
