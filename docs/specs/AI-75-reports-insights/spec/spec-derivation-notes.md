---
status: not_started
---

# Derivation & Decision Rationale: Reports & Insights

## 1. Decomposition Rationale (Phase 3)

The full 3-agent debate ran. The Debate-Skip Shortcut did not apply. The PRD has four capability groupings, and its own text names three distinct outcomes: totals, top payees and an export. Capability-map classification was uniform ("not available" for all four), which does not by itself justify a skip. A BA nudge also existed.

No decision-ledger precedent existed (`context/decisions.md` is absent). `potential-specs.md` (three candidates) was handed to Round 1 as advisory background only. The BA nudge was withheld from Round 1.

### Round 1 — Independent Proposals

**aifsd-buildability** proposed N=2: SPEC A = Reports Page, Summary and Top Payees (19 requirements), SPEC B = Export (5 requirements). Justification: the summary and top list are one new in-memory aggregation over the same transaction list, sharing one counted-transactions selector. They reuse `getTransactionsForUserByObj` and `transactionsWithinDateRange` in `backend/database.ts`. The export is an independently-new backend capability. Nothing in the repo returns a `text/csv` attachment. It needs a serializer that quotes commas and quotes, and verification that reads file content. Expected shape: about 15 source files for SPEC A and 6 to 8 for SPEC B. Its own counter: one repo, one gate, and a second ticket whose code-context must be built after the first merges.

**review-burden-minimizer** proposed N=1: all 24 requirements. Justification: FR-SUM-004 (the counting rule) is cited by FR-SUM-001, -002, -005, -006, -007, FR-TOP-004 and FR-EXP-004. FR-RPT-003 (the date range) is cited by every capability. Splitting three ways would create about 10 reviewer jumps. Its own counter: one gate over 24 requirements, and EXP becomes the cleanest cut if DEC-009 is answered "export all transactions".

**evidence-conservative** proposed N=1: all 24 requirements. Justification: no PRD sentence states independent delivery. It quoted section 3 ("from one Reports page"), APP-RPT-002 and FR-RPT-003 ("One range controls every section of the page") as evidence of the opposite. One repository means no cross-repo edge. It would reject a buildability claim that lacks create/modify/reuse tagging of real files. Its own counter: EXP and TOP are different outputs and triggers.

### Round 2 — Rebuttal

**aifsd-buildability**: conceded that the three-way split in `potential-specs.md` is worse than its own cut. It withdrew any support for isolating Top Payees. It conceded that "different frontend pattern" was too strong, because `httpClient` is reusable. It defended the EXP boundary, citing a code search of `backend/`, `src/` and `cypress/support` for `text/csv`, `content-disposition`, `createObjectURL`, `res.download` and `.csv`, which returned zero matches. It opposed the BA nudge on the buildability criterion only. It raised the artifact-grounded claim that merging forces one code-plan to bundle the JSON aggregation endpoint and the CSV attachment response.

**review-burden-minimizer**: conceded that no CSV code exists and that the serializer is new. It corrected two of the claims. `report-routes.ts` and `ReportsContainer` do not exist yet, so SPEC B's modify tags can only be grounded after SPEC A merges. `httpClient` must be used for the download, because a plain link would lose the Bearer header in the Auth0, Okta, Cognito and Google modes. It counted three cited and three uncited references from EXP into SPEC A. It said buildability's core claim stands and its remaining objection is review burden, which does not rebut it. It kept N=1, and named the same two-spec cut as the only acceptable fallback.

**evidence-conservative**: checked each factual claim in the code. It confirmed that no CSV or file-download code exists, that a CSV response is a different backend shape from a JSON aggregate, and that the existing `dataMachine` does not fit a download. It said these facts do not discriminate between EXP and SUM or TOP, since aggregation is also new. It stated plainly that it did not claim the facts were wrong. It could refute only the weighting. It kept N=1 and said it would not call an N=2 outcome ungrounded.

### Resolution — Step 0 Veto

Resolved by the Step 0 veto. `aifsd-buildability` raised a concrete claim grounded in real files. Merging forces one repo's code-plan to bundle two independently-new backend capabilities: the JSON aggregation endpoint and the CSV attachment serializer and response. No CSV or download code exists in `backend/` or `src/`. A rebuttal would have to show existing CSV or download code, or show that the serializer reduces to an existing helper. Neither other reviewer did. Both confirmed the facts and argued weight, which is not a rebuttal.

