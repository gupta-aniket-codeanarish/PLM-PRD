# API Requirements & Technical Endpoint Specification — Isler PLM
**Version:** 2.0 · Updated September 2026 · **Parent:** `PRODUCT-REQUIREMENTS-DOCUMENT.md` §11  
**Architecture Context:** NestJS (Node.js/TypeScript) REST API with Prisma ORM on MySQL (`plm_db`), integrated with OpenProject (work packages, schedule execution, project membership) and Nextcloud (DMS, CAD, and document storage).

> [!NOTE]
> **Status:** **ACTIVE / IMPLEMENTED**. Replaces the previous hypothetical 76-endpoint proposal with the verified runtime API contracts extracted directly from `backend/src/` controllers and services. Audit findings from `PROJECT-AUDIT.md` are annotated where security gaps or stubs exist.

---

## 1. Conventions & Standards

| Aspect | Standard | Codebase Implementation |
|---|---|---|
| **Base Path** | Direct module prefix on port `4000` (e.g. `http://localhost:4000`) | Handled by NestJS controllers (`@Controller('...')`) |
| **Authentication** | `Authorization: Bearer <jwt_access_token>` | Handled by `JwtAuthGuard` (`src/auth/jwt.guard.ts`) |
| **Security Headers**| OWASP recommended security headers | Injected globally by `helmet` in `main.ts` (`SAMEORIGIN`, `nosniff`, `HSTS`) |
| **Rate Limiting**  | Tiered IP throttling | Managed by `@nestjs/throttler` (Global 100/min; Auth 3–5/min) |
| **Payload Format** | `application/json`; `multipart/form-data` for file uploads | `Multer` configured with 25MB limit and CAD/Doc whitelist |
| **Primary Keys** | UUID v4 strings (`@id @default(uuid())`) | Standard across all Prisma models in `schema.prisma` |
| **Date Format** | ISO-8601 UTC (`YYYY-MM-DDTHH:mm:ss.sssZ`) | Stored in MySQL `DATETIME(3)` with UTC offsets |
| **Pagination** | `?page=1&pageSize=10&search=&status=` | Query parameters mapped in service pagination logic |
| **Error Handling** | `{ statusCode: number, message: string | string[], error: string }` | NestJS standard `HttpException` response format |

---

## 2. Comprehensive Endpoint Register by Module

### 2.1 Authentication (`src/auth/auth.controller.ts`)
Base path: `/auth`

| Method | Endpoint | Auth | Throttling | Purpose & Business Logic |
|---|---|---|---|---|
| `POST` | `/auth/login` | Public | **5 req/min** | Validates user credentials (`email`, `password`), returns `{ access_token, user }`. |
| `POST` | `/auth/refresh` | `@UseGuards(JwtAuthGuard)` | Global (100/min) | Verifies session & active user status; issues refreshed JWT token. |
| `POST` | `/auth/register` | Public | Global (100/min) | Self-registration endpoint for onboarding new team members. |
| `POST` | `/auth/forgot-password`| Public | **3 req/min** | Initiates password reset flow; generates raw token, stores SHA-256 hash in DB, and dispatches reset email. |
| `POST` | `/auth/reset-password` | Public | **5 req/min** | Hashes input token with SHA-256, verifies unexpired token, and updates password. |
| `GET` | `/auth/users` | `@UseGuards(JwtAuthGuard)` | Global (100/min) | Returns tenant-isolated assignable employee directory, cached per-tenant for 60 seconds. |
| `GET` | `/auth/designations` | Public | Global (100/min) | Returns list of company designations for registration dropdowns. |
| `GET` | `/auth/departments` | Public | Global (100/min) | Returns list of company departments for registration dropdowns. |

---

### 2.2 Users & Organization Management (`src/users/users.controller.ts`)
Base path: `/users`  
Protected by: `@UseGuards(JwtAuthGuard)`

