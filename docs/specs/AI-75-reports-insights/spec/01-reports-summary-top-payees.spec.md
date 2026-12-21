---
spec_id: SPEC-001
spec_name: Reports Page, Spending Summary and Top Payees
spec_slug: reports-summary-top-payees
feature_name: Reports & Insights
source_prd: ba/prds/AI-75-reports-insights/prd.md
source_prd_sha: b7ce14ce8258879656a389ef12ce7963652d3f33
jira_ticket_id: null
confluence_page_id: null
confluence_url: null
tech_spec_confluence_page_id: null
tech_spec_confluence_url: null
tests_confluence_page_id: null
tests_confluence_url: null
team: firstAlt team
artifact_type: feature-spec
status: draft
grounded_in: []
capability_map_classifications:
  - grouping: Reports Page (RPT)
    classification: not available
    cap_id: null
    req_ids: [RSP-001, RSP-002, RSP-003, RSP-004]
  - grouping: Spending Summary (SUM)
    classification: not available
    cap_id: null
    req_ids: [RSP-005, RSP-006, RSP-007, RSP-008, RSP-009, RSP-010, RSP-011]
  - grouping: Top Payees (TOP)
    classification: not available
    cap_id: null
    req_ids: [RSP-012, RSP-013, RSP-014, RSP-015, RSP-016]
size_tier: M
size_confidence:
  score: 0.7074
  label: Medium
content_confidence:
  score: 0.95
  label: High
---

# SPEC-001: Reports Page, Spending Summary and Top Payees

## Review Focus (BA / Product Owner)

**For BA / PO:**
- Product Decisions: OP-RSP-001 (net change total), OP-RSP-002 (which date places an accepted request), OP-RSP-003 (non-contacts in the top list), OP-RSP-004 (ties), OP-RSP-005 (loading and error behavior), OP-RSP-006 (accessibility), OP-RSP-007 (clearing the date range), OP-RSP-008 (day boundaries compared with the feeds).
- Business Rules & Scenarios: BR-RSP-01 (what counts as money that moved) and BR-RSP-02 (direction of an accepted request). Every total and the top list depend on these two rules.

---

## 1. Purpose & Scope

### 1.1 Purpose
Give a signed-in user one Reports page that shows how much money they sent and received in a date range, and the five people they paid most.

### 1.2 In Scope
- A Reports item in the nav drawer that opens a Reports page. (`RSP-001`, `RSP-002`)
- One date range that controls the whole page, set to the current calendar month by default. (`RSP-003`, `RSP-004`)
- Totals for money sent and money received, plus the net change. (`RSP-005`, `RSP-006`, `RSP-007`)
- Rules for what counts toward the totals, which way an accepted request flows, and a note that explains them. (`RSP-008`, `RSP-009`, `RSP-010`)
- A zero-activity message when nothing qualifies in the range. (`RSP-011`)
- A list of the five people the user paid the most, with the same counting rule as the totals. (`RSP-012`, `RSP-013`, `RSP-014`, `RSP-015`, `RSP-016`)
- Speed, privacy and money-accuracy expectations for the page. (`NFR-RSP-01`, `NFR-RSP-02`, `NFR-RSP-03`)

### 1.3 Out of Scope (Non-Goals)
- The CSV download. SPEC-002 delivers it.
- Charts and trend graphs.
- Amount-range filtering on the Reports page.
- Budget limits and spending alerts.
- Reports about other users' activity.
- Changes to how payments and requests are created or settled.

---

## 2. User & Business Outcome

- A user answers "how much did I spend this month?" without adding up amounts by hand.
- A user answers "who do I pay most?" without scrolling the feeds.
- Totals follow one stated rule, so they can be trusted and explained.

---

## 3. Actors & Personas

| Actor / Persona | Role in this Capability | Known Permissions / Scoping |
|---|---|---|
| Signed-in user | Opens Reports, picks a date range, reads totals and the top-payees list | Sees only their own figures |

---

## 4. Definitions & Terminology

| Term | Definition | Source / Provenance |
|---|---|---|
| Payment | A transaction with no request status. The sender pays the receiver at once. | EVIDENCE |
| Request | A transaction with a request status. The requester asks another user to pay. | EVIDENCE |
| Request status | Where a request stands: pending, accepted or rejected. | EVIDENCE |
| Counted transaction | A completed payment, or an accepted request. Only counted transactions feed the totals and the top list. | STATED |
| Total sent | The sum of counted amounts the user paid in the range. | STATED |
| Total received | The sum of counted amounts the user was paid in the range. | STATED |
| Net change | Total received minus total sent. | DERIVED |
| Top payee | A person the user paid, ranked by the total the user paid them in the range. | STATED |
| Date range | A start date and an end date. Both dates are included. | STATED |

**Request status states.** A request starts pending, then the person asked to pay accepts or rejects it.

