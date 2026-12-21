---
status: not_started
---

# Test Derivation & Decision Rationale: Reports & Insights

## 1. Precision Backfills

Only the backfills that shaped a test's own data are listed.

- **Time zone boundary (SPEC-001-BC02):** the test uses Pacific/Auckland, which is UTC+13 on 1 April 2026. The local clock reads 00:30 on 1 April while UTC reads 11:30 on 31 March. That gap makes the browser time zone matter. This depends on OP-RSP-008.
- **Rejected requests stored as complete (SPEC-001-TC12, SPEC-002-TC07):** the data mirrors the seed pattern, `status` complete with `requestStatus` rejected. A test with a plain "rejected" status would miss the defect the counting rule guards against.
- **CSV values (SPEC-002-TC05, TC12):** the date as `2026-03-05` and the amount as `12.50` are assumed formats. They are DERIVED from the open OP-EXP-002 defaults. A format change changes only these expected values.
- **No-activity message (SPEC-001-TC17):** the spec says "a no-activity message" without wording. The test checks for the words "No activity". That wording is assumed and DERIVED.

## 2. Scope-Tier Rationale

### D-01: SPEC-002 rows that need SPEC-001 are `package-level` (SPEC-002 test plan §1)

**Decision:** SPEC-002-TC01, TC03, BC01, TC04, TC05, TC07, TC08 and TC11 are `package-level`.
**Rationale:** these rows depend on the counted-transactions selector and the Reports page that SPEC-001 builds. The mock contract in SPEC-002's §3 lets them run early. They are only fully real once SPEC-001 has shipped.
**Alternatives considered:**
- Tag them `contract-level` and test against the mock alone. Rejected, because the risk is that the selector and the file disagree, and a mock cannot show that.

### D-02: Priority and Test Level scoring

The risk rubric gives P0 where probability is high and impact is medium-high or high.

- **P0 clusters:** the counting rule, request direction, the totals, the ranking, the range boundaries, the default month, the CSV content and the own-data checks. All of it is first-time logic. A wrong figure is a user-facing incorrect result with no easy self-service recovery.
- **P1:** the sign-in checks, the page opening, the name and amount display, the net-change zero case and the Excel and Sheets check.
- **P2 and P3:** the nav item, the zero-state messages and the explanatory note. Those are cosmetic or have an easy retry.
- **Test Level:** logic that lives in one function is `unit`. Request and response contracts are `api`. Behavior seen through screens is `e2e`. The rubric has no separate component level, so Cypress component tests count as `e2e`.

## 3. Shared-Fixture Classification Rationale

The `reports-month-mix` fixture is shared because SPEC-001-TC10 to TC13 and TC22, and SPEC-002-TC03, TC07 and TC08, all need the same mix of completed, accepted, pending and rejected transactions. Defining it once keeps the two specs' counting tests on identical data.

## 4. Provisional Cross-Repo Tags — Original State

Each of these carries `DERIVED (provisional — unconfirmed against real code): cypress-realworld-app` because the requirement matches a §3 interface row. With one repository, no cross-repo risk is expected. The tag stays until `qa-test-plan-generation` checks it at PLAN.

- SPEC-001: TC04, BC01, TC05 (RSP-003). TC06, BC02 (RSP-004). TC07 (RSP-005). TC08 (RSP-006). TC09, BC03 (RSP-007). TC19, BC04 (RSP-012). TC20 (RSP-013). TC21 (RSP-014).
- SPEC-002: TC01, TC02 (EXP-001). TC03, BC01, TC04 (EXP-002). TC05 (EXP-003). TC11 (NFR-EXP-02).

## 5. QA-Automation Candidate Pool (Step 6.1b)

This deployment has no `repo-manifest.csv`, so the candidate pool is empty for both the `api` and the `e2e` surface. Every `api` and `e2e` Test Case therefore reads "pending resolution". Four Open QA Points ask the same question per spec and surface: whether `cypress-realworld-app` itself, whose `cypress/tests/api` and `cypress/tests/ui` folders hold Cypress tests, is the automation repo. Rows with `unit` or `manual-exploratory` levels never query the pool.

## 6. Resolution Entries (appended by `test-plan-review-walkthrough`)

None yet.
