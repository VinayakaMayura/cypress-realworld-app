---
status: not_started
---

# Technical Derivation & Decision Rationale: Reports & Insights

## 1. Per-Decision Rationale (`tech-spec-prd.md` + per-spec `tech-spec.md`)

The three foundational categories come first.

### D-01: Overall cross-spec integration approach (`tech-spec-prd.md` §1)

**Decision:** SPEC-002 builds on SPEC-001. One counted-transactions selector is built once, in SPEC-001, and reused.
**Rationale:** FR-EXP-004 says the file counts the same transactions as the totals. A second counting implementation could drift from the first.
**Alternatives considered:**
- Duplicate the counting logic inside the export endpoint. Rejected because the two rules could disagree on the same user and range.
**ADR candidate:** No — one shared function, not a new convention.

### D-02: Extend or add for each interface row (`01-…tech-spec.md` §3, `02-…tech-spec.md` §3)

**Decision:** Add a new router, `backend/report-routes.ts`, mounted at `/reports`. It holds `GET /reports/summary` and `GET /reports/export`. Both are new.
**Rationale:** `backend/transaction-routes.ts` already defines `/:transactionId`. A new `/transactions/summary` route would need to be registered before it, or Express would read "summary" as an id. A separate router removes that ordering hazard. The existing `isTransactionQSValidator` checks `rangeStartTs` and `rangeEndTs`, while the database functions read `dateRangeStart` and `dateRangeEnd`, so a new validator is needed either way.
**Alternatives considered:**
- Add the routes to `transaction-routes.ts`. Rejected because of the route-order hazard and because it mixes reporting into the feed router.
- Return totals and top payees from two separate endpoints. Rejected because both depend on the same counted set for the same range, and one request avoids two scans of the same data.
**ADR candidate:** No — local routing choice.

### D-03: Subsystem ownership (`tech-spec-prd.md` §4)

**Decision:** The Express API owns counting, aggregation and CSV text. The React app only fetches and shows.
**Rationale:** the counting rule and the CSV quoting need unit tests without a browser. One server-side implementation keeps the page and the file in step.
**Alternatives considered:**
- Count in the browser from the feed endpoints. Rejected because the feed endpoints paginate and would need many requests to cover a range.
**ADR candidate:** No.

### D-04: CSV built on the server (`02-…tech-spec.md` §1 EXP-003)

**Decision:** The server builds the CSV and sends it as an attachment. The browser fetches it through `httpClient` as a blob.
**Rationale:** the serializer is a pure function that unit tests can check. `httpClient` adds the Bearer header in the Auth0, Okta, Cognito and Google modes, which a plain link would lose.
**Alternatives considered:**
- Build the CSV in the browser from JSON rows. Open as OP-TECH-004 because it removes the time-zone parameter but adds a second counting-and-formatting path in the UI.
**ADR candidate:** No — a file-format and transport detail.

### D-05: No second counting rule (`01-…tech-spec.md` §1 RSP-015)

**Decision:** The top-payee ranking reads the same selector as the totals.
**Rationale:** FR-TOP-004 says the ranking uses the same rule as the totals. Reading one selector makes drift impossible.
**ADR candidate:** No.

**Consistency check across same-shaped decisions.** Both interface rows are "add a new endpoint", and each got the same evaluation: a new route in the same new router, the same auth middleware and the same validator. Neither found a real alternative beyond those in D-02 and D-04.

## 2. Repository Classification Rationale

No repository needed debate. The one affected repository, `cypress-realworld-app`, is classified `DIRECT` from direct code inspection (`EVIDENCE`).

This deployment has no `repo-manifest.csv`, no engineering profile and no pattern registry. No other repository could be checked, so none is named. This is a gap in the context store and is flagged in `spec-index.md` §4.

**Buildability re-verification (Step 6.2).** Phase 3 estimated no repo-breadth signal. The real classification found one repository and no cross-repo contract edge, so there is no mismatch. The decomposition was not re-run.

**Shared-registry companion check.** No requirement introduces a feature flag, a permission entry or any registry entry. Nothing to classify.

**Rollup check.** `check-requirement-ledger.sh` could not read the six-column `impacted-repositories.md` table in this version, because its row pattern stops at five columns. The check was done by script instead, in both directions, across all 26 requirement IDs. It found no difference.