```mermaid
stateDiagram-v2
    [*] --> Pending
    Pending --> Accepted: the person asked to pay accepts
    Pending --> Rejected: the person asked to pay rejects
    Accepted --> [*]
    Rejected --> [*]
```

---

## 5. Requirements

| **Req ID** | **Requirement** | **PRD Ref** | **In Scope Detail** | **Business Rule Ref** | **AC Ref** |
|---|---|---|---|---|---|
| RSP-001 | The nav drawer shows a Reports item. | FR-RPT-001 | Every signed-in user sees it.<br>It sits with the other nav drawer items.<br>Only a signed-in user can open the Reports page. | — | AC-RSP-001, AC-RSP-002 |
| RSP-002 | Selecting the Reports item opens the Reports page. | FR-RPT-002 | The page holds the totals and the top payees.<br>SPEC-002 adds the export action to the same page. | — | AC-RSP-003 |
| RSP-003 | The user can choose a date range on the Reports page. | FR-RPT-003 | One range controls every section of the page.<br>The range includes both its start date and its end date. | BR-RSP-03 | AC-RSP-004, AC-RSP-005, AC-RSP-006 |
| RSP-004 | The Reports page shows the current calendar month until the user chooses another range. | FR-RPT-004 | Opening the page needs no filter choice first.<br>The month follows the user's browser time zone. | BR-RSP-03 | AC-RSP-007, AC-RSP-008 |
| RSP-005 | The Reports page shows the total amount the user sent in the selected range. | FR-SUM-001 | The total adds up whole counted transactions only. | BR-RSP-01, BR-RSP-02 | AC-RSP-009 |
| RSP-006 | The Reports page shows the total amount the user received in the selected range. | FR-SUM-002 | The total adds up whole counted transactions only. | BR-RSP-01, BR-RSP-02 | AC-RSP-010 |
| RSP-007 | The Reports page shows the net change, which is the total received minus the total sent. | FR-SUM-003 | A negative net change is possible and shows with a minus sign.<br>Equal totals show $0.00. | — | AC-RSP-011, AC-RSP-012 |
| RSP-008 | Only completed payments and accepted requests count toward the totals. | FR-SUM-004 | Pending requests, rejected requests and payments that are not complete do not count. | BR-RSP-01 | AC-RSP-013, AC-RSP-014, AC-RSP-015, AC-RSP-016 |
| RSP-009 | An accepted request counts as money sent for the person who paid it and as money received for the requester. | FR-SUM-005 | The direction is the reverse of a payment's direction. | BR-RSP-02 | AC-RSP-017, AC-RSP-018 |
| RSP-010 | The Reports page tells the user what counts toward the totals. | FR-SUM-006 | The note says the totals can differ from the feed.<br>The feed also shows pending and rejected requests. | — | AC-RSP-019 |
| RSP-011 | The Reports page shows zero totals and a no-activity message when nothing qualifies in the range. | FR-SUM-007 | All three money totals show $0.00. | — | AC-RSP-020, AC-RSP-021 |
| RSP-012 | The Reports page lists up to five people the user paid the most in the selected range. | FR-TOP-001 | A user who paid fewer than five people sees only those people. | BR-RSP-04 | AC-RSP-022, AC-RSP-023 |
| RSP-013 | The list ranks people by the total amount the user paid them, highest first. | FR-TOP-002 | The ranking question is "who do I pay most?". | BR-RSP-02, BR-RSP-04 | AC-RSP-024 |
| RSP-014 | Each person in the list shows their name and the total amount paid. | FR-TOP-003 | Amounts show in US dollars. | BR-RSP-04 | AC-RSP-025 |
| RSP-015 | Only completed payments and accepted requests count toward the ranking. | FR-TOP-004 | The rule is the same one the totals use. | BR-RSP-01 | AC-RSP-026, AC-RSP-027 |
| RSP-016 | The Reports page shows a message when the user paid no one in the range. | FR-TOP-005 | The message replaces the list. | — | AC-RSP-028 |

*All requirement IDs share the prefix `RSP`. Non-functional requirements are the bullets in section 8.*

---

## 6. Business Rules

**BR-RSP-01** — Money that moved — Elaborates: RSP-005, RSP-006, RSP-008, RSP-015
- A payment counts when it is complete.
- A request counts only when it is accepted.
- Pending requests, rejected requests and payments that are not complete never count.
- The request status decides. A complete status alone is not enough, because rejected requests are stored as complete.

Decision flow:

```mermaid
flowchart TD
    A[Transaction created in the date range] --> B{Is it a request?}
    B -- No --> C{Is the payment complete?}
    C -- Yes --> D[Counts]
    C -- No --> E[Does not count]
    B -- Yes --> F{Is the request accepted?}
    F -- Yes --> D
    F -- No --> E
```

