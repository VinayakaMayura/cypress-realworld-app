---
feature_name: Reports & Insights
feature_slug: AI-75-reports-insights
spec_id: SPEC-001
artifact_type: tests
status: draft
sourceSpecSha: null
sourceTechSpecSha: null
---

# Test Cases: Reports Page, Spending Summary and Top Payees (SPEC-001)

## 1. Test Cases

Amounts in the Concrete Data column are integer cents unless a dollar sign is shown. Test users come from the seed data: Ted, Ana, Ben, Cy, Dee and Eli are stand-ins for seeded users.

#### RSP-001 (Reports nav item)

| Test ID | Type | Given | When | Then | Concrete Data / Expected Value | Priority | Test Level | Repo(s) | Scope Tier | Origin |
|---|---|---|---|---|---|---|---|---|---|---|
| SPEC-001-TC01 | Positive | A signed-in user | They open the nav drawer | A Reports item shows with the other items | User Ted. An item with `data-test="sidenav-reports"` shows beside Home, My Account, Bank Accounts and Notifications. | P2 | e2e | cypress-realworld-app | spec-level | spec.md §10 (AC-RSP-001) |
| SPEC-001-TC02 | Negative | A visitor who is not signed in | They open /reports directly | They are asked to sign in and see no report data | No session. Visit /reports. Expect a redirect to /signin and no call to /reports/summary. | P1 | e2e | cypress-realworld-app | spec-level | spec.md §10 (AC-RSP-002) |

**Provisional / Cross-Repo Risk:** None
**Blocked On:** —
**Suggested Automation Repo:** pending resolution (see OP-QA-002)
**Automation Status:** not yet authored

#### RSP-002 (Reports page opens)

| Test ID | Type | Given | When | Then | Concrete Data / Expected Value | Priority | Test Level | Repo(s) | Scope Tier | Origin |
|---|---|---|---|---|---|---|---|---|---|---|
| SPEC-001-TC03 | Positive | A signed-in user | They select Reports | The page opens with the date range, the totals and the top-payees list | Ted selects Reports. The URL is /reports. The date range control, three money totals and the top-payees list all show. | P1 | e2e | cypress-realworld-app | spec-level | spec.md §10 (AC-RSP-003) |

**Provisional / Cross-Repo Risk:** None
**Blocked On:** —
**Suggested Automation Repo:** pending resolution (see OP-QA-002)
**Automation Status:** not yet authored

#### RSP-003 (date range)

| Test ID | Type | Given | When | Then | Concrete Data / Expected Value | Priority | Test Level | Repo(s) | Scope Tier | Origin |
|---|---|---|---|---|---|---|---|---|---|---|
| SPEC-001-TC04 | Positive | Counted activity in March and in April | A range covering only March is chosen | Totals and the top list use March only | Ted paid 5000 on 2026-03-10 and 2000 on 2026-04-10. Range 2026-03-01T00:00:00.000Z to 2026-03-31T23:59:59.999Z. Response `totalSent` is 5000. | P0 | api | cypress-realworld-app | spec-level | spec.md §10 (AC-RSP-004) |
| SPEC-001-BC01 | Boundary | A counted transaction on the first day and one on the last day | The range is applied | Both are included | Payments of 1000 at 2026-03-01T00:00:00.000Z and 2000 at 2026-03-31T23:59:59.999Z. Range is the whole of March. `totalSent` is 3000. | P0 | unit | cypress-realworld-app | spec-level | spec.md §10 (AC-RSP-005) |
| SPEC-001-TC05 | Negative | A counted transaction the day after the end date | The range is applied | It is not included | Payment of 1500 at 2026-04-01T00:00:00.000Z. Range ends 2026-03-31T23:59:59.999Z. `totalSent` is 0. | P0 | unit | cypress-realworld-app | spec-level | spec.md §10 (AC-RSP-006) |

**Provisional / Cross-Repo Risk:** DERIVED (provisional — unconfirmed against real code): cypress-realworld-app — SPEC-001-TC04, SPEC-001-BC01, SPEC-001-TC05 match the GET /reports/summary row in this spec's tech-spec §3.
**Blocked On:** OP-RSP-008 (which day-boundary rule applies)
**Suggested Automation Repo:** SPEC-001-TC04: pending resolution (see OP-QA-001). SPEC-001-BC01 and SPEC-001-TC05: —
**Automation Status:** SPEC-001-TC04: not yet authored. SPEC-001-BC01 and SPEC-001-TC05: skipped-not-applicable

