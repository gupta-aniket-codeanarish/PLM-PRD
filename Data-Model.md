# Data Model & Prisma Database Schema — Isler PLM
**Version:** 2.0 · Updated September 2026 · **Parent:** `PRODUCT-REQUIREMENTS-DOCUMENT.md` §10  
**Source of Truth:** MySQL 8.x (`plm_db`) managed via **Prisma ORM** (`backend/prisma/schema.prisma` and `DATABASE_SCHEMA.md`).

> [!NOTE]
> **Status:** **ACTIVE / VERIFIED AGAINST PRODUCTION SCHEMA**. Replaces the preliminary reverse-engineered UI guesses with the complete technical reference of the MySQL `plm_db` database models, foreign keys, enums, indexes, and all 44 relationships managed via Prisma ORM.

---

## 1. Database Architecture & Standards

- **Database Engine:** MySQL 8.x (`plm_db`)
- **ORM:** Prisma Client v6.x
- **Primary Key Strategy:** UUID v4 strings (`@id @default(uuid())`) across all domain models
- **Audit Columns:** Every model implements `createdAt DATETIME(3) DEFAULT NOW(3)`, `updatedAt DATETIME(3) ON UPDATE NOW(3)`, and optional `deletedAt DATETIME(3) NULL` for soft deletes.
- **External Systems of Record:**
  - **OpenProject:** Backing engine for project execution, work packages, phases, tasks, risks, and meetings.
  - **Nextcloud:** Backing engine for CAD files, DMS documents, attachments, and binary assets.

---

## 2. Complete Entity Relationship Architecture

```mermaid
erDiagram
    %% Identity & Organization
    Organization ||--o{ Workspace : "has"
    Organization ||--o{ Department : "has"
    Organization ||--o{ User : "employs"
    Department ||--o{ User : "assigns"
    Designation ||--o{ User : "job_title"
    User ||--o{ UserRole : "has"
    Role ||--o{ UserRole : "assigned_to"
    Role ||--o{ RolePermission : "grants"
    Permission ||--o{ RolePermission : "defines"

    %% Project & Schedule Domain
    Workspace ||--o{ Project : "scopes"
    Project ||--o{ ProjectMember : "staffs"
    Project ||--o{ ProjectDocument : "attaches"
    Project ||--o{ ProjectPhase : "contains"
    Project ||--o{ ApprovalRequest : "routes"
    ProjectPhase ||--o{ ProjectTask : "breaks_down"
    ProjectTask ||--o{ ProjectSubTask : "sub_tasks"

    %% Templates & Grade Configuration
    DevelopmentGrade ||--o{ GradeActivity : "links"
    StageTemplate ||--o{ ActivityTemplate : "stages"
    ActivityTemplate ||--o{ GradeActivity : "configures"
    ActivityTemplate ||--o{ ActivitySubTaskTemplate : "sub_activities"

    %% BOM & Sourcing Domain
    Component ||--o{ BOMLine : "referenced_in"
    BOMRevision ||--o{ BOMLine : "lines"
    Supplier ||--o{ ComponentSupplier : "supplies"
    Component ||--o{ ComponentSupplier : "sourced_from"

    %% Engineering Change Domain
    ECR ||--o{ ECO : "converts_to"
    ECR ||--o{ ApprovalRequest : "evaluates"

    %% Quality Assurance Domain
    QualityPlan ||--o{ QualityInspection : "governs"
    QualityInspection ||--o{ Nonconformance : "flags"

    %% Integrations
    Project ||--o{ OpenProjectResourceLink : "syncs"
    ProjectDocument ||--o{ NextcloudResourceLink : "stores"
```

---

## 3. Entity Domain Breakdown (12 Core Domains)