**BR-RSP-02** — Direction of money — Elaborates: RSP-005, RSP-006, RSP-009, RSP-013
- For a payment, the sender pays and the receiver is paid.
- For an accepted request, the person asked to pay is the payer. The requester is the person paid.
- Total sent adds the counted amounts the user paid.
- Total received adds the counted amounts the user was paid.

**BR-RSP-03** — Which transactions fall in a range — Elaborates: RSP-003, RSP-004
- A transaction belongs to a range by the date and time it was created.
- A range includes its whole start day and its whole end day.
- Days follow the user's browser time zone.
- The default range runs from the first day to the last day of the current calendar month.

**BR-RSP-04** — Top-payee ranking — Elaborates: RSP-012, RSP-013, RSP-014
- For each person the user paid, add the counted amounts the user paid that person in the range.
- List the five people with the highest totals, highest first.
- If fewer than five people qualify, list all of them.
- How to order two people with the same total is not decided. See OP-RSP-004.

---

## 7. Required Business Information

| **Data Attribute** | **Business Meaning** | **Required?** | **Logical Source / Notes** | **Required By** |
|---|---|---|---|---|
| Transaction amount | The money value of a transaction, kept in cents. | Yes | Existing transaction data | RSP-005, RSP-006, RSP-007, RSP-013, RSP-014 |
| Transaction creation time | When the transaction was created. Places it in a range. | Yes | Existing transaction data | RSP-003, RSP-004 |
| Transaction status | Whether a payment is complete. | Yes | Existing transaction data | RSP-008 |
| Request status | Whether a request is pending, accepted or rejected. Empty for a payment. | Yes | Existing transaction data | RSP-008, RSP-009, RSP-015 |
| Sender and receiver | The two people in a transaction. | Yes | Existing transaction data | RSP-005, RSP-006, RSP-009, RSP-012, RSP-013 |
| Person's full name | The name shown for each top payee. | Yes | Existing user data | RSP-014 |

---

## 8. Business Dependencies & Constraints

- NFR-RSP-01 (Performance) — PRD Ref: NFR-RPT-001 — The totals and the top payees appear within a target time. The target is TBD until the current feed load time is measured.
- NFR-RSP-02 (Security) — PRD Ref: NFR-RPT-002 — A user sees only their own totals and top payees.
- NFR-RSP-03 (Reliability) — PRD Ref: NFR-SUM-001 — Money amounts are calculated in whole cents and shown in US dollars.
- Existing transaction data: payments, requests and their statuses.
- Existing date range behavior on the transaction feeds.
- The existing nav drawer.
- Related Story AI-52 describes the spending summary cards in more detail.
- Cross-Spec Relationship: SPEC-002 depends on this spec. The relationship is `sequential-dependency`. SPEC-002's export action sits on this page and reuses this page's date range and counting rule.

---

## 9. Open Product Decisions (BA / PO Decisions Only)

| **OP ID** | **Category** | **Question** | **Options** | **Recommendation** | **Resolver** | **Priority** |
|---|---|---|---|---|---|---|
| OP-RSP-001 | Scope Clarification | Should the page show a net change total, which the Epic does not name? | A: Yes, keep it, because it answers "am I spending more than I receive".<br>B: No, show only sent and received. | A (MEDIUM confidence) | BA / PO | Should resolve before dev |
| OP-RSP-002 | Data Definition | Should an accepted request count on the day it was created or the day it was accepted? | A: Creation day, which matches the feeds.<br>B: Acceptance day, which matches when money moved.<br>C: Creation day, and the page note says so. | C (MEDIUM confidence) | BA / PO | Should resolve before dev |
| OP-RSP-003 | Scope Clarification | Can the top-payees list include people who are not the user's contacts? | A: Yes, anyone the user paid.<br>B: No, contacts only. | A (MEDIUM confidence) | BA / PO | Should resolve before dev |
| OP-RSP-004 | Business Rule | How should two people with the same total be ordered in the top list? | A: Most recent payment first.<br>B: Alphabetical by name. | A (LOW confidence) | BA / PO | Can resolve during dev |
| OP-RSP-005 | UX Behavior | What should the page show while the figures load, and if loading fails? | A: A loading indicator, then an error message with a retry.<br>B: Follow the loading and error patterns the feeds already use. | B (MEDIUM confidence) | BA / PO | Should resolve before dev |
| OP-RSP-006 | UX Behavior | What accessibility standard applies to the new page and list? | A: State that the page follows the app's existing accessibility level.<br>B: Set an explicit standard. | A (LOW confidence) | BA / PO | Should resolve before dev |
| OP-RSP-007 | UX Behavior | Does clearing the date range return the page to the current calendar month? | A: Yes.<br>B: No, it shows all time. | A (MEDIUM confidence) | BA / PO | Can resolve during dev |
| OP-RSP-008 | Data Definition | The existing feeds treat each picked day as a UTC day. This spec follows the user's browser time zone instead. For a user outside UTC, a transaction near midnight can fall on a different day in the feeds than on Reports. Which rule should Reports follow? | A: The browser time zone, as decided. Totals can differ from the feeds at day boundaries, and the page note says so.<br>B: The feeds' UTC days. Totals match the feeds exactly, but "this month" can start at the wrong local time. | None — A follows the PRD decision on time zones. B follows the Epic outcome that totals agree with the feed. A BA / PO call. | BA / PO | Should resolve before dev |

