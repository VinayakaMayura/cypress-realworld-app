---
feature_name: Reports & Insights
feature_slug: AI-75-reports-insights
spec_id: SPEC-002
artifact_type: tests
status: draft
sourceSpecSha: null
sourceTechSpecSha: null
---

# Test Cases: Transaction CSV Export (SPEC-002)

## 1. Test Cases

Amounts in the Concrete Data column are integer cents unless a dollar sign is shown. CSV examples show the file text with the byte-order mark left out for readability.

#### EXP-001 (download action)

| Test ID | Type | Given | When | Then | Concrete Data / Expected Value | Priority | Test Level | Repo(s) | Scope Tier | Origin |
|---|---|---|---|---|---|---|---|---|---|---|
| SPEC-002-TC01 | Positive | The user is on the Reports page | They use the download action | A CSV file downloads | User Ted on /reports with March 2026 selected. The download is named `transactions-2026-03-01-2026-03-31.csv`. | P1 | e2e | cypress-realworld-app | package-level | spec.md §10 (AC-EXP-001) |
| SPEC-002-TC02 | Negative | A visitor who is not signed in | They request the export address directly | No file is returned | No session. GET /reports/export returns status 401 and `{ "error": "Unauthorized" }`. | P1 | api | cypress-realworld-app | spec-level | spec.md §10 (AC-EXP-002) |

**Provisional / Cross-Repo Risk:** DERIVED (provisional — unconfirmed against real code): cypress-realworld-app — SPEC-002-TC01 and SPEC-002-TC02 match the GET /reports/export row in this spec's tech-spec §3.
**Blocked On:** —
**Suggested Automation Repo:** SPEC-002-TC01: pending resolution (see OP-QA-004). SPEC-002-TC02: pending resolution (see OP-QA-003).
**Automation Status:** not yet authored

#### EXP-002 (range)

| Test ID | Type | Given | When | Then | Concrete Data / Expected Value | Priority | Test Level | Repo(s) | Scope Tier | Origin |
|---|---|---|---|---|---|---|---|---|---|---|
| SPEC-002-TC03 | Positive | Counted transactions in March and in April, range March | They download the file | Only March rows are present | Ted paid 5000 on 2026-03-10 and 2000 on 2026-04-10. The file has a header and one row, for the 2026-03-10 payment. | P0 | api | cypress-realworld-app | package-level | spec.md §10 (AC-EXP-003) |
| SPEC-002-BC01 | Boundary | A counted transaction on the last day of the range | They download the file | It is in the file | Payment of 1000 at 2026-03-31T23:59:59.999Z. Range ends 2026-03-31T23:59:59.999Z. The row is present. | P0 | unit | cypress-realworld-app | package-level | spec.md §10 (AC-EXP-004) |
| SPEC-002-TC04 | Negative | A counted transaction the day after the end date | They download the file | It is not in the file | Payment of 1500 at 2026-04-01T00:00:00.000Z. The file holds only the header row. | P0 | unit | cypress-realworld-app | package-level | spec.md §10 (AC-EXP-005) |

**Provisional / Cross-Repo Risk:** DERIVED (provisional — unconfirmed against real code): cypress-realworld-app — these rows match the GET /reports/export row in this spec's tech-spec §3.
**Blocked On:** —
**Suggested Automation Repo:** SPEC-002-TC03: pending resolution (see OP-QA-003). SPEC-002-BC01 and SPEC-002-TC04: —
**Automation Status:** SPEC-002-TC03: not yet authored. SPEC-002-BC01 and SPEC-002-TC04: skipped-not-applicable

#### EXP-003 (row content)

