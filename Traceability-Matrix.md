# Traceability Matrix — Isler PLM
**Version:** 2.0 · Updated September 2026 · **Parent:** `PRODUCT-REQUIREMENTS-DOCUMENT.md` §28  
**Traceability Chain:** Feature / Screen $\rightarrow$ Functional Requirement (FR) $\rightarrow$ Next.js Route $\rightarrow$ NestJS Controller Endpoint $\rightarrow$ Prisma Model $\rightarrow$ Verification Status.

> [!NOTE]
> **Status:** **RECONCILED WITH RUNNING ARCHITECTURE**. Updates the preliminary Figma-only matrix to trace every screen and requirement to actual Next.js pages, NestJS endpoints, and MySQL Prisma models.

---

## 1. Master Traceability Matrix

| Feature / Figma Area | Requirement | Frontend Route | Backend Endpoint | Prisma Model | Status / Test ID |
|---|---|---|---|---|---|
| **User Login** (SCR-001..005) | FR-001 | `/login` | `POST /auth/login` | `User` | ✅ Verified (TC-SEC-01) |
| **Password Recovery** (SCR-006..013) | FR-004 | `/forgot-password`, `/reset-password` | `POST /auth/forgot-password`, `/reset-password` | `User` | ✅ Verified |
| **User Directory** (SCR-150..153) | FR-005 | `/admin/users` | `GET /users` | `User`, `Department`, `Designation` | ⚠️ Unguarded (TC-SEC-01) |
| **OpenProject User Sync** | FR-008 | `/admin/users` | `POST /users/sync-to-openproject` | `User` | ✅ Verified |
| **Project Creation Wizard** (SCR-020) | FR-010 | `/projects/new` | `POST /projects` | `Project` | ✅ Verified (TC-PRJ-01) |
| **Project RFQ Document** (SCR-021) | FR-011 | `/projects/new` (Step 1) | `POST /projects/:id/documents` | `ProjectDocument`, `NextcloudResourceLink` | ✅ Verified (TC-DMS-01) |
| **Team Assembly & OP Sync** (SCR-024) | FR-012 | `/projects/new` (Step 2) | `POST /projects/:id/team` | `ProjectMember`, OpenProject Memberships | ✅ Verified (TC-PRJ-02/03) |
| **Grade Schedule Materialization** (SCR-028) | FR-013 | `/projects/new` (Step 3) | `POST /projects/:id/schedule/generate` | `StageTemplate`, `ActivityTemplate`, `GradeActivity` | ✅ Verified (TC-PRJ-04) |
| **Schedule Timeline / Gantt** (SCR-032) | FR-014 | `/projects/timeline` | `GET /openproject/work-packages` | OpenProject Work Packages | ✅ Verified |
| **Project Approval Submission** (SCR-037) | FR-015 | `/projects/new` (Step 5) | `POST /projects/:id/approvals` | `ApprovalRequest`, `ApprovalDecision` | ✅ Verified (TC-PRJ-05) |
| **Project Portfolio List** (SCR-060) | FR-020 | `/projects` | `GET /projects` | `Project` | ✅ Verified |
| **Project Workspace Tabs** (SCR-070..080) | FR-022 | `/projects/[id]` | `GET /projects/:id`, `PATCH /status` | `Project`, `ProjectDocument` | ✅ Verified |
| **Work Package Execution** (SCR-090) | FR-024 | `/work-packages/[wpId]` | `GET /openproject/work-packages/:id` | OpenProject Work Package | 🟡 Handlers partial |
| **My Approvals Inbox** (SCR-120) | FR-060 | `/approvals` | `GET /projects/approvals/my` | `ApprovalRequest`, `ApprovalDecision` | ✅ Verified |
| **Approval Decision** (SCR-056) | FR-061 | `/approvals` | `POST /projects/approvals/:decisionId/decide` | `ApprovalDecision` | ✅ Verified |
| **BOM Management** (M24 Spec) | FR-030 | `/bom` | `GET/POST /bom/revisions`, `/lines` | `BOMRevision`, `BOMLine`, `Component` | ✅ Verified (TC-BOM-01) |
| **Visual BOM Diff** (M24 Spec) | FR-033 | `/bom/compare` | `GET /bom/compare` | `BOMRevision`, `BOMLine` | ✅ Verified (TC-BOM-03) |
| **ECR Workflow** (M26 Spec) | FR-040 | `/ecr` | `GET/POST /ecr`, `/submit`, `/approve` | `ECR` | ✅ Verified (TC-CHG-01/02) |
| **ECR to ECO Conversion** | FR-042 | `/ecr` | `POST /ecr/:id/convert-to-eco` | `ECR`, `ECO` | ✅ Verified (TC-CHG-03) |
| **ECO Checklist & Release** (M27 Spec) | FR-043 | `/eco` | `PATCH /eco/:id/checklist`, `/complete` | `ECO` | ✅ Verified (TC-CHG-04) |
| **Quality Plans & Inspections** (M28 Spec) | FR-050 | `/quality` | `GET/POST /quality/plans`, `/inspections` | `QualityPlan`, `QualityInspection` | ✅ Verified |
| **Supplier Directory** (M25 Spec) | FR-034 | `/suppliers` | `GET/POST/PATCH /suppliers` | `Supplier` | ✅ Verified |
| **Components Catalog & Sourcing** | FR-035 | `/components-catalog` | `GET/POST /suppliers/catalog/components` | `Component`, `ComponentSupplier` | ✅ Verified |
| **Master Data Hierarchies** (SCR-190) | FR-070 | `/admin/master-data` | `GET/POST/PATCH/DELETE /master-data/*` | `Brand`, `ProductCategory`, `BaseModel` | ✅ Verified |
| **Master Data CSV Import** (SCR-193) | FR-071 | `/admin/master-data` | `POST /master-data/import/validate`, `/commit` | Master tables | 🟡 Error catch partial |
| **Template Library** (SCR-210..235) | FR-072 | `/admin/templates` | `GET/POST/PATCH/DELETE /templates/*` | `StageTemplate`, `ActivityTemplate` | ✅ Verified |
| **Schedule Revisions** (SCR-130) | FR-062 | `/projects/[id]` | `POST /projects/:projectId/schedule-revisions` | `ScheduleRevision`, `ActivityRevision` | ✅ Verified |
| **Support Ticket Desk** (SCR-280) | FR-074 | `/tickets` | Awaiting `TicketsController` | None *(Prisma model unbuilt)* | ⭕ Missing backend |
| **Executive Dashboards** (SCR-050) | FR-075 | `/dashboard` | `GET /projects/metrics` | `Project` aggregates | 🟡 Cards partly mock |

---

## 2. Orphan & Technical Debt Analysis

1. **Dead Stubs:**
   - `src/stages/stages.controller.ts`: Entire controller returns dummy stubs; superseded by `/templates`. Flagged for deletion.
   - `GET/POST /projects/:id/schedule`: Returns `Promise.resolve([])`. The real schedule query is routed to OpenProject.
2. **Orphaned Frontend Page:**
   - `frontend/app/(authenticated)/work-packages/[wpId]/page.tsx`: Fully built with live API data fetching, but has no inbound link from the project schedule view.
3. **Missing Backend Services for Built Screens:**
   - `/tickets`: Frontend interface exists, but backend API and database tables do not exist yet.