## 3. Technical Open Points — Original Options

### OP-TECH-001: Does rejecting a request move money in the current app?

Options: A: Check in the running app. If a rejection moves money, raise a defect and keep the rule. B: If totals must match balances, change the rule to follow real movement. Recommendation: A.

### OP-TECH-002: What is the load-time target for the Reports figures?

Options: A: Measure the Everyone feed on the seed data and set the same target. B: Leave it TBD and record the measured value after build. Recommendation: A.

### OP-TECH-003: How should the file be encoded so Excel and Google Sheets both open it correctly?

Options: A: Add a UTF-8 byte-order mark and use CRLF. B: No mark, plain LF. Recommendation: A (HIGH confidence).

### OP-TECH-004: How does the server learn the browser time zone for the date column?

Options: A: The browser sends its IANA time zone name and the server formats the date. B: The browser builds the CSV from JSON rows. Recommendation: A (MEDIUM confidence).

## 4. Resolution Entries (appended by `tech-spec-review-walkthrough`)

### D-06: Reports date-range control (RSP-003, RSP-004, technical-requirement-review)

**Original options:** Recommendation given: B. A: add two opt-in props to the shared `TransactionDateRangeFilter`. B: a Reports-only control built on the exported `RangeCalendar`.
**Resolved by:** Vinayaka G G, 2026-12-21. Evidence: `cypress-realworld-app@23cdc51:src/components/TransactionDateRangeFilter.tsx#L45-L56`, `#L77-L82`, `#L104`; `src/utils/transactionUtils.ts#L235-L249`; `cypress/tests/ui/transaction-feeds.spec.ts#L240-L251`
**Resolution:** B. Reports gets its own range control built on the exported `RangeCalendar`. `ReportsContainer` holds the picked Dates, labels the chip and sends `toISOString()` values, so days follow the browser time zone. The shared filter, `localDateToUTCISOString` and the feeds are unchanged.
**ADR candidate:** No — a local component choice.

### D-07: Name of the downloaded CSV file (EXP-001, technical-requirement-review)

**Original options:** Recommendation given: A. A: the page builds the name and sets it as the link's `download` name. B: expose `Content-Disposition` in the shared CORS config and read it.
**Resolved by:** Vinayaka G G, 2026-12-21. Evidence: `cypress-realworld-app@23cdc51:backend/app.ts#L31-L34` (no `exposedHeaders`), `src/machines/createTransactionMachine.ts#L21` (absolute cross-origin API URLs)
**Resolution:** A. The page names the file from the two days it picked, formatted `yyyy-MM-dd` in the browser time zone. The server still sends `Content-Disposition` with the same name for non-browser callers. The shared CORS config is unchanged.
**ADR candidate:** No — a file-name detail.

### D-08: File encoding for Excel and Google Sheets (OP-TECH-003, resolved)

**Original options:** A: add a UTF-8 byte-order mark and use CRLF. B: no mark, plain LF.
**Resolved by:** Vinayaka G G, 2026-12-21
**Resolution:** A. The file starts with a UTF-8 byte-order mark and ends lines with CRLF.
**ADR candidate:** No — a file-format detail.

### D-09: How the server learns the browser time zone (OP-TECH-004, resolved)

**Original options:** A: the browser sends its IANA time zone name and the server formats the date. B: the browser builds the CSV from JSON rows.
**Resolved by:** Vinayaka G G, 2026-12-21
**Resolution:** A. `GET /reports/export` takes a `timeZone` query value. The server formats each row's date, and the file name's first and last days, in that zone with `formatInTimeZone`. An invalid zone name returns the existing 422, as §3 already states.
**ADR candidate:** No — the rule stays on the server either way.

### D-10: Rejected requests and balances (OP-TECH-001, resolved)

**Original options:** A: check in the running app. If a rejection moves money, raise a defect and keep the rule. B: if totals must match balances, change the rule to follow real movement.
**Resolved by:** Vinayaka G G, 2026-12-21. Evidence: `cypress-realworld-app@23cdc51:backend/database.ts#L578-L598`, `backend/transaction-routes.ts#L171-L183`, `backend/validators.ts#L90`, `src/components/TransactionDetail.tsx#L199-L213`
**Resolution:** A. The counting rule stays: only completed payments and accepted requests count. By code reading, a rejection runs the same balance transfer as an acceptance. This was read, not run. The running-app check, and any defect for that settlement behavior, sit outside this package, which does not change settlement.
**ADR candidate:** No — a behavior check, not a design choice.

