# User Flows & System Lifecycles — Isler PLM
**Version:** 2.0 · Updated September 2026 · **Parent:** `PRODUCT-REQUIREMENTS-DOCUMENT.md` §7  
**Architecture Context:** Next.js Frontend + NestJS/Prisma Backend + OpenProject Execution + Nextcloud DMS.  
**Reconciliation Reference:** [`PROJECT-AUDIT.md`](file:///f:/PLM/PROJECT-AUDIT.md) and [`ACTIVITY_REVISION_MANAGEMENT_SPECIFICATION.md`](file:///f:/PLM/ACTIVITY_REVISION_MANAGEMENT_SPECIFICATION.md).

---

## 1. Primary Flow: Customer RFQ to Executing Project

```mermaid
sequenceDiagram
    autonumber
    actor PM as Project Manager
    participant UI as Next.js Wizard
    participant API as NestJS Backend
    participant OP as OpenProject Engine
    participant NC as Nextcloud DMS
    participant DB as MySQL (Prisma)

    PM->>UI: 1. Enter Project Header Details (Name, Customer, Grade)
    UI->>NC: Upload Customer RFQ document
    NC-->>UI: Store document & return path
    UI->>API: POST /projects (Save header + RFQ)
    API->>DB: Persist Project record (PRJ-xxxxx)

    PM->>UI: 2. Assemble Team Members
    UI->>API: POST /projects/:id/team
    API->>OP: Synchronize team members & resolve role hrefs
    API->>DB: Persist ProjectMember records

    PM->>UI: 3. Select Development Grade (e.g. Grade 3)
    UI->>API: POST /projects/:id/schedule/generate
    API->>DB: Query StageTemplate, ActivityTemplate & GradeActivity
    API->>OP: Provision Work Packages (Phases, Tasks, Dates)
    API->>DB: Persist schedule task records

    PM->>UI: 4. Review Timeline & Gantt
    UI->>OP: GET /openproject/work-packages (Render Gantt)

    PM->>UI: 5. Configure Approvers & Submit
    UI->>API: POST /projects/:id/approvals
    API->>DB: Create ApprovalRequest (Status: UNDER_APPROVAL)
    API-->>PM: Show submission confirmation toast
```

---

## 2. Project State Machine

```mermaid
stateDiagram-v2
    [*] --> DRAFT: Project initialized in Wizard
    DRAFT --> UNDER_REGISTRATION: Step 1 submitted
    UNDER_REGISTRATION --> UNDER_APPROVAL: Submitted for multi-level approval
    UNDER_APPROVAL --> ON_TRACK: All approval levels approved
    UNDER_APPROVAL --> UNDER_REGISTRATION: Any level rejects (Requires PM correction)
    
    ON_TRACK --> DELAY: Slippage exceeds threshold setting
    DELAY --> ON_TRACK: Schedule adjusted / revision approved
    ON_TRACK --> ON_HOLD: Project put on hold
    ON_HOLD --> ON_TRACK: Project resumed
    
    ON_TRACK --> DROPPED: Drop requested & approved by Admin
    ON_TRACK --> COMPLETED: All mandatory activities complete
    COMPLETED --> [*]
```

---

## 3. Bill of Materials (BOM) Lifecycle & Compare Flow

```
1. Create Revision Header (DRAFT)
   └─> Add Component Lines (Part Number, Quantity, UOM, Find No.)
         └─> Assign Sourced Suppliers (Lead Time, Unit Cost)
               └─> Submit for Signoff
                     ├─> Transition Status to RELEASED (Baseline locked)
                     └─> Subsequent Changes Require "New Revision" (Rev 2)
                           └─> Visual Diff Engine (/bom/compare)
                                 ├─ Added Lines (Green)
                                 ├─ Removed Lines (Red)
                                 └─ Modified Quantities / Sourcing (Yellow)
```

---

## 4. Engineering Change Control (ECR $\rightarrow$ ECO) Flow

```mermaid
flowchart TD
    A[Engineer identifies change need] --> B[Create ECR: Title, Reason, Justification]
    B --> C[Submit ECR for Engineering Review]
    C --> D{Review Board Decision}
    D -- Rejected --> E[ECR Status: REJECTED with comments]
    D -- Approved --> F[ECR Status: APPROVED]
    F --> G[Click 'Convert to ECO']
    G --> H[System auto-generates linked ECO in PENDING status]
    H --> I[Assign Implementation Checklist: Tooling, Drawings, ERP, QA]
    I --> J[Checklist items completed and verified]
    J --> K[Click 'Complete ECO']
    K --> L[ECO Status: RELEASED; changes live in production]
```

---

## 5. Schedule & Activity Revision Management Flow
*(Per `ACTIVITY_REVISION_MANAGEMENT_SPECIFICATION.md`)*

1. **Trigger Revision:** Project Manager requests schedule revision on an active project (`POST /projects/:projectId/schedule-revisions`).
2. **Snapshot Creation:** System freezes current schedule state into a baseline snapshot (`ScheduleRevision`).
3. **Draft Adjustments:** Project Manager modifies dates, durations, or dependencies in preview mode (`/schedule-preview`).
4. **Change Inspection:** Field-by-field diff engine compares proposed schedule with current baseline (`/schedule-revisions/compare`).
5. **Approval Routing:** Multi-level approvers review changes and vote (`/revision-approvals/:approvalId/decide`).
6. **Baseline Promotion:** Upon final level approval, the new schedule is committed to live OpenProject work packages and becomes the active baseline.

---

## 6. OpenProject Team Synchronization Flow

1. **Member Addition:**
   - PM assigns user with a project role (`Thermal/CFD Engineer`, `Lead`, `PM`).
   - Backend calls OpenProject API v3: `resolveMemberRoleHref` resolves the OpenProject role.
   - User is provisioned as an OpenProject project member.
2. **Member Removal:**
   - PM removes team member from the roster.
   - Backend triggers `removeProjectMembership()` in `openproject.service.ts`.
   - OpenProject removes project membership, maintaining clean synchronization.

---

## 7. Admin Governance Interventions Flow

All administrative interventions adhere to a standardized 5-step pattern:
```
1. Admin opens Project Oversight Table (/admin)
2. Selects action menu (Change PM, Replace Team Member, Reopen Activity, Restore Activity)
3. Fills modal with new assignee/date + MANDATORY justification reason
4. Confirms action in confirmation prompt
5. Backend updates DB, records AuditEvent, and annotates row with "Replaced By Admin"
```
