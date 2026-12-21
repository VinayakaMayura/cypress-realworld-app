---
feature_name: Reports & Insights
feature_slug: AI-75-reports-insights
spec_id: SPEC-002
source_prd: ba/prds/AI-75-reports-insights/prd.md
team: firstAlt team
artifact_type: tech-spec
status: draft
reviewed_by: Pending
sourceSpecSha: null
---

# Technical Specification: Transaction CSV Export (SPEC-002)

## Review Focus (Tech Lead)

- **Interface Contracts:** one new endpoint, `GET /reports/export`. It is the first non-JSON response in this API. See §3.
- **Non-Goals:** no other file formats, no stored data, no second counting rule.
- **Technical Open Points:** OP-TECH-003 (file encoding for Excel), OP-TECH-004 (how the server learns the browser time zone).
- **Security-Sensitive:** Yes. The file holds a user's transactions, so it must be scoped to the signed-in user.
- **Repository Boundaries:** one repository, `cypress-realworld-app`. It builds on files SPEC-001 creates. See `tech-spec-prd.md` §2.

---

## 1. Proposed Technical Approach

#### EXP-001 (download action)
- **cypress-realworld-app** — [screen/field change] — Pattern: not available in this deployment — Add a download action to `src/containers/ReportsContainer.tsx`, the container SPEC-001 creates.
  - The action calls the shared `httpClient` with `responseType: "blob"`, then saves the result through an object URL.
  - Do not use a plain link. In the Auth0, Okta, Cognito and Google modes, `httpClient` adds the Bearer header, and a link would not.
  - The existing `dataMachine` expects an array of results, so the download sits outside it.

#### EXP-002, EXP-004 (range and counted filter)
- **cypress-realworld-app** — [API/contract change] — Pattern: not available in this deployment — `GET /reports/export` is added to `backend/report-routes.ts`, the router SPEC-001 creates.
  - It reuses `getCountedTransactionsForUser` from SPEC-001, with the same `dateRangeStart` and `dateRangeEnd`. It adds no counting logic.
  - The report query validator from SPEC-001 is reused, and the `timeZone` parameter is added to it.

#### EXP-003 (row content)
- **cypress-realworld-app** — [data change (derived)] — Pattern: not available in this deployment — A new pure serializer turns counted transactions into CSV text.
  - Each row has date, other person, direction, amount and description.
  - Direction and other person come from `getPayerId` and `getPayeeId`, the SPEC-001 helpers.
  - Money converts from cents to dollars with two decimals. Rows run newest created first. The feeds order by last-modified time (`formatTransactionsForApiResponse`), so the serializer sorts by creation time itself.
  - A header row is always written, even when there are no transactions.
  - A description with a comma, a quote or a line break is wrapped in quotes, and inner quotes are doubled.

#### NFR-EXP-01 (opens in Excel and Google Sheets)
- **cypress-realworld-app** — [API/contract change] — Pattern: not available in this deployment — The response is `text/csv; charset=utf-8` with `Content-Disposition: attachment`.
  - The body starts with a UTF-8 byte-order mark and ends lines with CRLF. See OP-TECH-003.

#### NFR-EXP-02 (own data only)
- **cypress-realworld-app** — [validation rule] — Pattern: not available in this deployment — The route uses `ensureAuthenticated` and reads the user id from `req.user`. It takes no user id from the request.

#### NFR-EXP-03 (exact money)
- **cypress-realworld-app** — [data change (derived)] — Pattern: not available in this deployment — The serializer builds the dollar string from integer cents with string arithmetic. No floating-point division touches money.

## 2. Goals & Non-Goals

- **Goals:**
  - A correct, escaped CSV for the selected range.
  - The same counting rule as the totals, with no second copy.
  - A serializer that unit tests can check without a server.
- **Non-Goals:**
  - No XLSX, PDF or JSON export.
  - No streaming or paging of very large files.
  - No change to what SPEC-001 counts.
- **Known Risks Not Addressed (pre-existing, PRD-accepted):** None — this change adds no new adjacency to an unaddressed gap.

## 3. Interface & Contract Discovery — this spec's own, local-only interfaces

| Interface / Endpoint | Producing Service | Consumer Service | Current Contract Status | Required Enhancements / Payload Changes | Requirement ID(s) |
|---|---|---|---|---|---|
| GET /reports/export | Express API | React app | New | Whole endpoint is new. First file-download response in this API. | SPEC-002: EXP-001, EXP-002, EXP-003, EXP-004 |

**GET /reports/export — New.** Auth is required.

- **Query:** `dateRangeStart` and `dateRangeEnd` as ISO 8601 timestamps, plus `timeZone`, an IANA name such as `Pacific/Auckland`. All three are required. An invalid value returns the existing 422 response.
- **Response headers:** `Content-Type: text/csv; charset=utf-8` and `Content-Disposition: attachment; filename="transactions-<start>-<end>.csv"`.
- **Response body:**

```csv
Date,Other person,Direction,Amount,Description
2026-03-05,Ana Smith,Sent,12.50,Lunch
```

- **Rules:** the header row is always present. Column names, date format and amount format are open. See OP-EXP-002.

## 4-5. Microservice Ownership / Data Model — pointer only

See `tech-spec-prd.md` §4 and §5.

## 6. Rollout Blast Radius — this spec's own flag(s)

- **Feature Flag Name:** None. The PRD names no flag.
- **Toggle Strategy:** Not applicable.
- **Fallback Behavior:** Not applicable.

## 7. Technical Open Points & Implementation Risks

### OP-TECH-003: How should the file be encoded so Excel and Google Sheets both open it correctly?

- **Category:** Technical Boundary
- **Technical Question:** Should the file carry a UTF-8 byte-order mark and CRLF line endings?
- **Context:** Excel often reads a UTF-8 file as another encoding when there is no byte-order mark. Names with accents then show as broken characters. Google Sheets reads either form.
- **Options & Trade-offs:** A: Add the mark and use CRLF. Excel and Sheets both read it. The mark is invisible to people but is an extra byte sequence tools may strip. B: No mark, plain LF. Cleaner for scripts, but Excel may garble non-ASCII names.
- **Recommendation:** A (HIGH confidence — the PRD requires Excel and Sheets, and this is the standard fix)
- **Resolver:** Tech Lead
- **Priority:** Must resolve before dev
- **ADR candidate:** No — a file-format detail.

### OP-TECH-004: How does the server learn the browser time zone for the date column?

- **Category:** Technical Boundary
- **Technical Question:** The server stores creation times in UTC. The date column must show the day in the user's browser time zone. What gives the server that zone?
- **Context:** The range arrives as exact timestamps, so range membership needs no zone. Only the printed date does.
- **Options & Trade-offs:** A: The browser sends its IANA time zone name and the server formats the date. One serializer, easy to unit test. B: The browser builds the CSV from JSON rows. No zone parameter, but a second counting-and-formatting path in the UI. The counting rule could then drift from the server's.
- **Recommendation:** A (MEDIUM confidence)
- **Resolver:** Tech Lead
- **Priority:** Must resolve before dev
- **ADR candidate:** No — the rule stays on the server either way.
