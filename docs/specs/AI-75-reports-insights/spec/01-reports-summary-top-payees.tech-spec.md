---
feature_name: Reports & Insights
feature_slug: AI-75-reports-insights
spec_id: SPEC-001
source_prd: ba/prds/AI-75-reports-insights/prd.md
team: firstAlt team
artifact_type: tech-spec
status: draft
reviewed_by: Pending
sourceSpecSha: null
---

# Technical Specification: Reports Page, Spending Summary and Top Payees (SPEC-001)

## Review Focus (Tech Lead)

- **Interface Contracts:** one new endpoint, `GET /reports/summary`. It returns totals and the top-payee list together. See §3.
- **Non-Goals:** no CSV, no persisted data, no change to how payments and requests are settled.
- **Technical Open Points:** OP-TECH-001 (does rejecting a request move money), OP-TECH-002 (load-time baseline).
- **Security-Sensitive:** Yes. The endpoint exposes financial figures, so it must be scoped to the signed-in user.
- **Repository Boundaries:** one repository, `cypress-realworld-app`. No new repository.

---

## 1. Proposed Technical Approach

#### RSP-001, RSP-002 (Reports nav item and page)
- **cypress-realworld-app** — [screen/field change] — Pattern: not available in this deployment — Add a Reports item to `src/components/NavDrawer.tsx`, same `ListItem` shape, with `data-test="sidenav-reports"`.
  - Add an exact `/reports` route to `src/containers/PrivateRoutesContainer.tsx`.
  - The route renders a new `src/containers/ReportsContainer.tsx`. The private-route guard already blocks signed-out visitors.

#### RSP-003, RSP-004 (date range and default month)
- **cypress-realworld-app** — [screen/field change] — Pattern: not available in this deployment — `ReportsContainer` owns the selected range and reuses `src/components/TransactionDateRangeFilter.tsx`. That component takes `filterDateRange`, `dateRangeFilters` and `resetDateRange`.
  - The default range runs from the first to the last day of the current month. The browser computes it.
  - The container sends `dateRangeStart` and `dateRangeEnd` as ISO timestamps on each request.
  - **Day boundaries are open.** The filter converts picked days with `localDateToUTCISOString`, which treats local clock fields as UTC. OP-RSP-008 decides whether Reports keeps that convention or uses true local-time boundaries.

#### RSP-008, RSP-009 (counting rule and direction)
- **cypress-realworld-app** — [data change (derived)] — Pattern: not available in this deployment — One selector decides what counts. SPEC-002 reuses it.
  - Add pure helpers to `src/utils/transactionUtils.ts`: `isCountedTransaction`, `getPayerId` and `getPayeeId`.
  - A payment counts when its status is complete. A request counts only when its request status is accepted.
  - For a payment the sender pays. For an accepted request the receiver pays the sender.
  - Add `getCountedTransactionsForUser` to `backend/database.ts`. It builds on `getTransactionsForUserByObj` and `transactionsWithinDateRange`.
  - Never test the status alone. `updateTransactionById` sets status to complete on every request edit, so rejected requests are stored as complete.

#### RSP-005, RSP-006, RSP-007 (totals)
- **cypress-realworld-app** — [API/contract change] — Pattern: not available in this deployment — A new endpoint returns the three totals. See §3.
  - Total sent adds the counted amounts where the user is the payer. Total received adds those where the user is the payee. Net change is received minus sent.
  - All sums use integer cents. A new `SpendingSummary` component shows them with the existing `formatAmount`.

#### RSP-010, RSP-011 (explanatory note and zero state)
- **cypress-realworld-app** — [screen/field change] — Pattern: not available in this deployment — `SpendingSummary` always shows the note about what counts.
  - When no counted transaction exists, the same component shows $0.00 for each total and a no-activity message.

#### RSP-012, RSP-013, RSP-014 (top-payees list)
- **cypress-realworld-app** — [API/contract change] — Pattern: not available in this deployment — The same endpoint returns `topPayees`, up to five entries.
  - Group the user's counted payments by payee and add the cents. Sort by total, highest first.
  - Take each name from the existing `getFullNameForUser`. A new `TopPayeesList` component shows name and amount.
  - How to order equal totals is open. See OP-RSP-004.

#### RSP-015 (counting rule for the ranking)
- **cypress-realworld-app** — [validation rule] — Pattern: not available in this deployment — The ranking reads the counted-transactions selector built for RSP-008 and RSP-009.
  - It never counts on its own, so the list cannot drift from the totals.

