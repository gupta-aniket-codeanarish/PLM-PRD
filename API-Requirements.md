# API Requirements — Isler
**Version:** 1.0 · 20 Aug 2026 · **Parent:** `PRODUCT-REQUIREMENTS-DOCUMENT.md` §11

**Status of every endpoint below: `PROPOSED`.** No API is confirmed to exist; all are inferred from the Figma screens and the flows they imply. Nothing here should be treated as an existing contract.

---

## 1. Conventions

| Aspect | Standard |
|---|---|
| Base path | `/api` |
| Auth | `Authorization: Bearer <access token>` on all endpoints except the public auth set |
| Content type | `application/json`; `multipart/form-data` for uploads |
| List parameters | `?page=1&pageSize=10&search=&sort=field:asc&filter[status]=` |
| List response | `{ data: [...], meta: { page, pageSize, total, totalPages } }` |
| Errors | `{ error: { code, message, fields?: { field: message } } }` with the correct HTTP status |
| Status codes | 200, 201, 202, 204, 400 validation, 401 unauthenticated, 403 unauthorised, 404, 409 conflict, 413 too large, 422 business-rule failure, 429 rate limited, 500 |
| Idempotency | `Idempotency-Key` header required on submit/commit/decide endpoints |
| Concurrency | `If-Match` / version field on update endpoints (optimistic locking) |
| Dates | ISO-8601 with offset; the server stores UTC, the client renders in the org time zone |
| Pagination default | pageSize 10, matching the design's "Show 10 Entries" |

---

## 2. Endpoint register

The full 76-endpoint table (API ID, Module, Method, Endpoint, Purpose, Request, Response, Auth, Status) is in **PRD §11**. This document expands the contracts that carry the most risk.

### Group index

| Group | IDs | Count |
|---|---|---|
| Authentication | AUTH-API-001..009 | 9 |
| Users | USER-API-001..009 | 9 |
| Roles | ROLE-API-001..002 | 2 |
| Master data | MASTER-API-001..008 | 8 |
| Templates | TEMPLATE-API-001..008 | 8 |
| Projects | PROJECT-API-001..012 | 12 |
| Activities | ACTIVITY-API-001..008 | 8 |
| Evaluation | EVAL-API-001..003 | 3 |
| Approvals | APPROVAL-API-001..006 | 6 |
| Revisions | REVISION-API-001..004 | 4 |
| Admin governance | ADMIN-API-001..002 | 2 |
| Tickets | TICKET-API-001..006 | 6 |
| Settings | SETTINGS-API-001..006 | 6 |
| Files & comments | FILE-API-001..003, COMMENT-API-001 | 4 |
| Notifications | NOTIF-API-001..002 | 2 |
| Dashboards & search | DASH-API-001..003, SEARCH-API-001 | 4 |
| Reports | REPORT-API-001 | TBD |

---

## 3. High-risk contracts expanded

### TEMPLATE-API-004 — Resolve the schedule template for a grade
`GET /api/templates/schedule?grade=Grade%203&version=<optional>`

The single most important read in the product: it produces the work breakdown a project is created from.

```jsonc
{
  "templateVersion": 3,
  "grade": "Grade 3",
  "stages": [
    {
      "id": "stg_01", "name": "Proposal Stage", "order": 1,
      "activities": [
        {
          "id": "atpl_001", "code": "MT-001", "name": "Project Plan",
          "ownerRoleId": "role_pm", "ownerRoleName": "Project Manager",
          "durationDays": 12,
          "previousActivityId": null,
          "isMandatory": true,
          "grades": ["Grade 1","Grade 2","Grade 3","Grade 4"],
          "subActivities": [
            { "id": "stpl_001", "name": "Define Project Scope", "ownerRoleId": "role_pm",
              "durationDays": 3, "isMandatory": true, "referenceDocumentId": "file_123" }
          ]
        }
      ]
    }
  ]
}
```
**Contract notes:** must return stages in `order`; must exclude activities whose `grades` array omits the requested grade; must resolve `previousActivityId` only to activities also present in the filtered result, or the dependency graph will contain dangling references. **This edge case is currently undefined — see Q-05.**

### PROJECT-API-005 — Submit a project for approval
`POST /api/projects/{id}/submit`