### 3.1 Identity & Organization Domain
1. **`Organization`**: Tenant root profile (`id`, `name`, `code`, `logoUrl`, `settings`).
2. **`Workspace`**: Operational boundary scoping projects and teams (`id`, `organizationId`, `name`).
3. **`Department`**: Organizational department (`id`, `organizationId`, `name`, `code`, `parentId`).
4. **`Designation`**: Professional job titles (`id`, `title`, `code`, `departmentId`).
5. **`User`**: System account (`id`, `employeeId`, `email`, `passwordHash`, `firstName`, `lastName`, `departmentId`, `designationId`, `status`).
6. **`Role`**: Platform authorization roles (`Admin`, `CXO`, `Project Manager`, `Project Lead`, `Engineer`).
7. **`Permission`**: Granular capability tokens (`module`, `action`).
8. **`UserRole` & `RolePermission`**: Normalized join tables for RBAC assignment.

### 3.2 Product Catalog & Specifications Domain
1. **`ProductCategory`**: High-level classification (`id`, `name`, `code`, `brandId`).
2. **`ProductSubCategory`**: Subordinate classification (`id`, `name`, `categoryId`).
3. **`Brand`**: Brand ownership record (`id`, `name`, `code`).
4. **`DevelopmentGrade`**: Standard development tiers (`Grade 1` through `Grade 5`).
5. **`ProductFamily` & `ProductVariant`**: Product portfolio groupings and variant options.
6. **`Product`**: Core PLM product entity (`id`, `name`, `sku`, `categoryId`, `familyId`, `brandId`, `status`).
7. **`ProductVersion`**: Product lifecycle version baseline (`versionNumber`, `lifecyclePhase`).
8. **`ProductSpecification`**: Key-value technical parameters linked to a specification template.

### 3.3 Project Management & OpenProject Sync Domain
1. **`Project`**: Core project execution header:
   - Primary key: `id` (UUID).
   - Display sequence: `code` (`PRJ-00001`).
   - Foreign keys: `workspaceId`, `categoryId`, `subCategoryId`, `brandId`, `gradeId`, `ownerId`.
   - Attributes: `name`, `description`, `status` (`ProjectStatus`), `startDate`, `targetDate`, `budget`.
   - OpenProject sync fields: `openProjectId`, `openProjectIdentifier`.
2. **`ProjectMember`**: Project team roster join table (`projectId`, `userId`, `roleId`, `openProjectMembershipId`).
3. **`ProjectPhase`**: High-level project stage synchronized from OpenProject (`name`, `order`, `startDate`, `endDate`).
4. **`ProjectTask`**: Work package task mapped to OpenProject (`title`, `openProjectWorkPackageId`, `status`, `assignedToId`).
5. **`ProjectSubTask`**: Sub-activity execution unit (`title`, `isMandatory`, `completed`).
6. **`ProjectDocument`**: Nextcloud DMS document binding (`name`, `fileUrl`, `nextcloudPath`, `version`).

### 3.4 Templates & Grade-Based Schedule Configuration
1. **`StageTemplate`**: Master stage template (`Proposal Stage`, `Sample PO Stage`, `N1 Stage`, etc.).
2. **`ActivityTemplate`**: Standard activity definition under a stage (`code` e.g. `MT-001`, `name`, `durationDays`, `ownerRoleId`, `isMandatory`).
3. **`ActivitySubTaskTemplate`**: Sub-activity checklist item under an activity (`name`, `isMandatory`).
4. **`GradeActivity`**: Matrix join table determining which activities are active for each `DevelopmentGrade` (`gradeId`, `activityTemplateId`, `customDurationDays`).

### 3.5 Bill of Materials (BOM) & Components Domain
1. **`Component`**: Catalog part (`id`, `partNumber`, `name`, `description`, `category`, `uom`, `cost`).
2. **`BOMRevision`**: BOM version container (`id`, `productId`, `revision` e.g. `Rev A`, `status` e.g. `DRAFT`/`RELEASED`/`OBSOLETE`, `releasedAt`).
3. **`BOMLine`**: Individual line item in a BOM revision (`bomRevisionId`, `componentId`, `quantity`, `referenceDesignator`, `findNumber`).
4. **`Supplier`**: Registered component vendor (`name`, `code`, `status`, `rating`, `contactEmail`).
5. **`ComponentSupplier`**: Approved vendor list (AVL) sourcing link (`componentId`, `supplierId`, `supplierPartNumber`, `leadTimeDays`, `unitPrice`, `isPreferred`).

