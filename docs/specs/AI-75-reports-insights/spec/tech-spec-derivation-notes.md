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

None yet.
