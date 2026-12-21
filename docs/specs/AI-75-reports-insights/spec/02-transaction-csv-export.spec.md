---
spec_id: SPEC-002
spec_name: Transaction CSV Export
spec_slug: transaction-csv-export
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
  - grouping: Transaction Export (EXP)
    classification: not available
    cap_id: null
    req_ids: [EXP-001, EXP-002, EXP-003, EXP-004]
size_tier: XS
size_confidence:
  score: 0.8715
  label: High
content_confidence:
  score: 0.95
  label: High
---

# SPEC-002: Transaction CSV Export

## Review Focus (BA / Product Owner)

**For BA / PO:**
- Product Decisions: OP-EXP-001 (which transactions the file holds), OP-EXP-002 (date and amount format, row order), OP-EXP-003 (loading and error behavior for the download), OP-EXP-004 (size limit).
- Business Rules & Scenarios: BR-EXP-01 (what the file contains) and BR-EXP-03 (text safety). The first restates the counting rule from SPEC-001 so this spec reads alone.

---

## 1. Purpose & Scope

### 1.1 Purpose
Let a signed-in user take their transactions out of the app as a CSV file for budgeting or tax use.

### 1.2 In Scope
- A download action on the Reports page that produces a CSV file. (`EXP-001`)
- A file that holds the transactions in the date range selected on the page. (`EXP-002`)
- One row per transaction with date, other person, direction, amount and description. (`EXP-003`)
- A file that holds only the transactions that count toward the totals. (`EXP-004`)
- A file that opens correctly in Excel and Google Sheets, holds only the user's own data and keeps money exact. (`NFR-EXP-01`, `NFR-EXP-02`, `NFR-EXP-03`)

### 1.3 Out of Scope (Non-Goals)
- Export formats other than CSV.
- Exporting a different user's transactions.
- Scheduled or emailed exports.
- The Reports page, its date range and its totals. SPEC-001 delivers them.

---

## 2. User & Business Outcome

- A user downloads their transactions without copying them by hand.
- The file matches what the user sees on the Reports page.
- The file opens in the spreadsheet tools people already use.

---

## 3. Actors & Personas

| Actor / Persona | Role in this Capability | Known Permissions / Scoping |
|---|---|---|
| Signed-in user | Downloads their own transactions | Sees only their own transactions |

---

## 4. Definitions & Terminology

| Term | Definition | Source / Provenance |
|---|---|---|
| CSV file | A plain-text file with one line per transaction and values separated by commas. | STATED |
| Counted transaction | A completed payment, or an accepted request. SPEC-001 defines it. | STATED |
| Direction | Whether the user sent money or received money in a transaction. | DERIVED |
| Other person | The person on the other side of the transaction from the user. | DERIVED |

---

## 5. Requirements

| **Req ID** | **Requirement** | **PRD Ref** | **In Scope Detail** | **Business Rule Ref** | **AC Ref** |
|---|---|---|---|---|---|
| EXP-001 | The Reports page has an action that downloads the user's transactions as a CSV file. | FR-EXP-001 | The action sits on the Reports page that SPEC-001 delivers.<br>Only a signed-in user can download a file. | — | AC-EXP-001, AC-EXP-002 |
| EXP-002 | The CSV contains the transactions in the selected date range. | FR-EXP-002 | The file matches what the user sees on the page. | BR-EXP-01 | AC-EXP-003, AC-EXP-004, AC-EXP-005 |
| EXP-003 | Each CSV row is one transaction with its date, the other person, the direction, the amount and the description. | FR-EXP-003 | Direction says whether the user sent or received the money. | BR-EXP-02, BR-EXP-03 | AC-EXP-006, AC-EXP-007, AC-EXP-008 |
| EXP-004 | The CSV includes only completed payments and accepted requests. | FR-EXP-004 | The file counts the same transactions as the totals. | BR-EXP-01 | AC-EXP-009, AC-EXP-010, AC-EXP-011 |

*All requirement IDs share the prefix `EXP`. Non-functional requirements are the bullets in section 8.*

---

## 6. Business Rules

**BR-EXP-01** — What the file contains — Elaborates: EXP-002, EXP-004
- A transaction is in the file when it was created inside the selected date range.
- The range includes its whole start day and its whole end day, in the user's browser time zone.
- A transaction is in the file only when it counts: a completed payment, or an accepted request.
- Pending requests, rejected requests and payments that are not complete are left out.
- These are the same rules SPEC-001 uses for the totals (BR-RSP-01 and BR-RSP-03). They are repeated here so this spec reads alone.
- The choice to leave out uncounted transactions is open. See OP-EXP-001.

**BR-EXP-02** — Content of each row — Elaborates: EXP-003
- A row holds five values in this order: date, other person, direction, amount, description.
- Direction is "Sent" when the user paid and "Received" when the user was paid.
- For an accepted request, the person asked to pay is the payer. This is the same rule as BR-RSP-02.
- The date is the day the transaction was created, in the user's browser time zone.
- The amount is in US dollars, with two decimal places.
- Rows run newest first by creation time. The feeds order by last-modified time instead, so the two can differ.
- A file with no rows still holds the header row.
- The exact date format, amount format and file name are open. See OP-EXP-002.