### 3.6 Engineering Changes & Approvals Domain
1. **`ECR`**: Engineering Change Request (`id`, `code` `ECR-xxxxx`, `title`, `reason`, `status`, `requestedById`).
2. **`ECO`**: Engineering Change Order (`id`, `code` `ECO-xxxxx`, `ecrId`, `status`, `implementationChecklist`).
3. **`ApprovalRequest`**: Multi-level approval container (`id`, `subjectType` `PROJECT|ACTIVITY|REVISION`, `subjectId`, `status`, `currentLevel`).
4. **`ApprovalDecision`**: Signoff row per approver (`requestId`, `levelNo`, `approverId`, `decision` `PENDING|APPROVED|REJECTED`, `comment`, `decidedAt`).

### 3.7 Quality Assurance Domain
1. **`QualityPlan`**: QA inspection protocol (`id`, `productId`, `revision`, `inspectionType`, `criteria`).
2. **`QualityInspection`**: Inspection execution record (`planId`, `inspectorId`, `sampleSize`, `defectsFound`, `result` `PASS|FAIL`).
3. **`Nonconformance`**: Formal NCR raised upon inspection failure (`id`, `inspectionId`, `defectDescription`, `disposition`).

### 3.8 Schedule Revision Management Domain
*(Per `ACTIVITY_REVISION_MANAGEMENT_SPECIFICATION.md`)*
1. **`ScheduleRevision`**: Container for project schedule baseline snapshot (`projectId`, `revisionNumber`, `status`, `snapshotData`).
2. **`ActivityRevision`**: Tracked change history for individual activity parameters (`activityId`, `revisionId`, `previousState`, `newState`).

### 3.9 Integration, Notification & Audit Domain
1. **`Notification`**: User notification (`userId`, `title`, `message`, `type`, `read`, `linkUrl`).
2. **`OpenProjectResourceLink`**: Mapping table between local UUIDs and OpenProject resource URIs.
3. **`NextcloudResourceLink`**: Mapping table between document IDs, Nextcloud file IDs, and WebDAV URIs.
4. **`AuditEvent`**: Append-only tamper-evident audit record (`id`, `actorId`, `action`, `entityType`, `entityId`, `beforeState`, `afterState`, `ipAddress`).

---

## 4. Primary Enumerations

| Enum Name | Defined Database Values |
|---|---|
| `ProjectStatus` | `DRAFT`, `UNDER_APPROVAL`, `ON_TRACK`, `DELAY`, `ON_HOLD`, `COMPLETED`, `DROPPED` |
| `BOMStatus` | `DRAFT`, `RELEASED`, `OBSOLETE` |
| `ECRStatus` | `DRAFT`, `SUBMITTED`, `UNDER_REVIEW`, `APPROVED`, `REJECTED`, `CONVERTED` |
| `ECOStatus` | `PENDING`, `IN_PROGRESS`, `RELEASED`, `CANCELLED` |
| `ApprovalStatus` | `PENDING`, `APPROVED`, `REJECTED` |
| `SubjectType` | `PROJECT`, `ACTIVITY`, `REVISION`, `SUB_ACTIVITY`, `DROP` |
| `SupplierStatus` | `ACTIVE`, `BLOCKED`, `AUDIT_PENDING` |
| `InspectionResult`| `PASS`, `FAIL`, `CONDITIONAL_PASS` |
| `UserStatus` | `ACTIVE`, `INACTIVE`, `PENDING_INVITE` |

---

## 5. Sequence & Identifier Configuration

| Entity | Primary Key (Internal) | Display Identifier | Generating Engine |
|---|---|---|---|
| Project | UUID v4 | `PRJ-00001` | Sequencer service with padding |
| Employee | UUID v4 | `EMP-00001` | Sequencer service (`/users/next-employee-id`) |
| Activity | UUID v4 | `MT-001` | Template configuration code |
| Sub-activity | UUID v4 | `SP-001` | Template configuration code |
| Approval | UUID v4 | `APR-00001` | Sequencer service |
| ECR | UUID v4 | `ECR-00001` | Change control sequencer |
| ECO | UUID v4 | `ECO-00001` | Change control sequencer |