| Method | Endpoint | Guard | Purpose & Business Logic |
|---|---|---|---|
| `GET` | `/users` | `JwtAuthGuard` | Returns paginated list of all users, filtered by department, designation, or active status. |
| `GET` | `/users/organizations` | `JwtAuthGuard` | Returns tenant organization metadata and settings. |
| `GET` | `/users/roles` | `JwtAuthGuard` | Returns available platform roles (`Admin`, `CXO`, `Project Manager`, `Project Lead`, `Engineer`). |
| `GET` | `/users/next-employee-id` | `JwtAuthGuard` | Generates next auto-incremented employee code (`EMP-xxxxx`). |
| `POST` | `/users/sync-to-openproject` | `JwtAuthGuard` | Provisions unlinked local users into OpenProject via OpenProject API v3. |
| `GET` | `/users/:id` | `JwtAuthGuard` | Retrieves single user profile with assigned roles and department. |
| `POST` | `/users` | `JwtAuthGuard` | Creates a new user record with hashed password and role assignments. |
| `PATCH` | `/users/:id` | `JwtAuthGuard` | Updates user profile, contact info, department, designation, or roles (self or admin). |
| `DELETE` | `/users/:id` | `JwtAuthGuard` | Soft-deletes / deactivates user (`status = INACTIVE`) (self or admin). |

---

### 2.3 Projects & Schedule Execution (`src/projects/projects.controller.ts`)
Base path: `/projects`  
Protected by: `@UseGuards(JwtAuthGuard)`

| Method | Endpoint | Purpose & Business Logic |
|---|---|---|
| `GET` | `/projects` | Lists projects with filters (`status`, `grade`, `search`). Computes progress % and date boundaries. |
| `GET` | `/projects/metadata` | Returns wizard dropdown metadata (brands, categories, models, grades, customers, PM users). |
| `POST` | `/projects/sync` | Triggers bidirectional synchronization between OpenProject work packages and PLM project tasks. |
| `GET` | `/projects/pending` | Returns projects currently awaiting approval by the authenticated user. |
| `GET` | `/projects/metrics` | Returns executive KPI counts. *(Audit note: Contains mixed DB aggregates with hardcoded market metrics).* |
| `GET` | `/projects/my-work` | Returns tasks, activities, and approvals assigned to the current user. |
| `GET` | `/projects/:id` | Fetches complete project details: metadata, brand/category, team members, and OpenProject links. |
| `POST` | `/projects` | Creates project header record (Step 1 of Wizard). Assigns `PRJ-xxxxx` code. |
| `PATCH` | `/projects/:id` | Updates project details, description, or target dates. |
| `DELETE` | `/projects/:id` | Soft-deletes project and cascades soft delete to tasks and risks. |
| `PATCH` | `/projects/:id/status` | Transitions project status (`DRAFT`, `UNDER_APPROVAL`, `ON_TRACK`, `DELAY`, `COMPLETED`, `DROPPED`). |
| `POST` | `/projects/:id/team` | Saves project team members. **Syncs additions and removals directly with OpenProject memberships**. |
| `GET` | `/projects/:id/team` | Returns team roster mapped by project role (`Project Manager`, `Lead`, `Engineers`). |
| `GET` | `/projects/:id/required-roles` | Returns list of mandatory roles required by the project's development grade. |
| `POST` | `/projects/:id/schedule/generate`| **Core schedule engine**: Materializes full work breakdown structure from `StageTemplate` / `ActivityTemplate` keyed to product grade and provisions OpenProject work packages. |
| `GET` | `/projects/:id/schedule` | ⚠️ *Dead Stub:* Returns `[]`. Real schedule is queried via `/openproject/work-packages`. |
| `POST` | `/projects/:id/schedule` | ⚠️ *Dead Stub:* Returns `[]`. Replaced by `/schedule/generate`. |
| `GET` | `/projects/:id/approvals` | Returns approval chain and history for the project. |
| `POST` | `/projects/:id/approvals` | Submits project for multi-level approval routing. |
| `GET` | `/projects/approvals/my` | Returns all pending approval requests assigned to the logged-in user. |
| `POST` | `/projects/approvals/:decisionId/decide` | Submits decision (`APPROVED` or `REJECTED`) with comments for a specific level. |
| `GET` | `/projects/:id/files` | Lists project files and attachments stored in Nextcloud. |
| `GET` | `/projects/:id/logs` | Returns project audit log and activity timeline events. |
| `POST` | `/projects/:id/documents` | Uploads project-level document to Nextcloud and registers `ProjectDocument` record. |
| `DELETE` | `/projects/:id/documents/:docId`| Deletes project document from Nextcloud and database. |

---

### 2.4 Templates & Grade-Based Schedule Configuration (`src/modules/templates/templates.controller.ts`)
Base path: `/templates`  
Protected by: `@UseGuards(JwtAuthGuard)`