Transactional; all-or-nothing:
1. Validate every wizard step server-side (do not trust the client's step gating).
2. Persist the schedule baseline snapshot.
3. Set status to `Under Approval`.
4. Create the approval request with its levels.
5. Activate Level 1 (or all levels in parallel mode).
6. Enqueue notifications.

Returns `409` if the project is not in a submittable state, `422` with a per-step field map if validation fails.

### ACTIVITY-API-004 — Complete an activity
`POST /api/activities/{id}/complete` · body `{ "comment": "..." }`

Enforces all five preconditions (BR-004, BR-006, FR-033) and returns the affected successor so the client can update the schedule without a refetch:

```jsonc
{
  "activity": { "id": "act_12", "status": "Completed", "completionDate": "2026-07-12", "completedBy": "usr_9" },
  "successors": [ { "id": "act_13", "status": "In Progress", "startDate": "2026-07-13", "ownerId": "usr_4" } ],
  "stageClosed": false
}
```
Failure returns `422` with a machine-readable reason: `MANDATORY_SUBACTIVITY_INCOMPLETE`, `REQUIRED_DOCUMENT_MISSING`, `COMPLETION_COMMENT_REQUIRED`, `APPROVAL_PENDING`, `PREDECESSOR_INCOMPLETE`.

### APPROVAL-API-001 / -003 — The generic approval engine

One engine, four subject types (`Project`, `Activity`, `Revision`, `ProjectDrop`).

`POST /api/approvals`
```jsonc
{
  "subjectType": "Project", "subjectId": "prj_001", "mode": "Sequential",
  "levels": [
    { "levelNo": 1, "requiredApprovers": 2,
      "approvers": [ { "userId": "usr_23", "comment": "" }, { "userId": "usr_24" } ] },
    { "levelNo": 2, "requiredApprovers": 1, "approvers": [ { "userId": "usr_28" } ] }
  ]
}
```

`POST /api/approvals/{id}/decide`
```jsonc
{ "decision": "Approved" | "Rejected", "comment": "Budget verified and aligned with Q3 targets" }
```
Returns the updated request including which level is now active. Must be idempotent, must verify the caller is a named approver on the **active** level (not merely a role holder — see Q-34), and must reject without a comment when `Require Comment on Rejection` is enabled.

### USER-API-005 / -006 and MASTER-API-005 / -006 — Two-phase import

`POST /api/{scope}/import/validate` (multipart) returns an `importId`, a summary and per-row verdicts:
```jsonc
{
  "importId": "imp_88",
  "summary": { "total": 45, "valid": 40, "invalid": 5 },
  "rows": [
    { "rowNo": 5, "status": "Invalid", "error": "Department not found",
      "data": { "employeeId": "EMP-00005", "email": "vikram@domain.com" } }
  ],
  "expiresAt": "2026-08-20T12:00:00+05:30"
}
```
`POST /api/{scope}/import/commit` with `{ "importId": "imp_88" }` returns `{ "created": 40, "skipped": 5 }`.

**Undefined:** whether commit is partial or all-or-nothing (Q-18). Build behind a configuration flag until decided.

### USER-API-008 — One-time password
`POST /api/users/{id}/temp-password`

**This endpoint replaces the "Reveal Password" screen (SCR-160).** It generates a new random password, stores only its hash, sets `mustChangePassword = true`, and returns the plaintext exactly once in the response body. The plaintext is never retrievable again and never logged. See RSK-01 / Q-01.

---

## 4. Endpoints that cannot be specified yet

| API | Blocker |
|---|---|
| `SEARCH-API-001` | Search scope, grouping and ranking undefined (Q-12) |
| `REPORT-API-001` | Reports module entirely undefined (Q-11) |
| Dashboard KPI endpoints | No internal data source for market/financial widgets (Q-13) |
| Budget endpoints | No budget data model (Q-14) |
| Timesheet endpoints | No timesheet feature (Q-15) |
| `APPROVAL-API-006` delegation | No design; ownership of the setting undecided (Q-26) |

---

## 5. Cross-cutting API requirements

- **Authorisation on every call.** Resolve the caller's role matrix server-side and additionally apply record-level scoping (Q-08). Hiding UI is not access control.
- **Rate limiting** on `AUTH-API-001/004/005/007` and all import endpoints.
- **Audit emission.** Every mutating endpoint writes an audit record: actor, action, subject, before/after, reason (where the UI collects one).
- **File handling.** MIME sniffing, size caps (25 MB documents, 2 MB logo), AV scan on ingest, signed time-limited download URLs, storage outside the web root.
- **Sequence generation.** Entity codes must be generated inside the same transaction as the record, using a concurrency-safe sequence, honouring the configured prefix, start value and padding.
- **OpenAPI.** Publish a specification from day one and contract-test the frontend against it.