### D-11: Load-time target for the Reports figures (OP-TECH-002, resolved)

**Original options:** A: measure the Everyone feed's response time on the seed data and set the same target. B: leave it TBD and record the measured value after build.
**Resolved by:** Vinayaka G G, 2026-12-21
**Resolution:** A. Measure the Everyone feed's response time on the seed data and set the same target for `GET /reports/summary`.
**ADR candidate:** No — a measurement, not a design choice.

## 4a. Technical Requirement Review Log (appended by `tech-spec-review-walkthrough`, per `technical-requirement-review-format.md`)

### Pass 1 — 2026-12-21 — Reviewed by Vinayaka G G

| Req ID / Group | Outcome | Notes |
|---|---|---|
| RSP-001, RSP-002 | Clean | — |
| RSP-003, RSP-004 | Recommendation accepted | See D-06. CAD-001 raised for the stale §1 block. |
| RSP-008, RSP-009 | Clean | Advisory: reuse the existing `isPayment` and `isAcceptedRequestTransaction`. `getTransactionsForUserByObj` already applies the date range. |
| RSP-005, RSP-006, RSP-007 | Clean | OP-TECH-001 is walked in Phase 1. |
| RSP-010, RSP-011 | Clean | Advisory: the note's content grew (time zone, creation day). The block is still accurate. |
| RSP-012, RSP-013, RSP-014 | Clean | OP-RSP-004 (tie order) is still open and low priority. |
| RSP-015 | Clean | — |
| RSP-016 | Clean | — |
| NFR-RSP-01 | Clean | OP-TECH-002 is walked in Phase 1. |
| NFR-RSP-02 | Clean | `ensureAuthenticated` and `req.user?.id` verified in code. |
| NFR-RSP-03 | Clean | — |
| EXP-001 | Recommendation accepted | See D-07. The snapshot shows the post-fix text. |
| EXP-002, EXP-004 | Clean | Advisory: new validators belong in `backend/validators.ts`. Name the file when SPEC-001's report validator is built. |
| EXP-003 | Drift raised | CAD-002. OP-TECH-004 is walked in Phase 1. |
| NFR-EXP-01 | Clean | OP-TECH-003 is walked in Phase 1. |
| NFR-EXP-02 | Clean | — |
| NFR-EXP-03 | Clean | — |

<details><summary>Snapshot (§1/§3/§9 content reviewed this pass, for delta detection next pass)</summary>

**RSP-001, RSP-002:** - **cypress-realworld-app** — [screen/field change] — Pattern: not available in this deployment — Add a Reports item to `src/components/NavDrawer.tsx`, same `ListItem` shape, with `data-test="sidenav-reports"`.
  - Add an exact `/reports` route to `src/containers/PrivateRoutesContainer.tsx`.
  - The route renders a new `src/containers/ReportsContainer.tsx`. The private-route guard already blocks signed-out visitors.
§3 row(s): no §3 counterpart — no interface implication
§9 repo tier(s): cypress-realworld-app: DIRECT (EVIDENCE)

**RSP-003, RSP-004:** - **cypress-realworld-app** — [screen/field change] — Pattern: not available in this deployment — `ReportsContainer` owns the selected range and reuses `src/components/TransactionDateRangeFilter.tsx`. That component takes `filterDateRange`, `dateRangeFilters` and `resetDateRange`.
  - The default range runs from the first to the last day of the current month. The browser computes it.
  - The container sends `dateRangeStart` and `dateRangeEnd` as ISO timestamps on each request.
  - **Day boundaries are open.** The filter converts picked days with `localDateToUTCISOString`, which treats local clock fields as UTC. OP-RSP-008 decides whether Reports keeps that convention or uses true local-time boundaries.
§3 row(s): GET /reports/summary — New. Whole endpoint is new. — Requirement ID(s): SPEC-001: RSP-003, RSP-004, RSP-005, RSP-006, RSP-007, RSP-012, RSP-013, RSP-014
§9 repo tier(s): cypress-realworld-app: DIRECT (EVIDENCE)

