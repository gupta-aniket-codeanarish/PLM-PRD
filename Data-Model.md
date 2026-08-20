# Data Model — Isler
**Version:** 1.0 · 20 Aug 2026 · **Parent:** `PRODUCT-REQUIREMENTS-DOCUMENT.md` §10

Source markers: `F` confirmed in Figma · `I` inferred · `T` to be determined.
**No backend schema was supplied.** This model is reverse-engineered from the UI and must be reviewed by the backend team before migration work begins.

---

## 1. Domain map

```
                          ┌──────────────┐
                          │ Organisation │ (single-tenant assumed — Q-24)
                          └──────┬───────┘
        ┌────────────────────────┼─────────────────────────┐
        v                        v                         v
   ┌─────────┐            ┌────────────┐            ┌─────────────┐
   │  User   │───┐        │ MasterData │            │  Settings   │
   └────┬────┘   │        │  Brand     │            └─────────────┘
        │        │        │   └ Category
   ┌────┴────┐   │        │      └ SubCategory
   │  Role   │   │        │         └ Model     │
   └────┬────┘   │        └────────────┘
        │        │
   ┌────┴──────────┐      ┌───────────────── Templates ─────────────────┐
   │RolePermission │      │ ProjectDetailTemplateField                  │
   │  × Module     │      │ TeamTemplateRole                            │
   └───────────────┘      │ ApprovalTemplateLevel                       │
                          │ StageTemplate → ActivityTemplate            │
                          │                   → SubActivityTemplate     │
                          └──────────────────┬──────────────────────────┘
                                             │ generates
                                             v
   ┌────────────────────────────────── Project ──────────────────────────────────┐
   │  ProjectMember      ProjectActivity ── ProjectSubActivity                    │
   │  Attachment              │  └── Evaluation ── EvaluationItem                 │
   │  ActivityLog             │                                                    │
   │  Revision                └── ApprovalRequest ── ApprovalLevel ── ApprovalDecision
   │  Ticket ── TicketComment / TicketEvent                                        │
   └───────────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Entity tables

Full field-level tables (Entity, Field, Type, Required, Description, Source) for **User, Project, ProjectMember, ProjectActivity, ProjectSubActivity, ApprovalRequest/Level/Decision, Evaluation, Revision, Ticket, Master data and Templates** are in **PRD §10.2**.

### Entity summary

| Entity | Key identifier | Approx. fields | Source confidence |
|---|---|---|---|
| User | `EMP-#####` | 16 | High (F) |
| Role | name | 4 | High (F) |
| RolePermission | role × module | 7 | High (F) |
| Department | name | 3 | Medium (F, no CRUD screen) |
| Project | `PRJ-#####` | 22 | High (F) |
| ProjectMember | project × user × role | 7 | High (F) |
| ProjectActivity | `MT-###` / `ACT-#####` | 17 | High (F, code scheme T) |
| ProjectSubActivity | `SP-###` | 9 | High (F) |
| ApprovalRequest | `APR-#####` | 8 | High (F) |
| ApprovalLevel | request × level no | 4 | High (F) |
| ApprovalDecision | level × approver | 8 | High (F) |
| Evaluation / EvaluationItem | activity × type | 5 / 6 | Medium (F, scale T) |
| Revision | project × revision no | 8 | Medium (F, numbering T) |
| Attachment | id | 9 | High (F) |
| ActivityLog | id | 8 | Medium (I) |
| Ticket | `TKT-####` | 15 | High (F) |
| Brand / Category / SubCategory / Model | `BRD/PRC/PRS/MDL-#####` | 6–9 each | High (F) |
| Template entities (6) | id | 5–10 each | High (F) |
| Setting | group × key | 5 | High (F) |
| Notification / Preference | id | 8 / 4 | Medium (F) |

---

## 3. Identifier scheme

| Entity | Format seen in design | Configurable in Settings? |
|---|---|---|
| Project | `PRJ-00001`, `PRJ-10028` | Yes (SCR-186) |
| Employee | `EMP-00001`, `EMP-10568` | Yes |
| Approval | `APR-00001` | Yes |
| Base Model | `MDL-00001` | Yes |
| Activity | `ACT-00001` in settings, **`MT-001` in schedules** | Yes — **inconsistent, see Q-20** |
| Sub-activity | `SP-140` | Not exposed in settings |
| Brand | `BRD-00001` | Not exposed |
| Product Category | `PRC-00001` | Not exposed |
| Product Sub-Category | `PRS-00001` | Not exposed |
| Ticket | `TKT-1023` | Not exposed |
| Approver row | `PO23`, `PO30` | Not exposed — **purpose unclear** |

