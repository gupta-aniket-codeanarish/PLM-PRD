# Functional Requirements & Implementation Status — Isler PLM
**Version:** 2.0 · Updated September 2026 · **Parent:** `PRODUCT-REQUIREMENTS-DOCUMENT.md` §8, §12, §13  
**System Architecture:** Next.js (App Router) Frontend + NestJS / Prisma (`plm_db`) Backend + OpenProject Core Engine + Nextcloud DMS Storage.

> [!NOTE]
> **Status:** **RECONCILED WITH RUNNING CODEBASE**. Replaces the preliminary spec with the verified functional requirements, business rules, validation criteria, and codebase implementation status documented in [`PROJECT-AUDIT.md`](file:///f:/PLM/PROJECT-AUDIT.md).

---

## 1. Requirement Register & Codebase Implementation Status

Status Legend:
- ✅ **Done**: Built, tested against live DB/services, functionally complete.
- 🟡 **Partial**: Implemented with documented gaps, stubbed sub-routes, or partial UI event handlers.
- ⭕ **Missing**: Model exists or planned, but API or business logic is unbuilt.

### 1.1 Authentication & User Lifecycle (M01, M16, M17)
| FR ID | Feature Description | Priority | Backend Implementation | Frontend Route | Status |
|---|---|---|---|---|---|
| **FR-001** | User Login (JWT credentials) | P0 | `POST /auth/login` | `/login` | ✅ Done |
| **FR-002** | Token Refresh & Session Mgmt | P0 | `POST /auth/refresh` | Axios / Fetch interceptors | ✅ Done |
| **FR-003** | Self-Registration & Onboarding | P0 | `POST /auth/register` | `/register` | ✅ Done |
| **FR-004** | Forgot / Reset Password Flow | P0 | `POST /auth/forgot-password`, `/auth/reset-password` | `/forgot-password`, `/reset-password` | ✅ Done |
| **FR-005** | User List & Employee ID Sequencer | P0 | `GET /users`, `GET /users/next-employee-id` | `/admin/users` | ✅ Done |
| **FR-006** | User CRUD & Profile Updates | P0 | `POST /users`, `PATCH /users/:id` | `/admin/users` | ✅ Done |
| **FR-007** | User Soft Deactivation | P0 | `DELETE /users/:id` (`status = INACTIVE`) | `/admin/users` | ✅ Done |
| **FR-008** | OpenProject User Account Sync | P0 | `POST /users/sync-to-openproject` | `/admin/users` | ✅ Done |
| **FR-009** | Role-Based Access Control (RBAC) | P0 | Prisma models: `Role`, `Permission`, `RolePermission` | `/admin` (Roles view) | 🟡 Partial *(Modeled, but no runtime guard)* |

---

### 1.2 Project Creation & Schedule Materialization (M04, M07, M19)
| FR ID | Feature Description | Priority | Backend Implementation | Frontend Route | Status |
|---|---|---|---|---|---|
| **FR-010** | 5-Step Project Wizard Shell | P0 | `POST /projects` | `/projects/new` | ✅ Done |
| **FR-011** | Project Details & RFQ Upload | P0 | `POST /projects/:id/documents` | `/projects/new` (Step 1) | ✅ Done |
| **FR-012** | Team Assembly & OpenProject Sync | P0 | `POST /projects/:id/team`, OpenProject API | `/projects/new` (Step 2) | ✅ Done |
| **FR-013** | Grade-Based Schedule Generation | P0 | `POST /projects/:id/schedule/generate` | `/projects/new` (Step 3) | ✅ Done |
| **FR-014** | Interactive Schedule Gantt / Timeline | P1 | OpenProject Work Packages API | `/projects/new` (Step 4), `/projects/timeline` | ✅ Done |
| **FR-015** | Multi-Level Approval Setup & Submit | P0 | `POST /projects/:id/approvals` | `/projects/new` (Step 5) | ✅ Done |
| **FR-016** | Legacy Schedule Stubs | — | `GET/POST /projects/:id/schedule` *(Stub returning `[]`)* | — | 🟡 Partial *(Dead stubs, superseded by `/generate`)* |

---

### 1.3 Project Portfolio, Workspace & Work Packages (M05, M06, M08)
| FR ID | Feature Description | Priority | Backend Implementation | Frontend Route | Status |
|---|---|---|---|---|---|
| **FR-020** | Project Portfolio List & Filters | P0 | `GET /projects` | `/projects` | ✅ Done |
| **FR-021** | Project Status State Transitions | P0 | `PATCH /projects/:id/status` | `/projects/[id]` | ✅ Done |
| **FR-022** | Project Workspace Multi-Tab View | P0 | `GET /projects/:id` | `/projects/[id]` | ✅ Done |
| **FR-023** | Project Document Management (DMS) | P0 | `POST/DELETE /projects/:id/documents` (Nextcloud) | `/projects/[id]` (Files tab) | ✅ Done |
| **FR-024** | Work Package Detail View | P0 | `GET /openproject/work-packages/:id` | `/work-packages/[wpId]` | 🟡 Partial *(UI built; action handlers need wiring)* |
| **FR-025** | Work Package Document Attachments | P0 | `POST /openproject/work-packages/:wpId/documents` | `/work-packages/[wpId]` | ✅ Done |
| **FR-026** | Work Package Comments & Journal | P1 | `GET/POST /openproject/work-packages/:wpId/comments`| `/work-packages/[wpId]` | ✅ Done |

---

### 1.4 Bill of Materials (BOM) & Sourcing (M24, M25)
| FR ID | Feature Description | Priority | Backend Implementation | Frontend Route | Status |
|---|---|---|---|---|---|
| **FR-030** | Multi-Revision BOM Management | P0 | `GET/POST /bom/revisions` | `/bom` | ✅ Done |
| **FR-031** | BOM Line Item CRUD & Sequencing | P0 | `POST/PATCH/DELETE /bom/lines/:id` | `/bom` | ✅ Done |
| **FR-032** | BOM Lifecycle Transition (`DRAFT` $\rightarrow$ `RELEASED`) | P0 | `PATCH /bom/revisions/:id/status` | `/bom` | ✅ Done |
| **FR-033** | Visual Side-by-Side BOM Diff Engine | P0 | `GET /bom/compare` | `/bom/compare` | ✅ Done |
| **FR-034** | Supplier Onboarding & Profiles | P0 | `GET/POST/PATCH /suppliers` | `/suppliers` | ✅ Done |
| **FR-035** | Components Catalog Directory | P0 | `GET/POST /suppliers/catalog/components` | `/components-catalog` | ✅ Done |
| **FR-036** | Component-Supplier Sourcing & Lead Times | P0 | `POST/DELETE /suppliers/catalog/components/:id/sourcing`| `/components-catalog` | ✅ Done |

---

### 1.5 Engineering Change Control (ECR & ECO) (M26, M27)
| FR ID | Feature Description | Priority | Backend Implementation | Frontend Route | Status |
|---|---|---|---|---|---|
| **FR-040** | ECR Creation & Justification | P0 | `POST /ecr` | `/ecr` | ✅ Done |
| **FR-041** | ECR Engineering Review & Approvals | P0 | `POST /ecr/:id/submit`, `/approve`, `/reject` | `/ecr` | ✅ Done |
| **FR-042** | Automatic Conversion from ECR to ECO | P0 | `POST /ecr/:id/convert-to-eco` | `/ecr` | ✅ Done |
| **FR-043** | ECO Implementation Checklist Execution | P0 | `PATCH /eco/:id/checklist` | `/eco` | ✅ Done |
| **FR-044** | ECO Signoff & Formal Release | P0 | `POST /eco/:id/complete` | `/eco` | ✅ Done |

---

### 1.6 Quality Assurance & Inspection (M28)
| FR ID | Feature Description | Priority | Backend Implementation | Frontend Route | Status |
|---|---|---|---|---|---|
| **FR-050** | Quality Inspection Plan Creation | P0 | `GET/POST/PATCH /quality/plans` | `/quality` | ✅ Done |
| **FR-051** | Quality Inspection Execution & Defect Logs | P0 | `GET/POST /quality/inspections` | `/quality` | ✅ Done |
| **FR-052** | Nonconformance (NCR) Auto-Generation | P1 | Prisma model `Nonconformance` | — | ⭕ Missing *(Service layer unbuilt)* |

---

### 1.7 Schedule Revisions & Approvals (M10, M11)
| FR ID | Feature Description | Priority | Backend Implementation | Frontend Route | Status |
|---|---|---|---|---|---|
| **FR-060** | My Approvals Central Inbox | P0 | `GET /projects/approvals/my` | `/approvals` | ✅ Done |
| **FR-061** | Approval Signoff Decision (`APPROVED`/`REJECTED`) | P0 | `POST /projects/approvals/:decisionId/decide` | `/approvals` | ✅ Done |
| **FR-062** | Schedule Revision Baseline Snapshots | P0 | `POST /projects/:projectId/schedule-revisions` | `/projects/[id]` (Revisions) | ✅ Done |
| **FR-063** | Schedule Revision Comparison & Change Tracking | P0 | `GET /projects/:projectId/schedule-revisions/compare` | `/projects/[id]` (Revisions) | ✅ Done |
| **FR-064** | Activity-Level Revision & Signoff Audit History | P1 | `GET /activities/:activityId/revisions` | `/work-packages/[wpId]` | ✅ Done |

---

### 1.8 Master Data & System Administration (M18, M19, M20)
| FR ID | Feature Description | Priority | Backend Implementation | Frontend Route | Status |
|---|---|---|---|---|---|
| **FR-070** | Master Data Hierarchies (Brand/Category/Model) | P0 | `GET/POST/PATCH/DELETE /master-data/*` | `/admin/master-data` | ✅ Done |
| **FR-071** | Two-Phase CSV Bulk Import (Validate & Commit) | P0 | `POST /master-data/import/validate`, `/commit` | `/admin/master-data` | 🟡 Partial *(Catch-block swallows errors)* |
| **FR-072** | Stage, Activity & Sub-Activity Templates | P0 | `GET/POST/PATCH/DELETE /templates/*` | `/admin/templates` | ✅ Done |
| **FR-073** | Grade-to-Activity Matrix Mapping | P0 | `GET/PUT /master-data/grades/:id/activities` | `/admin/master-data` | ✅ Done |
| **FR-074** | Support Ticket Desk | P1 | UI built in frontend | `/tickets` | ⭕ Missing *(Backend controller unbuilt)* |
| **FR-075** | Executive KPI Dashboard Analytics | P1 | `GET /projects/metrics` | `/dashboard` | 🟡 Partial *(Top KPIs real; 4 tables hardcoded)* |

---

## 2. Core Business Rules

1. **BR-001 (Template-Driven WBS):** The project work breakdown structure is strictly derived from the selected `DevelopmentGrade` (Grade 1 through 5). Changing grades requires recalculation or a formal schedule revision.
2. **BR-002 (OpenProject Bidirectional Sync):** Any team member added or removed from a PLM project roster must automatically synchronize with the corresponding OpenProject project memberships via `resolveMemberRoleHref`.
3. **BR-003 (Document Immutability & DMS):** All project drawings, CAD models, RFQs, and work package deliverables are stored in Nextcloud storage with version stamps and accessible via signed proxy links.
4. **BR-004 (BOM Release Gating):** A BOM Revision in `DRAFT` status can only be transitioned to `RELEASED` if all required line items have valid component part numbers and approved supplier sourcing records.
5. **BR-005 (ECR to ECO Auto-Progression):** Approval of an ECR automatically transitions its state to `APPROVED` and generates a linked `ECO` in `PENDING` status with the required implementation checklist.
6. **BR-006 (Sequential Approval Gating):** For sequential approval requests, Level $N+1$ cannot be voted on until Level $N$ reaches its required approval count. Rejection at any level halts the chain.
7. **BR-007 (Schedule Change Auditing):** Once a project is approved and in `ON_TRACK` status, all timeline and activity date shifts must go through a formal `ScheduleRevision` round.

---

## 3. High-Priority Remediation Requirements

Per [`PROJECT-AUDIT.md`](file:///f:/PLM/PROJECT-AUDIT.md):
- **SEC-001 (Auth Guard Enforcement):** Add `@UseGuards(JwtAuthGuard)` to `UsersController` and `OpenprojectController`.
- **SEC-002 (Directory Data Leak Fix):** Remove or guard unauthenticated employee directory endpoints in `auth.controller.ts`.
- **SEC-003 (RBAC Enforcement):** Implement `RolesGuard` to enforce permissions defined in `RolePermission`.
- **VAL-001 (DTO Input Validation):** Enable global `ValidationPipe` with `class-validator` across all incoming payloads.
- **UI-001 (WorkPackageDetail Handler Wiring):** Wire up `onClick` handlers for "Complete Activity", "Closure Date", and "Re-Assigned to" in `frontend/components/projects/WorkPackageDetail.tsx`.