**RSP-008, RSP-009:** - **cypress-realworld-app** — [data change (derived)] — Pattern: not available in this deployment — One selector decides what counts. SPEC-002 reuses it.
  - Add pure helpers to `src/utils/transactionUtils.ts`: `isCountedTransaction`, `getPayerId` and `getPayeeId`.
  - A payment counts when its status is complete. A request counts only when its request status is accepted.
  - For a payment the sender pays. For an accepted request the receiver pays the sender.
  - Add `getCountedTransactionsForUser` to `backend/database.ts`. It builds on `getTransactionsForUserByObj` and `transactionsWithinDateRange`.
  - Never test the status alone. `updateTransactionById` sets status to complete on every request edit, so rejected requests are stored as complete.
§3 row(s): no §3 counterpart — no interface implication
§9 repo tier(s): cypress-realworld-app: DIRECT (EVIDENCE)

**RSP-005, RSP-006, RSP-007:** - **cypress-realworld-app** — [API/contract change] — Pattern: not available in this deployment — A new endpoint returns the three totals. See §3.
  - Total sent adds the counted amounts where the user is the payer. Total received adds those where the user is the payee. Net change is received minus sent.
  - All sums use integer cents. A new `SpendingSummary` component shows them with the existing `formatAmount`.
§3 row(s): GET /reports/summary — New. Whole endpoint is new. — Requirement ID(s): SPEC-001: RSP-003, RSP-004, RSP-005, RSP-006, RSP-007, RSP-012, RSP-013, RSP-014
§9 repo tier(s): cypress-realworld-app: DIRECT (EVIDENCE)

**RSP-010, RSP-011:** - **cypress-realworld-app** — [screen/field change] — Pattern: not available in this deployment — `SpendingSummary` always shows the note about what counts.
  - When no counted transaction exists, the same component shows $0.00 for each total and a no-activity message.
§3 row(s): no §3 counterpart — no interface implication
§9 repo tier(s): cypress-realworld-app: DIRECT (EVIDENCE)

**RSP-012, RSP-013, RSP-014:** - **cypress-realworld-app** — [API/contract change] — Pattern: not available in this deployment — The same endpoint returns `topPayees`, up to five entries.
  - Group the user's counted payments by payee and add the cents. Sort by total, highest first.
  - Take each name from the existing `getFullNameForUser`. A new `TopPayeesList` component shows name and amount.
  - How to order equal totals is open. See OP-RSP-004.
§3 row(s): GET /reports/summary — New. Whole endpoint is new. — Requirement ID(s): SPEC-001: RSP-003, RSP-004, RSP-005, RSP-006, RSP-007, RSP-012, RSP-013, RSP-014
§9 repo tier(s): cypress-realworld-app: DIRECT (EVIDENCE)

**RSP-015:** - **cypress-realworld-app** — [validation rule] — Pattern: not available in this deployment — The ranking reads the counted-transactions selector built for RSP-008 and RSP-009.
  - It never counts on its own, so the list cannot drift from the totals.
§3 row(s): no §3 counterpart — no interface implication
§9 repo tier(s): cypress-realworld-app: DIRECT (EVIDENCE)

**RSP-016:** - **cypress-realworld-app** — [screen/field change] — Pattern: not available in this deployment — `TopPayeesList` shows a message when `topPayees` is empty.
§3 row(s): no §3 counterpart — no interface implication
§9 repo tier(s): cypress-realworld-app: DIRECT (EVIDENCE)

**NFR-RSP-01:** - **cypress-realworld-app** — [no interface implication] — Pattern: not available in this deployment — The endpoint filters and sums in memory over the lowdb data, the same way the feeds do.
  - No target exists yet. See OP-TECH-002.
§3 row(s): no §3 counterpart — no interface implication
§9 repo tier(s): cypress-realworld-app: DIRECT (EVIDENCE)

**NFR-RSP-02:** - **cypress-realworld-app** — [validation rule] — Pattern: not available in this deployment — The route uses `ensureAuthenticated` and reads the user id from `req.user`.
  - It takes no user id from the request, so one user cannot ask for another's figures.
§3 row(s): no §3 counterpart — no interface implication
§9 repo tier(s): cypress-realworld-app: DIRECT (EVIDENCE)