#### RSP-004 (default month)

| Test ID | Type | Given | When | Then | Concrete Data / Expected Value | Priority | Test Level | Repo(s) | Scope Tier | Origin |
|---|---|---|---|---|---|---|---|---|---|---|
| SPEC-001-TC06 | Positive | Today is 15 March | The page opens | The range is 1 March to 31 March | Clock fixed at 2026-03-15T10:00:00 with TZ=UTC. Range is 2026-03-01T00:00:00.000 to 2026-03-31T23:59:59.999. | P0 | unit | cypress-realworld-app | spec-level | spec.md §10 (AC-RSP-007) |
| SPEC-001-BC02 | Boundary | It is 00:30 on 1 April in the browser zone and still 31 March in UTC | The page opens | The range is April | TZ=Pacific/Auckland. Clock at 2026-04-01T00:30 local, which is 2026-03-31T11:30:00Z. Range is 2026-04-01 to 2026-04-30. | P0 | unit | cypress-realworld-app | spec-level | spec.md §10 (AC-RSP-008) |

**Provisional / Cross-Repo Risk:** DERIVED (provisional — unconfirmed against real code): cypress-realworld-app — SPEC-001-TC06 and SPEC-001-BC02 match the GET /reports/summary row in this spec's tech-spec §3.
**Blocked On:** OP-RSP-008
**Suggested Automation Repo:** —
**Automation Status:** skipped-not-applicable

#### RSP-005 (total sent)

| Test ID | Type | Given | When | Then | Concrete Data / Expected Value | Priority | Test Level | Repo(s) | Scope Tier | Origin |
|---|---|---|---|---|---|---|---|---|---|---|
| SPEC-001-TC07 | Positive | Two completed payments by the user in the range | The page loads | Total sent is their sum | Ted paid 5000 and 2000, both complete. `totalSent` is 7000. The page shows $70.00. | P0 | unit | cypress-realworld-app | spec-level | spec.md §10 (AC-RSP-009) |

**Provisional / Cross-Repo Risk:** DERIVED (provisional — unconfirmed against real code): cypress-realworld-app — matches the GET /reports/summary row in this spec's tech-spec §3.
**Blocked On:** —
**Suggested Automation Repo:** —
**Automation Status:** skipped-not-applicable

#### RSP-006 (total received)

| Test ID | Type | Given | When | Then | Concrete Data / Expected Value | Priority | Test Level | Repo(s) | Scope Tier | Origin |
|---|---|---|---|---|---|---|---|---|---|---|
| SPEC-001-TC08 | Positive | Another user paid the user in a completed payment | The page loads | Total received shows the amount | Ana paid Ted 3000, complete. `totalReceived` is 3000. The page shows $30.00. | P0 | unit | cypress-realworld-app | spec-level | spec.md §10 (AC-RSP-010) |

**Provisional / Cross-Repo Risk:** DERIVED (provisional — unconfirmed against real code): cypress-realworld-app — matches the GET /reports/summary row in this spec's tech-spec §3.
**Blocked On:** —
**Suggested Automation Repo:** —
**Automation Status:** skipped-not-applicable

#### RSP-007 (net change)

| Test ID | Type | Given | When | Then | Concrete Data / Expected Value | Priority | Test Level | Repo(s) | Scope Tier | Origin |
|---|---|---|---|---|---|---|---|---|---|---|
| SPEC-001-TC09 | Positive | Sent $50.00 and received $20.00 | The page loads | Net change shows -$30.00 | `totalSent` 5000, `totalReceived` 2000, `netChange` -3000. The page shows -$30.00. | P0 | unit | cypress-realworld-app | spec-level | spec.md §10 (AC-RSP-011) |
| SPEC-001-BC03 | Boundary | Sent equals received | The page loads | Net change shows $0.00 | `totalSent` 4000, `totalReceived` 4000, `netChange` 0. The page shows $0.00. | P1 | unit | cypress-realworld-app | spec-level | spec.md §10 (AC-RSP-012) |

**Provisional / Cross-Repo Risk:** DERIVED (provisional — unconfirmed against real code): cypress-realworld-app — matches the GET /reports/summary row in this spec's tech-spec §3.
**Blocked On:** OP-RSP-001 (net change is not yet confirmed)
**Suggested Automation Repo:** —
**Automation Status:** skipped-not-applicable

