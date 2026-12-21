---
created_at: 2026-12-21T11:12:20Z
tokens_used: 7871105
tshirt_size: M
epic_key: AI-75
epic_ingestion_summary: Ingested Jira Epic AI-75 into a normalized PRD draft; 6 questions answered, 12 open questions remain for BA.
---

# Reports & Insights

## 1. Problem Statement

- Signed-in users cannot see how much money they sent or received over a period.
- Users cannot see who they pay most.
- Users add up amounts by hand from the transaction feeds.
- Users cannot take their transactions out of the app for budgeting or tax purposes.

## 2. Business Need

- Users want to understand their payment activity without doing arithmetic.
- Totals that agree with the user's transactions build trust in the app's numbers.
- A CSV export lets users reuse their data in budgeting and tax tools.
- The KPIs in section 3 measure success.

## 3. Expected Outcome

- A signed-in user gets totals, their top payees and a CSV download from one Reports page.

| **KPI** | **Baseline** | **Target** |
|---|---|---|
| Reports page reachable from the nav drawer | Not available | Reachable for every signed-in user |
| Totals agree with the user's completed transactions | No totals exist | 100% agreement |
| CSV opens correctly in Excel and Google Sheets | No export exists | Opens correctly in both |
| Automated test coverage of the Epic | None | Cypress component, API and E2E tests cover the Epic |

# 4. Background & Context

- **Current Process (As-Is):** Users scroll the Everyone, Friends and Mine feeds and add up amounts by hand.
- **Customer/User Pain Points:**
    - A user cannot answer "how much did I spend this month?" without manual arithmetic.
    - A user cannot answer "who do I pay most?" without manual arithmetic.
    - A user cannot export transactions for budgeting or tax purposes.
- **Business Drivers:** Give users insight into their own payment activity.
- **Regulatory Drivers:** N/A

# 5. Functional Requirements

### Capability: Reports Page (`RPT`) — Capability-map classification: not available (no context/analysis/known-capabilities.md in context)

| **Req ID** | **Requirement** | **In Scope Detail** | **Assumptions** | **Dependencies** | **Approach Ref** |
|---|---|---|---|---|---|
| FR-RPT-001 | The nav drawer shows a Reports item. | Every signed-in user sees it.<br>It sits with the other nav drawer items. | — | Existing nav drawer | APP-RPT-001 |
| FR-RPT-002 | Selecting the Reports item opens the Reports page. | The page holds the totals, the top payees and the export. | — | FR-RPT-001 | APP-RPT-002 |
| FR-RPT-003 | The user can choose a date range on the Reports page. | One range controls every section of the page.<br>The range includes both the start date and the end date. | Matches how the feed date filter behaves. | FR-RPT-002 | APP-RPT-003 |
| FR-RPT-004 | The Reports page shows the current calendar month until the user chooses another range. | Opening the page needs no filter choice first. | The calendar month follows the user's browser time zone. | FR-RPT-003 | APP-RPT-004 |

### Capability: Spending Summary (`SUM`) — Capability-map classification: not available (no context/analysis/known-capabilities.md in context)

| **Req ID** | **Requirement** | **In Scope Detail** | **Assumptions** | **Dependencies** | **Approach Ref** |
|---|---|---|---|---|---|
| FR-SUM-001 | The Reports page shows the total amount the user sent in the selected range. | The total adds up whole transactions only. | — | FR-SUM-004, FR-RPT-003 | APP-SUM-001 |
| FR-SUM-002 | The Reports page shows the total amount the user received in the selected range. | The total adds up whole transactions only. | — | FR-SUM-004, FR-RPT-003 | APP-SUM-002 |
| FR-SUM-003 | The Reports page shows the net change, which is the total received minus the total sent. [NEEDS VALIDATION] | A negative net change is possible. | The BA has not confirmed this extra total. | FR-SUM-001, FR-SUM-002 | APP-SUM-003 |
| FR-SUM-004 | Only completed payments and accepted requests count toward the totals. | Pending requests, rejected requests and unfinished payments do not count.<br>The BA chose this rule over matching the feed row for row. | — | Existing transaction data | APP-SUM-004 |
| FR-SUM-005 | An accepted request counts as money sent for the person who paid it and as money received for the requester. | The direction is the reverse of a payment's direction. | — | FR-SUM-004 | APP-SUM-005 |
| FR-SUM-006 | The Reports page tells the user what counts toward the totals. | The note says the totals can differ from the feed.<br>The feed also shows pending and rejected requests. | — | FR-SUM-004 | APP-SUM-006 |
| FR-SUM-007 | The Reports page shows zero totals and a no-activity message when nothing qualifies in the range. | All three money totals show $0.00. | — | FR-SUM-004 | APP-SUM-007 |