Adopted boundary:
- SPEC-001: FR-RPT-001 to 004, FR-SUM-001 to 007, FR-TOP-001 to 005, NFR-RPT-001, NFR-RPT-002, NFR-SUM-001.
- SPEC-002: FR-EXP-001 to 004, NFR-EXP-001. It repeats the own-data and exact-cents checks as its own NFR bullets.

Dissent: `review-burden-minimizer` and `evidence-conservative` argued for N=1 because review burden is lower and the PRD never states independent delivery. That was not adopted because the veto turns on a code fact they confirmed.

### Nudge-Conflict Escalation

The adopted decomposition conflicts with the BA's one-spec nudge. The conflict was surfaced to the BA on 2026-12-21 with the Round 2 verdicts. The BA accepted the debate's boundary and offered no rebuttal. No re-run happened. The BA's acceptance is the confirmation, so no package-level open point was raised.

## 2. Per-Spec Content Derivation

### 01-reports-summary-top-payees.spec.md

#### RSP-001, RSP-002 Reports nav item and page (STATED)
- **Source:** FR-RPT-001 and FR-RPT-002.
- **Context cross-match:** `NavDrawer.tsx` and `PrivateRoutesContainer.tsx` hold the existing items and routes. The sign-in statement on RSP-001 comes from PRD §10 Assumptions ("Only signed-in users can open the Reports page").

#### RSP-003 Date range (STATED)
- **Source:** FR-RPT-003, "One range controls every section of the page."
- **Context cross-match:** the feed date filter. `domain-model.md` §5 says it includes both ends. The code shows a more specific fact. `localDateToUTCISOString` maps the picked local clock fields onto UTC, so the feeds treat each picked day as a UTC day.
- **Reasoning:** this conflicts with the BA's closed decision to follow the browser time zone (PRD DEC-006). The conflict is raised as OP-RSP-008 with no recommendation. It is a product trade-off.

#### RSP-004 Default month (STATED)
- **Source:** FR-RPT-004 and the BA's round 2 answers (current calendar month, browser time zone).

#### RSP-005, RSP-006 Totals (STATED)
- **Source:** FR-SUM-001 and FR-SUM-002.

#### RSP-007 Net change (NEEDS VALIDATION)
- **Source:** FR-SUM-003 is marked as not yet confirmed by the BA.
- **Reasoning:** the minus-sign and zero formatting is DERIVED. It was a separate rule, BR-RSP-03, in the first draft. It only restated this row, so it was folded in.

#### RSP-008, RSP-009 Counting rule and direction (STATED, EVIDENCE)
- **Source:** FR-SUM-004 and FR-SUM-005, and the BA's round 1 answer ("only money that moved").
- **Context cross-match:** `domain-model.md` §4. A request flows from receiver to sender once accepted, and rejected requests are stored as complete. That is why BR-RSP-01 keys on the request status.

#### RSP-010 Explanatory note (STATED)
- **Source:** FR-SUM-006.

#### RSP-011 Zero state (DERIVED)
- **Source:** FR-SUM-007.
- **Reasoning:** the PRD review's GAP-02 (empty states) prompted this row. The exact message wording is left to build.

#### RSP-012 to RSP-016 Top payees (STATED, one DERIVED)
- **Source:** FR-TOP-001 to FR-TOP-005, and the BA's round 1 answer (top five by amount paid).
- **Reasoning:** RSP-016 (message when the user paid no one) is DERIVED, for the same reason as RSP-011. How to order equal totals was never decided, so it is OP-RSP-004. No AC was written for a tie, because the outcome is undefined.

#### BR-RSP-01 to BR-RSP-04 (EVIDENCE, STATED)
- **Source:** `domain-model.md` §4 and §5, and the BA's answers in rounds 1 and 2.
- **Reasoning:** the decision-flow diagram under BR-RSP-01 is drawn because the rule has two sequential conditional branches. It shows business behavior only.

#### Acceptance criteria shaping
- AC-RSP-008 (time zone boundary) comes from BR-RSP-03. It uses Pacific/Auckland, which is UTC+13 on 1 April 2026.
- The top-payee ordering has no tie AC on purpose. See OP-RSP-004.

### 02-transaction-csv-export.spec.md

#### EXP-001, EXP-002 Download and range (STATED)
- **Source:** FR-EXP-001 and FR-EXP-002, and the BA's round 1 answer (selected date range only).

#### EXP-003 Row content (STATED, DERIVED)
- **Source:** FR-EXP-003 and the BA's round 2 answer (five columns).
- **Reasoning:** the amount in dollars with two decimals, the YYYY-MM-DD date, the file name and newest-created-first order are DERIVED. The feeds sort by last-modified time in `formatTransactionsForApiResponse`, so this order is a choice and not a copy of the feeds. They are open as OP-EXP-002.