**NFR-RSP-03:** - **cypress-realworld-app** — [data change (derived)] — Pattern: not available in this deployment — Sums use the integer cents already stored. The response carries cents.
  - The UI converts to dollars with `formatAmount`. No floating-point arithmetic touches money.
§3 row(s): no §3 counterpart — no interface implication
§9 repo tier(s): cypress-realworld-app: DIRECT (EVIDENCE)

**EXP-001:** - **cypress-realworld-app** — [screen/field change] — Pattern: not available in this deployment — Add a download action to `src/containers/ReportsContainer.tsx`, the container SPEC-001 creates.
  - The action calls the shared `httpClient` with `responseType: "blob"`, then saves the result through an object URL.
  - The page names the file itself. It formats the range's first and last days as `yyyy-MM-dd` in the browser time zone and sets `transactions-<start>-<end>.csv` as the link's `download` name. The browser cannot read the server's `Content-Disposition` across origins, because the CORS config sets no `exposedHeaders`.
  - Do not use a plain link. In the Auth0, Okta, Cognito and Google modes, `httpClient` adds the Bearer header, and a link would not.
  - The existing `dataMachine` expects an array of results, so the download sits outside it.
§3 row(s): GET /reports/export — New. Whole endpoint is new. First file-download response in this API. — Requirement ID(s): SPEC-002: EXP-001, EXP-002, EXP-003, EXP-004
§9 repo tier(s): cypress-realworld-app: DIRECT (EVIDENCE)

**EXP-002, EXP-004:** - **cypress-realworld-app** — [API/contract change] — Pattern: not available in this deployment — `GET /reports/export` is added to `backend/report-routes.ts`, the router SPEC-001 creates.
  - It reuses `getCountedTransactionsForUser` from SPEC-001, with the same `dateRangeStart` and `dateRangeEnd`. It adds no counting logic.
  - The report query validator from SPEC-001 is reused, and the `timeZone` parameter is added to it.
§3 row(s): GET /reports/export — New. Whole endpoint is new. First file-download response in this API. — Requirement ID(s): SPEC-002: EXP-001, EXP-002, EXP-003, EXP-004
§9 repo tier(s): cypress-realworld-app: DIRECT (EVIDENCE)

**EXP-003:** - **cypress-realworld-app** — [data change (derived)] — Pattern: not available in this deployment — A new pure serializer turns counted transactions into CSV text.
  - Each row has date, other person, direction, amount and description.
  - Direction and other person come from `getPayerId` and `getPayeeId`, the SPEC-001 helpers.
  - Money converts from cents to dollars with two decimals. Rows run newest created first. The feeds order by last-modified time (`formatTransactionsForApiResponse`), so the serializer sorts by creation time itself.
  - A header row is always written, even when there are no transactions.
  - A description with a comma, a quote or a line break is wrapped in quotes, and inner quotes are doubled.
§3 row(s): GET /reports/export — New. Whole endpoint is new. First file-download response in this API. — Requirement ID(s): SPEC-002: EXP-001, EXP-002, EXP-003, EXP-004
§9 repo tier(s): cypress-realworld-app: DIRECT (EVIDENCE)

**NFR-EXP-01:** - **cypress-realworld-app** — [API/contract change] — Pattern: not available in this deployment — The response is `text/csv; charset=utf-8` with `Content-Disposition: attachment`.
  - The body starts with a UTF-8 byte-order mark and ends lines with CRLF. See OP-TECH-003.
§3 row(s): no §3 counterpart — no interface implication
§9 repo tier(s): cypress-realworld-app: DIRECT (EVIDENCE)

**NFR-EXP-02:** - **cypress-realworld-app** — [validation rule] — Pattern: not available in this deployment — The route uses `ensureAuthenticated` and reads the user id from `req.user`. It takes no user id from the request.
§3 row(s): no §3 counterpart — no interface implication
§9 repo tier(s): cypress-realworld-app: DIRECT (EVIDENCE)

**NFR-EXP-03:** - **cypress-realworld-app** — [data change (derived)] — Pattern: not available in this deployment — The serializer builds the dollar string from integer cents with string arithmetic. No floating-point division touches money.
§3 row(s): no §3 counterpart — no interface implication
§9 repo tier(s): cypress-realworld-app: DIRECT (EVIDENCE)

</details>
