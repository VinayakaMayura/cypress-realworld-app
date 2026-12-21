---
feature_name: Reports & Insights
feature_slug: AI-75-reports-insights
artifact_type: tech-spec-common
status: draft
sourceTechSpecCommonSha: null
---

# Technical Specification — Shared Architecture: Reports & Insights

*Package-level facts shared by SPEC-001 and SPEC-002.*

## Review Focus (Tech Lead)

- **Shared rule:** one counted-transactions selector serves the SPEC-001 totals, the SPEC-001 top list and the SPEC-002 export. It is built once, in SPEC-001.
- **Sequencing:** SPEC-002 builds on files and helpers that SPEC-001 creates.
- **Open points raised here:** none. See each spec's own §7.

---

## 1. Cross-Spec Integration Summary

Both specs add endpoints to the one Express API in this repository and screens to the one React app.

- **Relationship:** SPEC-002 depends on SPEC-001. The relationship is `sequential-dependency`. It matches `spec-index.md` §3 and each spec's own §8.
- **What SPEC-002 reuses from SPEC-001:** the Reports page and its date range, the new `backend/report-routes.ts`, the counted-transactions selector and the payer and payee helpers.
- **Execution order:** the two requests run separately, one when the page loads and one when the user starts a download. They never run as one aggregated result.

**Cross-service request flow.** The browser calls the API twice, once per spec.

```mermaid
sequenceDiagram
    participant U as User
    participant B as Browser (React app)
    participant A as API (Express)
    U->>B: Open Reports
    B->>A: GET /reports/summary (date range)
    A-->>B: totals and top payees (JSON)
    U->>B: Use the download action
    B->>A: GET /reports/export (date range, time zone)
    A-->>B: CSV file (attachment)
```

## 2. Cross-Cutting Policy

**Shared file ownership.** This is a single-repository package, so there is no cross-repository owner to assign. These files are touched by both specs. SPEC-001 creates them and SPEC-002 changes them.

| File | Change | Owning Spec | Non-Owning Sibling | Relationship |
|---|---|---|---|---|
| `backend/report-routes.ts` | New router. Holds `GET /reports/summary`. | SPEC-001 | SPEC-002 adds `GET /reports/export` | sequential-dependency |
| `backend/database.ts` | New counted-transactions selector | SPEC-001 | SPEC-002 reuses it | sequential-dependency |
| `src/utils/transactionUtils.ts` | New counted, payer and payee helpers | SPEC-001 | SPEC-002 reuses them | sequential-dependency |
| `src/containers/ReportsContainer.tsx` | New container. Holds the date range. | SPEC-001 | SPEC-002 adds the download action | sequential-dependency |

Not mechanically enforced. `gs:next` has no cross-ticket coordination, so confirm SPEC-001 has reached at least PR_RAISED before starting SPEC-002's own BUILD. Otherwise SPEC-002's code context sees none of these files and tags them `create`, which duplicates them.

## 3. Interface & Contract Discovery — shared interfaces

No interface is touched by both specs. `GET /reports/summary` is SPEC-001's alone and `GET /reports/export` is SPEC-002's alone. See each spec's own §3.

## 4. Microservice Ownership & System Boundaries

| Subsystem / Capability | Owning Microservice | Data Flow Role | Security / Tenant Isolation Context |
|---|---|---|---|
| Counting and aggregating a user's transactions | Express API (`backend/`) | Reads transactions from the lowdb database through `backend/database.ts` | The route reads the signed-in user's id from the session. It never accepts a user id from the request. |
| Showing the Reports page | React app (`src/`) | Calls the API through the shared `httpClient` | Uses the existing private-route guard |

## 5. Data Model, Scoping & Persistence Assessment

| Data Entity / Attribute | Derived vs Persisted | Persistence Location (DB/Table) | Scoping & Indexing Requirements |
|---|---|---|---|
| Counted transaction | Derived. Computed on each request. | None. Computed from the `transactions` table. | Scoped to the signed-in user as sender or receiver. No new index. The database is an in-memory JSON file. |
| Totals and top-payee ranking | Derived | None | Computed from counted transactions in the selected range |

**Migration & Backward Compatibility:** not applicable. No stored data is added or changed.

## 9. Repository Classification

See [`impacted-repositories.md`](./impacted-repositories.md). It is a mechanical rollup of every sibling's own §1 blocks and is not restated here.

## 10. Sequencing & Rollout Order Across Repositories

Single-repo package — no cross-repo sequencing required. The order between the two specs is in §1 and §2 above.