---

## 10. Acceptance Criteria

| **AC ID** | **Req ID** | **Type** | **Given** | **When** | **Then** |
|---|---|---|---|---|---|
| AC-RSP-001 | RSP-001 | Positive | A signed-in user | They open the nav drawer | A Reports item shows with the other items |
| AC-RSP-002 | RSP-001 | Negative | A visitor who is not signed in | They open the Reports page address directly | They are asked to sign in and see no report data |
| AC-RSP-003 | RSP-002 | Positive | A signed-in user | They select Reports | The Reports page opens with the date range, the totals and the top-payees list |
| AC-RSP-004 | RSP-003 | Positive | The user has counted activity in March and in April | They choose a range covering only March | The totals and the top list use March activity only |
| AC-RSP-005 | RSP-003 | Boundary | A counted transaction created on the first day and one on the last day of the range | The range is applied | Both transactions are included |
| AC-RSP-006 | RSP-003 | Negative | A counted transaction created the day after the range's end date | The range is applied | The transaction is not included |
| AC-RSP-007 | RSP-004 | Positive | Today is 15 March | The user opens the Reports page | The range shown is 1 March to 31 March |
| AC-RSP-008 | RSP-004 | Boundary | It is 00:30 on 1 April in the browser's time zone and still 31 March in UTC | The user opens the page | The range shown is April |
| AC-RSP-009 | RSP-005 | Positive | The user paid $50.00 and $20.00 in two completed payments in the range | The page loads | Total sent shows $70.00 |
| AC-RSP-010 | RSP-006 | Positive | Another user paid the user $30.00 in a completed payment in the range | The page loads | Total received shows $30.00 |
| AC-RSP-011 | RSP-007 | Positive | The user sent $50.00 and received $20.00 in the range | The page loads | Net change shows -$30.00 |
| AC-RSP-012 | RSP-007 | Boundary | The user sent and received the same amount in the range | The page loads | Net change shows $0.00 |
| AC-RSP-013 | RSP-008 | Positive | The range holds one completed payment and one accepted request | The page loads | Both count toward the totals |
| AC-RSP-014 | RSP-008 | Negative | The range holds a pending request | The page loads | The request does not change any total |
| AC-RSP-015 | RSP-008 | Negative | The range holds a rejected request | The page loads | The request does not change any total |
| AC-RSP-016 | RSP-008 | Negative | The range holds a payment that is not complete | The page loads | The payment does not change any total |
| AC-RSP-017 | RSP-009 | Positive | The user requested $40.00 from another user, who accepted | The requester views the page | Total received includes $40.00 |
| AC-RSP-018 | RSP-009 | Positive | Another user requested $40.00 from the user, and the user accepted | The user views the page | Total sent includes $40.00 |
| AC-RSP-019 | RSP-010 | Positive | The page loads | The user reads the page | A note says only completed payments and accepted requests count and that totals can differ from the feed |
| AC-RSP-020 | RSP-011 | Positive | No counted transaction exists in the range | The page loads | Total sent, total received and net change show $0.00 and a no-activity message shows |
| AC-RSP-021 | RSP-011 | Negative | The range holds only pending and rejected requests | The page loads | The same zero totals and no-activity message show |
| AC-RSP-022 | RSP-012 | Positive | The user paid seven different people in the range | The page loads | The list shows five people |
| AC-RSP-023 | RSP-012 | Boundary | The user paid three different people in the range | The page loads | The list shows those three people |
| AC-RSP-024 | RSP-013 | Positive | The user paid Ana $90.00, Ben $40.00 and Cy $120.00 | The page loads | The list order is Cy, Ana, Ben |
| AC-RSP-025 | RSP-014 | Positive | The user paid Cy Doe $120.00 in the range | The page loads | The row shows "Cy Doe" and $120.00 |
| AC-RSP-026 | RSP-015 | Positive | The user accepted a $25.00 request from Eli | The page loads | Eli appears with $25.00 paid |
| AC-RSP-027 | RSP-015 | Negative | The user was asked to pay Dee, and the request was rejected | The page loads | Dee does not appear in the list |
| AC-RSP-028 | RSP-016 | Positive | The user paid no one in the range | The page loads | A message shows in place of the list |