#### RSP-016 (empty list message)
- **cypress-realworld-app** — [screen/field change] — Pattern: not available in this deployment — `TopPayeesList` shows a message when `topPayees` is empty.

#### NFR-RSP-01 (load time)
- **cypress-realworld-app** — [no interface implication] — Pattern: not available in this deployment — The endpoint filters and sums in memory over the lowdb data, the same way the feeds do.
  - No target exists yet. See OP-TECH-002.

#### NFR-RSP-02 (own data only)
- **cypress-realworld-app** — [validation rule] — Pattern: not available in this deployment — The route uses `ensureAuthenticated` and reads the user id from `req.user`.
  - It takes no user id from the request, so one user cannot ask for another's figures.

#### NFR-RSP-03 (whole cents)
- **cypress-realworld-app** — [data change (derived)] — Pattern: not available in this deployment — Sums use the integer cents already stored. The response carries cents.
  - The UI converts to dollars with `formatAmount`. No floating-point arithmetic touches money.

## 2. Goals & Non-Goals

- **Goals:**
  - One endpoint returns totals and the top payees for one range.
  - One selector decides what counts, for this spec and for SPEC-002.
  - The pure rules are unit-testable without a server.
- **Non-Goals:**
  - No CSV or file download. SPEC-002 owns it.
  - No stored data and no change to settlement.
  - No second counting implementation in the UI.
- **Known Risks Not Addressed (pre-existing, PRD-accepted):** the backend runs its balance transfer for any stored request, so rejecting a request may move money. This change does not fix it. See OP-TECH-001.

## 3. Interface & Contract Discovery — this spec's own, local-only interfaces

| Interface / Endpoint | Producing Service | Consumer Service | Current Contract Status | Required Enhancements / Payload Changes | Requirement ID(s) |
|---|---|---|---|---|---|
| GET /reports/summary | Express API | React app | New | Whole endpoint is new | SPEC-001: RSP-003, RSP-004, RSP-005, RSP-006, RSP-007, RSP-012, RSP-013, RSP-014 |

**GET /reports/summary — New.** Auth is required.

- **Query:** `dateRangeStart` and `dateRangeEnd`, both ISO 8601 timestamps. Both are required. The end must not be before the start.
- **Validation:** a new report query validator. The existing `isTransactionQSValidator` checks `rangeStartTs` and `rangeEndTs`, not the names the database functions read, so it cannot be reused. A failure returns the existing 422 response.
- **Response:**

```json
{
  "totalSent": 7000,
  "totalReceived": 3000,
  "netChange": -4000,
  "topPayees": [{ "userId": "t45AiwidW", "fullName": "Cy Doe", "totalPaid": 12000 }]
}
```

- **Rules:** every figure is an integer in cents. `topPayees` holds at most five entries and is empty when the user paid no one.

## 4-5. Microservice Ownership / Data Model — pointer only

See `tech-spec-prd.md` §4 and §5.

## 6. Rollout Blast Radius — this spec's own flag(s)

- **Feature Flag Name:** None. The PRD names no flag.
- **Toggle Strategy:** Not applicable.
- **Fallback Behavior:** Not applicable. The Reports item is simply absent until this ships.

## 7. Technical Open Points & Implementation Risks

### OP-TECH-001: Does rejecting a request move money in the current app?

- **Category:** Data Definition
- **Technical Question:** `updateTransactionById` runs the balance transfer for any stored request, not only an accepted one. Does a rejection move money today?
- **Context:** `context/00-overview/domain-model.md` §10 flags this from a code reading. The seed data stores rejected requests as complete. The counting rule is clear either way, but the answer decides whether "money that moved" matches users' balances.
- **Options & Trade-offs:** A: Check in the running app. If a rejection moves money, raise a defect and keep the rule. B: If totals must match balances, change the rule to follow real movement.
- **Recommendation:** A. Verify first, before any change.
- **Resolver:** Tech Lead
- **Priority:** Should resolve before dev
- **ADR candidate:** No — a behavior check, not a design choice.

### OP-TECH-002: What is the load-time target for the Reports figures?

- **Category:** Performance
- **Technical Question:** What response time should the summary endpoint meet?
- **Context:** The PRD sets no target. The endpoint scans a user's transactions in memory, as the feeds do.
- **Options & Trade-offs:** A: Measure the Everyone feed's response time on the seed data and set the same target. B: Leave it TBD and record the measured value after build.
- **Recommendation:** A
- **Resolver:** Tech Lead
- **Priority:** Should resolve before dev
- **ADR candidate:** No — a measurement, not a design choice.