#### RSP-008 (counting rule)

| Test ID | Type | Given | When | Then | Concrete Data / Expected Value | Priority | Test Level | Repo(s) | Scope Tier | Origin |
|---|---|---|---|---|---|---|---|---|---|---|
| SPEC-001-TC10 | Positive | One completed payment and one accepted request | The page loads | Both count | Ted paid 5000 in a complete payment. Ted accepted a 2500 request from Ana. `totalSent` is 7500. | P0 | unit | cypress-realworld-app | spec-level | spec.md §10 (AC-RSP-013) |
| SPEC-001-TC11 | Negative | A pending request | The page loads | It changes no total | Request of 3000, status pending, request status pending. All totals are 0. | P0 | unit | cypress-realworld-app | spec-level | spec.md §10 (AC-RSP-014) |
| SPEC-001-TC12 | Negative | A rejected request | The page loads | It changes no total | Request of 3000, status complete, request status rejected. All totals are 0. | P0 | unit | cypress-realworld-app | spec-level | spec.md §10 (AC-RSP-015) |
| SPEC-001-TC13 | Negative | A payment that is not complete | The page loads | It changes no total | Payment of 4000, status pending, no request status. All totals are 0. | P0 | unit | cypress-realworld-app | spec-level | spec.md §10 (AC-RSP-016) |

**Provisional / Cross-Repo Risk:** None
**Blocked On:** —
**Suggested Automation Repo:** —
**Automation Status:** skipped-not-applicable

#### RSP-009 (request direction)

| Test ID | Type | Given | When | Then | Concrete Data / Expected Value | Priority | Test Level | Repo(s) | Scope Tier | Origin |
|---|---|---|---|---|---|---|---|---|---|---|
| SPEC-001-TC14 | Positive | The user requested money and the other user accepted | The requester views the page | Total received includes it | Ana requested 4000 from Ted. Ted accepted. For Ana, `totalReceived` is 4000. | P0 | unit | cypress-realworld-app | spec-level | spec.md §10 (AC-RSP-017) |
| SPEC-001-TC15 | Positive | Another user requested money and the user accepted | The user views the page | Total sent includes it | The same request. For Ted, `totalSent` is 4000. | P0 | unit | cypress-realworld-app | spec-level | spec.md §10 (AC-RSP-018) |

**Provisional / Cross-Repo Risk:** None
**Blocked On:** —
**Suggested Automation Repo:** —
**Automation Status:** skipped-not-applicable

#### RSP-010 (explanatory note)

| Test ID | Type | Given | When | Then | Concrete Data / Expected Value | Priority | Test Level | Repo(s) | Scope Tier | Origin |
|---|---|---|---|---|---|---|---|---|---|---|
| SPEC-001-TC16 | Positive | The page loads | The user reads the page | A note explains what counts | The note names completed payments and accepted requests and says totals can differ from the feed. | P3 | e2e | cypress-realworld-app | spec-level | spec.md §10 (AC-RSP-019) |

**Provisional / Cross-Repo Risk:** None
**Blocked On:** —
**Suggested Automation Repo:** pending resolution (see OP-QA-002)
**Automation Status:** not yet authored

#### RSP-011 (zero state)

| Test ID | Type | Given | When | Then | Concrete Data / Expected Value | Priority | Test Level | Repo(s) | Scope Tier | Origin |
|---|---|---|---|---|---|---|---|---|---|---|
| SPEC-001-TC17 | Positive | No counted transaction in the range | The page loads | Zero totals and a no-activity message | A user with no transactions in March. Sent, received and net show $0.00. A message containing "No activity" shows. | P2 | e2e | cypress-realworld-app | spec-level | spec.md §10 (AC-RSP-020) |
| SPEC-001-TC18 | Negative | Only pending and rejected requests in the range | The page loads | The same zero state shows | A pending request of 3000 and a rejected request of 2000. All three totals show $0.00 and the message shows. | P2 | e2e | cypress-realworld-app | spec-level | spec.md §10 (AC-RSP-021) |

**Provisional / Cross-Repo Risk:** None
**Blocked On:** —
**Suggested Automation Repo:** pending resolution (see OP-QA-002)
**Automation Status:** not yet authored

#### RSP-012 (up to five people)