### Capability: Top Payees (`TOP`) — Capability-map classification: not available (no context/analysis/known-capabilities.md in context)

| **Req ID** | **Requirement** | **In Scope Detail** | **Assumptions** | **Dependencies** | **Approach Ref** |
|---|---|---|---|---|---|
| FR-TOP-001 | The Reports page lists up to five people the user paid the most in the selected range. | A user who paid fewer than five people sees only those people. | — | FR-RPT-003 | APP-TOP-001 |
| FR-TOP-002 | The list ranks people by the total amount the user paid them, highest first. | The BA chose "who do I pay most?" as the ranking question. | — | FR-TOP-004 | APP-TOP-002 |
| FR-TOP-003 | Each person in the list shows their name and the total amount paid. | Amounts show in US dollars. | — | FR-TOP-001 | APP-TOP-003 |
| FR-TOP-004 | Only completed payments and accepted requests count toward the ranking. | The rule is the same one the totals use. | — | FR-SUM-004, FR-SUM-005 | APP-TOP-004 |
| FR-TOP-005 | The Reports page shows a message when the user paid no one in the range. | The message replaces the list. | — | FR-TOP-004 | APP-TOP-005 |

### Capability: Transaction Export (`EXP`) — Capability-map classification: not available (no context/analysis/known-capabilities.md in context)

| **Req ID** | **Requirement** | **In Scope Detail** | **Assumptions** | **Dependencies** | **Approach Ref** |
|---|---|---|---|---|---|
| FR-EXP-001 | The Reports page has an action that downloads the user's transactions as a CSV file. | The action sits on the Reports page. | — | FR-RPT-002 | APP-EXP-001 |
| FR-EXP-002 | The CSV contains the transactions in the selected date range. | The file matches what the user sees on the page. | — | FR-RPT-003 | APP-EXP-002 |
| FR-EXP-003 | Each CSV row is one transaction with its date, the other person, the direction, the amount and the description. | Direction says whether the user sent or received the money. | — | FR-EXP-002 | APP-EXP-003 |
| FR-EXP-004 | The CSV includes only completed payments and accepted requests. [NEEDS VALIDATION] | The file counts the same transactions as the totals. | The BA has not confirmed this choice for the export. | FR-SUM-004 | APP-EXP-004 |

# 6. Non-Functional Requirements

| **Req ID** | **Capability** | **Story Title** | **In Scope** | **Assumptions** | **Dependencies** | **Approach Ref** |
|---|---|---|---|---|---|---|
| NFR-RPT-001 | Performance | Reports figures load quickly | The totals and the top payees appear within TBD (requires baseline measurement). | — | — | APP-RPT-NFR-001 |
| NFR-RPT-002 | Security | Users see only their own data | A user sees only their own totals, top payees and exports. | — | FR-RPT-002 | APP-RPT-NFR-002 |
| NFR-SUM-001 | Reliability | Money amounts are exact | Amounts are calculated in whole cents and shown in US dollars. | — | — | APP-SUM-NFR-001 |
| NFR-EXP-001 | Usability | CSV opens correctly | The CSV opens correctly in Excel and Google Sheets. | — | FR-EXP-001 | APP-EXP-NFR-001 |

# 7. Requirement Dependency Map

```
FR-RPT-001  Nav drawer shows a Reports item
│
├── Direct consequences of this row:
│     FR-RPT-002  Selecting it opens the Reports page
│           │
│           └── Direct consequences of FR-RPT-002:
│                 FR-RPT-003  The user chooses a date range
│                       │
│                       └── Direct consequences of FR-RPT-003:
│                             FR-RPT-004  The default range is the current calendar month
│
└── Wraps every row above, regardless of outcome:
      NFR-RPT-001  Figures load quickly
      NFR-RPT-002  Users see only their own data
```

```
FR-SUM-004  Only completed payments and accepted requests count
│         Root row: every total in this grouping applies this rule
│
├── Gated by (must be true before this row applies):
│     FR-RPT-003  The user chooses a date range
│
├── Direct consequences of this row:
│     FR-SUM-001  Total sent
│     FR-SUM-002  Total received
│     FR-SUM-003  Net change, which builds on FR-SUM-001 and FR-SUM-002
│     FR-SUM-005  An accepted request reverses direction
│     FR-SUM-006  The page explains what counts
│     FR-SUM-007  Zero totals and a message when nothing qualifies
│
└── Wraps every row above, regardless of outcome:
      NFR-SUM-001  Amounts are exact, in whole cents
```

