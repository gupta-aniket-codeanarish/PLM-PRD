# Open Questions & Decision Log — Isler PLM
**Version:** 2.0 · Updated September 2026 · **Parent:** `PRODUCT-REQUIREMENTS-DOCUMENT.md` §30, §31  
**Reconciliation Reference:** Codebase audit findings from [`PROJECT-AUDIT.md`](file:///f:/PLM/PROJECT-AUDIT.md) and [`DATABASE_SCHEMA.md`](file:///f:/PLM/DATABASE_SCHEMA.md).

---

## 1. Resolved Decisions (Closed by Implementation)

| # | Question / Topic | Resolution & Architectural Decision | Closed Date |
|---|---|---|---|
| **Q-01** | **Password Security & Reveal Flow** | Passwords are cryptographically hashed using **bcrypt** at rest (`User.passwordHash`). Plaintext passwords are never retrievable or exposed in the API. | 2026-08-21 |
| **Q-04** | **Date Arithmetic & Scheduling** | Schedule generation in `projects.service.ts` calculates project calendar dates using duration offsets derived from `StageTemplate` and `ActivityTemplate`. | 2026-08-21 |
| **Q-05** | **Grade-Based Schedule Generation** | Grade determines which activities are included via `GradeActivity` links. `projects.service.ts:generateScheduleFromTemplate` materializes the work packages. | 2026-08-21 |
| **Q-24** | **System Architecture & Tenancy** | Multi-workspace single-tenant deployment backed by **OpenProject** (work packages, schedule execution) and **Nextcloud** (DMS, file storage) with NestJS/Prisma. | 2026-08-21 |
| **Q-30** | **Team Member OpenProject Sync** | Handled bidirectionally: adding a team member maps the user and role href in OpenProject; removing a team member removes the OpenProject project membership. | 2026-08-21 |
| **Q-41** | **Department Management** | Modeled in MySQL via `Department` Prisma entity, accessible through `/auth/departments` and `/users`. | 2026-08-22 |
| **Q-49** | **Specialist Roles for Grades B/C/D** | Specialist role titles (Thermal/CFD Engineer, Hardware/PCB Engineer, Tooling Incharge, Firmware Engineer, Packaging Engineer, etc.) aligned in `seed.ts`, `templates.service.ts`, and frontend pickers. | 2026-08-24 |

---

## 2. Active Blocking Decisions (High Impact on Architecture)

| # | Question | Impact Area | Architectural Options & Trade-offs | Priority |
|---|---|---|---|---|
| **Q-DEC-01** | **Template Versioning vs. In-Place Mutation** | Templates & Projects | **Current state:** Editing an `ActivityTemplate` directly mutates the row; existing projects point to generated tasks but do not maintain template version pins.<br>**Options:**<br>1. Immutable versioning (`TemplateVersion` table with pinned foreign keys on `Project`).<br>2. Full JSON snapshotting of template state at project generation time (recommended in `ACTIVITY_REVISION_MANAGEMENT_SPECIFICATION.md`). | 🔴 Critical |
| **Q-DEC-02** | **Decoupling `Product` from `Project`** | Core Data Model | **Current state:** `Product` is modeled in Prisma (`Product`, `ProductCategory`, `ProductFamily`, `ProductVariant`), but controllers treat `projectId` and `productId` interchangeably (`dto.projectId \|\| dto.productId`).<br>**Question:** Should `Product` be established as an independent catalog entity where multiple projects (e.g. initial NPD, facelift, cost reduction) link to one Product? | 🔴 Critical |
| **Q-DEC-03** | **Enforcing RBAC in API Layer** | Security & Auth | **Current state:** `Role`, `Permission`, and `RolePermission` tables are populated in MySQL, but zero controller code reads them; any authenticated JWT can access any route.<br>**Proposed resolution:** Implement NestJS `RolesGuard` and `@Roles(...)` metadata decorator on controllers. | 🔴 Critical |
| **Q-DEC-04** | **Dashboard Business Analytics Feeds** | Executive KPIs | **Current state:** Top cards (Active Projects, Pending Approvals) pull real DB aggregates, but the 4 dashboard tables and market metrics (CSAT, NPS, ROI, Market Share) are static JSX.<br>**Question:** Should these metrics integrate with an external ERP / BI system, or should native PLM tables be designed to capture them? | 🟠 High |
| **Q-DEC-05** | **Support Tickets Module Backend** | Tickets / Support Desk | **Current state:** Frontend `/tickets` route exists, but has no backend controller (`TicketsController`) or Prisma models.<br>**Question:** Should tickets be backed by OpenProject work packages of type `Ticket` / `Issue`, or native MySQL tables? | 🟠 High |

---

## 3. Product & Governance Questions (Medium Priority)

| # | Question | Impact Area | Proposed Resolution |
|---|---|---|---|
| **Q-PRD-01** | **Formal Approval State Machine Rejection Flow** | Approvals | On rejection at Level 2, should Level 1 approvals be retained upon resubmission, or should the entire approval chain reset to Level 1? *(Recommendation: Reset to Level 1 if dates or scope change; allow fast-track if comments only).* |
| **Q-PRD-02** | **Single vs. Multi-Revision Concurrency** | Schedule Revisions | Can a project have more than one draft revision in flight simultaneously, or must Revision $N$ be resolved (`APPROVED`/`REJECTED`) before Revision $N+1$ can be drafted? *(Recommendation: Strictly one active draft revision per project).* |
| **Q-PRD-03** | **Disposal of Legacy Stages Module** | Technical Debt | `src/stages/stages.controller.ts` is an obsolete stub module left behind after `modules/templates` was built. Confirm approval to permanently delete `src/stages`. |
| **Q-PRD-04** | **Wiring or Deprecating `/work-packages/[wpId]`** | Frontend Navigation | The route is fully implemented with real API data fetching, but has no inbound link from the project schedule or timeline. Confirm whether to link from schedule activity rows or integrate into a side panel. |