| Test ID | Type | Given | When | Then | Concrete Data / Expected Value | Priority | Test Level | Repo(s) | Scope Tier | Origin |
|---|---|---|---|---|---|---|---|---|---|---|
| SPEC-001-TC19 | Positive | The user paid seven people | The page loads | The list shows five | Seven payees paid 100, 200, 300, 400, 500, 600 and 700. The list holds the people paid 700, 600, 500, 400 and 300. | P0 | unit | cypress-realworld-app | spec-level | spec.md §10 (AC-RSP-022) |
| SPEC-001-BC04 | Boundary | The user paid three people | The page loads | The list shows three | Three payees paid 100, 200 and 300. The list holds all three. | P1 | unit | cypress-realworld-app | spec-level | spec.md §10 (AC-RSP-023) |

**Provisional / Cross-Repo Risk:** DERIVED (provisional — unconfirmed against real code): cypress-realworld-app — matches the GET /reports/summary row in this spec's tech-spec §3.
**Blocked On:** —
**Suggested Automation Repo:** —
**Automation Status:** skipped-not-applicable

#### RSP-013 (ranked by amount paid)

| Test ID | Type | Given | When | Then | Concrete Data / Expected Value | Priority | Test Level | Repo(s) | Scope Tier | Origin |
|---|---|---|---|---|---|---|---|---|---|---|
| SPEC-001-TC20 | Positive | Three people paid different totals | The page loads | They are listed highest first | Ana 9000, Ben 4000, Cy 12000. Order is Cy, Ana, Ben. | P0 | unit | cypress-realworld-app | spec-level | spec.md §10 (AC-RSP-024) |

**Provisional / Cross-Repo Risk:** DERIVED (provisional — unconfirmed against real code): cypress-realworld-app — matches the GET /reports/summary row in this spec's tech-spec §3.
**Blocked On:** OP-RSP-004 (order of equal totals)
**Suggested Automation Repo:** —
**Automation Status:** skipped-not-applicable

#### RSP-014 (name and amount)

| Test ID | Type | Given | When | Then | Concrete Data / Expected Value | Priority | Test Level | Repo(s) | Scope Tier | Origin |
|---|---|---|---|---|---|---|---|---|---|---|
| SPEC-001-TC21 | Positive | The user paid one person | The page loads | The row shows name and amount | Ted paid Cy Doe 12000. The row shows "Cy Doe" and "$120.00". | P1 | e2e | cypress-realworld-app | spec-level | spec.md §10 (AC-RSP-025) |

**Provisional / Cross-Repo Risk:** DERIVED (provisional — unconfirmed against real code): cypress-realworld-app — matches the GET /reports/summary row in this spec's tech-spec §3.
**Blocked On:** —
**Suggested Automation Repo:** pending resolution (see OP-QA-002)
**Automation Status:** not yet authored

#### RSP-015 (counting rule for the ranking)

| Test ID | Type | Given | When | Then | Concrete Data / Expected Value | Priority | Test Level | Repo(s) | Scope Tier | Origin |
|---|---|---|---|---|---|---|---|---|---|---|
| SPEC-001-TC22 | Positive | The user accepted a request | The page loads | The requester appears as paid | Ted accepted a 2500 request from Eli. The list holds Eli with 2500. | P0 | unit | cypress-realworld-app | spec-level | spec.md §10 (AC-RSP-026) |
| SPEC-001-TC23 | Negative | A rejected request | The page loads | The person does not appear | Dee asked Ted to pay 1500. The request is rejected, stored as complete. Dee is not in the list. | P0 | unit | cypress-realworld-app | spec-level | spec.md §10 (AC-RSP-027) |

**Provisional / Cross-Repo Risk:** None
**Blocked On:** —
**Suggested Automation Repo:** —
**Automation Status:** skipped-not-applicable

#### RSP-016 (empty list message)

| Test ID | Type | Given | When | Then | Concrete Data / Expected Value | Priority | Test Level | Repo(s) | Scope Tier | Origin |
|---|---|---|---|---|---|---|---|---|---|---|
| SPEC-001-TC24 | Positive | The user paid no one | The page loads | A message replaces the list | A user whose only activity is receiving a 3000 payment. The list is absent and a message shows in its place. | P2 | e2e | cypress-realworld-app | spec-level | spec.md §10 (AC-RSP-028) |

**Provisional / Cross-Repo Risk:** None
**Blocked On:** —
**Suggested Automation Repo:** pending resolution (see OP-QA-002)
**Automation Status:** not yet authored