```
FR-TOP-004  Only completed payments and accepted requests count toward the ranking
│         Same counting rule as FR-SUM-004
│
├── Gated by (must be true before this row applies):
│     FR-SUM-004  Only completed payments and accepted requests count
│     FR-SUM-005  An accepted request reverses direction
│
├── Direct consequences of this row:
│     FR-TOP-002  People are ranked by total amount paid
│     FR-TOP-005  A message shows when the user paid no one
│
└── Applies to the list as a whole:
      FR-TOP-001  Up to five people
      FR-TOP-003  Name and total amount per person
```

```
FR-EXP-001  The Reports page has a CSV download action
│
├── Direct consequences of this row:
│     FR-EXP-002  The CSV holds the selected date range
│           │
│           └── Direct consequences of FR-EXP-002:
│                 FR-EXP-003  One row per transaction with five columns
│     FR-EXP-004  Only completed payments and accepted requests, gated by FR-SUM-004
│
└── Wraps every row above, regardless of outcome:
      NFR-EXP-001  The CSV opens in Excel and Google Sheets
```

# 8. In Scope

- A Reports item in the nav drawer that opens a Reports page (FR-RPT-001, FR-RPT-002)
- A date range that controls the whole page, set to the current calendar month by default (FR-RPT-003, FR-RPT-004)
- Totals for money sent and money received, plus the net change (FR-SUM-001, FR-SUM-002, FR-SUM-003)
- Rules for what counts toward the totals, and a note that explains them (FR-SUM-004, FR-SUM-005, FR-SUM-006, FR-SUM-007)
- A list of the five people the user paid the most (FR-TOP-001, FR-TOP-002, FR-TOP-003, FR-TOP-004, FR-TOP-005)
- A CSV download of the user's transactions in the selected range (FR-EXP-001, FR-EXP-002, FR-EXP-003, FR-EXP-004)
- Speed, privacy, accuracy and spreadsheet-compatibility expectations for the page and the export (NFR-RPT-001, NFR-RPT-002, NFR-SUM-001, NFR-EXP-001)

# 9. Out of Scope

The BA has not confirmed this list yet. [NEEDS VALIDATION]

- Charts and trend graphs
- Export formats other than CSV
- Amount-range filtering on the Reports page
- Budget limits and spending alerts
- Reports about other users' activity
- Changes to how payments and requests are created or settled

# 10. Assumptions

- **Assumptions**
    - Only signed-in users can open the Reports page.
    - Amounts are stored in cents and shown in US dollars.
    - A transaction belongs to a date by its creation time, as in the feeds.
    - Date ranges follow the user's browser time zone.
    - The top-payees list can include anyone the user paid, not only the user's contacts. [NEEDS VALIDATION]
- **Dependencies**
    - Existing transaction data: payments, requests and their statuses.
    - Existing date range behavior on the transaction feeds.
    - The existing nav drawer.
    - Related Story AI-52 describes the spending summary cards in more detail.

## 11. User Personas

- **Signed-in user**
    - Role: A person with an account who pays and requests money.
    - Responsibility: Keeps track of their own spending and receipts.
    - Interaction with this feature: Opens Reports, picks a range, reads the totals and top payees, and downloads a CSV.

## 12. UX Reference

| **Screen / Flow** | **Type** | **Reference** | **Notes** |
|---|---|---|---|
| Reports page | TBD | TBD — requires UX design | No design work has started. |

## 13. Appendix A: Approach Reference

**APP-RPT-001 — Nav drawer entry**
- The Reports item sits with the existing nav drawer items.
- It uses the same label style as the other items.

**APP-RPT-002 — One page for all report content**
- The totals, the top payees and the export live on one page.
- This is the single place the Epic asks for.

**APP-RPT-003 — Date range matches the feeds**
- The range includes both the start date and the end date, as the feed filter does.
- One range controls every section of the page.

**APP-RPT-004 — Default period**
- The Epic's own example asks "how much did I spend this month?".
- The BA chose the current calendar month as the default.
- The month follows the user's browser time zone.

**APP-SUM-001 — Total sent**
- The total adds up the money that left the user's balance in the range.
- A payment the user made counts as sent.

**APP-SUM-002 — Total received**
- The total adds up the money that entered the user's balance in the range.
- A payment the user received counts as received.

**APP-SUM-003 — Net change**
- Net change is the total received minus the total sent.
- The BA has not yet confirmed that this total belongs on the page.