**Requirement:** all of these must be generated through one concurrency-safe sequence service honouring the Auto Numbering, Sequence Start From and Number Padding settings.

---

## 4. Enumerations

| Enum | Values (from the design) | Source |
|---|---|---|
| Platform role | Admin, CXO, Project Manager, Project Lead, Engineer | F |
| Permission module | Dashboard, Projects, Task & Activities, Approvals, Users Management, Roles & Permissions, Master Data, System Settings | F |
| Permission action | View, Create, Edit, Delete, Approve | F |
| Account status | Active, Inactive, (Pending) | F/I |
| Invitation status | Not Sent, (Sent, Accepted, Expired) | F/I |
| Project status | Draft, Under Registration, Under Approval, Under Approved, On Track, Delay/Delayed, On Hold, Completed, Dropped | F — transitions T |
| Activity status | To-Do, In Progress/Progress, Completed, Delay, (Reopened) | F/I |
| Approval status | Pending, Approved, Rejected | F |
| Approval mode | Sequential, Parallel | F |
| Priority | High, Medium, Low | F |
| Development grade | Grade 1 … Grade 5 (plus "All Grades" on templates) | F |
| Engagement | Part Time, Full Time | F |
| Field type | Text, Text Area, Dropdown, Date Selector, File Upload | F |
| Field data source | Master Data (Existing), Custom Options | F |
| Ticket status | Open, In Progress, Escalated, Resolved | F |
| Revision type | Project Approval, Revision Request | F |
| Notification channel | In-App, Email, SMS | F |
| Notification event | New Project Assigned, New Task Assigned, Task Overdue, Approval Requested, Project Approved, Project Rejected, Budget Threshold Reached | F |

---

## 5. Key relationships and integrity rules

| Relationship | Cardinality | Rule |
|---|---|---|
| Brand → ProductCategory | 1:N | Category cannot exist without a brand (VR-027) |
| ProductCategory → SubCategory | 1:N | Enforced in cascading pickers |
| SubCategory → Model | 1:N | Enforced |
| Project → Brand/Category/SubCategory/Model | N:1 each | Chain must be internally consistent (VR-006) |
| Project → ProjectMember | 1:N | Mandatory template roles must be filled (VR-010) |
| Project → ProjectActivity | 1:N | Generated from template by grade (BR-001) |
| ProjectActivity → ProjectActivity | N:1 self | `previous_activity_id`; must be acyclic (VR-032) |
| ProjectActivity → SubActivity | 1:N | Mandatory children block parent completion (BR-006) |
| ApprovalRequest → subject | polymorphic | Project \| Activity \| Revision \| ProjectDrop |
| Project → Revision | 1:N | Only one open revision at a time (`T`) |
| Any entity → Attachment | 1:N | Attachments carry activity/sub-activity provenance |
| Master data → Project | referenced | Hard delete blocked when referenced (BR-027) |
| Template → Project | versioned | Project pins a template version (BR-028) — **not yet designed** |

---

## 6. Indexing and storage guidance `RECOMMENDED`

- **Indices:** `project(status, owner_user_id, due_date)`, `project_activity(project_id, stage_id, status, target_date)`, `approval_decision(approver_user_id, status)`, `user(email unique, employee_id unique, department_id, account_status)`, master-data code uniques, `ticket(status, priority, created_at)`.
- **Full-text:** project name/code, activity name, user name/email — feeding SEARCH-API-001.
- **JSONB:** `project.custom_field_values` (from the Detail Template) and `revision.snapshot` (schedule baseline).
- **Soft delete:** `project_activity`, `project_member`, master-data entities — required by the Restore feature and by referential-integrity rules.
- **Audit:** append-only table, never updated or deleted, with actor, action, subject type/id, before/after JSON, reason, IP and timestamp.

---

## 7. Data gaps blocking schema sign-off

| Gap | Question | Effect on schema |
|---|---|---|
| Tenancy | Q-24 | Every table may need an `organisation_id` |
| Budget | Q-14 | Missing entity; notification event unimplementable |
| Timesheet | Q-15 | Missing entity; completion rule unimplementable |
| Template versioning | Q-02 | Needs version tables and a pinning column on Project |
| Activity ID scheme | Q-20 | Determines code generation |
| Revision numbering | Q-19 | Determines the revision key format |
| Evaluation scale | Q-21 | Determines score column type and constraints |
| Departments | A-15 | Needs a managed table plus CRUD screens |
| `PO##` approver codes | — | Unknown entity; may be an employee code or an approval-row code |
