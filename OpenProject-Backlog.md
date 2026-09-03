# OpenProject Backlog & Delivery Status — Isler PLM
**Version:** 2.0 · Updated September 2026 · **Parent:** `PRODUCT-REQUIREMENTS-DOCUMENT.md` §24–§26  
**Project Management Engine:** OpenProject (Work Packages, Epics, Tasks, Sprints)  
**Reconciliation Reference:** [`PROJECT-AUDIT.md`](file:///f:/PLM/PROJECT-AUDIT.md)

---

## 1. OpenProject Setup & Backlog Hierarchy

### Project Structure in OpenProject
```
Isler — NPD Platform
├── PLM Core Backend (NestJS + Prisma + MySQL)
├── PLM Web Application (Next.js 14 App Router)
├── OpenProject Core Engine Sync
└── Nextcloud DMS Integration
```

### Work Package Types
`Epic` · `Feature` · `Security Task` · `Bug` · `Milestone` · `Decision`

---

## 2. Epic Register & Current Delivery Status

| Epic ID | Epic Title | Module | Status | Audit Reference |
|---|---|---|---|---|
| **EPIC-001** | Foundations, Design System & App Shell | UI / Shared | ✅ **Done** | 19 of 20 authenticated routes complete |
| **EPIC-002** | Authentication & Account Lifecycle | Auth | ✅ **Done** | Login, refresh, register, reset password live |
| **EPIC-003** | Users, Roles & Permissions | Users / RBAC | 🟡 **Partial** | Users CRUD done; 🔴 **Security: No auth guard on UsersController, No RBAC guard** |
| **EPIC-004** | Master Data Management | Master Data | ✅ **Done** | Hierarchy & CRUD complete; bulk import functional |
| **EPIC-005** | System Settings | Settings | ✅ **Done** | Settings endpoints & forms implemented |
| **EPIC-006** | Project Configuration & Templates | Templates | ✅ **Done** | Stages, activities, sub-activities & grade mapping complete |
| **EPIC-007** | Project Creation Wizard | Projects | ✅ **Done** | 5-step wizard creates project, team, schedule & approvals |
| **EPIC-008** | Project Portfolio & Workspace | Projects | ✅ **Done** | Multi-tab project workspace operational |
| **EPIC-009** | Schedule Engine & OpenProject Sync | OpenProject | ✅ **Done** | Template $\rightarrow$ schedule materialization & bidirectional sync live |
| **EPIC-010** | Approvals Engine | Approvals | ✅ **Done** | Multi-level sequential/parallel signoffs operational |
| **EPIC-011** | Files & DMS via Nextcloud | Nextcloud | ✅ **Done** | File upload/download/proxy proxying via Nextcloud |
| **EPIC-012** | My Work & Approvals Inbox | Tasks / Approvals | ✅ **Done** | `/approvals` and `/projects/my-work` functional |
| **EPIC-013** | Timeline / Gantt Schedule View | Timeline | ✅ **Done** | Visual timeline view bound to schedule |
| **EPIC-014** | Revision Control System | Revisions | ✅ **Done** | Schedule revisions & comparison engine implemented |
| **EPIC-015** | Evaluation & Scoring | Quality / Gate | 🟡 **Partial** | Stage gate evaluation modeled |
| **EPIC-016** | Notification Engine | Notifications | 🟡 **Partial** | Notification tables & read endpoints live; event dispatch pending |
| **EPIC-017** | Bulk Import Framework | Master Data | 🟡 **Partial** | Validate & commit live; error catch block needs reporting fix |
| **EPIC-018** | Admin Governance Interventions | Admin | ✅ **Done** | Change PM, replace team member, sync removals live |
| **EPIC-019** | Support Ticket Desk | Tickets | ⭕ **Missing** | Frontend `/tickets` exists; backend controller unbuilt |
| **EPIC-020** | Executive KPI Dashboards | Dashboard | 🟡 **Partial** | Top counters real; 4 tables/market cards static JSX |
| **EPIC-021** | Global Search | Search | ⭕ **Missing** | Search UI stubbed; search backend index unbuilt |
| **EPIC-022** | Reports Module | Reports | ⭕ **Missing** | Reports placeholder |
| **EPIC-025** | Bill of Materials (BOM) & Diff Engine | BOM | ✅ **Done** | Multi-revision BOM, line items & compare engine live |
| **EPIC-026** | Engineering Change Control (ECR/ECO) | Change Control | ✅ **Done** | ECR review $\rightarrow$ auto ECO creation $\rightarrow$ checklist release |
| **EPIC-027** | Suppliers & Components Catalog | Sourcing | ✅ **Done** | Supplier directory & component sourcing links live |
| **EPIC-028** | Quality Assurance Plans & Inspections | Quality | ✅ **Done** | Inspection plans & execution records live |

---

## 3. Immediate Prioritized Sprints

### Sprint S-SEC: Critical Security Hardening (Highest Priority)
1. **TASK-SEC-01:** Add `@UseGuards(JwtAuthGuard)` to `backend/src/users/users.controller.ts`.
2. **TASK-SEC-02:** Add `@UseGuards(JwtAuthGuard)` to `backend/src/modules/openproject/openproject.controller.ts`.
3. **TASK-SEC-03:** De-duplicate and secure `/auth/users`, `/auth/designations`, `/auth/departments` in `auth.controller.ts`.
4. **TASK-SEC-04:** Implement `RolesGuard` and `@Roles()` decorator reading `UserRole` $\rightarrow$ `RolePermission` tables.
5. **TASK-SEC-05:** Introduce global NestJS `ValidationPipe` with `class-validator` DTOs across all controllers.
6. **TASK-SEC-06:** Write automated integration test suite (`*.spec.ts`) for approval state machine and OpenProject sync.

### Sprint S-CLEAN: Codebase Hygiene & UI Event Wiring
1. **TASK-CLN-01:** Remove dead legacy `src/stages/stages.controller.ts` and `stages.service.ts`.
2. **TASK-CLN-02:** Wire interactive button handlers in `frontend/components/projects/WorkPackageDetail.tsx` ("Complete Activity", "Re-Assigned to", "Closure Date").
3. **TASK-CLN-03:** Fix `ProjectsHeader.tsx` page title mapping for BOM, ECR, ECO, Quality, and Suppliers.
4. **TASK-CLN-04:** Wire navigation to `/work-packages/[wpId]` from project schedule rows.
5. **TASK-CLN-05:** Fix empty catch-block in `master-data.service.ts:commitImport()` to report row errors accurately.

### Sprint S-NEXT: Roadmap Features
1. **TASK-FEAT-01:** Implement `TicketsController` and Prisma ticket models for `/tickets`.
2. **TASK-FEAT-02:** Implement automatic `Nonconformance` (NCR) record generation upon Quality inspection failure.
3. **TASK-FEAT-03:** Integrate dynamic BI feeds or real database aggregations for Dashboard market/financial KPI cards.
4. **TASK-FEAT-04:** Decouple `Product` entity from `Project` in BOM/ECR/ECO relationships.
