# Impacted Repositories: Reports & Insights

*A mechanical rollup of every requirement's own Technical Approach block in each sibling `tech-spec.md` §1. It is not a second classification.*

This deployment has no `repo-manifest.csv` and no engineering profile. Only the workspace's own repository could be checked against real code. No other repository is named, because none is evidenced.

## 9.1 Directly Impacted Repositories

| **Repository** | **Requirement IDs** | **Tier** | **Evidence** | **Confidence Marker** | **Repo Status** |
|---|---|---|---|---|---|
| cypress-realworld-app | RSP-001, RSP-002, RSP-003, RSP-004, RSP-005, RSP-006, RSP-007, RSP-008, RSP-009, RSP-010, RSP-011, RSP-012, RSP-013, RSP-014, RSP-015, RSP-016, NFR-RSP-01, NFR-RSP-02, NFR-RSP-03, EXP-001, EXP-002, EXP-003, EXP-004, NFR-EXP-01, NFR-EXP-02, NFR-EXP-03 | DIRECT | Direct code inspection. The nav drawer (`src/components/NavDrawer.tsx`), the private routes (`src/containers/PrivateRoutesContainer.tsx`), the transaction data layer (`backend/database.ts`), the route mounting (`backend/app.ts`), the query validators (`backend/validators.ts`) and the amount helpers (`src/utils/transactionUtils.ts`) all live here. | EVIDENCE | existing |

## 9.2 Indirectly Impacted Repositories

None identified. No other repository is known to this deployment.

## 9.3 Excluded Repositories

None identified. No other repository is known to this deployment.

## 9.4 QA-Automation Repos

None resolved yet — see `01-reports-summary-top-payees.test-plan.md` §4 and `02-transaction-csv-export.test-plan.md` §4 (Open QA Points).

The workspace's own `cypress/tests/api` and `cypress/tests/ui` folders hold Cypress tests. No manifest row tags them as a QA-automation repo, so the package asks QA to confirm.