#### EXP-004 Counted only (NEEDS VALIDATION)
- **Source:** FR-EXP-004 is marked as not yet confirmed by the BA. Open as OP-EXP-001.

#### BR-EXP-01 to BR-EXP-03 (STATED, DERIVED)
- **Reasoning:** BR-EXP-01 repeats SPEC-001's counting and range rules so this spec reads alone. The review-burden reviewer asked for this condition if the split was adopted. BR-EXP-03 (text safety) follows from NFR-EXP-001.

## 3. Corrections Applied (Phase 5 and Phase 7)

- **Merged BR-RSP-03 into RSP-007:** it restated the requirement and added one qualifier, the minus sign. The qualifier moved into the row.
- **Backfilled a sign-in statement on RSP-001 and EXP-001:** two ACs asserted it. The PRD's own assumption states it, so this was mechanical.
- **Backfilled a header-only-file rule in BR-EXP-02:** AC-EXP-011 asserted it. A file with no rows still holding the header is the unambiguous reading.
- **Escalated three precision gaps:** OP-RSP-002 (which date an accepted request uses), OP-RSP-004 (equal totals) and OP-RSP-008 (day boundaries). Each was genuinely ambiguous.
- **Phase 7:** all 24 PRD requirements are covered. Nothing was backfilled or escalated.

## 4. Resolution Entries (appended by `spec-review-walkthrough`)

### D-01: Boundary case for exactly five payees (RSP-012, requirement-review)

**Original options:** Recommendation given: add a Boundary AC for a user who paid exactly five people (HIGH confidence).
**Resolved by:** Vinayaka G G, 2026-12-21
**Resolution:** Recommendation accepted. AC-RSP-029 (Boundary) added to SPEC-001, and RSP-012's AC Ref now lists it.
**ADR candidate:** No

### D-02: Day boundaries for the Reports page (OP-RSP-008, resolved)

**Original options:** A: the browser time zone, as decided. B: the feeds' UTC days.
**Resolved by:** Vinayaka G G, 2026-12-21
**Resolution:** Option A. Reports follows the user's browser time zone. The page note (RSP-010) says days can differ from the feeds' days.
**ADR candidate:** No

### D-03: Which date places an accepted request (OP-RSP-002, resolved)

**Original options:** A: creation day. B: acceptance day. C: creation day, and the page note says so.
**Resolved by:** Vinayaka G G, 2026-12-21
**Resolution:** Option C. An accepted request counts on the day it was created. BR-RSP-03, RSP-010, AC-RSP-019 and SPEC-002's BR-EXP-01 now state it.
**ADR candidate:** No

### D-04: Net change total (OP-RSP-001, resolved)

**Original options:** A: keep the net change total. B: show only sent and received.
**Resolved by:** Vinayaka G G, 2026-12-21
**Resolution:** Option A. The net change total stays (RSP-007).
**ADR candidate:** No

### D-05: Non-contacts in the top-payees list (OP-RSP-003, resolved)

**Original options:** A: anyone the user paid. B: contacts only.
**Resolved by:** Vinayaka G G, 2026-12-21
**Resolution:** Option A. The list can include anyone the user paid, not only contacts.
**ADR candidate:** No

### D-06: Loading and error behavior for the Reports page (OP-RSP-005, resolved)

**Original options:** A: a loading indicator, then an error message with a retry. B: follow the loading and error patterns the feeds already use.
**Resolved by:** Vinayaka G G, 2026-12-21
**Resolution:** Option B. SPEC-001 section 8 now states it.
**ADR candidate:** No

### D-07: Accessibility standard for the Reports page (OP-RSP-006, resolved)

**Original options:** A: follow the app's existing accessibility level. B: set an explicit standard.
**Resolved by:** Vinayaka G G, 2026-12-21
**Resolution:** Option A. SPEC-001 section 8 now states it. No new standard is set.
**ADR candidate:** No

### D-08: Which transactions the CSV holds (OP-EXP-001, resolved)

**Original options:** A: only counted transactions. B: every transaction in the range, with a status column.
**Resolved by:** Vinayaka G G, 2026-12-21
**Resolution:** Option A. The file holds only counted transactions, the same ones as the totals.
**ADR candidate:** No

### D-09: File formats and row order (OP-EXP-002, resolved)