| Method | Endpoint | Purpose & Business Logic |
|---|---|---|
| `GET` | `/templates/schedule` | Resolves schedule template for a specific grade (`?grade=Grade 1..5`). Returns stages, activities, and sub-activities. |
| `GET` | `/templates/stages` | Returns all stage templates with child activity templates. |
| `POST` | `/templates/stages` | Creates a new stage template (e.g. "Proposal Stage", "Sample PO Stage"). |
| `PATCH` | `/templates/stages/:id` | Updates stage template title, order, or description. |
| `DELETE` | `/templates/stages/:id` | Deletes stage template. |
| `POST` | `/templates/stages/:stageId/activities` | Adds an activity template under a stage with duration, role, and grade applicability. |
| `PATCH` | `/templates/activities/:id` | Updates activity template name, duration, owner role, or grade associations. |
| `DELETE` | `/templates/activities/:id` | Deletes activity template. |
| `POST` | `/templates/activities/:activityId/sub-activities` | Adds sub-activity template under an activity. |
| `PATCH` | `/templates/sub-activities/:id` | Updates sub-activity template parameters. |
| `DELETE` | `/templates/sub-activities/:id` | Deletes sub-activity template. |

---

### 2.5 OpenProject Integration & Proxy (`src/modules/openproject/openproject.controller.ts`)
Base path: `/openproject`  
> [!WARNING]
> **Security Audit Finding:** `OpenprojectController` routes currently have no auth guard. Anyone can mutate work packages or access documents. Needs `@UseGuards(JwtAuthGuard)`.

| Method | Endpoint | Purpose & Business Logic |
|---|---|---|
| `GET` | `/openproject/projects` | Lists synchronized projects from OpenProject instance. |
| `GET` | `/openproject/projects/:id` | Fetches single OpenProject project representation. |
| `GET` | `/openproject/work-packages` | Fetches work packages for a project with status, dates, and assignee. |
| `POST` | `/openproject/work-packages` | Creates an individual work package in OpenProject. |
| `PATCH` | `/openproject/work-packages/bulk-update` | Updates multiple work packages (dates, assignees, progress) in a single batch. |
| `GET` | `/openproject/work-packages/:id` | Fetches single work package details, hierarchy, and custom fields. |
| `PATCH` | `/openproject/work-packages/:id` | Updates work package status, progress, start/due dates, or description. |
| `DELETE` | `/openproject/work-packages/:id` | Deletes work package in OpenProject. |
| `GET` | `/openproject/statuses` | Retrieves OpenProject status options (`New`, `In Progress`, `Closed`, etc.). |
| `GET` | `/openproject/priorities` | Retrieves OpenProject priority dictionary. |
| `GET` | `/openproject/types` | Retrieves work package types (`Milestone`, `Phase`, `Task`). |
| `GET` | `/openproject/users` | Retrieves OpenProject user directory for assignment matching. |
| `GET` | `/openproject/work-packages/:parentId/sub-documents` | Lists attachments linked to child work packages. |
| `POST` | `/openproject/work-packages/:wpId/documents` | Uploads attachment to Nextcloud folder linked to work package. |
| `DELETE` | `/openproject/documents/:docId` | Removes work package document from Nextcloud and link table. |
| `GET` | `/openproject/work-packages/:wpId/comments` | Fetches activity log and comments from OpenProject work package journal. |
| `POST` | `/openproject/work-packages/:wpId/comments` | Adds user comment to work package journal in OpenProject. |
| `GET` | `/openproject/work-packages/:wpId/template` | Returns activity template details associated with work package. |
| `POST` | `/openproject/work-packages/:wpId/template` | Binds work package to template specification. |

---

### 2.6 Schedule & Activity Revisions (`src/modules/schedule-revisions/schedule-revisions.controller.ts`)
Base paths: `/projects/:projectId/...`, `/schedule-revisions/...`, `/activities/:activityId/...`  
Protected by: `@UseGuards(JwtAuthGuard)`