| Test ID | Type | Given | When | Then | Concrete Data / Expected Value | Priority | Test Level | Repo(s) | Scope Tier | Origin |
|---|---|---|---|---|---|---|---|---|---|---|
| SPEC-002-TC05 | Positive | One completed payment | They download the file | A header row and one correct row | Ted paid Ana Smith 1250 on 2026-03-05, described "Lunch". File text: `Date,Other person,Direction,Amount,Description` then `2026-03-05,Ana Smith,Sent,12.50,Lunch`. | P0 | api | cypress-realworld-app | package-level | spec.md §10 (AC-EXP-006) |
| SPEC-002-TC06 | Positive | The user accepted a request | They download the file | The row shows the payer's direction | Ted accepted an 800 request from Ben. The row shows other person Ben Jones, direction Sent, amount 8.00. | P0 | unit | cypress-realworld-app | spec-level | spec.md §10 (AC-EXP-007) |
| SPEC-002-BC02 | Boundary | A description with a comma and quotes | They download the file | It stays in one cell | Description `Pizza, "large"`. The cell is written `"Pizza, ""large"""`. | P0 | unit | cypress-realworld-app | spec-level | spec.md §10 (AC-EXP-008) |

**Provisional / Cross-Repo Risk:** DERIVED (provisional — unconfirmed against real code): cypress-realworld-app — SPEC-002-TC05 matches the GET /reports/export row in this spec's tech-spec §3.
**Blocked On:** OP-EXP-002 (date and amount format are open), OP-TECH-004
**Suggested Automation Repo:** SPEC-002-TC05: pending resolution (see OP-QA-003). SPEC-002-TC06 and SPEC-002-BC02: —
**Automation Status:** SPEC-002-TC05: not yet authored. SPEC-002-TC06 and SPEC-002-BC02: skipped-not-applicable

#### EXP-004 (counted transactions only)

| Test ID | Type | Given | When | Then | Concrete Data / Expected Value | Priority | Test Level | Repo(s) | Scope Tier | Origin |
|---|---|---|---|---|---|---|---|---|---|---|
| SPEC-002-TC07 | Negative | A pending request and a rejected request | They download the file | Neither is in the file | Pending request 3000. Rejected request 2000, stored as complete. The file holds only the header row. | P0 | unit | cypress-realworld-app | package-level | spec.md §10 (AC-EXP-009) |
| SPEC-002-TC08 | Positive | A completed payment and an accepted request | They download the file | Both are in the file | Payment 5000 and accepted request 2500. The file has a header and two rows. | P0 | unit | cypress-realworld-app | package-level | spec.md §10 (AC-EXP-010) |
| SPEC-002-BC03 | Boundary | No counted transaction in the range | They download the file | Only the header row | A user with no counted transaction. The file text is exactly the header line. | P1 | unit | cypress-realworld-app | spec-level | spec.md §10 (AC-EXP-011) |

**Provisional / Cross-Repo Risk:** None
**Blocked On:** OP-EXP-001
**Suggested Automation Repo:** —
**Automation Status:** skipped-not-applicable

#### NFR-EXP-01 (opens in Excel and Google Sheets)

| Test ID | Type | Given | When | Then | Concrete Data / Expected Value | Priority | Test Level | Repo(s) | Scope Tier | Origin |
|---|---|---|---|---|---|---|---|---|---|---|
| SPEC-002-TC09 | Positive | A file with a non-ASCII name | The file is built | It carries the encoding both tools need | Other person "José Núñez". The file starts with the bytes EF BB BF and ends each line with CRLF. | P0 | unit | cypress-realworld-app | spec-level | derived (NFR-EXP-01) |
| SPEC-002-TC10 | Positive | The downloaded file | It is opened in Excel and in Google Sheets | Columns and characters read correctly | Open the SPEC-002-TC05 file and a file holding "José Núñez" in both tools. Five columns, names intact. | P1 | manual-exploratory | cypress-realworld-app | spec-level | derived (NFR-EXP-01) |

**Provisional / Cross-Repo Risk:** None
**Blocked On:** OP-TECH-003
**Suggested Automation Repo:** —
**Automation Status:** skipped-not-applicable

#### NFR-EXP-02 (own data only)

