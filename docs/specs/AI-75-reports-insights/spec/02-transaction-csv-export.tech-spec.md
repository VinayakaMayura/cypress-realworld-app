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
  - The page names the file itself. It formats the range's first and last days as `yyyy-MM-dd` in the browser time zone and sets `transactions-<start>-<end>.csv` as the link's `download` name. The browser cannot read the server's `Content-Disposition` across origins, because the CORS config sets no `exposedHeaders`.
  - Do not use a plain link. In the Auth0, Okta, Cognito and Google modes, `httpClient` adds the Bearer header, and a link would not.
  - The existing `dataMachine` expects an array of results, so the download sits outside it.

#### EXP-002, EXP-004 (range and counted filter)
- **cypress-realworld-app** — [API/contract change] — Pattern: not available in this deployment — `GET /reports/export` is added to `backend/report-routes.ts`, the router SPEC-001 creates.
  - It reuses `getCountedTransactionsForUser` from SPEC-001, with the same `dateRangeStart` and `dateRangeEnd`. It adds no counting logic.
  - The report query validator from SPEC-001 is reused, and the `timeZone` parameter is added to it.

#### EXP-003 (row content)
- **cypress-realworld-app** — [data change (derived)] — Pattern: not available in this deployment — A new pure serializer turns counted transactions into CSV text.
  - Each row has date, other person, direction, amount and description.
  - The date is the day the transaction was created, written `YYYY-MM-DD` in the zone given by `timeZone`. The serializer formats it with `formatInTimeZone` from `date-fns-tz`, which the repository already depends on. See D-09.
  - Direction and other person come from `getPayerId` and `getPayeeId`, the SPEC-001 helpers.
  - Money converts from cents to dollars with two decimals, written as a plain number with no currency symbol, for example `12.50`. Rows run newest created first. The feeds order by last-modified time (`formatTransactionsForApiResponse`), so the serializer sorts by creation time itself.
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
- **Response headers:** `Content-Type: text/csv; charset=utf-8` and `Content-Disposition: attachment; filename="transactions-<start>-<end>.csv"`. `<start>` and `<end>` are the range's first and last days, written `YYYY-MM-DD` in the `timeZone` zone. The page does not read this header. It builds the same name itself (D-07).
- **Response body:**

```csv
Date,Other person,Direction,Amount,Description
2026-03-05,Ana Smith,Sent,12.50,Lunch
```

- **Rules:** the header row is always present. Its text is `Date,Other person,Direction,Amount,Description`. BR-EXP-02 lists these five values in this order but does not fix the header text, so this text is the tech spec's proposal. The date is `YYYY-MM-DD` and the amount is a number with two decimals and no currency symbol, as BR-EXP-02 states.

## 4-5. Microservice Ownership / Data Model — pointer only

See `tech-spec-prd.md` §4 and §5.

## 6. Rollout Blast Radius — this spec's own flag(s)

- **Feature Flag Name:** None. The PRD names no flag.
- **Toggle Strategy:** Not applicable.
- **Fallback Behavior:** Not applicable.

## 7. Technical Open Points & Implementation Risks

~~OP-TECH-003: How should the file be encoded so Excel and Google Sheets both open it correctly?~~ — Resolved 2026-12-21 by Vinayaka G G. Full record: tech-spec-derivation-notes.md#D-08.

~~OP-TECH-004: How does the server learn the browser time zone for the date column?~~ — Resolved 2026-12-21 by Vinayaka G G. Full record: tech-spec-derivation-notes.md#D-09.