| Method | Endpoint | Purpose & Business Logic |
|---|---|---|
| `GET` | `/revision-reasons` | Returns standard enum/list of reasons for revision (e.g. Scope Change, Supplier Delay). |
| `GET` | `/projects/:projectId/schedule-preview` | Previews proposed schedule changes before creating formal revision. |
| `POST` | `/projects/:projectId/schedule-revisions` | Creates a new draft schedule revision (`ScheduleRevision`) for a project. |
| `GET` | `/projects/:projectId/schedule-revisions` | Lists all revision records (`Rev 1`, `Rev 2`) for a project with approval status. |
| `GET` | `/projects/:projectId/schedule-revisions/current` | Returns the currently active/released schedule revision baseline. |
| `GET` | `/projects/:projectId/schedule-revisions/compare` | Compares two revisions (e.g. `baseRevId` vs `targetRevId`) and returns field-level diffs. |
| `GET` | `/schedule-revisions/:revisionId` | Fetches revision metadata, target scope, and baseline snapshot. |
| `GET` | `/schedule-revisions/:revisionId/changes` | Returns granular list of changed activities, dates, and assignees. |
| `GET` | `/schedule-revisions/:revisionId/approvals` | Fetches multi-level approvers configured for the revision. |
| `PUT` | `/schedule-revisions/:revisionId/approvals` | Updates approver assignments for the revision round. |
| `POST` | `/schedule-revisions/:revisionId/submit` | Submits draft revision to approval state machine (`SUBMITTED`). |
| `POST` | `/revision-approvals/:approvalId/decide` | Submits approval decision (`APPROVED` / `REJECTED`). Upon final approval, applies baseline to live schedule. |
| `GET` | `/activities/:activityId/revisions` | Returns revision history specific to an individual activity. |
| `GET` | `/activities/:activityId/approval-history` | Returns complete signoff chain for all historical revisions of the activity. |

---

### 2.7 Bill of Materials (BOM) (`src/modules/bom/bom.controller.ts`)
Base path: `/bom`  
Protected by: `@UseGuards(JwtAuthGuard)`

| Method | Endpoint | Purpose & Business Logic |
|---|---|---|
| `GET` | `/bom/revisions` | Lists BOM revisions filtered by `productId` or `projectId`. |
| `GET` | `/bom/revisions/:id` | Fetches single BOM revision with all line items and component specs. |
| `POST` | `/bom/revisions` | Creates a new BOM revision header in `DRAFT` status. |
| `PATCH` | `/bom/revisions/:id/status` | Transitions revision status (`DRAFT` $\rightarrow$ `RELEASED` $\rightarrow$ `OBSOLETE`). |
| `POST` | `/bom/revisions/:id/lines` | Adds component line item to BOM (part number, quantity, UOM, reference designator). |
| `PATCH` | `/bom/lines/:id` | Modifies BOM line item quantity, scrap factor, or sourcing preference. |
| `DELETE` | `/bom/lines/:id` | Removes component line from BOM revision. |
| `GET` | `/bom/compare` | **BOM Diff Engine**: Compares two BOM revisions (`baseRevisionId` & `targetRevisionId`), returning added, removed, modified, and unchanged lines. |

---

### 2.8 Engineering Change Requests (ECR) (`src/modules/ecr/ecr.controller.ts`)
Base path: `/ecr`  
Protected by: `@UseGuards(JwtAuthGuard)`

| Method | Endpoint | Purpose & Business Logic |
|---|---|---|
| `GET` | `/ecr` | Lists ECRs with status filters (`DRAFT`, `SUBMITTED`, `APPROVED`, `REJECTED`, `CONVERTED`). |
| `GET` | `/ecr/:id` | Fetches ECR details, reason, affected items, and approval history. |
| `POST` | `/ecr` | Creates a new Engineering Change Request. |
| `PATCH` | `/ecr/:id` | Updates draft ECR description, priority, or justification. |
| `POST` | `/ecr/:id/submit` | Submits ECR for engineering review (`SUBMITTED`). |
| `POST` | `/ecr/:id/approve` | Approves ECR (`APPROVED`), making it eligible for ECO conversion. |
| `POST` | `/ecr/:id/reject` | Rejects ECR with reason (`REJECTED`). |
| `POST` | `/ecr/:id/convert-to-eco` | **Auto-generates an ECO** (`Engineering Change Order`) from the approved ECR and links the records. |

---

### 2.9 Engineering Change Orders (ECO) (`src/modules/eco/eco.controller.ts`)
Base path: `/eco`  
Protected by: `@UseGuards(JwtAuthGuard)`

| Method | Endpoint | Purpose & Business Logic |
|---|---|---|
| `GET` | `/eco` | Lists ECOs with implementation status (`PENDING`, `IN_PROGRESS`, `RELEASED`). |
| `GET` | `/eco/:id` | Fetches ECO with checklist tasks, linked ECR, and affected components. |
| `POST` | `/eco` | Creates direct ECO record. |
| `PATCH` | `/eco/:id` | Updates ECO details and rollout target dates. |
| `PATCH` | `/eco/:id/checklist` | Updates implementation checklist items (Tooling, ERP, Drawings, Quality). |
| `POST` | `/eco/:id/complete` | Validates checklist completion and advances status to `RELEASED`. |
| `DELETE` | `/eco/:id` | Cancels or removes ECO. |