**Original options:** A: YYYY-MM-DD dates, 12.50 amounts, file name transactions-<start>-<end>.csv, rows newest created first. B: on-screen formats with a currency symbol, rows in the feeds' last-modified order.
**Resolved by:** Vinayaka G G, 2026-12-21
**Resolution:** Option A. BR-EXP-02 now states the formats. AC-EXP-006 and AC-EXP-007 already matched them.
**ADR candidate:** No

### D-10: Loading and error behavior for the download (OP-EXP-003, resolved)

**Original options:** A: a busy indicator on the action, then an error message with a retry. B: follow the patterns the feeds already use.
**Resolved by:** Vinayaka G G, 2026-12-21
**Resolution:** Option B. SPEC-002 section 8 now states it. The feeds have no download in progress, so only the error style has an existing pattern.
**ADR candidate:** No

## 4a. Requirement Review Log

### Pass 1 — 2026-12-21 — Reviewed by Vinayaka G G

| Req ID | Outcome | Notes |
|---|---|---|
| RSP-001 | Clean | — |
| RSP-002 | Advisory | No Negative-type AC; judgment layer found nothing further |
| RSP-003 | Clean | — |
| RSP-004 | Advisory | No Negative-type AC; judgment layer found nothing further |
| RSP-005 | Advisory | No Negative-type AC; judgment layer found nothing further |
| RSP-006 | Advisory | No Negative-type AC; judgment layer found nothing further |
| RSP-007 | Advisory | No Negative-type AC; judgment layer found nothing further |
| RSP-008 | Clean | — |
| RSP-009 | Advisory | No Negative-type AC; judgment layer found nothing further |
| RSP-010 | Advisory | No Negative-type AC; judgment layer found nothing further |
| RSP-011 | Clean | — |
| RSP-012 | Recommendation accepted | See D-01 |
| RSP-013 | Advisory | No Negative-type AC; judgment layer found nothing further |
| RSP-014 | Advisory | No Negative-type AC; judgment layer found nothing further |
| RSP-015 | Clean | — |
| RSP-016 | Advisory | No Negative-type AC; judgment layer found nothing further |
| EXP-001 | Clean | — |
| EXP-002 | Clean | — |
| EXP-003 | Advisory | No Negative-type AC; judgment layer found nothing further |
| EXP-004 | Clean | — |

<details><summary>Snapshot (§5/§6/§10 content reviewed this pass, for delta detection next pass)</summary>

**RSP-001:** `| RSP-001 | The nav drawer shows a Reports item. | FR-RPT-001 | Every signed-in user sees it.<br>It sits with the other nav drawer items.<br>Only a signed-in user can open the Reports page. | — | AC-RSP-001, AC-RSP-002 |`
BR: None
AC: AC-RSP-001, AC-RSP-002

**RSP-002:** `| RSP-002 | Selecting the Reports item opens the Reports page. | FR-RPT-002 | The page holds the totals and the top payees.<br>SPEC-002 adds the export action to the same page. | — | AC-RSP-003 |`
BR: None
AC: AC-RSP-003

**RSP-003:** `| RSP-003 | The user can choose a date range on the Reports page. | FR-RPT-003 | One range controls every section of the page.<br>The range includes both its start date and its end date. | BR-RSP-03 | AC-RSP-004, AC-RSP-005, AC-RSP-006 |`
BR: BR-RSP-03
AC: AC-RSP-004, AC-RSP-005, AC-RSP-006

**RSP-004:** `| RSP-004 | The Reports page shows the current calendar month until the user chooses another range. | FR-RPT-004 | Opening the page needs no filter choice first.<br>The month follows the user's browser time zone. | BR-RSP-03 | AC-RSP-007, AC-RSP-008 |`
BR: BR-RSP-03
AC: AC-RSP-007, AC-RSP-008

**RSP-005:** `| RSP-005 | The Reports page shows the total amount the user sent in the selected range. | FR-SUM-001 | The total adds up whole counted transactions only. | BR-RSP-01, BR-RSP-02 | AC-RSP-009 |`
BR: BR-RSP-01, BR-RSP-02
AC: AC-RSP-009

**RSP-006:** `| RSP-006 | The Reports page shows the total amount the user received in the selected range. | FR-SUM-002 | The total adds up whole counted transactions only. | BR-RSP-01, BR-RSP-02 | AC-RSP-010 |`
BR: BR-RSP-01, BR-RSP-02
AC: AC-RSP-010

**RSP-007:** `| RSP-007 | The Reports page shows the net change, which is the total received minus the total sent. | FR-SUM-003 | A negative net change is possible and shows with a minus sign.<br>Equal totals show $0.00. | — | AC-RSP-011, AC-RSP-012 |`
BR: None
AC: AC-RSP-011, AC-RSP-012