**BR-EXP-03** — Text safety — Elaborates: EXP-003
- A description that holds a comma, a quote or a line break stays in one cell.
- The file reads the same in Excel and in Google Sheets.

---

## 7. Required Business Information

| **Data Attribute** | **Business Meaning** | **Required?** | **Logical Source / Notes** | **Required By** |
|---|---|---|---|---|
| Transaction creation time | When the transaction was created. Places it in the range and gives the row's date. | Yes | Existing transaction data | EXP-002, EXP-003 |
| Transaction amount | The money value, kept in cents and written in dollars. | Yes | Existing transaction data | EXP-003 |
| Transaction status and request status | Decide whether a transaction counts. | Yes | Existing transaction data | EXP-004 |
| Sender and receiver | Decide the direction and the other person. | Yes | Existing transaction data | EXP-003 |
| Person's full name | The other person's name in the row. | Yes | Existing user data | EXP-003 |
| Description | The note the user typed with the transaction. | Yes | Existing transaction data | EXP-003 |

---

## 8. Business Dependencies & Constraints

- NFR-EXP-01 (Usability) — PRD Ref: NFR-EXP-001 — The CSV opens correctly in Excel and Google Sheets.
- NFR-EXP-02 (Security) — PRD Ref: NFR-RPT-002 — The file holds only the signed-in user's own transactions.
- NFR-EXP-03 (Reliability) — PRD Ref: NFR-SUM-001 — Amounts in the file are exact, calculated in whole cents and written in US dollars.
- SPEC-001's Reports page, date range and counting rule.
- Existing transaction data: payments, requests and their statuses.
- Cross-Spec Relationship: this spec depends on SPEC-001. The relationship is `sequential-dependency`. The export action cannot exist until the Reports page and its date range exist.

---

## 9. Open Product Decisions (BA / PO Decisions Only)

| **OP ID** | **Category** | **Question** | **Options** | **Recommendation** | **Resolver** | **Priority** |
|---|---|---|---|---|---|---|
| OP-EXP-001 | Business Rule | Should the CSV hold only the transactions that count toward the totals? | A: Yes, only counted transactions. The file matches the totals.<br>B: No, every transaction in the range, with a status column for pending and rejected ones. | A (MEDIUM confidence) | BA / PO | Should resolve before dev |
| OP-EXP-002 | Data Definition | What are the date format, the amount format, the file name and the row order? | A: Date as YYYY-MM-DD, amount as 12.50 with no currency symbol, name "transactions-<start>-<end>.csv", rows newest created first.<br>B: Match the on-screen formats, with a currency symbol, and order rows as the feeds do (last modified first). | A (MEDIUM confidence) | BA / PO | Should resolve before dev |
| OP-EXP-003 | UX Behavior | What does the user see while the download runs, and if it fails? | A: A busy indicator on the action, then an error message with a retry.<br>B: Follow the patterns the feeds already use. | B (MEDIUM confidence) | BA / PO | Should resolve before dev |
| OP-EXP-004 | Scope Clarification | Should the export have a size limit? | A: No limit. A long range makes a large file.<br>B: Set a limit and say so on the page. | A (LOW confidence) | BA / PO | Can resolve during dev |

---

## 10. Acceptance Criteria

| **AC ID** | **Req ID** | **Type** | **Given** | **When** | **Then** |
|---|---|---|---|---|---|
| AC-EXP-001 | EXP-001 | Positive | The user is on the Reports page | They use the download action | A CSV file downloads |
| AC-EXP-002 | EXP-001 | Negative | A visitor who is not signed in | They request the export address directly | No file is returned and they are asked to sign in |
| AC-EXP-003 | EXP-002 | Positive | The user has counted transactions in March and in April, and the range is March | They download the file | The file holds March transactions only |
| AC-EXP-004 | EXP-002 | Boundary | A counted transaction created on the last day of the range | They download the file | The transaction is in the file |
| AC-EXP-005 | EXP-002 | Negative | A counted transaction created the day after the range's end date | They download the file | The transaction is not in the file |
| AC-EXP-006 | EXP-003 | Positive | One completed payment of $12.50 to Ana on 2026-03-05, described "Lunch" | They download the file | The file has a header row and one row: 2026-03-05, Ana, Sent, 12.50, Lunch |
| AC-EXP-007 | EXP-003 | Positive | The user accepted an $8.00 request from Ben | They download the file | The row shows Ben as the other person, direction Sent and amount 8.00 |
| AC-EXP-008 | EXP-003 | Boundary | A description of: Pizza, "large" | They download the file | The description stays in one cell and keeps its comma and quotes |
| AC-EXP-009 | EXP-004 | Negative | The range holds a pending request and a rejected request | They download the file | Neither request is in the file |
| AC-EXP-010 | EXP-004 | Positive | The range holds a completed payment and an accepted request | They download the file | Both transactions are in the file |
| AC-EXP-011 | EXP-004 | Boundary | No counted transaction exists in the range | They download the file | The file holds only the header row |