---

### 2.10 Quality Assurance (`src/modules/quality/quality.controller.ts`)
Base path: `/quality`  
Protected by: `@UseGuards(JwtAuthGuard)`

| Method | Endpoint | Purpose & Business Logic |
|---|---|---|
| `GET` | `/quality/plans` | Lists quality inspection plans by product/project. |
| `GET` | `/quality/plans/:id` | Fetches quality plan with inspection criteria, sample sizes, and AQL standards. |
| `POST` | `/quality/plans` | Creates a quality plan record. |
| `PATCH` | `/quality/plans/:id` | Updates quality plan parameters. |
| `GET` | `/quality/inspections` | Lists quality inspection execution records with pass/fail metrics. |
| `POST` | `/quality/inspections` | Records inspection results. (Future linkage: automatically raises `Nonconformance` record on failure). |

---

### 2.11 Suppliers & Components Catalog (`src/modules/suppliers/suppliers.controller.ts`)
Base path: `/suppliers`  
Protected by: `@UseGuards(JwtAuthGuard)`

| Method | Endpoint | Purpose & Business Logic |
|---|---|---|
| `GET` | `/suppliers` | Lists registered suppliers with qualification rating and contact details. |
| `GET` | `/suppliers/:id` | Fetches single supplier profile. |
| `POST` | `/suppliers` | Registers a new supplier. |
| `PATCH` | `/suppliers/:id` | Updates supplier profile or status (`ACTIVE`, `BLOCKED`, `AUDIT_PENDING`). |
| `DELETE` | `/suppliers/:id` | Removes supplier record. |
| `GET` | `/suppliers/catalog/components` | Returns components catalog with manufacturer part numbers and specifications. |
| `POST` | `/suppliers/catalog/components` | Registers new component in catalog. |
| `POST` | `/suppliers/catalog/components/:id/sourcing` | Links component to a supplier with lead time, unit cost, and preferred flag (`ComponentSupplier`). |
| `DELETE` | `/suppliers/catalog/sourcing/:sourceId` | Removes component-supplier sourcing linkage. |

---

### 2.12 Master Data & Bulk Import (`src/modules/master-data/master-data.controller.ts`)
Base path: `/master-data`  
Protected by: `@UseGuards(JwtAuthGuard)`

| Method | Endpoint | Purpose & Business Logic |
|---|---|---|
| `GET` | `/master-data/all` | Returns complete hierarchy: Brands $\rightarrow$ Categories $\rightarrow$ SubCategories $\rightarrow$ Models. |
| `GET` | `/master-data/brands` | Lists all brand entities. |
| `POST` | `/master-data/brands` | Creates brand. |
| `PATCH` | `/master-data/brands/:id` | Updates brand. |
| `DELETE` | `/master-data/brands/:id` | Deletes brand. |
| `GET` | `/master-data/categories` | Lists categories for a brand. |
| `POST` | `/master-data/categories` | Creates category. |
| `PATCH` | `/master-data/categories/:id`| Updates category. |
| `DELETE` | `/master-data/categories/:id`| Deletes category. |
| `GET` | `/master-data/sub-categories` | Lists sub-categories. |
| `POST` | `/master-data/sub-categories` | Creates sub-category. |
| `PATCH` | `/master-data/sub-categories/:id`| Updates sub-category. |
| `DELETE` | `/master-data/sub-categories/:id`| Deletes sub-category. |
| `GET` | `/master-data/models` | Lists base product models. |
| `POST` | `/master-data/models` | Creates base model. |
| `PATCH` | `/master-data/models/:id` | Updates base model. |
| `DELETE` | `/master-data/models/:id` | Deletes base model. |
| `GET` | `/master-data/customers` | Lists customer organizations for RFQ alignment. |
| `POST` | `/master-data/customers` | Creates customer record. |
| `PATCH` | `/master-data/customers/:id` | Updates customer details. |
| `DELETE` | `/master-data/customers/:id` | Deletes customer record. |
| `GET` | `/master-data/grades` | Lists Development Grades (Grade 1 through Grade 5). |
| `POST` | `/master-data/grades` | Creates custom development grade. |
| `PATCH` | `/master-data/grades/:id` | Updates grade definition. |
| `DELETE` | `/master-data/grades/:id` | Deletes grade definition. |
| `GET` | `/master-data/grades/:id/config` | Retrieves full grade configuration (associated roles and activities). |
| `GET` | `/master-data/grades/:id/roles` | Lists required project roles for grade. |
| `PUT` | `/master-data/grades/:id/roles` | Updates required roles mapping for grade. |
| `GET` | `/master-data/grades/:id/activities` | Lists active activities for grade. |
| `PUT` | `/master-data/grades/:id/activities` | Configures activity subset included in grade schedule. |
| `GET` | `/master-data/project-roles` | Lists project-level roles used in team assignment. |
| `POST` | `/master-data/project-roles` | Creates project role. |
| `PATCH` | `/master-data/project-roles/:id` | Updates project role. |
| `DELETE` | `/master-data/project-roles/:id` | Deletes project role. |
| `POST` | `/master-data/import/validate` | **Stage 1 of CSV Import**: Validates uploaded file structure and foreign keys, returning row-by-row validation report. |
| `POST` | `/master-data/import/commit` | **Stage 2 of CSV Import**: Persists validated rows in transaction. *(Audit note: Catch block needs improvement to report skipped vs failed rows).* |
| `GET` | `/master-data/form-fields` | Returns custom dynamic fields configured for project wizard. |
| `POST` | `/master-data/form-fields` | Creates custom dynamic field. |
| `PATCH` | `/master-data/form-fields/:id`| Updates custom field parameters. |
| `DELETE` | `/master-data/form-fields/:id`| Deletes custom field. |