**RSP-008:** `| RSP-008 | Only completed payments and accepted requests count toward the totals. | FR-SUM-004 | Pending requests, rejected requests and payments that are not complete do not count. | BR-RSP-01 | AC-RSP-013, AC-RSP-014, AC-RSP-015, AC-RSP-016 |`
BR: BR-RSP-01
AC: AC-RSP-013, AC-RSP-014, AC-RSP-015, AC-RSP-016

**RSP-009:** `| RSP-009 | An accepted request counts as money sent for the person who paid it and as money received for the requester. | FR-SUM-005 | The direction is the reverse of a payment's direction. | BR-RSP-02 | AC-RSP-017, AC-RSP-018 |`
BR: BR-RSP-02
AC: AC-RSP-017, AC-RSP-018

**RSP-010:** `| RSP-010 | The Reports page tells the user what counts toward the totals. | FR-SUM-006 | The note says the totals can differ from the feed.<br>The feed also shows pending and rejected requests. | — | AC-RSP-019 |`
BR: None
AC: AC-RSP-019

**RSP-011:** `| RSP-011 | The Reports page shows zero totals and a no-activity message when nothing qualifies in the range. | FR-SUM-007 | All three money totals show $0.00. | — | AC-RSP-020, AC-RSP-021 |`
BR: None
AC: AC-RSP-020, AC-RSP-021

**RSP-012:** `| RSP-012 | The Reports page lists up to five people the user paid the most in the selected range. | FR-TOP-001 | A user who paid fewer than five people sees only those people. | BR-RSP-04 | AC-RSP-022, AC-RSP-023, AC-RSP-029 |`
BR: BR-RSP-04
AC: AC-RSP-022, AC-RSP-023, AC-RSP-029

**RSP-013:** `| RSP-013 | The list ranks people by the total amount the user paid them, highest first. | FR-TOP-002 | The ranking question is "who do I pay most?". | BR-RSP-02, BR-RSP-04 | AC-RSP-024 |`
BR: BR-RSP-02, BR-RSP-04
AC: AC-RSP-024

**RSP-014:** `| RSP-014 | Each person in the list shows their name and the total amount paid. | FR-TOP-003 | Amounts show in US dollars. | BR-RSP-04 | AC-RSP-025 |`
BR: BR-RSP-04
AC: AC-RSP-025

**RSP-015:** `| RSP-015 | Only completed payments and accepted requests count toward the ranking. | FR-TOP-004 | The rule is the same one the totals use. | BR-RSP-01 | AC-RSP-026, AC-RSP-027 |`
BR: BR-RSP-01
AC: AC-RSP-026, AC-RSP-027

**RSP-016:** `| RSP-016 | The Reports page shows a message when the user paid no one in the range. | FR-TOP-005 | The message replaces the list. | — | AC-RSP-028 |`
BR: None
AC: AC-RSP-028

**EXP-001:** `| EXP-001 | The Reports page has an action that downloads the user's transactions as a CSV file. | FR-EXP-001 | The action sits on the Reports page that SPEC-001 delivers.<br>Only a signed-in user can download a file. | — | AC-EXP-001, AC-EXP-002 |`
BR: None
AC: AC-EXP-001, AC-EXP-002

**EXP-002:** `| EXP-002 | The CSV contains the transactions in the selected date range. | FR-EXP-002 | The file matches what the user sees on the page. | BR-EXP-01 | AC-EXP-003, AC-EXP-004, AC-EXP-005 |`
BR: BR-EXP-01
AC: AC-EXP-003, AC-EXP-004, AC-EXP-005

**EXP-003:** `| EXP-003 | Each CSV row is one transaction with its date, the other person, the direction, the amount and the description. | FR-EXP-003 | Direction says whether the user sent or received the money. | BR-EXP-02, BR-EXP-03 | AC-EXP-006, AC-EXP-007, AC-EXP-008 |`
BR: BR-EXP-02, BR-EXP-03
AC: AC-EXP-006, AC-EXP-007, AC-EXP-008, AC-EXP-012

**EXP-004:** `| EXP-004 | The CSV includes only completed payments and accepted requests. | FR-EXP-004 | The file counts the same transactions as the totals. | BR-EXP-01 | AC-EXP-009, AC-EXP-010, AC-EXP-011 |`
BR: BR-EXP-01
AC: AC-EXP-009, AC-EXP-010, AC-EXP-011

</details>