#### NFR-RSP-01 (load time)

| Test ID | Type | Given | When | Then | Concrete Data / Expected Value | Priority | Test Level | Repo(s) | Scope Tier | Origin |
|---|---|---|---|---|---|---|---|---|---|---|
| SPEC-001-TC25 | Positive | The seed database | The response times are measured | A baseline exists to set the target | Seed data, 600 transactions, user Ted, a full-year range. Record the response time of the Everyone feed and of /reports/summary. Target equals the feed time. | P2 | manual-exploratory | cypress-realworld-app | spec-level | derived (NFR-RSP-01) |

**Provisional / Cross-Repo Risk:** None
**Blocked On:** OP-TECH-002
**Suggested Automation Repo:** —
**Automation Status:** skipped-not-applicable

#### NFR-RSP-02 (own data only)

| Test ID | Type | Given | When | Then | Concrete Data / Expected Value | Priority | Test Level | Repo(s) | Scope Tier | Origin |
|---|---|---|---|---|---|---|---|---|---|---|
| SPEC-001-TC26 | Negative | Two users with different counted payments | One user requests the summary | Only their own figures return | Ted paid 7000. Ana paid 9900. Ted's request returns `totalSent` 7000. Adding `userId=<Ana's id>` to the query changes nothing. | P0 | api | cypress-realworld-app | spec-level | derived (NFR-RSP-02) |

**Provisional / Cross-Repo Risk:** None
**Blocked On:** —
**Suggested Automation Repo:** pending resolution (see OP-QA-001)
**Automation Status:** not yet authored

#### NFR-RSP-03 (whole cents)

| Test ID | Type | Given | When | Then | Concrete Data / Expected Value | Priority | Test Level | Repo(s) | Scope Tier | Origin |
|---|---|---|---|---|---|---|---|---|---|---|
| SPEC-001-TC27 | Positive | Amounts that fractions would round badly | The totals are added | The result is exact | Payments of 10 and 20 cents give 30, not 0.30000000000000004. Payments of 1999 and 1 give 2000, shown as $20.00. | P1 | unit | cypress-realworld-app | spec-level | derived (NFR-RSP-03) |

**Provisional / Cross-Repo Risk:** None
**Blocked On:** —
**Suggested Automation Repo:** —
**Automation Status:** skipped-not-applicable

## 2. API Payload Contract Assertions

For `GET /reports/summary`:

- **Success:** status 200. The body has integer `totalSent`, `totalReceived` and `netChange`, and a `topPayees` array of at most five entries. Each entry has `userId`, `fullName` and an integer `totalPaid`.
- **Zero state:** a user with no counted transaction in the range gets zeros and `topPayees` equal to `[]`.
- **Not signed in:** status 401 with `{ "error": "Unauthorized" }`.
- **Bad range:** a missing `dateRangeStart` or `dateRangeEnd`, a value that is not ISO 8601, or an end before the start returns status 422 with an `errors` array.

## 3. Mock API Contracts for Sister-Spec Dependencies

None — no cross-spec dependency. SPEC-002 depends on this spec, not the reverse.

## 4. Open QA Points

| **OP ID** | **Category** | **Question** | **Options** | **Recommendation** | **Resolver** | **Priority** |
|---|---|---|---|---|---|---|
| OP-QA-001 | Test Coverage Ambiguity | No manifest tags a QA-automation repo for the `api` surface. This workspace's own `cypress/tests/api` folder holds Cypress API tests. Is `cypress-realworld-app` itself the automation repo for SPEC-001-TC04 and SPEC-001-TC26? | A: Yes, use this repo's `cypress/tests/api`.<br>B: No. A separate QA repo exists. Name it. | A (HIGH confidence — the folder exists and the Epic names Cypress API tests) | QA | Should resolve before dev |
| OP-QA-002 | Test Coverage Ambiguity | No manifest tags a QA-automation repo for the `e2e` surface. This workspace's own `cypress/tests/ui` folder holds Cypress UI tests. Is `cypress-realworld-app` itself the automation repo for SPEC-001-TC01, TC02, TC03, TC16, TC17, TC18, TC21 and TC24? | A: Yes, use this repo's `cypress/tests/ui`.<br>B: No. A separate QA repo exists. Name it. | A (HIGH confidence — the folder exists and the Epic names Cypress E2E tests) | QA | Should resolve before dev |