---

### 2.13 Notifications (`src/modules/notifications/notifications.controller.ts`)
Base path: `/notifications`  
Protected by: `@UseGuards(JwtAuthGuard)`

| Method | Endpoint | Purpose & Business Logic |
|---|---|---|
| `GET` | `/notifications` | Fetches notification list for the authenticated user, ordered by timestamp descending. |
| `PATCH` | `/notifications/:id/read` | Marks a specific notification as read. |
| `POST` | `/notifications/mark-all-read` | Marks all notifications for the authenticated user as read. |

---

## 3. Security Remediation Status & Architecture

Per [`PROJECT-AUDIT.md`](file:///f:/PLM/PROJECT-AUDIT.md), the critical security flaws have been remediated:

1. ✅ **Protect `UsersController`**:
   `@UseGuards(JwtAuthGuard)` is active across `backend/src/users/users.controller.ts`, requiring authenticated session and admin role for user management.
2. ✅ **Protect `OpenprojectController`**:
   `@UseGuards(JwtAuthGuard)` is active at class level on `backend/src/modules/openproject/openproject.controller.ts`, securing all work packages, templates, and document endpoints.
3. ✅ **Guard & Isolate Directory Endpoints**:
   `GET /auth/users` in `backend/src/auth/auth.controller.ts` is protected with `@UseGuards(JwtAuthGuard)` and isolated per tenant using a 60-second TTL partitioned cache.
4. ✅ **Rate Limiting (`@nestjs/throttler`)**:
   Global rate limit (100 req/min) active with strict brute-force limits on `/auth/login` (5 req/min), `/auth/forgot-password` (3 req/min), and `/auth/reset-password` (5 req/min).
5. ✅ **HTTP Security Headers (`helmet`)**:
   Mounted in `main.ts` setting `X-Frame-Options: SAMEORIGIN`, `X-Content-Type-Options: nosniff`, and `Strict-Transport-Security`.
6. ✅ **File Upload Constraints (`upload.config.ts`)**:
   Enforced 25 MB max size and 10 files limit on `POST /projects/:id/documents` and `POST /openproject/work-packages/:wpId/documents`, whitelisting CAD/drawings/documents and rejecting executable scripts.
7. ✅ **Token Cryptographic Hashing**:
   Password reset and tenant invitation tokens are stored as SHA-256 hashes in MySQL; raw tokens are transmitted only via email.

### Future Enterprise Roadmap:
1. **Granular Permission Decorators**: Expand binary `isAdmin` check to permission-based decorators (`@RequirePermissions(...)`) backed by `RolePermission` tables.
2. **Global DTO Validation Pipe**: Bind `new ValidationPipe({ whitelist: true })` in `backend/src/main.ts`.