**APP-SUM-004 — Money that moved**
- A completed payment moved money. An accepted request moved money.
- Pending requests, rejected requests and unfinished payments moved no money.
- The BA chose this rule over matching the feed row for row.

**APP-SUM-005 — Request direction**
- In a request, the requester is stored as the sender. The person asked to pay is the receiver.
- Once the request is accepted, money flows from the receiver to the sender.

**APP-SUM-006 — Explaining the difference**
- The feed also shows pending and rejected requests. The totals do not.
- A short note on the page explains this, so the numbers do not look wrong.

**APP-SUM-007 — Empty state**
- An empty range shows zero amounts, not a blank page.
- The message tells the user that no activity qualified in the range.

**APP-TOP-001 — Five people**
- The list stops at five people.
- A user with fewer payees sees only those people.

**APP-TOP-002 — Ranked by amount paid**
- The BA chose "who do I pay most?" as the ranking question.
- How to order two people with the same total is not decided yet.

**APP-TOP-003 — What each row shows**
- Each row shows the person's name and the total amount paid.
- The amount uses the same US dollar format as the rest of the app.

**APP-TOP-004 — Same counting rule**
- The list uses the rules in FR-SUM-004 and FR-SUM-005.
- That keeps the list in step with the totals.

**APP-TOP-005 — Empty list**
- A user who paid no one sees a message, not an empty box.

**APP-EXP-001 — Download from the page**
- The export is one action on the Reports page.

**APP-EXP-002 — Same range as the page**
- The BA chose the selected date range over all transactions.
- The file matches what the user sees on screen.

**APP-EXP-003 — One row per transaction**
- The BA chose five columns: date, other person, direction, amount and description.
- Direction says whether the user sent or received the money.

**APP-EXP-004 — Same transactions as the totals**
- The file counts the same transactions as the totals.
- This suits budgeting and tax use.
- The BA has not yet confirmed it for the export.

**APP-RPT-NFR-001 — Speed target**
- No baseline exists yet.
- The target stays TBD until someone measures the current feeds.

**APP-RPT-NFR-002 — Own data only**
- Every figure and every file is scoped to the signed-in user.

**APP-SUM-NFR-001 — Whole cents**
- The app stores money in cents.
- Totals add whole cents and never fractions of a cent.

**APP-EXP-NFR-001 — Spreadsheet compatibility**
- Dates and amounts must read correctly in both tools.
- A description that contains a comma or a quote must stay in one cell.

## 14. Appendix B: Open Decisions & Ambiguities Log

| **ID** | **Issue** | **Resolution / Default Decision** | **Stakeholder / Date** | **Status** |
|---|---|---|---|---|
| DEC-001 | Where do totals, top payees and export live? | One Reports page, reached from the nav drawer. | Epic AI-75 / 2026-12-21 | Closed |
| DEC-002 | What counts toward the totals? | Only money that moved: completed payments and accepted requests. | BA / 2026-12-21 | Closed |
| DEC-003 | How are the top payees ranked? | The top five by total amount paid. | BA / 2026-12-21 | Closed |
| DEC-004 | What does the CSV contain? | The transactions in the selected date range. | BA / 2026-12-21 | Closed |
| DEC-005 | Which period shows first? | The current calendar month. | BA / 2026-12-21 | Closed |
| DEC-006 | Which time zone decides a date range? | The user's browser time zone. | BA / 2026-12-21 | Closed |
| DEC-007 | Which columns does the CSV have? | Date, other person, direction, amount, description. | BA / 2026-12-21 | Closed |
| DEC-008 | Should the page show a net change total? | Proposed: yes. Not yet confirmed. | Open | Open |
| DEC-009 | Should the CSV include only the transactions that count toward totals? | Proposed: yes. Not yet confirmed. | Open | Open |
| DEC-010 | Is the proposed Out of Scope list right? | Proposed from the Epic's goal. Not yet confirmed. | Open | Open |
| DEC-011 | Can the top-payees list include people who are not contacts? | Proposed: yes. Not yet confirmed. | Open | Open |
| DEC-012 | Does rejecting a request move money in the current app? | Not known. The code suggests it may. Check the running app. | Open | Open |
| DEC-013 | Should the page also show a transaction count, as Story AI-52 does? | Not in the Epic. Not added. | Open | Open |

## 15. Change Log

| **Version** | **Date** | **Author / Tool** | **Summary of Changes** |
| :--- | :--- | :--- | :--- |
| 1.0 | 2026-12-21 | gs:idea-to-prd | Initial baseline |