| Test ID | Type | Given | When | Then | Concrete Data / Expected Value | Priority | Test Level | Repo(s) | Scope Tier | Origin |
|---|---|---|---|---|---|---|---|---|---|---|
| SPEC-002-TC11 | Negative | Two users with different counted payments | One user downloads | Only their own rows are in the file | Ted paid 7000. Ana paid 9900. Ted's file has Ted's row only. Adding `userId=<Ana's id>` to the query changes nothing. | P0 | api | cypress-realworld-app | package-level | derived (NFR-EXP-02) |

**Provisional / Cross-Repo Risk:** DERIVED (provisional — unconfirmed against real code): cypress-realworld-app — matches the GET /reports/export row in this spec's tech-spec §3.
**Blocked On:** —
**Suggested Automation Repo:** pending resolution (see OP-QA-003)
**Automation Status:** not yet authored

#### NFR-EXP-03 (exact money)

| Test ID | Type | Given | When | Then | Concrete Data / Expected Value | Priority | Test Level | Repo(s) | Scope Tier | Origin |
|---|---|---|---|---|---|---|---|---|---|---|
| SPEC-002-TC12 | Positive | Amounts in cents | The file is built | Each amount is exact | 1999 cents is written `19.99`. 5 cents is written `0.05`. 100000 cents is written `1000.00`. | P1 | unit | cypress-realworld-app | spec-level | derived (NFR-EXP-03) |

**Provisional / Cross-Repo Risk:** None
**Blocked On:** —
**Suggested Automation Repo:** —
**Automation Status:** skipped-not-applicable

## 2. API Payload Contract Assertions

For `GET /reports/export`:

- **Success:** status 200 with header `Content-Type: text/csv; charset=utf-8` and a `Content-Disposition` that starts with `attachment; filename="transactions-`.
- **Body:** the first line is `Date,Other person,Direction,Amount,Description`. Lines end with CRLF.
- **Not signed in:** status 401 with `{ "error": "Unauthorized" }`.
- **Bad request:** a missing `dateRangeStart`, `dateRangeEnd` or `timeZone`, a value that is not valid, or an end before the start returns status 422 with an `errors` array.

## 3. Mock API Contracts for Sister-Spec Dependencies

SPEC-002 depends on SPEC-001 (`sequential-dependency`). A test can stand in for SPEC-001 with this mock until SPEC-001 ships:

- **Counted-transactions selector.** `getCountedTransactionsForUser(userId, { dateRangeStart, dateRangeEnd })` returns the user's counted transactions in the range, newest first. Each item has `id`, `senderId`, `receiverId`, `amount` in cents, `description`, `createdAt`, `status` and `requestStatus`.
- **Payer and payee helpers.** `getPayerId(transaction)` returns the id of the person who paid. `getPayeeId(transaction)` returns the id of the person paid.

## 4. Open QA Points

| **OP ID** | **Category** | **Question** | **Options** | **Recommendation** | **Resolver** | **Priority** |
|---|---|---|---|---|---|---|
| OP-QA-003 | Test Coverage Ambiguity | No manifest tags a QA-automation repo for the `api` surface. This workspace's own `cypress/tests/api` folder holds Cypress API tests. Is `cypress-realworld-app` itself the automation repo for SPEC-002-TC02, TC03, TC05 and TC11? | A: Yes, use this repo's `cypress/tests/api`.<br>B: No. A separate QA repo exists. Name it. | A (HIGH confidence — the folder exists and the Epic names Cypress API tests) | QA | Should resolve before dev |
| OP-QA-004 | Test Coverage Ambiguity | No manifest tags a QA-automation repo for the `e2e` surface. This workspace's own `cypress/tests/ui` folder holds Cypress UI tests. Is `cypress-realworld-app` itself the automation repo for SPEC-002-TC01? | A: Yes, use this repo's `cypress/tests/ui`.<br>B: No. A separate QA repo exists. Name it. | A (HIGH confidence — the folder exists and the Epic names Cypress E2E tests) | QA | Should resolve before dev |
