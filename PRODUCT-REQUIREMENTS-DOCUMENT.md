# PRODUCT REQUIREMENTS DOCUMENT
## Isler — New Product Development (NPD) Project Management Platform

| Field | Value |
|---|---|
| **Product Name** | Isler (tenant branding in design: "Corellian Enterprise") |
| **Version** | 1.0 |
| **Status** | Draft — reverse-engineered from Figma |
| **Date** | 20 August 2026 |
| **Author** | Product / BA team (AI-assisted Figma audit) |
| **Source of Truth (UI)** | Figma — `kyQ5AtepSoHff7XcHOHPYZ` — file "Isler" |
| **PM System** | OpenProject |
| **Documentation System** | Nextcloud |
| **Scope of this document** | Everything derivable from the Figma design + explicitly flagged gaps |

### Revision History

| Version | Date | Change | Author |
|---|---|---|---|
| 0.1 | 20 Aug 2026 | Initial Figma audit, screen inventory | BA |
| 1.0 | 20 Aug 2026 | Full PRD, OpenProject backlog, QA plan, traceability | BA |

### Legend — Confidence Markers

| Marker | Meaning |
|---|---|
| `FIGMA CONFIRMED` | Directly visible in the Figma design |
| `INFERRED` | Logically implied by the design but not drawn |
| `RECOMMENDED` | Not in Figma; required for a production system |
| `TBD` | Cannot be determined from Figma; needs client decision |
| `ASSUMPTION` | A reasonable working assumption, must be validated |

### Figma Coverage Statement

Both pages of the file were inspected programmatically via the Figma MCP (structure + text extraction), not just the initially-selected frame.

| Figma Page | Sections | Screen-level frames inspected |
|---|---|---|
| `Product manager` (0:1) | Isler → Creating a project, Task View and Sub Tasks, Dashboard / Project / Todo list, Approve flow, Login Page, Revision Flow, Project Schedule Pages | 70 large frames + ~90 modal/component frames |
| `Admin` (1:2) | Admin → Admin User Management, Roles and permissions, System Settings, Master data, Project Configuration, Admin Projects, Admin Ticket, Components | 101 large frames + ~70 modal/component frames |

**Not inspectable / not present in Figma:**
- No tablet or mobile artboards exist. Every screen frame is 1440×720 or 1444×720/900 (desktop only).
- No prototype interaction wiring was read (flows below are reconstructed from screen adjacency, naming and content).
- No design-token variable collections were queried; colour/spacing tokens are not documented here.
- No "Reports" screens exist despite a `Reports` nav item on the Product-Manager navigation.

---

# 1. Executive Summary

Isler is a **web-based, role-driven New Product Development (NPD) project-management platform for a manufacturing organisation**. It takes a customer RFQ and drives it through a governed, template-driven lifecycle: project creation → team assembly → schedule generation → multi-level approval → stage-by-stage execution of activities and sub-activities → self/final evaluation at stage gates → revision control → completion.

Its distinguishing characteristic versus a generic task tracker is that **almost nothing is free-form**. An Admin defines *templates* — which project fields exist, which team roles are required, how many approval levels there are, and a full Stage → Activity → Sub-Activity work-breakdown library keyed to a product **Development Grade (Grade 1–5)**. When a Project Manager creates a project and picks a grade, the system materialises the correct schedule automatically. Master data (Brand → Product Category → Product Sub-Category → Model) is likewise centrally governed and bulk-importable.

The design comprises **two distinct application surfaces sharing one design system**:

1. **Operational app** (nav: Corellian / My Work / Projects / Reports / System Settings) — used by Project Managers, Project Leads and Engineers to create and execute projects.
2. **Admin console** (nav: Dashboard / Projects / Tickets / User Management / Roles & Permissions / Master Data / Project Configuration / System Settings) — used by Admin/CXO for configuration, governance interventions (change PM, replace approver, reopen activity, restore activity) and a support ticket desk.

**Design maturity is high for happy paths and unusually strong on governance/exception flows** (replace approver, reopen a completed activity, restore a deleted activity, revision-with-approval, escalation). It is **weak on system states** — there are no loading, empty, offline, permission-denied or 404 screens anywhere in the file, and no responsive variants at all.

**Headline recommendation:** the product is ready for backend design and for frontend build of ~70% of screens. Before sprint 1, the client must resolve the grade→activity mapping rules, the exact approval state machine, and the Reports module scope, all of which are load-bearing and currently undefined.

---

# 2. Product Overview

## 2.1 What the product is

`FIGMA CONFIRMED` A multi-tenant-styled (single organisation profile configurable in General Settings), desktop web application for managing new-product development projects from customer RFQ through to mass production handover.

The stage vocabulary visible throughout the schedule screens confirms the industrial domain:

| Stage (from Schedule Template + project schedules) |
|---|
| Proposal Stage |
| Sample PO Stage |
| N1 Stage |
| Mass PI Release to Customer Stage |
| Mass PO Release to Suppliers Stage |
| PD-PS Handover Stage |

Representative activities inside these stages: *Project Plan, Product Specification Sheet, CFT Feasibility Review, Supplier Proposal, Supplier Onboarding, SKD BOM Alignment, Product Benchmarking, Standard DVP Update, Pricing Submission, Freight & Cost Review, Budget Approval, Stage Final Evaluation*, and in the timeline view *Complete PFMEA & Control Plan, Prepare Artworks & Drawings, Complete Long-term DVP Testing, Prepare BIS Test Samples, Conduct Pilot Production (N10), Complete Material Receipt & GRN, Release Manufacturing Order (N1)*.

## 2.2 Problem being solved

`INFERRED` from the design's structure:

1. **Process inconsistency** — NPD projects were run ad-hoc; templates enforce a repeatable WBS per product grade.
2. **Approval opacity** — multi-level approvals with named approvers, comments, timestamps and full approval history replace email chains.
3. **Schedule drift invisibility** — Schedule + Timeline views with `To do / Progress / Completed / Delay` status colouring and a configurable delay threshold surface slippage.
4. **Change control** — schedule changes cannot be made silently; they require a Revision Request that itself goes through approval.
5. **Master-data sprawl** — Brand/Category/Sub-Category/Model are governed centrally with bulk import + row-level validation.
6. **Accountability gaps** — every activity and sub-activity has an owner role, a responsible person, mandatory-document requirements, and self/final evaluation scoring.

## 2.3 Core domain model (plain English)

```
Organisation
 └── Users (roles: Admin, CXO, Project Manager, Project Lead, Engineer)
 └── Master Data: Brand → Product Category → Product Sub-Category → Model
 └── Templates (Project Configuration)
      ├── Project Detail Template  (custom fields)
      ├── Team Template            (required roles, min/max members)
      ├── Approval Template        (levels, roles allowed, required approvers)
      └── Schedule Template        (Stage → Activity → Sub-Activity, per Grade)
 └── Projects
      ├── Details (RFQ doc, brand/category/model, grade, priority, dates)
      ├── Team (members, role, department, part/full time)
      ├── Schedule (Stages → Activities → Sub-Activities, dates, owners)
      ├── Timeline (weekly Gantt-style view)
      ├── Approvals (levels → approvers → decisions)
      ├── Revisions (schedule revision requests + their approvals)
      ├── Files, Recent Logs / Activity feed
      └── Tickets (support issues raised against the project)
```

## 2.4 Key product behaviours (all `FIGMA CONFIRMED` unless noted)

- Project creation is a **5-step wizard**: Details → Teams → Schedule → Timeline → Approval, with Previous/Next and a final "Submit for Approval".
- The **Development Grade** field on project details drives which template activities apply (Schedule Template rows carry `Grade 1..Grade 5` checkboxes and an "All Grades" option).
- Activities carry a **Previous Activity** dependency and a **Duration (Days)**; target dates appear computed. `INFERRED`
- Sub-activities can be **Mandatory** and can require a **Reference Document**.
- Activities support **Self Evaluation** and **Final Evaluation** with a numeric **Score** (example: 80) and per-work-item comments.
- Approvals are **level-based** (Level 1, Level 2, … up to Level 4 seen) with per-level "Required Approvers" counts and role restrictions.
- Approvers can **Approve** or **Reject** with a comment; decisions are timestamped and retained in **Approval History**.
- Schedule edits post-approval require a **Revision Request** which is itself approved; revisions are versioned (`Rev 1`, `Rev 2`, `Rev 1.1` …).
- Admin can **Change Project Manager**, **Replace Team Member**, **Replace Approver**, **Reopen Activity**, **Restore Activity** — each with a mandatory reason and a confirmation dialog; the affected row is then annotated "Replaced By Admin".
- A **Ticket desk** exists with statuses Open / In Progress / Escalated / Resolved, attachments, threaded comments and an event timeline.

---

# 3. User Roles

## 3.1 Roles confirmed by the design

`FIGMA CONFIRMED` — the Roles & Permissions screen lists exactly five roles with descriptions and user counts.

| Role | Description (verbatim from design) | Users | Primary surface |
|---|---|---|---|
| **Admin** | Full Platform access and configuration | 5 | Admin console |
| **CXO** | Business oversight and reporting | 6 | Admin console (read-heavy) |
| **Project Manager** | Manage projects and approvals | 18 | Operational app |
| **Project Lead** | Manage team execution | 42 | Operational app |
| **Engineer** | Execute assigned work | 60 | Operational app |

Screen header states "5 of 5 roles", confirming the role list is closed/seeded rather than user-created. Whether Admin can create a *new* role is `TBD` — the Roles screen shows a search box and role cards but no visible "Add Role" button.

## 3.2 Contextual (per-project) roles

`FIGMA CONFIRMED` Separate from platform roles, projects assign **team roles** drawn from the Team Template, e.g. *Project Manager, Software Engineer, Product Manager, UX Designer, Data Scientist, Marketing Specialist, DevOps Engineer, Quality Assurance Tester, Business Analyst, Systems Architect*, and domain roles *IQC Incharge, LQC Incharge, OQC Incharge, Quality Engineer, Reliability Engineer, Performance Engineer*. Members also carry a **Department** and a **Part/Full Time** flag.

`ASSUMPTION` Platform role governs *what screens you can reach*; team role governs *which activities you own inside a project*. This two-tier model must be confirmed.

## 3.3 Personas

| Persona | Goal | Pain the product removes |
|---|---|---|
| **Priya — Project Manager** | Launch an RFQ into a governed project in under an hour | Manual schedule building; chasing approvals |
| **Arun — Project Lead** | Keep his stage's activities on schedule | No visibility of who owes what by when |
| **Meera — Engineer** | Complete her sub-activities and upload evidence | Unclear document requirements; rework |
| **Kavya — Admin** | Keep templates, master data and users correct | Ad-hoc process drift; stuck approvals |
| **Rajan — CXO** | See portfolio health and market/launch KPIs | No single dashboard |

---

# 4. Module List

| # | Module | Surface | Figma section |
|---|---|---|---|
| M01 | Authentication & Account Recovery | Both | Login Page |
| M02 | Dashboard & Home | Both | Dashboard / Project / Todo list |
| M03 | My Work / To-Do | Operational | Dashboard / Project / Todo list |
| M04 | Project Creation Wizard | Operational | Creating a project |
| M05 | Project Portfolio (list) | Both | Dashboard/Todo list; Admin Projects |
| M06 | Project Workspace (tabbed detail) | Both | Project Schedule Pages; Admin Projects |
| M07 | Schedule & Timeline | Both | Project Schedule Pages |
| M08 | Activities & Sub-Activities | Operational | Task View and Sub Tasks |
| M09 | Evaluation & Scoring | Operational | Task View and Sub Tasks |
| M10 | Approvals Engine | Both | Approve flow; Task View |
| M11 | Revision Control | Both | Revision Flow |
| M12 | Files & Documents | Both | Project Schedule Pages |
| M13 | Activity Log / Audit Feed | Both | Project Schedule Pages |
| M14 | Notifications | Both | header bell + Notification Settings |
| M15 | Support Tickets | Admin + Operational | Admin Ticket |
| M16 | User Management | Admin | Admin User Management |
| M17 | Roles & Permissions | Admin | Roles and permissions |
| M18 | Master Data | Admin | Master data |
| M19 | Project Configuration (Templates) | Admin | Project Configuration |
| M20 | System Settings | Admin | System Settings |
| M21 | Admin Governance Interventions | Admin | Admin Projects |
| M22 | Reports | Operational | **No screens — `TBD`** |
| M23 | Global Search | Both | header search — **behaviour `TBD`** |

---

# 5. Complete Screen Inventory

> Every screen has a unique `SCR-` ID. Node IDs are Figma node identifiers in file `kyQ5AtepSoHff7XcHOHPYZ`. Visually-similar frames representing different *states* are listed separately, as instructed.

## 5.1 M01 — Authentication (Figma page: Product manager → Login Page)

| ID | Screen | Node | Purpose | Role | Entry Point | Main Actions | Next | UI State |
|---|---|---|---|---|---|---|---|---|
| SCR-001 | Login — default | 13:212586 | Authenticate | Anonymous | App root | Enter email/username, password, Remember Password, Sign in, Forgot password, Register | Dashboard | Default |
| SCR-002 | Login — focused/typing | 13:212780 | — | Anonymous | SCR-001 | — | — | Focus |
| SCR-003 | Login — validation error | 13:212977 | Show field errors | Anonymous | SCR-001 submit | Correct + resubmit | SCR-001 | Error |
| SCR-004 | Login — password masked/filled | 13:214954 | — | Anonymous | SCR-001 | Sign in | Dashboard | Filled |
| SCR-005 | Login — alt state | 13:213171 | — | Anonymous | — | — | — | Variant |
| SCR-006 | Forgot Password — empty | 13:213366 | Request reset code | Anonymous | SCR-001 "Forgot password?" | Enter email, Send Code, Go back to Sign In | SCR-008 | Empty |
| SCR-007 | Forgot Password — filled | 13:213565 | — | Anonymous | SCR-006 | Send Code | SCR-008 | Filled |
| SCR-008 | Verify Email — OTP empty | 13:213764 | Enter 6-digit code | Anonymous | SCR-006 | Enter code, Verify Code, Resend Code | SCR-010 | Empty |
| SCR-009 | Verify Email — OTP partial | 13:213976 | — | Anonymous | SCR-008 | — | — | Partial |
| SCR-010 | Create New Password — empty | 13:214188 | Set new password | Anonymous | SCR-008 | New password, Confirm password, Reset Password | SCR-013 | Empty |
| SCR-011 | Create New Password — rules shown | 13:214384 | Live password-policy feedback | Anonymous | SCR-010 typing | — | — | Validation |
| SCR-012 | Create New Password — filled | 13:214586 | — | Anonymous | SCR-010 | Reset Password | SCR-013 | Filled |
| SCR-013 | Password Reset Successful | 13:214788 | Confirm reset | Anonymous | SCR-010 | Back to Login | SCR-001 | Success |

**Absent from Figma:** registration screen (despite "Register here!" link), account-locked, session-expired, SSO. `TBD`

## 5.2 M04 — Project Creation Wizard (Figma section: Creating a project)

| ID | Screen | Node | Purpose | Role | Entry Point | Main Actions | Next | UI State |
|---|---|---|---|---|---|---|---|---|
| SCR-020 | Create Project — Step 1 Details | 12:15872 | Capture project header data + RFQ | PM | Projects → Create New Project | Fill fields, upload RFQ, Next, Cancel | SCR-024 | Empty |
| SCR-021 | RFQ Upload — dropzone | 12:19000 | Upload RFQ | PM | SCR-020 | Browse Files / drag-drop, Download Import Template | — | Empty |
| SCR-022 | RFQ Upload — success | 12:19000 (variant) | Confirm upload | PM | SCR-021 | Replace document | — | Success |
| SCR-023 | Priority dropdown | 12:18883 / 12:18887 | Select priority | PM | SCR-020 | Choose High/Medium/Low | — | Open |
| SCR-024 | Create Project — Step 2 Teams (empty) | 12:16188 | Assemble team | PM | SCR-020 Next | Add Team Member, Previous, Next | SCR-028 | Empty |
| SCR-025 | Teams — member picker open | 12:16284 | Pick person per role | PM | SCR-024 | Select member | — | Dropdown open |
| SCR-026 | Teams — rows selected / removable | 12:59405 | Bulk remove members | PM | SCR-024 | Select rows, Remove | — | Selection |
| SCR-027 | Member search modal | 12:18916 / 12:19135 / 12:19222 / 12:19341 | Search people | PM | SCR-024 | Search, pick | — | Search |
| SCR-028 | Create Project — Step 3 Schedule | 12:16380 | Review generated schedule | PM | SCR-024 Next | Expand stages, edit dates/owner/duration | SCR-032 | Default |
| SCR-029 | Schedule — 2 activities selected | 12:16517 | Bulk remove activities | PM | SCR-028 | Remove | — | Selection |
| SCR-030 | Schedule table (expanded) | 12:19480 / 12:151399 | Full WBS with dates | PM | SCR-028 | — | — | Expanded |
| SCR-031 | Delete Activity confirmation | 12:19462 / 12:28031 | Confirm destructive delete | PM | SCR-029 | Confirm / Cancel | SCR-028 | Confirm |
| SCR-032 | Create Project — Step 4 Timeline | 12:16649 | Weekly Gantt review | PM | SCR-028 Next | Add New Category, scroll weeks | SCR-034 | Default |
| SCR-033 | Approval template (creation) | 12:165326 | Level scaffold | PM | — | — | — | Variants |
| SCR-034 | Create Project — Step 5 Approval (empty) | 12:18765 | Add approvers per level | PM | SCR-032 Next | Add Team Member, Submit for Approval | SCR-037 | Empty |
| SCR-035 | Approval — populated levels | 12:18168 | Level 1 / Level 2 approvers | PM | SCR-034 | Edit comments | — | Filled |
| SCR-036 | Approval — rows selected | 12:24471 | Remove approver | PM | SCR-035 | Remove | SCR-038 | Selection |
| SCR-037 | Submit For Approval confirmation | 12:18873 | Confirm submission | PM | SCR-035 | Confirm / Cancel | SCR-040 | Confirm |
| SCR-038 | Remove Approver confirmation | 12:24461 / 12:24589 | Confirm | PM | SCR-036 | Confirm / Cancel | — | Confirm |
| SCR-039 | Remove Team Member confirmation | 12:24579 | Confirm | PM | SCR-026 | Confirm / Cancel | — | Confirm |
| SCR-040 | Project List — submitted toast | 12:23740 | Confirm submission | PM | SCR-037 | — | SCR-050 | Success toast |

## 5.3 M02/M03/M05 — Dashboard, To-Do, Portfolio

| ID | Screen | Node | Purpose | Role | Entry Point | Main Actions | Next | UI State |
|---|---|---|---|---|---|---|---|---|
| SCR-050 | PM Dashboard | 12:37117 | Portfolio + market KPIs | PM/CXO | Login | Drill into widgets | SCR-060 | Default |
| SCR-051 | Dashboard widget — Financial Performance | 12:38432 | KPI card | PM | SCR-050 | — | — | Default |
| SCR-052 | Dashboard widget — Revision Performance | 12:38452 | KPI card | PM | SCR-050 | — | — | Default |
| SCR-053 | My To-Do List (widget) | 12:39027 / 135:64644 / 151:65366 | Personal queue | All | SCR-050 | Open item | SCR-090 | Default |
| SCR-054 | Need Your Attention (widget) | 173:68164 / 173:68552 / 173:68894 | Items awaiting the user | All | SCR-050 | Open item | — | Default / short |
| SCR-055 | To-Do List (full page) | 12:38480 | All due tasks + approvals | All | Nav → My Work | Open task, Approve/Reject | SCR-090 | Default |
| SCR-056 | Approval Accept & Reject | 12:43364 | Decide on an approval | Approver | SCR-055 | Accept / Reject | SCR-057 | Default |
| SCR-057 | Approve confirmation | 12:44143 / 12:44491 | Confirm approval + comment | Approver | SCR-056 | Confirm | — | Confirm |
| SCR-058 | Reject confirmation | 12:44417 / 12:44503 | Confirm rejection + reason | Approver | SCR-056 | Confirm | — | Confirm |
| SCR-059 | Searching state | 12:44293 | In-flight search | All | — | — | — | Loading (partial) |
| SCR-060 | Project List | 12:40077 | Portfolio table | PM | Nav → Projects | Search, filter, sort, paginate, row actions | SCR-070 | Default |
| SCR-061 | Project List — row action menu | 12:43230 / 12:43234 | Row actions | PM | SCR-060 | Open / Drop | — | Menu |
| SCR-062 | Drop Project modal | 12:41112 | Request project cancellation | PM | SCR-061 | Enter reason, Submit Request | SCR-063 | Confirm |
| SCR-063 | Project List — dropped/completed | 12:42180 | Post-drop statuses | PM | SCR-062 | — | — | Updated |
| SCR-064 | Status filter | 12:43238 / 12:43244 | Filter by status | PM | SCR-060 | — | — | Menu |
| SCR-065 | Category filter | 12:43248 / 12:43254 | Filter by category | PM | SCR-060 | — | — | Menu |
| SCR-066 | Overlay / drawer | 12:43215 | Contextual overlay | PM | SCR-060 | — | — | Overlay |
| SCR-067 | Project Overview (logs + attention) | 125:62318 | Recent logs & pending items | PM | SCR-070 | View All | — | Default |
| SCR-068 | Calendar view (to-do) | 151:65366 / 151:67586 | Date-based task view | All | SCR-055 | — | — | Default |
| SCR-069 | Nav Bar — expanded / collapsed | 12:43967, 2:88636 | Navigation | All | Global | Collapse/expand | — | 2 variants |

## 5.4 M06/M07 — Project Workspace (Figma section: Project Schedule Pages)

Tabs confirmed: **Details · Team · Schedule · Recent Logs · Files · Approval · Approval History · (Revision)**

| ID | Screen | Node | Purpose | Role | Entry Point | Main Actions | Next | UI State |
|---|---|---|---|---|---|---|---|---|
| SCR-070 | Project → Details tab | 12:125560 | View/edit header data | PM/Lead | SCR-060 row | Edit fields, open RFQ | — | Default |
| SCR-071 | Project → Team tab | 12:125723 | Team roster | PM/Lead | SCR-070 | Add Team Member | — | Default |
| SCR-072 | Project → Schedule tab | 12:125404 | Stage/activity table | All | SCR-070 | Expand, open activity, toggle list/timeline | SCR-090 | Default |
| SCR-073 | Project → Timeline tab | 12:135522 | Weekly Gantt | All | SCR-072 toggle | Scroll, Add New Category | — | Default |
| SCR-074 | Project → Recent Logs tab | 12:134953 | Audit/activity feed | All | SCR-070 | Search tasks, Upload New File | — | Default |
| SCR-075 | Project → Files tab | 12:135119 | Document register | All | SCR-070 | Download, filter | — | Default |
| SCR-076 | Project → Revision tab | 12:135339 | Revision & approval history | All | SCR-070 | Expand revision | — | Default |
| SCR-077 | Revision request — pending approval | 12:140915 | Approver view of revision | Approver | SCR-076 | Approve/Reject | — | Pending |
| SCR-078 | Revision request — rejected | 12:141287 | Outcome | All | SCR-077 | — | — | Rejected |
| SCR-079 | Schedule/List-Timeline toggle | 12:125389 / 12:125557 | Switch view | All | SCR-072 | Toggle | SCR-073 | Control |
| SCR-080 | Schedule table variants (expand/collapse) | 12:182879 | Row expansion states | All | SCR-072 | Expand/Collapse | — | 6 variants |

## 5.5 M08/M09 — Activities & Sub-Activities (Figma section: Task View and Sub Tasks)

| ID | Screen | Node | Purpose | Role | Entry Point | Main Actions | Next | UI State |
|---|---|---|---|---|---|---|---|---|
| SCR-090 | Activity detail — assigned | 12:25028 | Work an activity | Owner | SCR-072 | Mark as Completed, Attach Document, Add Comment, Add Team Member, Send For Approval, View Review Request | SCR-100 | Default |
| SCR-091 | Activity detail — reassignment | 12:24600 | Re-assign owner + closure date | PM/Lead | SCR-090 | Re-Assign, Complete Activity | — | Variant |
| SCR-092 | Activity detail — send for approval | 12:30480 | Route for approval | Owner | SCR-090 | Send For Approval | SCR-100 | Variant |
| SCR-093 | Sub-Activity panel | 12:30663 | Manage sub-activities | Owner | SCR-090 | Add/Save/Cancel, attach doc | — | Panel |
| SCR-094 | Confirm Assignment modal | 12:35803 / 12:30635 | Confirm assignee | PM/Lead | SCR-091 | Confirm / Cancel | — | Confirm |
| SCR-095 | Activity Completed modal | 12:24758 / 12:34569 / 12:34579 | Success confirmation | Owner | SCR-090 | Close | SCR-096 | Success |
| SCR-096 | Schedule — activity completed toast | 12:25356 | "Next activity has started" | Owner | SCR-095 | — | — | Success |
| SCR-097 | Not Approved Yet modal | 12:24768 | Block completion | Owner | SCR-090 | Close | — | Error/Block |
| SCR-098 | Submit For Approval modal | 12:30649 / 12:125307 | Confirm routing | Owner | SCR-092 | Confirm | — | Confirm |
| SCR-099 | Document preview | 12:24785 / 12:24778 | Preview attachment | All | SCR-090 | Open/Download | — | Preview |
| SCR-100 | Activity Approval — build list | 12:28296 | Add approvers | Owner | SCR-092 | Add Team Member, Send For Approval | SCR-102 | Default |
| SCR-101 | Activity Approval — selection | 12:28410 | Remove approvers | Owner | SCR-100 | Remove | — | Selection |
| SCR-102 | Activity Approval — submit | 12:28726 | Submit for approval | Owner | SCR-100 | Submit for Approval, Cancel | SCR-103 | Confirm |
| SCR-103 | Activity Approval — pending | 12:29342 | Awaiting decisions | All | SCR-102 | — | SCR-104 | Pending |
| SCR-104 | Activity Approval — decided | 12:29901 | Approved with comments | All | SCR-103 | — | — | Approved |
| SCR-105 | Approval — Level 1 only | 12:31742 | Single-level config | Owner | SCR-100 | Add Member | — | Variant |
| SCR-106 | Approval — Level 1 + 2 (decided) | 12:32280 | Two levels with outcomes | All | — | — | — | Variant |
| SCR-107 | Approval — Level 1 + 2 (pending) | 12:32916 | Level 2 pending | All | — | — | — | Variant |
| SCR-108 | Approval — up to Level 4 | 12:125076 | Four-level config | All | — | — | — | Variant |
| SCR-109 | Self Evaluation — empty | 12:33653 | Score work items | Owner | SCR-090 | Enter score/comments | SCR-110 | Empty |
| SCR-110 | Self Evaluation — completed | 12:34104 | Filled evaluation | Owner | SCR-109 | Complete Activity | — | Filled |
| SCR-111 | Self + Final Evaluation — pending | 12:34589 | Two-column self vs final | Approver | SCR-110 | Approve items, comment, attach | SCR-112 | Pending |
| SCR-112 | Self + Final Evaluation — approved | 12:35196 | Final decision recorded | Approver | SCR-111 | — | — | Approved |
| SCR-113 | Self Evaluation table component | 12:36345 / 12:36682 | Reusable table | — | — | — | — | Component |
| SCR-114 | Self final status chip | 12:34555 / 12:34562 | Status indicator | — | — | — | — | Component |

## 5.6 M10 — Approve Flow (approver's read-only journey)

| ID | Screen | Node | Purpose | Role | Entry Point | Main Actions | Next | UI State |
|---|---|---|---|---|---|---|---|---|
| SCR-120 | Approver → Project Details | 12:44517 | Review submitted project | Approver | To-Do / notification | Next, Cancel | SCR-121 | Read |
| SCR-121 | Approver → Teams | 12:44859 | Review team | Approver | SCR-120 | Previous/Next | SCR-122 | Read |
| SCR-122 | Approver → Schedule | 12:54110 | Review schedule | Approver | SCR-121 | Previous/Next | SCR-123 | Read |
| SCR-123 | Approver → Timeline | 12:54247 | Review timeline | Approver | SCR-122 | Previous/Next | SCR-124 | Read |
| SCR-124 | Approver → Approval decision | 12:55766 | Approve/Reject | Approver | SCR-123 | Submit for Approval / decide | SCR-057/058 | Decision |

## 5.7 M11 — Revision Flow

| ID | Screen | Node | Purpose | Role | Entry Point | Main Actions | Next | UI State |
|---|---|---|---|---|---|---|---|---|
| SCR-130 | Schedule — baseline | 12:121394 | Approved schedule | PM | SCR-072 | Request Revision | SCR-132 | Default |
| SCR-131 | Timeline — baseline | 12:121558 | — | PM | SCR-130 | — | — | Default |
| SCR-132 | "Are you sure you want revision?" | 12:125321 | Confirm intent | PM | SCR-130 | Confirm / Cancel | SCR-133 | Confirm |
| SCR-133 | Schedule — revision editing | 12:120608 | Edit dates/activities | PM | SCR-132 | Submit for Approval, Cancel | SCR-134 | Editable |
| SCR-134 | Revision — choose approvers | 12:120776 | Add approvers + justification doc | PM | SCR-133 | Add Team Member, upload | SCR-135 | Empty |
| SCR-135 | Revision — approvers populated | 12:120966 | — | PM | SCR-134 | Submit for Approval | SCR-136 | Filled |
| SCR-136 | Revision request submitted toast | 12:123275 | Confirmation | PM | SCR-135 | — | SCR-137 | Success |
| SCR-137 | Revision request — pending approval | 12:124052 | Approver view | Approver | notification | Approve/Reject | SCR-138 | Pending |
| SCR-138 | Revision request — approved | 12:124421 | Outcome | All | SCR-137 | — | SCR-139 | Approved |
| SCR-139 | Schedule — post-revision states | 12:123442 / 12:123665 / 12:123888 | Updated baseline | All | SCR-138 | — | — | Variants |
| SCR-140 | Approval Added panel | 12:124791 | Approval block added to revision | PM | SCR-134 | — | — | Default |
| SCR-141 | Submit For Approval (revision) | 12:125307 | Confirm | PM | SCR-135 | Confirm | — | Confirm |
| SCR-142 | Revision-only schedule table | 12:125335 | Diff/compare table | All | SCR-133 | — | — | Component |

## 5.8 M16 — User Management (Admin)

| ID | Screen | Node | Purpose | Role | Entry Point | Main Actions | Next | UI State |
|---|---|---|---|---|---|---|---|---|
| SCR-150 | User Management — list | 2:20678 | Manage users | Admin | Admin nav | Search, filter dept/status, paginate | SCR-153 | Default |
| SCR-151 | User list — search results | 2:21682 | Filtered results | Admin | SCR-150 | — | — | Filtered |
| SCR-152 | User list — invitation "Not Sent" | 2:22655 | Invitation tracking | Admin | SCR-150 | Send Invitation | — | Variant |
| SCR-153 | User list — bulk selection | 2:23624 | Bulk invite/remove ("45 Users Selected") | Admin | SCR-150 | Send Invitation, Remove | SCR-160 | Selection |
| SCR-154 | Add User | 2:24604 | Create a user | Admin | SCR-150 | Fill, choose login setup, Create User | SCR-158 | Empty |
| SCR-155 | Add User — credential options | 2:34414 / 2:34500 | Temporary password vs invitation link | Admin | SCR-154 | Choose | — | 3 variants |
| SCR-156 | Import Users — upload | 2:25083 | Bulk import | Admin | SCR-150 | Download template, upload, Validate User | SCR-157 | Empty |
| SCR-157 | Import Users — validation result | 2:25677 | Row-level validation | Admin | SCR-156 | Fix/Reupload, Import User | SCR-158 | Mixed valid/invalid |
| SCR-158 | User Created Successfully | 2:27195 / 2:27206 / 2:27217 / 2:30063 | Success | Admin | SCR-154 / SCR-157 | Close | SCR-150 | Success |
| SCR-159 | Toast — generic | 2:24598 | Inline feedback | Admin | any | — | — | Toast |
| SCR-160 | View / Reveal Password | 2:31863 | Reveal temporary password | Admin | SCR-150 row action | Reveal Password, Cancel | — | Modal |
| SCR-161 | Account status filter | 2:27227 / 2:29049 / 2:29055 | Active/Inactive filter | Admin | SCR-150 | — | — | Menu |
| SCR-162 | Department filter | 2:29076 / 2:29088 | Filter | Admin | SCR-150 | — | — | Menu |
| SCR-163 | User row action menu | 2:29068 | Edit/Deactivate/View password | Admin | SCR-150 | — | — | Menu |
| SCR-164 | Pending-invitation row menu | 2:29061 | Resend/Cancel invite | Admin | SCR-152 | — | — | Menu |

## 5.9 M17 — Roles & Permissions (Admin)

| ID | Screen | Node | Purpose | Role | Entry Point | Main Actions | Next | UI State |
|---|---|---|---|---|---|---|---|---|
| SCR-170 | Roles list | 2:35001 | 5 role cards + search | Admin | Admin nav | Search, open role | SCR-171 | Default |
| SCR-171 | Permissions — Admin | 2:35483 | Matrix editor | Admin | SCR-170 | Toggle View/Create/Edit/Delete/Approve, Select All, Save/Cancel | SCR-170 | Editable |
| SCR-172 | Permissions — CXO | 2:36275 | — | Admin | SCR-170 | — | — | Editable |
| SCR-173 | Permissions — Project Manager | 2:37067 | — | Admin | SCR-170 | — | — | Editable |
| SCR-174 | Permissions — Project Lead | 2:37859 | — | Admin | SCR-170 | — | — | Editable |
| SCR-175 | Permissions — Engineer | 2:38651 | — | Admin | SCR-170 | — | — | Editable |

## 5.10 M20 — System Settings (Admin)

| ID | Screen | Node | Purpose | Role | Entry Point | Main Actions | Next | UI State |
|---|---|---|---|---|---|---|---|---|
| SCR-180 | System Settings hub | 2:39997 | Settings navigation | Admin | Admin nav | Open a settings group | SCR-181..186 | Default |
| SCR-181 | General Settings | 2:40515 | Org profile + localisation | Admin | SCR-180 | Upload logo, edit fields, Save/Cancel | — | Editable |
| SCR-182 | Project Settings | 2:41650 | Lifecycle rules | Admin | SCR-180 | Toggles, thresholds, Save | — | Editable |
| SCR-183 | Task & Activity Settings | 2:42787 | Task behaviour | Admin | SCR-180 | Toggles, Save | — | Editable |
| SCR-184 | Approval Settings | 2:43938 | Approval workflow rules | Admin | SCR-180 | Levels, reminders, escalation, Save | — | Editable |
| SCR-185 | Notification Settings | 2:46373 | Channel matrix (In-App/Email/SMS) | Admin | SCR-180 | Toggle per event, Save | — | Editable |
| SCR-186 | ID & Naming Format Settings | 2:45070 | ID patterns & sequences | Admin | SCR-180 | Edit formats, Save | — | Editable |
| SCR-187 | Settings toast | 2:47119 | Save confirmation | Admin | any | — | — | Toast |

## 5.11 M18 — Master Data (Admin)

| ID | Screen | Node | Purpose | Role | Entry Point | Main Actions | Next | UI State |
|---|---|---|---|---|---|---|---|---|
| SCR-190 | Master Data hub | 20:34268 | 4 entity cards with record counts | Admin | Admin nav | Manage | SCR-191/194/197/200 | Default |
| SCR-191 | Brands list | 20:34391 | Manage brands | Admin | SCR-190 | Search, filter status, Add Brand, Import Brands | SCR-192 | Default |
| SCR-192 | Add Brand | 20:39105 | Create brand | Admin | SCR-191 | Save, Cancel | SCR-203 | Empty |
| SCR-193 | Import Brands — upload | 20:40204 | Bulk import | Admin | SCR-191 | Upload, Validate | SCR-204 | Empty |
| SCR-194 | Product Category list | 20:35176 | Manage categories | Admin | SCR-190 | Add / Import / filter | SCR-195 | Default |
| SCR-195 | Add Product Category | 20:39307 | Create category (brand-linked) | Admin | SCR-194 | Save | — | Empty |
| SCR-196 | Import Product Category | 20:40803 | Bulk import | Admin | SCR-194 | Upload, Validate | SCR-205 | Empty |
| SCR-197 | Product Sub-Category list | 20:36259 | Manage sub-categories | Admin | SCR-190 | Add / Import | SCR-198 | Default |
| SCR-198 | Add Product Sub-Category | 20:39571 | Create sub-category | Admin | SCR-197 | Save | — | Empty |
| SCR-199 | Import Product Sub-Category | 20:41407 | Bulk import | Admin | SCR-197 | Upload, Validate | SCR-206 | Empty |
| SCR-200 | Models list | 20:37346 | Manage models | Admin | SCR-190 | Add / Import | SCR-201 | Default |
| SCR-201 | Add Model | 20:39885 | Create model | Admin | SCR-200 | Save | — | Empty |
| SCR-202 | Import Models | 20:42004 | Bulk import | Admin | SCR-200 | Upload, Validate | SCR-207 | Empty |
| SCR-203 | Master-data success modals | 20:49192 / 20:49203 / 20:49214 / 20:49225 / 22:66983 / 20:49239 / 26:79001 / 20:49253 | Confirmations | Admin | any add/import | Close | — | Success |
| SCR-204 | Validate Brands | 20:42606 | Row validation ("04 of 05 valid · 1 requires attention") | Admin | SCR-193 | Fix, Import Brands | — | Mixed |
| SCR-205 | Validate Product Category | 20:44203 | "36 of 40 valid · 4 require attention" | Admin | SCR-196 | Reupload, Import | — | Mixed |
| SCR-206 | Validate Sub-Category | 20:45636 | "115 of 125 valid · 10 require attention" | Admin | SCR-199 | Reupload, Import | — | Mixed |
| SCR-207 | Validate Models | 20:47389 | "38 of 40 valid · 02 require attention" | Admin | SCR-202 | Reupload, Import | — | Mixed |

## 5.12 M19 — Project Configuration / Templates (Admin)

Tabs confirmed: **Details · Teams · Schedule · Approval**

| ID | Screen | Node | Purpose | Role | Entry Point | Main Actions | Next | UI State |
|---|---|---|---|---|---|---|---|---|
| SCR-210 | Project Detail Template — near-empty | 2:72080 | Define project fields | Admin | Admin nav | Add Field, search, filter type | SCR-213 | Near-empty |
| SCR-211 | Project Detail Template — inline add | 27:83905 | Inline row creation | Admin | SCR-210 | Type name, pick type | — | Editing |
| SCR-212 | Project Detail Template — populated | 27:87226 | Full field list | Admin | SCR-210 | Edit/Delete/Reorder | — | Default |
| SCR-213 | Add Field | 2:79031 / 2:79573 | Create custom field | Admin | SCR-210 | Name, Type, Placeholder, Default, Required, Save | — | Form |
| SCR-214 | Field data-source config | 27:83901 / 27:92750 | Master-data vs custom options | Admin | SCR-213 | Add Option | — | Variants |
| SCR-215 | Team Template — near-empty | 2:73269 | Define required roles | Admin | SCR-210 tab | Add Role | SCR-218 | Near-empty |
| SCR-216 | Team Template — inline add | 30:210081 | Inline role creation | Admin | SCR-215 | — | — | Editing |
| SCR-217 | Team Template — populated | 30:211805 | Role list | Admin | SCR-215 | Edit/Delete | — | Default |
| SCR-218 | Add Team Role | 2:79573 | Role + min/max members + mandatory | Admin | SCR-215 | Save Role | — | Form |
| SCR-219 | Approval Template | 2:74281 | Levels + roles + required approvers | Admin | tab | Add Level | SCR-221 | Default |
| SCR-220 | Approval Template — role picker | 30:216323 | Multi-select roles | Admin | SCR-219 | Search, select | — | Picker |
| SCR-221 | Add Approval Level | 2:80140 | Level config incl. comments-required | Admin | SCR-219 | Save Approval Level | — | Form |
| SCR-222 | Schedule Template — Stages (empty) | 30:219672 | Define stages | Admin | tab | Add Stage | SCR-225 | Near-empty |
| SCR-223 | Schedule Template — Stages list | 2:74776 | Stage list + per-grade counts | Admin | SCR-222 | Open stage | SCR-226 | Default |
| SCR-224 | Schedule Template — Stages populated | 30:221770 | 6 stages with grade columns | Admin | SCR-223 | — | — | Default |
| SCR-225 | Add Stage | 2:81091 | Stage name + order | Admin | SCR-223 | Save | — | Form |
| SCR-226 | Activities list (within stage) | 2:75645 | Activities of a stage | Admin | SCR-223 | Add Activity, search, filter | SCR-230 | Default |
| SCR-227 | Activities — grade selector | 30:224846 | Per-grade applicability G1–G5 | Admin | SCR-226 | Select grades | — | Picker |
| SCR-228 | Activities — "All Grades" | 107:54686 | Select-all grades | Admin | SCR-226 | — | — | Picker |
| SCR-229 | Activities — populated | 71:42858 / 107:55233 | Full activity library | Admin | SCR-226 | — | — | Default |
| SCR-230 | Add Activity | 2:81668 | Name, owner role, duration, previous activity, mandatory | Admin | SCR-226 | Save Activity | — | Form |
| SCR-231 | Sub-Activities list | 2:77858 | Sub-activities of an activity | Admin | SCR-226 | Add Sub Activity | SCR-233 | Default |
| SCR-232 | Sub-Activities — with draft save | 2:77320 | Save / Save as Draft | Admin | SCR-231 | Save as Draft | — | Draft |
| SCR-233 | Add Sub-Activity | 2:82811 | Name, owner role, duration, mandatory, reference doc | Admin | SCR-231 | Save Sub-Activity | — | Form |
| SCR-234 | Activity open/close row component | 2:85361 / 107:51530 | Expandable row states | — | — | — | — | 4 variants |
| SCR-235 | Grade chip / All Grade selector | 107:53124 / 135:63734 | Default / Selected / Partial | — | — | — | — | 3 variants |

## 5.13 M21 — Admin Projects & Governance Interventions

| ID | Screen | Node | Purpose | Role | Entry Point | Main Actions | Next | UI State |
|---|---|---|---|---|---|---|---|---|
| SCR-240 | Admin Projects list | 2:90605 | All projects oversight | Admin | Admin nav | Search, filter, row actions, paginate | SCR-243 | Default |
| SCR-241 | Admin Projects — filtered | 2:94274 | — | Admin | SCR-240 | — | — | Filtered |
| SCR-242 | Admin Projects — paginated | 2:91816 / 2:93045 | "1-10 of 120 Projects" | Admin | SCR-240 | Next | — | Paginated |
| SCR-243 | Change Project Manager | 2:96125 | Reassign PM with reason | Admin | SCR-240 row action | Select new PM, effective date, reason, Update | SCR-244 | Form |
| SCR-244 | Confirm Project Manager | 30:105741 | Confirm | Admin | SCR-243 | Confirm | SCR-245 | Confirm |
| SCR-245 | Toast — PM updated | 2:103310 | Feedback | Admin | SCR-244 | — | — | Toast |
| SCR-246 | Admin → Project Details tab | 30:184955 | Read/edit | Admin | SCR-240 | — | — | Default |
| SCR-247 | Admin → Team tab | 30:130964 | Team roster | Admin | SCR-246 | Replace Member | SCR-252 | Default |
| SCR-248 | Admin → Team tab (replaced) | 30:160749 | "Replaced By Admin" annotation | Admin | SCR-252 | — | — | Updated |
| SCR-249 | Admin → Schedule tab | 30:119015 / 30:128685 | Schedule oversight | Admin | SCR-246 | — | — | Default |
| SCR-250 | Admin → Schedule restore selection | 30:126030 | "2 Activity Selected" → Restore | Admin | SCR-249 | Restore, Cancel | SCR-251 | Selection |
| SCR-251 | Restore Activity confirmation | 2:113583 / 30:130598 | Confirm restore | Admin | SCR-250 | Confirm | — | Confirm |
| SCR-252 | Replace Member | 2:156517 | Swap a team member with reason | Admin | SCR-247 | Select new member, reason, Replace | SCR-253 | Form |
| SCR-253 | Replace member/approver confirmation | 2:157172 / 30:183036 | Confirm | Admin | SCR-252 | Confirm | — | Confirm |
| SCR-254 | Replace Approver | 2:114312 | Swap an approver with reason | Admin | SCR-256 | Select new approver, reason, Replace | SCR-253 | Form |
| SCR-255 | Admin → Approval tab (decided) | 30:179453 | Approval oversight | Admin | SCR-246 | Add Team Member | — | Default |
| SCR-256 | Admin → Approval tab (pending) | 30:181204 | Pending level visible | Admin | SCR-255 | Replace Approver | SCR-254 | Pending |
| SCR-257 | Admin → Approval tab (replaced) | 30:183055 | "Replaced By Admin" | Admin | SCR-254 | — | — | Updated |
| SCR-258 | Reopen Activity | 2:113633 | Reopen a completed activity | Admin | SCR-260 | Reason, Reopen, Cancel | SCR-259 | Form |
| SCR-259 | Reopen Activity confirmation | 2:148290 | Confirm | Admin | SCR-258 | Confirm | — | Confirm |
| SCR-260 | Admin → Sub-activity (reopen) | 30:129482 / 30:129924 | Activity view with Reopen | Admin | SCR-249 | Reopen Activity | SCR-258 | Default |
| SCR-261 | Admin → Timeline tab | 30:126912 | Timeline oversight | Admin | SCR-246 | — | — | Default |
| SCR-262 | Admin → Activity/Recent Logs tab | 30:184716 | Audit feed | Admin | SCR-246 | Upload New File | — | Default |
| SCR-263 | Admin → Files tab | 30:184423 | Document register | Admin | SCR-246 | — | — | Default |
| SCR-264 | Admin → Revision tab | 30:184100 | Revision history | Admin | SCR-246 | — | — | Default |
| SCR-265 | Admin → Revision approval | 30:185994 | Approve/reject revision | Admin | SCR-264 | — | — | Pending |
| SCR-266 | Admin Dashboard | 2:32869 | Projects Overview, To-Do, User Activity | Admin | Admin nav | Accept/Reject, View All | — | Default |
| SCR-267 | Accordion for restore activity | 30:128593 | Expandable restore block | Admin | SCR-250 | — | — | Component |
| SCR-268 | Admin project row actions | 2:95503 / 2:121050 | Menus | Admin | SCR-240 | — | — | Menu |

## 5.14 M15 — Support Tickets (Admin Ticket)

| ID | Screen | Node | Purpose | Role | Entry Point | Main Actions | Next | UI State |
|---|---|---|---|---|---|---|---|---|
| SCR-280 | Tickets list — all | 2:160233 | Ticket queue | Admin | Admin nav | Search, filter, paginate | SCR-283 | Default |
| SCR-281 | Tickets list — Open tab | 2:162016 | Open (12) | Admin | SCR-280 | — | — | Filtered |
| SCR-282 | Raise Ticket | 2:161201 | Create a ticket | All | SCR-280 / project | Category, priority, send-to, description, attachment, Submit | SCR-280 | Form |
| SCR-283 | Ticket detail — Open | 2:161388 | Work a ticket | Admin | SCR-280 | Comment, attach, Resolve, Escalate | SCR-284 | Open |
| SCR-284 | Ticket detail — In Progress | 2:161594 | With comments | Admin | SCR-283 | — | SCR-285 | In Progress |
| SCR-285 | Ticket detail — Resolved | 2:161819 | Resolution recorded | Admin | SCR-284 | — | — | Resolved |
| SCR-286 | Tickets — Escalated tab | 2:162996 | Escalated (2) with escalated-to/reason | Admin | SCR-280 | — | — | Filtered |
| SCR-287 | Tickets — Resolved tab | 2:163766 | Resolved (18) | Admin | SCR-280 | — | — | Filtered |
| SCR-288 | Resolve Activity modal | 2:164662 | Capture resolution | Admin | SCR-283 | Confirm | — | Modal |
| SCR-289 | Escalation modal | 2:164672 | Escalate to + reason | Admin | SCR-283 | Confirm | — | Modal |
| SCR-290 | Resolving Ticket (full modal) | 2:164684 | Long resolution form | Admin | SCR-283 | Submit | — | Modal |
| SCR-291 | Ticket Tile component | 12:56317 / 12:56336 | Ticket card | — | — | — | — | 2 variants |

## 5.15 Shared components (not screens, but requirement-bearing)

| ID | Component | Node | Variants |
|---|---|---|---|
| CMP-01 | Button | 20:33291 | primary/secondary/outline/ghost × default/hover/pressed/focus/disabled (20 variants) |
| CMP-02 | Button content layout | 20:33221 / 20:33224 / 20:33227 / 20:33230 | Text-only, left icon, right icon, icon-only |
| CMP-03 | Nav Bar | 2:88636 | Nav / Collapse |
| CMP-04 | Table (header + rows) | many | header cell, body cell, expandable, pagination |
| CMP-05 | Pagination | 12:59350 / 2:157186 / 2:169810 | Show N entries, page numbers, Next |
| CMP-06 | Field types | 12:142119 / 12:142157 | Text, Dropdown, Date editor |
| CMP-07 | Chip | 107:53124 | Default / Selected / Partial |
| CMP-08 | Toggle | 12:125557 / 2:47040 | On / Off |
| CMP-09 | Radio button | 13:215148 | — |
| CMP-10 | Password option card | 2:20666 | Selected / Not selected |
| CMP-11 | Toast | 2:24598 / 2:47119 / 2:103310 | Success |
| CMP-12 | Icon set | 20:33232 | ~25 Phosphor-style icons |
| CMP-13 | Typography ramp | 20:33274 | Type@9 → Type@36 (16 steps) |
| CMP-14 | Dashboard card | 12:60005 | One member / Two members / Variant3 |
| CMP-15 | Schedule table | 12:182879 | Expandable ×3, Collapsable ×3 |
| CMP-16 | KPI Card | 2:160203 | 4 instances |

**Total distinct screens/states inventoried: 168 (SCR-001 → SCR-291 with gaps) + 16 component families.**

---

# 6. Navigation Map

## 6.1 Operational app (left sidebar)

```
Corellian (org switcher / brand)
├── My Work            → To-Do List (SCR-055), Calendar (SCR-068)
├── Projects           → Project List (SCR-060)
│                         └── Create New Project (SCR-020 → 040)
│                         └── Project Workspace (SCR-070)
│                               ├── Details      (SCR-070)
│                               ├── Team         (SCR-071)
│                               ├── Schedule     (SCR-072) ⇄ Timeline (SCR-073)
│                               │     └── Activity (SCR-090)
│                               │           └── Sub-activity (SCR-093)
│                               │           └── Self Evaluation (SCR-109)
│                               │           └── Approval (SCR-100)
│                               ├── Recent Logs  (SCR-074)
│                               ├── Files        (SCR-075)
│                               ├── Approval     (SCR-124)
│                               ├── Approval History
│                               └── Revision     (SCR-076)
├── Reports            → ⚠ NO SCREENS IN FIGMA — `TBD`
└── System Settings    → (shared with Admin settings? `TBD`)

Header bar: global search ("Search for projects, tasks, or people") · notification bell · user avatar
```

## 6.2 Admin console (left sidebar)

```
Admin
├── Dashboard             → SCR-266
├── Projects              → SCR-240 → project workspace (SCR-246…265)
├── Tickets               → SCR-280 → SCR-283
├── User Management       → SCR-150 → Add (SCR-154) / Import (SCR-156)
├── Roles & Permissions   → SCR-170 → SCR-171..175
├── Master Data           → SCR-190 → Brands / Categories / Sub-Categories / Models
├── Project Configuration → SCR-210 (Details | Teams | Schedule | Approval tabs)
└── System Settings       → SCR-180 → 6 settings groups
```

## 6.3 Navigation observations

- `FIGMA CONFIRMED` The nav bar has an expanded (240px) and a collapsed (72px) variant.
- `FIGMA CONFIRMED` The operational and admin navs are **different**; role determines which is served.
- `TBD` Whether "System Settings" in the operational nav is the same screen as the Admin one, or a personal-preferences screen.
- `TBD` Whether Admin users can switch into the operational app (the Admin Projects section replicates the project workspace, suggesting they do *not* switch but get an admin-flavoured copy).

---

# 7. User Journeys

### JRN-01 — First login via invitation

- **User:** Any invited user
- **Preconditions:** Admin created the user with "Send Invitation Email"; invitation link within validity window
- **Steps:** Receive email → open activation link → set password (policy enforced) → redirected to Login → sign in → land on role-appropriate dashboard
- **Expected result:** Account activated; `Account Status` moves from Pending/Not Sent to Active
- **Error cases:** Expired link `RECOMMENDED screen missing`; password fails policy (SCR-011); email already activated
- **Edge cases:** User invited twice; invitation resent after expiry
- **Gap:** The invitation-acceptance / set-password-on-first-login screen **does not exist in Figma**. The reset-password screens (SCR-010..013) could be reused. `RECOMMENDED`

### JRN-02 — Forgot password

- **User:** Any user · **Preconditions:** Active account
- **Steps:** SCR-001 → "Forgot password?" → SCR-006 enter email → Send Code → SCR-008 enter 6-digit OTP → Verify → SCR-010 new password (policy: ≥8 chars, 1 uppercase, 1 number, 1 special) → Reset → SCR-013 success → Back to Login
- **Expected:** Password changed, all other sessions invalidated `RECOMMENDED`
- **Errors:** Unknown email (behaviour `TBD` — reveal or generic message?); wrong OTP; expired OTP; OTP resend rate-limit `RECOMMENDED`
- **Edges:** New password equals old password; OTP requested repeatedly

### JRN-03 — Create a project (the primary flow)

- **User:** Project Manager · **Preconditions:** Templates configured; master data seeded; user has Projects.Create
- **Steps:**
  1. Projects → **Create New Project** → SCR-020
  2. Enter Project Name; Project ID auto-generated (`PRJ-00000` format from settings); select Product Category → Sub-Category → Base Model (cascading, from master data); Brand; Priority; Start Date; Due Date; Requested By Customer; **Development Grade**; Description; upload **RFQ Document** (PDF/DOCX/XLSX ≤25 MB)
  3. **Next** → SCR-024 Teams. Template-required roles are pre-listed; for each, pick a member (searchable, shows name + department); set Part/Full Time
  4. **Next** → SCR-028 Schedule. System materialises Stage → Activity rows filtered by the chosen Grade. PM adjusts Responsibility, Start Date, Duration (Days); Target Date recalculates `INFERRED`. Activities can be removed (with confirmation)
  5. **Next** → SCR-032 Timeline — weekly Gantt review; optionally "Add New Category"
  6. **Next** → SCR-034 Approval — add approvers per level (levels/roles constrained by Approval Template); optional comments
  7. **Submit for Approval** → SCR-037 confirm → SCR-040 toast "Project Submitted for approval successfully"; project status → `Under Approval`
- **Expected:** Project persisted; approval requests dispatched to Level-1 approvers; project appears in list with status `Under Approval`
- **Error cases:** Required field missing; RFQ > 25 MB or wrong type; template-mandatory role unfilled; fewer approvers than "Required Approvers" for a level; due date before start date
- **Edge cases:** Draft/save-and-exit mid-wizard (`TBD` — no Save Draft button on the wizard, though the Sub-Activity template has one); grade changed after schedule generated (does the schedule regenerate? `TBD`); two PMs creating the same project name

### JRN-04 — Approve a project

- **User:** Approver (role permitted by template) · **Preconditions:** Project in `Under Approval`, user is on the current level
- **Steps:** Notification / To-Do (SCR-055) → open request → walk SCR-120 Details → SCR-121 Teams → SCR-122 Schedule → SCR-123 Timeline → SCR-124 Approval → **Approve** (SCR-057) or **Reject** (SCR-058) with comment
- **Expected:** Decision + timestamp + comment recorded; when all required approvers at Level *n* approve, Level *n+1* is activated; when the final level approves, project status → `On Track` / active and schedule baseline is locked
- **Errors:** Rejection without comment when "Require Comment on Rejection" is on; approver acts twice; approver no longer holds the role
- **Edges:** Parallel vs sequential mode (Approval Settings toggle "Allow Parallel Approval"); delegation during absence ("Allow Approval Delegations"); reminder after N days; auto-escalation after N days

### JRN-05 — Execute an activity and its sub-activities

- **User:** Activity owner (Engineer / Lead) · **Preconditions:** Project approved; predecessor activity complete
- **Steps:** Schedule (SCR-072) → open activity (SCR-090) → review Start/Due/Status → work sub-activities (SCR-093): attach documents where mandatory, tick complete → add comments → optionally Add Team Member → **Mark as Completed** or **Send For Approval**
- **Expected:** On completion → SCR-095 modal, SCR-096 toast "Activity Completed Successfully. The next activity has started" — i.e. **successor activity auto-starts** `FIGMA CONFIRMED`
- **Errors:** SCR-097 "Not Approved yet" blocks completion when approval is pending; mandatory sub-activity incomplete; mandatory document missing; completion comment required (setting)
- **Edges:** Activity reassigned mid-flight (SCR-091 + SCR-094 confirmation); activity overdue → delay flag; owner leaves the project → Admin replaces member

### JRN-06 — Self & final evaluation (stage gate)

- **User:** Owner then Approver · **Preconditions:** Activity is an evaluation-type activity (e.g. "Stage Final Evaluation")
- **Steps:** SCR-109 → owner scores each Work Item (e.g. *Project Plan (NPD Head), Gate Approval, Product Specification sheet, All Drawings for the Proposal, Product BOM (SKD Level), DVP (DQ), Product Benchmarking, Pricing, Gate Meeting Deck, Supplier Assessment Completed, Product Price Updated, Budget Deviation Approval*) with an evaluation status and comment; total Score shown (e.g. 80) → SCR-110 → Complete Activity → approver reviews in SCR-111 (Self vs Final columns) → approves per item with comments and optional attachments → SCR-112
- **Expected:** Both self and final evaluation retained; stage gate passes
- **Errors:** Item left un-evaluated; score outside range (`TBD` — 0–100 assumed)
- **Edges:** Final differs from self; partial approval

### JRN-07 — Request a schedule revision

- **User:** Project Manager · **Preconditions:** Project approved (baseline locked)
- **Steps:** SCR-130 → request revision → SCR-132 "Are you sure you want revision?" → SCR-133 edit schedule → SCR-134/135 choose approvers + attach justification → Submit for Approval (SCR-141) → SCR-136 toast "Revision request submitted" → approver sees SCR-137 → approves (SCR-138) or rejects (SCR-078)
- **Expected:** On approval a new revision number is issued (`Rev 1`, `Rev 2`, …) and becomes the active baseline; the Revision tab (SCR-076) shows the full history with submitter, date and outcome
- **Errors:** No changes made; approvers not set; justification missing
- **Edges:** Revision rejected → prior baseline retained; concurrent revision requests (`TBD`); revision while activities are in progress

### JRN-08 — Admin replaces a stuck approver

- **User:** Admin · **Preconditions:** Approval pending, approver unavailable
- **Steps:** SCR-240 → project → Approval tab (SCR-256, shows Level 2 `Pending`) → Replace Approver → SCR-254 select new approver + reason → SCR-253 confirm → SCR-257 row annotated "Replaced By Admin"
- **Expected:** New approver notified; audit entry written; original approver can no longer act
- **Errors:** New approver already on the same level; reason blank
- **Edges:** Replacement after partial approval at that level

### JRN-09 — Admin reopens a completed activity

- **Steps:** SCR-249 → SCR-260 → **Reopen Activity** → SCR-258 (shows Project, Activity, Stage, Owner, Current Status, Completed On + mandatory reason) → Reopen → SCR-259 confirm
- **Expected:** Activity returns to an open status; downstream successors handled `TBD`; audit entry
- **Business rule dependency:** System Settings → "Allow Reopen Completed Tasks" and "Allow Project Reopening"

### JRN-10 — Admin restores deleted activities

- **Steps:** SCR-249 → select rows (SCR-250 "2 Activity Selected") → Restore → SCR-251 confirmation
- **Implication:** Activity deletion is a **soft delete** `INFERRED`

### JRN-11 — Admin changes the Project Manager

- **Steps:** SCR-240 row action → SCR-243 (Project Name, Current PM, Effective From, New PM, Reason) → SCR-244 confirm → SCR-245 toast
- **Edge:** Effective-from in the future — is the change scheduled or immediate? `TBD`

### JRN-12 — Bulk-import users

- **Steps:** SCR-150 → Import User → SCR-156 (Download Import Template, upload XLSX/CSV ≤25 MB) → **Validate User** → SCR-157 shows per-row Valid/Invalid with error text ("Department not found") and a summary "40 of 45 previewed rows valid · 5 require attention" → fix or reupload → **Import User** → SCR-158 success
- **Errors:** Wrong file type; oversize; duplicate Employee ID or email; unknown department/role
- **Edges:** Partial import — are the 40 valid rows imported while 5 are skipped? `TBD` (the design implies yes)

### JRN-13 — Bulk-import master data

Identical shape for Brands (SCR-193→204), Product Category (SCR-196→205), Sub-Category (SCR-199→206) and Models (SCR-202→207). Error strings confirmed: "Brand code missing", "Code is required", "Brand is required", "Product category is required".

### JRN-14 — Configure a schedule template

- **Steps:** Project Configuration → Schedule tab → SCR-223 Stages → Add Stage (SCR-225: name + order) → open stage → SCR-226 Activities → Add Activity (SCR-230: name, owner role, duration days, previous activity, mandatory "Stage cannot close until completed") → select applicable Grades (SCR-227/228) → open activity → SCR-231 Sub-Activities → Add Sub-Activity (SCR-233: name, owner role, duration, mandatory, reference document)
- **Expected:** Template becomes the source for schedule generation on new projects
- **Edge:** Editing a template that existing projects were generated from — do live projects change? `TBD` **(critical business decision)**

### JRN-15 — Raise and resolve a support ticket

- **Steps:** SCR-282 Raise Ticket (Issue Category, Priority, Send to, Issue Title, Description, optional attachment) → ticket enters Open queue (SCR-281) → Admin opens SCR-283 → comments → status moves to In Progress (SCR-284) → **Resolve** (SCR-288) → SCR-285 Resolved, or **Escalate** (SCR-289 with Escalated To + Reason) → SCR-286
- **Expected:** Full event timeline recorded ("Ticket created by …", "Admin View the ticket", "Admin Started working on the issue", "Ticket resolved by Admin")

### JRN-16 — Drop a project

- **Steps:** SCR-060 row action → SCR-062 "Drop Project?" with mandatory reason → Submit Request ("Your request will be sent to the approver") → status becomes `Dropped` after approval (SCR-063)
- **Note:** Dropping is **approval-gated**, not immediate. `FIGMA CONFIRMED`

---

# 8. Functional Requirements

> Format: every FR is written as a system-shall statement, actionable by a developer and testable by QA.

## 8.1 M01 — Authentication

**FR-001 — User login**
- Module: M01 · Feature: Email/username + password sign-in · Role: All
- Preconditions: Account exists and is Active
- Main flow: The system shall authenticate a user against email-or-username and password, and on success establish a session and route the user to the dashboard appropriate to their platform role.
- Alternative flow: If "Remember Password" is selected, the system shall persist the session beyond browser close for a configurable duration (`TBD`, `RECOMMENDED` 30 days).
- Validation: identifier required; password required; identifier format accepted as either a valid email or a username string.
- Error handling: On invalid credentials the system shall display a non-enumerating error ("Invalid email or password") and shall not indicate which field was wrong. `RECOMMENDED`
- Permissions: none (public)
- Dependencies: AUTH-API-001
- Acceptance criteria:
  - Given valid credentials, when the user submits, then a session is created and the user lands on their dashboard within 2s (p95).
  - Given invalid credentials, when the user submits, then an inline error is shown and no session is created.
  - Given 5 consecutive failures, then the account is temporarily locked. `RECOMMENDED` — lockout policy `TBD`

**FR-002 — Forgot password (OTP)**
- Main flow: The system shall accept a registered email, issue a 6-digit numeric verification code valid for a limited period, and email it to the account holder.
- Validation: email format; email must exist (response message must not confirm existence `RECOMMENDED`).
- Error handling: expired code, incorrect code, exhausted attempts.
- Acceptance criteria: Given a valid email, when Send Code is pressed, then a 6-digit code is emailed and the user advances to the verification screen; codes expire after N minutes (`TBD`, `RECOMMENDED` 10).

**FR-003 — Verify code**
- Main flow: The system shall validate the 6-digit code and, on success, authorise a one-time password-reset token.
- Alternative: "Resend Code" reissues a code and invalidates the previous one; resend shall be rate-limited. `RECOMMENDED`
- Acceptance criteria: Given a correct unexpired code, then the user reaches Create New Password; given an incorrect code, then an error is shown and the user remains on the screen.

**FR-004 — Password policy & reset**
- Main flow: The system shall enforce and visually confirm, in real time, that a new password has **at least 8 characters, one uppercase letter, one number and one special character** (`FIGMA CONFIRMED` from SCR-011), and that New Password equals Confirm Password.
- Error handling: mismatch; policy failure; reuse of previous password `RECOMMENDED`.
- Acceptance criteria: each rule shows as satisfied/unsatisfied as the user types; Reset Password is disabled until all rules pass and the two fields match.

**FR-005 — Session management** `RECOMMENDED`
- The system shall expire idle sessions after a configurable period, invalidate all sessions on password change, and provide sign-out.

**FR-006 — Registration** `TBD`
- The login screen presents "If you don't have an account register. You can Register here!" but **no registration screen exists**. Either the link must be removed (invite-only product) or a registration flow must be designed. **Decision required.**

## 8.2 M04 — Project creation

**FR-010 — Create project (wizard shell)**
- The system shall provide a 5-step guided creation flow (Details, Teams, Schedule, Timeline, Approval) with Previous/Next navigation, a step indicator, and a terminal "Submit for Approval" action.
- Validation: forward navigation shall be blocked until the current step's mandatory fields are valid.
- Acceptance: Given an incomplete Details step, when Next is pressed, then the user remains on the step and field-level errors are shown.

**FR-011 — Project header data**
- The system shall capture: Project Name*, Project ID (system-generated per ID format), Product Category*, Product Sub-Category*, Base Model*, Brand*, Priority*, Start Date*, Due Date*, Requested By Customer, Development Grade*, Description.
- The system shall render this form from the **Project Detail Template** (M19), so that fields, their types (Text, Text Area, Dropdown, Date Selector, File Upload), placeholders, defaults and required flags are administrator-configurable. `FIGMA CONFIRMED`
- Validation: Due Date ≥ Start Date; category→sub-category→model cascade must be consistent.
- Acceptance: Given the Admin adds a required custom field, when a PM opens step 1, then that field appears and blocks submission when empty.

**FR-012 — RFQ document upload**
- The system shall accept a single RFQ document of type PDF, DOCX or XLSX up to 25 MB, via file picker or drag-and-drop, shall display name, type and size on success, and shall allow replacement.
- The system shall provide a downloadable import template link. `FIGMA CONFIRMED`
- Errors: unsupported type; size exceeded; upload failure with retry `RECOMMENDED`.

**FR-013 — Team assembly**
- The system shall present the roles required by the **Team Template**, allow assignment of one or more members per role subject to the template's Minimum/Maximum Members, capture Department (derived from the user record) and Part/Full Time, and allow member search by name.
- The system shall prevent progression while any role flagged Mandatory is unfilled.
- The system shall support multi-row selection and bulk removal with a confirmation dialog.
- Acceptance: Given a mandatory role with Minimum Members = 1 and none assigned, when Next is pressed, then progression is blocked with an explanatory message.

**FR-014 — Schedule generation from template**
- On entering step 3, the system shall generate the project schedule from the Schedule Template, including only those Activities whose Grade set contains the project's Development Grade.
- Each generated row shall carry: Stage, Activity ID, Activity name, Responsibility (defaulted from Owner Role → the team member holding that role), Start Date, Duration (Days), Target Date.
- The system shall compute Target Date from Start Date + Duration, honouring the Previous Activity dependency so that a successor's default start follows its predecessor's target. `INFERRED — must be confirmed`
- The PM shall be able to edit Responsibility, Start Date and Duration, and to remove activities (confirmation required).
- Acceptance: Given a project of Grade 3, when step 3 loads, then only activities whose grade set includes Grade 3 appear, grouped under their stages, in stage order.

**FR-015 — Timeline view**
- The system shall render a week-bucketed timeline of activities with a "Today" marker, horizontal scrolling across weeks, and status colouring (To do / Progress / Completed / Delay).
- The system shall allow adding a category/swimlane ("Add New Category"). Purpose `TBD`.

**FR-016 — Approval routing setup**
- The system shall present approval levels as defined by the Approval Template, restrict selectable approvers to the roles permitted for each level, enforce the per-level Required Approvers count, and allow an optional comment per approver.
- The system shall support at least 4 levels (`FIGMA CONFIRMED`: Level 1–4 rendered).
- Removal of an approver shall require confirmation.

**FR-017 — Submit project for approval**
- The system shall, on confirmed submission, persist the project, set status to `Under Approval`, lock the schedule baseline against direct edits, create approval requests for the first active level, and notify those approvers per Notification Settings.
- Acceptance: Given a complete wizard, when Submit is confirmed, then a success toast is shown, the user is returned to the Project List, and the project row shows `Under Approval`.

## 8.3 M05/M06 — Portfolio and project workspace

**FR-020 — Project list**
- The system shall list projects with: Project ID, Project Name, Category/Industry, Project Manager/Owner, PO Type, Start Date, Revision, Target/Due Date, Priority, Status.
- The system shall support free-text search, filters (Status, Category, Priority, Department), column sorting, a page-size selector ("Show 10 Entries") and numbered pagination showing a total ("1 - 10 of 120 Projects").
- Row-level actions shall be exposed via an overflow menu.
- Acceptance: Given 120 projects and page size 10, then 12 pages are navigable and the count label is accurate.

**FR-021 — Project statuses**
- `FIGMA CONFIRMED` status values observed: `Under Registration`, `Under Approval`, `Under Approved`, `On Track`, `Delay`, `Delayed`, `On Hold`, `Completed`, `Dropped`, `Draft` (default per settings).
- The system shall maintain a documented state machine over these values. **The permitted transitions are `TBD` and must be defined before build.**

**FR-022 — Project workspace tabs**
- The system shall present a project in tabs: Details, Team, Schedule (⇄ Timeline), Recent Logs, Files, Approval, Approval History, Revision.
- Tab visibility shall respect the user's module permissions.

**FR-023 — Drop project**
- The system shall allow an authorised user to request dropping a project, requiring a free-text reason, and shall route the request to an approver rather than dropping immediately.
- Acceptance: Given a drop request is submitted, then the project remains in its current status until approved, and an approval task is created.

**FR-024 — Files register**
- The system shall list all documents attached anywhere in the project with: File name, Activity, Sub-activity, Uploaded by, Uploaded on, File size; and shall permit download and upload of new files.

**FR-025 — Recent Logs / activity feed**
- The system shall record and display a chronological, searchable feed of project events (comments, status changes, uploads, assignments) with actor, action and relative timestamp.

## 8.4 M07/M08 — Schedule, activities, sub-activities

**FR-030 — Schedule table**
- The system shall display the schedule grouped by Stage with expand/collapse, showing per activity: ID, Activity, Owner, Start Date, Target Date, Completion (date), Delay (days), Status, Actions.
- The system shall provide a list/timeline toggle.

**FR-031 — Activity detail**
- The system shall present an activity with: Project, Stage, Activity name, ID, Start Date, Due Date, Status, Assigned To, Closure Date, Documents, Sub-Activity list, comments, and actions Mark as Completed, Attach Document, Add Comment, Add Team Member, Send For Approval, View Review Request.

**FR-032 — Sub-activities**
- The system shall allow adding, editing and deleting sub-activities on an activity; each carries a name, a mandatory flag, a responsible person, and optional/required document attachments.
- The system shall block activity completion while any Mandatory sub-activity is incomplete. `INFERRED from the asterisk convention and template "Mandatory" flags — confirm`

**FR-033 — Complete an activity**
- The system shall, on completion, validate that all mandatory sub-activities are done, that any required documents are attached, that a completion comment is present when "Require Completion Comment" is enabled, and that no approval is outstanding.
- On success the system shall set the activity to Completed, record the closure date and actor, and **automatically start the successor activity**, notifying its owner.
- On failure due to a pending approval, the system shall display the blocking message ("Activity Completed / Not Approved yet" — SCR-097).
- Acceptance: Given all preconditions met, when Mark as Completed is pressed, then a success modal appears and the schedule shows the next activity as started.

**FR-034 — Reassign an activity**
- The system shall allow an authorised user to reassign an activity to another project team member, showing a confirmation dialog naming the assignee, and shall record the change in the log.

**FR-035 — Auto-complete sub-activities** (setting-driven)
- When "Auto Complete Sub-Activities" is enabled, the system shall mark a parent complete automatically once all children are complete.

**FR-036 — Overdue tracking**
- When "Enable Overdue Tracking" is enabled, the system shall flag activities past their due date, compute a Delay in days, apply the `Delay` visual status, and follow the configured Overdue Escalation Path.

## 8.5 M09 — Evaluation

**FR-040 — Self evaluation**
- For evaluation-type activities the system shall present a Work Items table (ID, Work Item, Score, Evaluation, Comments), allow the owner to record an evaluation outcome and comment per item, and display an aggregate Score.
- Acceptance: Given all items evaluated, when the owner completes the activity, then the self-evaluation is frozen and routed for final evaluation.

**FR-041 — Final evaluation**
- The system shall present Self and Final columns side by side, allow the approver to record a Final outcome and comment per item, attach evidence, and record a final aggregate score.
- Scoring scale, weighting and pass threshold are `TBD`.

## 8.6 M10 — Approvals engine

**FR-050 — Approval request lifecycle**
- The system shall create an approval request against a subject (Project | Activity | Schedule Revision | Project Drop) with an ordered set of levels; each level has a set of eligible approvers and a Required Approvers count.
- The system shall activate Level 1 on submission and activate Level *n+1* only when Level *n* is satisfied, unless "Allow Parallel Approval" is enabled, in which case all levels/approvers are notified simultaneously.
- Acceptance: Given a 2-level sequential approval, when Level 1 approves, then Level 2 approvers are notified and Level 2 rows change from blank to Pending.

**FR-051 — Approve / Reject**
- The system shall allow an eligible approver to Approve or Reject with a comment, recording decision, actor, timestamp ("30 Jul 2026, 10:42") and comment.
- When "Require Comment on Rejection" is enabled the system shall block rejection without a comment.
- Rejection outcome: the subject returns to the submitter for correction and resubmission. `INFERRED — confirm whether rejection at Level 2 resets Level 1.`

**FR-052 — Approval history**
- The system shall retain an immutable history of every approval round on a subject, including superseded rounds, and display it in an Approval History tab.

**FR-053 — Reminders and escalation**
- The system shall send an approval reminder after the configured number of days ("Approval Reminder After", default 3) and auto-escalate after the configured number of days ("Auto Escalation After", default 7). Escalation target is `TBD`.

**FR-054 — Delegation**
- When "Allow Approval Delegations" is enabled, the system shall allow an approver to nominate a proxy for a date range. **No screen exists for configuring a delegation.** `RECOMMENDED — design needed`

**FR-055 — Replace approver (Admin)**
- The system shall allow an Admin to replace a pending approver, requiring a reason, and shall annotate the row "Replaced By Admin", notify the new approver, and revoke the original approver's ability to act.

## 8.7 M11 — Revisions

**FR-060 — Request a schedule revision**
- The system shall require explicit confirmation of intent, then unlock the schedule for editing in a revision draft that does not affect the live baseline until approved.

**FR-061 — Revision approval**
- The system shall route a revision to a configurable approver set with an optional justification document, display "Revision Schedule Request" with Requested By and Requested On, and apply the revised schedule as the new baseline only on approval.
- On rejection the previous baseline shall remain in force.

**FR-062 — Revision history & numbering**
- The system shall number revisions sequentially (`Rev 1`, `Rev 2`, … ; the Admin project list also shows `Rev 1.1`, `Rev 2.2` — the numbering scheme is `TBD`), and shall present each revision with submitter, submission timestamp and outcome.

## 8.8 M14 — Notifications

**FR-070 — Notification events**
- `FIGMA CONFIRMED` the system shall support these events, each independently toggleable across In-App, Email and SMS channels: New Project Assigned; New Task Assigned; Task Overdue; Approval Requested; Project Approved; Project Rejected; Budget Threshold Reached (at ≥80% budget consumed).
- **Gap:** "Budget Threshold Reached" implies a budget field on projects that **does not exist anywhere in the design**. `TBD`

**FR-071 — In-app notification centre**
- The header exposes a bell icon; **no notification panel screen exists**. `RECOMMENDED — design needed`

## 8.9 M15 — Tickets

**FR-080 — Raise a ticket**
- The system shall capture Issue Category, Priority, Send To, Issue Title, Description and optional attachments (PDF/DOCX/XLSX ≤25 MB), and shall generate a Ticket ID in the format `TKT-####`.

**FR-081 — Ticket queue**
- The system shall present tickets in tabs by status with counts: Open, In Progress, Escalated, Resolved; each row showing Ticket-ID, Issue, Project, Raised By, Priority, Date and Action.

**FR-082 — Work a ticket**
- The system shall allow an agent to add comments (with attachments), transition status, Resolve (capturing a resolution summary) and Escalate (capturing Escalated To and Reason), maintaining an event timeline.

## 8.10 M16 — User management

**FR-090 — User list**
- The system shall list users with Employee ID, Name, Phone, Email, Company, Department, Role and Account Status, with search, department filter, status filter, pagination and row actions.

**FR-091 — Create user**
- The system shall capture Employee ID (auto-suggested, e.g. `EMP-10568`), Full Name*, Email*, Phone, Company*, Department*, Role*, and a Login Setup choice of **Send Invitation Email** (user sets their own password via a secure activation link with a configurable validity period) **or Temporary Password** (Admin sets a password the user must change on first login `INFERRED`).
- Validation: unique Employee ID; unique, well-formed email; phone format `TBD`.

**FR-092 — Import users**
- The system shall accept XLSX/CSV up to 25 MB, provide a downloadable template, run a validation pass producing per-row Valid/Invalid verdicts with human-readable error text, and present a summary ("40 of 45 previewed rows valid · 5 require attention") before commit.
- Whether invalid rows block the whole import or are skipped is `TBD`.

**FR-093 — Invitations**
- The system shall track invitation state (e.g. `Not Sent`), allow single and bulk "Send Invitation" (bulk selection shown as "45 Users Selected"), and allow resending.

**FR-094 — Reveal temporary password**
- The system shall allow an Admin to reveal a user's temporary password behind an explicit "Reveal Password" action.
- **Security note:** revealing a stored password implies reversible storage, which is unacceptable. `RECOMMENDED` — replace with "generate and display a new one-time password" that is hashed at rest and shown exactly once. **This must be resolved with the client.**

**FR-095 — Activate / deactivate**
- The system shall support Active and Inactive account statuses; deactivated users shall be unable to sign in while their historical records remain intact.

## 8.11 M17 — Roles & permissions

**FR-100 — Permission matrix**
- The system shall express permissions as a matrix of Modules × Actions.
- Modules (`FIGMA CONFIRMED`): Dashboard, Projects, Task & Activities, Approvals, Users Management, Roles & Permissions, Master Data, System Settings.
- Actions (`FIGMA CONFIRMED`): View, Create, Edit, Delete, Approve.
- The system shall provide a "Select All Permissions" affordance and Save/Cancel.
- Note: an **Export** action appears in no screen; if export is required it must be added.

**FR-101 — Enforcement**
- The system shall enforce permissions server-side on every API call, not only by hiding UI. `RECOMMENDED — mandatory`

**FR-102 — Role CRUD** `TBD`
- The design shows exactly five roles and no "Add Role" control. Whether custom roles are creatable must be decided.

## 8.12 M18 — Master data

**FR-110 — Master-data hierarchy**
- The system shall maintain Brand → Product Category → Product Sub-Category → Model as a four-level hierarchy where each level references its parent, and shall present total/active record counts and last-updated dates per entity.
- Code formats confirmed: `BRD-#####`, `PRC-#####`, `PRS-#####`, `MDL-#####`.

**FR-111 — Master-data CRUD**
- The system shall allow create, edit, delete/deactivate and search for each entity, with an Active/Inactive status filter.

**FR-112 — Master-data import** — as FR-092, per entity, with the same validate-then-commit pattern.

**FR-113 — Referential integrity** `RECOMMENDED`
- The system shall prevent deletion of a master-data record that is referenced by an existing project, or shall soft-deactivate instead.

## 8.13 M19 — Project configuration (templates)

**FR-120 — Project Detail Template**
- The system shall allow an Admin to define the project Details form: Field Name, Field Type (Text, Text Area, Dropdown, Date Selector, File Upload), Placeholder, Default Value, Required flag, and for Dropdowns a Data Source of either **Master Data (existing)** or **Custom Options** with a managed option list.
- Fields shall be reorderable (drag handle present) and searchable/filterable by type.

**FR-121 — Team Template**
- The system shall allow definition of project team roles with a Mandatory flag and Minimum/Maximum Members.

**FR-122 — Approval Template**
- The system shall allow definition of approval levels, each with a Level number, Required Approvers count, an allowed-roles multi-select, and a "Comments Required" flag.

**FR-123 — Schedule Template — Stages**
- The system shall allow definition of Stages with a name and an explicit Stage Order, and shall show per-stage activity counts broken down by Grade 1–5.

**FR-124 — Schedule Template — Activities**
- The system shall allow definition of Activities within a Stage with: Activity Name, Owner Role, Duration (Days), Previous Activity (dependency), Required/Mandatory flag ("Stage cannot close until completed"), and applicable Grades (individually or All Grades).

**FR-125 — Schedule Template — Sub-Activities**
- The system shall allow definition of Sub-Activities within an Activity with: Name, Owner Role, Duration, Mandatory flag, and a Reference Document upload.
- The system shall support saving a template as a **Draft** as well as publishing it. `FIGMA CONFIRMED` (Save / Save as Draft)

**FR-126 — Template versioning** `RECOMMENDED`
- The system shall version templates so that in-flight projects retain the template revision they were created from. **Not represented in Figma; required to avoid corrupting live projects.**

## 8.14 M20 — System settings

**FR-130 — General Settings** — Organisation Name, Company Email, Company Website, Country, organisation logo (PNG/SVG ≤2 MB, recommended 256×256); Localisation: Time Zone, Default Language, Date Format, Time Format, Currency, Weeks Start On.

**FR-131 — Project Settings** — Default Project Status; Project ID Format; Default Project Owner; Priority default; Lifecycle Rules (Enable Project Archiving, Archive completed projects after N days, Allow Project Reopening, Automatically archive completed projects); Project Health & Monitoring (Enable Project Health Monitoring, Project Delay Threshold in days); Portfolio Default View.

**FR-132 — Task & Activity Settings** — Default Activity Status; Activity ID Format; Default Due Duration (days); Enable Overdue Tracking; Overdue Escalation Path; Allow Reopen Completed Tasks; Require Completion Comment; Auto Complete Sub-Activities; Allow Task Reassignments; Task Completion Requirements (Timesheet entry, Document upload, Manager sign-off); Enable Recurring Tasks.
- **Note:** "Timesheet entry" is a completion requirement, but **no timesheet feature exists in the design**. `TBD`
- **Note:** "Enable Recurring Tasks" has no supporting UI. `TBD`

**FR-133 — Approval Settings** — Default Approval Workflow (Sequential | Parallel); Required Approval Levels; Approval Reminder After (days); Auto Escalation After (days); Allow Approval Delegations; Require Comment on Rejection; Allow Parallel Approval.

**FR-134 — Notification Settings** — per-event × per-channel matrix (see FR-070).

**FR-135 — ID & Naming Format Settings** — configurable ID formats for Project (`PRJ-00001`), Employee (`EMP-00001`), Approval (`APR-00001`), Base Model (`MDL-00001`), Activity (`ACT-00001`); Auto Numbering toggle; Sequence Start From; Number Padding.
- The system shall guarantee gapless-or-unique sequence generation under concurrency. `RECOMMENDED`

## 8.15 M21 — Admin governance

**FR-140 — Change Project Manager** — capture Project, Current PM, Effective From, New PM and a mandatory Reason; confirm; notify both parties; write an audit entry.

**FR-141 — Replace Team Member** — capture Project, Role, Current Member, New Member, Reason; confirm; reassign that member's open activities `INFERRED — confirm`; annotate "Replaced By Admin".

**FR-142 — Reopen Activity** — display Project, Activity, Stage, Owner, Current Status and Completed On; require a Reason; confirm; return the activity to an open state and write an audit entry.

**FR-143 — Restore Activity** — allow multi-select of removed activities and restore them after confirmation (implies soft delete).

**FR-144 — Admin project oversight** — Admin shall see every project regardless of membership, with the same tab structure plus intervention actions.

## 8.16 M22/M23 — Undesigned

**FR-150 — Reports** `TBD` — a Reports nav item exists with no screens. Scope, report list, filters, export formats and scheduling are all undefined.

**FR-151 — Global search** `TBD` — the header search placeholder is "Search for projects, tasks, or people" but no results screen exists. Scope, ranking, permissions-filtering and result presentation are undefined.

---

# 9. Screen-by-Screen Requirements

> Full templates are provided for the highest-risk screens. The remaining screens follow the same structure and are enumerated in `Screen-Inventory.md`; each inherits the module-level FRs listed against it.

### SCR-020 — Create Project · Step 1 · Details

- **Purpose:** Capture the project header record and the source RFQ document.
- **User Role:** Project Manager (Projects.Create)
- **Navigation:** Projects (SCR-060) → "Create New Project"; exits via Cancel (discard, confirm `RECOMMENDED`) or Next → SCR-024.
- **UI Components:** page title "Create New Project"; 5-step tab strip (Details/Teams/Schedule/Timeline/Approval); two-column field grid; dropdowns with search; date pickers; rich-text-lite Description (font family + size controls visible); file dropzone; Cancel + Next buttons.
- **Data Displayed:** generated Project ID; cascading master-data options; grade list.
- **User Inputs:** Project Name, Product Category, Product Sub-Category, Base Model, Brand, Priority, Start Date, Due Date, Requested By Customer, Development Grade, Description, RFQ file.
- **Actions:** select, type, upload, replace file, download import template, Next, Cancel.
- **Validation:** all `*` fields required; Due Date ≥ Start Date; file type ∈ {PDF, DOCX, XLSX}; file ≤ 25 MB; sub-category must belong to the chosen category; model must belong to the chosen sub-category.
- **Loading State:** `RECOMMENDED` skeleton while dropdown master data loads; progress bar during upload.
- **Empty State:** N/A (form).
- **Error State:** inline field errors `RECOMMENDED` (not drawn); upload error banner `RECOMMENDED`.
- **Success State:** uploaded-file card with name, type and size (`FIGMA CONFIRMED` SCR-022) plus toast "Your Document has been uploaded successfully".
- **Permissions:** Projects.Create.
- **API:** PROJECT-API-001 (create draft), MASTER-API-001..004 (cascading lookups), FILE-API-001 (upload), SETTINGS-API-006 (ID format).
- **Acceptance Criteria:**
  - Given a category is selected, when the sub-category dropdown opens, then it lists only sub-categories of that category.
  - Given a 30 MB PDF, when uploaded, then the upload is rejected with a size message and no file is stored.
  - Given all required fields valid, when Next is pressed, then step 2 loads with the draft persisted.

### SCR-028 — Create Project · Step 3 · Schedule

- **Purpose:** Present and tune the template-generated work breakdown.
- **User Role:** Project Manager
- **Navigation:** ← SCR-024, → SCR-032.
- **UI Components:** collapsible stage groups; table columns ID, Project Activity, Responsibility, Start Date, Duration (Days), Target Date; row checkboxes; row action menu; bulk action bar ("2 Activity" + Remove).
- **Data Displayed:** activities filtered by Development Grade; owner defaulted from Owner Role.
- **User Inputs:** Responsibility (person picker), Start Date, Duration.
- **Actions:** expand/collapse stage, edit cell, select rows, Remove (→ SCR-031 confirm), Previous, Next.
- **Validation:** Duration ≥ 1; Responsibility must be a member of the project team; a removed activity flagged Mandatory in the template shall not be removable `INFERRED — confirm`.
- **Loading:** `RECOMMENDED` — template resolution may be slow for large WBS.
- **Empty:** `RECOMMENDED` — "No activities apply to this grade. Check the Schedule Template."
- **Error:** `RECOMMENDED` — template unavailable / generation failed.
- **Permissions:** Projects.Create.
- **API:** TEMPLATE-API-004 (resolve schedule for grade), PROJECT-API-003 (save schedule draft).
- **Acceptance Criteria:**
  - Given Grade 2, then activities marked only Grade 4 do not appear.
  - Given Duration changed from 5 to 8, then Target Date recalculates and dependent successors shift. *(dependency propagation `TBD` — must be confirmed)*
  - Given 2 rows selected and Remove pressed, then a confirmation dialog appears and nothing is removed until confirmed.

### SCR-090 — Activity Detail

- **Purpose:** The unit of work execution.
- **User Role:** activity owner; PM/Lead with edit rights; approvers read-only.
- **Navigation:** Schedule (SCR-072) row → activity; back to schedule.
- **UI Components:** breadcrumb Project ▸ Stage ▸ Activity; metadata panel (Start Date, Due Date, Status, Assigned to, Closure Date); Sub-Activity table (ID, Template, Sub Activity, Documents, Responsibility, Action); document chips with type and size; comment composer; action buttons.
- **Data Displayed:** activity metadata, sub-activities, attached documents, comment thread, approval state.
- **User Inputs:** comment text, document uploads, sub-activity completion ticks, assignee.
- **Actions:** Mark as Completed, Attach Document, Add Comment, Add Team Member, Send For Approval, View Review Request.
- **Validation:** mandatory sub-activities complete; required documents present; completion comment when configured.
- **Loading:** `RECOMMENDED`. **Empty:** `RECOMMENDED` "No sub-activities". **Error:** upload failure `RECOMMENDED`.
- **Success:** SCR-095 modal + SCR-096 toast.
- **Blocked state:** SCR-097 "Not Approved yet".
- **Permissions:** Task & Activities.Edit for the owner; .View otherwise.
- **API:** ACTIVITY-API-002/003/004, FILE-API-001, COMMENT-API-001, APPROVAL-API-001.
- **Acceptance Criteria:**
  - Given a mandatory sub-activity is incomplete, when Mark as Completed is pressed, then completion is refused with a specific message.
  - Given approval is pending, when Mark as Completed is pressed, then the "Not Approved yet" dialog is shown.
  - Given completion succeeds, then the successor activity's status becomes started and its owner is notified.

### SCR-171 — Roles & Permissions · Matrix editor

- **Purpose:** Define what a role can do per module.
- **User Role:** Admin (Roles & Permissions.Edit)
- **UI Components:** role name header; description; "Select All Permissions"; matrix rows = 8 modules, columns = View, Create, Edit, Delete, Approve; Save Changes / Cancel.
- **Validation:** `RECOMMENDED` — Create/Edit/Delete/Approve shall imply and require View; the Admin role shall not be able to remove its own Roles & Permissions.Edit (lock-out protection).
- **Error:** save conflict if another admin edited concurrently `RECOMMENDED`.
- **Success:** toast.
- **API:** ROLE-API-002.
- **Acceptance Criteria:**
  - Given Create is ticked and View is not, when Save is pressed, then View is auto-ticked or a validation error is raised.
  - Given permissions are saved, then affected users' next API call reflects the new rights without requiring re-login. *(or a documented session-refresh rule — `TBD`)*

### SCR-157 — Import Users · Validation result

- **Purpose:** Show a per-row verdict before committing an import.
- **UI Components:** summary line "40 of 45 previewed rows valid · 5 require attention"; table with Row No, Employee ID, Name, Phone, Email, Company, Department, Role, Status (Valid/Invalid), Error; Cancel / Reupload / Import User.
- **Validation rules surfaced:** "Department not found", missing required columns, malformed email, duplicate ID.
- **Empty:** file parsed but zero rows `RECOMMENDED`.
- **Error:** unparsable file `RECOMMENDED`.
- **API:** USER-API-005 (validate), USER-API-006 (commit).
- **Acceptance Criteria:**
  - Given a file with 45 rows of which 5 fail, then the summary and per-row errors match exactly.
  - Given Import is pressed, then only valid rows are created *(pending confirmation of partial-import policy)* and a result summary is shown.

### SCR-243 — Change Project Manager

- **Purpose:** Governed reassignment of project ownership.
- **UI Components:** read-only Project Name, Current Project Manager; Effective From date; New Project Manager picker; Reason textarea; Update Project Manager / Cancel.
- **Validation:** New PM ≠ Current PM; New PM must hold the Project Manager role; Reason required; Effective From ≥ today `INFERRED`.
- **Success:** SCR-244 confirmation then SCR-245 toast.
- **API:** ADMIN-API-001.
- **Acceptance Criteria:** Given a valid new PM and reason, when confirmed, then the project's owner changes, both users are notified, and an audit record captures actor, before/after and reason.

### SCR-283 — Ticket Detail

- **Purpose:** Work a support ticket to resolution.
- **UI Components:** left metadata rail (Project, Raised By, Ticket ID, Priority, Current Status, Created On, Resolved On); Issue Description; Attachments list with type/size and Download; Recent Log Timeline; Comments thread; comment composer with attachment dropzone; Resolve / Escalate.
- **Validation:** resolution summary required on Resolve; Escalated To + Reason required on Escalate.
- **API:** TICKET-API-003/004/005.
- **Acceptance Criteria:** Given Resolve is confirmed with a summary, then status becomes Resolved, Resolved On is stamped, the timeline gains "Ticket resolved by …", and the raiser is notified.

---

# 10. Data Requirements

## 10.1 Entity model

```
User ──< ProjectMember >── Project ──< ProjectActivity >──< ProjectSubActivity
 │                            │              │
 │                            │              └──< Evaluation >── EvaluationItem
 │                            ├──< ApprovalRequest >──< ApprovalLevel >──< ApprovalDecision
 │                            ├──< Revision >── (own ApprovalRequest)
 │                            ├──< Attachment
 │                            ├──< ActivityLog
 │                            └──< Ticket >──< TicketComment / TicketEvent
Role ──< RolePermission >── Module
Brand ──< ProductCategory ──< ProductSubCategory ──< Model
ProjectDetailTemplateField / TeamTemplateRole / ApprovalTemplateLevel
StageTemplate ──< ActivityTemplate ──< SubActivityTemplate
Setting (key/value by group)
Notification / NotificationPreference
```

## 10.2 Field-level definitions

**Legend for Source:** `F` = confirmed in Figma · `I` = inferred · `T` = TBD

### User

| Entity | Field | Type | Required | Description | Source |
|---|---|---|---|---|---|
| User | id | UUID | Y | PK | I |
| User | employee_id | String(20) | Y | `EMP-#####`, unique | F |
| User | full_name | String(120) | Y | | F |
| User | email | String(180) | Y | Unique, login identifier | F |
| User | username | String(60) | N | Alternate login identifier | F |
| User | phone | String(20) | N | e.g. "+91 21098765" | F |
| User | company | String(120) | Y | e.g. "Finance Corp" | F |
| User | department | FK Department | Y | | F |
| User | role_id | FK Role | Y | Platform role | F |
| User | account_status | Enum(Active, Inactive, Pending) | Y | | F |
| User | invitation_status | Enum(Not Sent, Sent, Accepted, Expired) | N | | F (partial) |
| User | invitation_expires_at | Timestamp | N | "Invitation Link Valid for" | F |
| User | password_hash | String | Y | | I |
| User | must_change_password | Boolean | N | Temp-password flow | I |
| User | last_login_at | Timestamp | N | | T |
| User | avatar_url | String | N | Initials shown in design | I |

### Project

| Entity | Field | Type | Required | Description | Source |
|---|---|---|---|---|---|
| Project | id | UUID | Y | | I |
| Project | project_code | String(20) | Y | `PRJ-#####`, unique | F |
| Project | name | String(150) | Y | e.g. "Alpha One" | F |
| Project | short_code | String(10) | N | e.g. "A1" | F |
| Project | brand_id | FK Brand | Y | | F |
| Project | product_category_id | FK | Y | | F |
| Project | product_sub_category_id | FK | Y | | F |
| Project | model_id | FK Model | Y | "Base Model" | F |
| Project | development_grade | Enum(Grade 1..5) | Y | Drives schedule generation | F |
| Project | priority | Enum(High, Medium, Low) | Y | | F |
| Project | start_date | Date | Y | | F |
| Project | due_date | Date | Y | | F |
| Project | requested_by_customer | String(120) | N | | F |
| Project | po_type | String(60) | N | "Final PO", "Sample PO", "Internal PO"… | F |
| Project | industry | String(60) | N | Admin list shows "Education", "Retail"… | F |
| Project | description | Text | N | Rich text | F |
| Project | rfq_document_id | FK Attachment | Y | | F |
| Project | status | Enum (see FR-021) | Y | | F |
| Project | current_revision | String(10) | N | "Rev 1", "Rev 2.2" | F |
| Project | owner_user_id | FK User | Y | Project Manager | F |
| Project | budget_amount | Decimal | N | Implied by "Budget Threshold Reached" | T |
| Project | archived_at | Timestamp | N | Archiving settings | I |
| Project | custom_field_values | JSON | N | From Project Detail Template | I |

### ProjectMember

| Entity | Field | Type | Required | Description | Source |
|---|---|---|---|---|---|
| ProjectMember | project_id / user_id | FK | Y | | F |
| ProjectMember | team_role_id | FK TeamTemplateRole | Y | e.g. Software Engineer | F |
| ProjectMember | department | String | Y | Displayed in table | F |
| ProjectMember | engagement | Enum(Part Time, Full Time) | Y | | F |
| ProjectMember | replaced_by_admin | Boolean | N | Annotation seen in design | F |
| ProjectMember | replaced_reason | Text | N | | F |

### ProjectActivity

| Entity | Field | Type | Required | Description | Source |
|---|---|---|---|---|---|
| ProjectActivity | activity_code | String(20) | Y | `MT-###` in schedules, `ACT-#####` in settings — **inconsistent, `TBD`** | F |
| ProjectActivity | project_id / stage_id | FK | Y | | F |
| ProjectActivity | template_activity_id | FK | N | Provenance | I |
| ProjectActivity | name | String(150) | Y | | F |
| ProjectActivity | owner_user_id | FK User | Y | "Responsibility" | F |
| ProjectActivity | start_date / target_date / completion_date | Date | Y/Y/N | | F |
| ProjectActivity | duration_days | Integer | Y | | F |
| ProjectActivity | delay_days | Integer | N | Computed | F |
| ProjectActivity | previous_activity_id | FK self | N | Dependency | F |
| ProjectActivity | status | Enum(To-Do, In Progress, Completed, Delay, Reopened) | Y | | F |
| ProjectActivity | is_mandatory | Boolean | Y | "Stage cannot close until completed" | F |
| ProjectActivity | requires_evaluation | Boolean | N | Evaluation-type activities | I |
| ProjectActivity | is_deleted / deleted_at | Boolean/TS | N | Soft delete (restore exists) | I |
| ProjectActivity | reopened_reason | Text | N | | F |

### ProjectSubActivity

| Field | Type | Required | Description | Source |
|---|---|---|---|---|
| sub_activity_code | String(20) | Y | `SP-###` | F |
| activity_id | FK | Y | | F |
| name | String(150) | Y | | F |
| is_mandatory | Boolean | Y | | F |
| owner_user_id | FK User | Y | "Responsibility" | F |
| reference_document_id | FK Attachment | N | | F |
| status | Enum(Open, Completed) | Y | | I |
| completed_at / completed_by | TS / FK | N | | I |

### ApprovalRequest / ApprovalLevel / ApprovalDecision

| Entity | Field | Type | Required | Description | Source |
|---|---|---|---|---|---|
| ApprovalRequest | approval_code | String(20) | Y | `APR-#####` | F |
| ApprovalRequest | subject_type | Enum(Project, Activity, Revision, ProjectDrop) | Y | | F |
| ApprovalRequest | subject_id | UUID | Y | | I |
| ApprovalRequest | mode | Enum(Sequential, Parallel) | Y | From settings | F |
| ApprovalRequest | status | Enum(Pending, Approved, Rejected, Cancelled) | Y | | F |
| ApprovalRequest | requested_by / requested_on | FK / TS | Y | | F |
| ApprovalLevel | level_no | Integer | Y | 1..4+ | F |
| ApprovalLevel | required_approvers | Integer | Y | | F |
| ApprovalDecision | approver_user_id | FK User | Y | | F |
| ApprovalDecision | department | String | N | Displayed | F |
| ApprovalDecision | status | Enum(Pending, Approved, Rejected) | Y | | F |
| ApprovalDecision | decided_on | Timestamp | N | "30 Jul 2026, 10:42" | F |
| ApprovalDecision | comments | Text | N | Mandatory on reject when configured | F |
| ApprovalDecision | replaced_by_admin | Boolean | N | | F |

### Evaluation

| Field | Type | Required | Description | Source |
|---|---|---|---|---|
| activity_id | FK | Y | | F |
| type | Enum(Self, Final) | Y | | F |
| total_score | Integer | N | e.g. 80 | F |
| status | Enum(Pending, Completed, Approved) | Y | | F |
| EvaluationItem.work_item | String(150) | Y | e.g. "Gate Approval" | F |
| EvaluationItem.score | Integer | N | Scale `TBD` | F |
| EvaluationItem.evaluation | Enum(Pending, Approved, Completed, Rejected) | Y | | F |
| EvaluationItem.comments | Text | N | | F |
| EvaluationItem.attachment_id | FK | N | | F |

### Revision

| Field | Type | Required | Description | Source |
|---|---|---|---|---|
| revision_no | String(10) | Y | "Revision 1" / "Rev 1.1" | F |
| project_id | FK | Y | | F |
| type | Enum(Project Approval, Revision Request) | Y | | F |
| submitted_by / submitted_on | FK / TS | Y | | F |
| status | Enum(Pending, Approved, Rejected) | Y | | F |
| justification_document_id | FK | N | | F |
| snapshot | JSON | Y | Pre/post schedule baseline | I |

### Ticket

| Field | Type | Required | Description | Source |
|---|---|---|---|---|
| ticket_code | String(12) | Y | `TKT-####` | F |
| project_id | FK | N | | F |
| raised_by | FK User | Y | | F |
| issue_category | String(60) | Y | | F |
| issue_title | String(150) | Y | | F |
| description | Text | Y | | F |
| priority | Enum(High, Medium, Low) | Y | | F |
| send_to | FK User/Group | Y | | F |
| status | Enum(Open, In Progress, Escalated, Resolved) | Y | | F |
| escalated_to / escalated_on / escalation_reason | FK / TS / Text | N | | F |
| resolution_summary / resolved_on | Text / TS | N | | F |

### Master data

| Entity | Fields | Source |
|---|---|---|
| Brand | brand_code (`BRD-#####`), brand_name, status, created/updated | F |
| ProductCategory | product_code (`PRC-#####`), name, brand_id, status | F |
| ProductSubCategory | code (`PRS-#####`), name, product_category_id, brand_id, status | F |
| Model | model_code (`MDL-#####`), description, sub_category_id, category_id, brand_id, status | F |
| Department | name (Finance, HR, Engineering, Design, Marketing, Operations, R&D, IT, Manufacturing, Sales, Customer Support, Quality Assurance, Product, Accounting and Finance) | F |

### Templates

| Entity | Fields | Source |
|---|---|---|
| ProjectDetailTemplateField | field_name, field_type(Text/Text Area/Dropdown/Date Selector/File Upload), placeholder, default_value, is_required, data_source(Master Data / Custom), options[], sort_order | F |
| TeamTemplateRole | role_name, is_mandatory, min_members, max_members | F |
| ApprovalTemplateLevel | level_no, required_approvers, allowed_role_ids[], comments_required | F |
| StageTemplate | stage_name, stage_order | F |
| ActivityTemplate | name, owner_role_id, duration_days, previous_activity_id, is_mandatory, grades[] | F |
| SubActivityTemplate | name, owner_role_id, duration_days, is_mandatory, reference_document_id | F |

### Settings — all settings are key/value grouped by General, Project, Task & Activity, Approval, Notification, ID & Format (see FR-130..135 for the complete key list, all `FIGMA CONFIRMED`).

## 10.3 Data gaps

| Gap | Impact | Marker |
|---|---|---|
| No budget entity despite budget-threshold notification and "Allocate Project Budget"/"Sample Budget Approval" activities | Cannot implement FR-070 budget alert | `TBD` |
| No timesheet entity despite "Timesheet entry" completion requirement | Setting is unimplementable | `TBD` |
| Activity code inconsistency (`MT-###` vs `ACT-#####`) | ID strategy ambiguous | `TBD` |
| Revision numbering (`Rev 1` vs `Rev 1.1`) | Scheme undefined | `TBD` |
| Evaluation score scale / weighting / pass mark | Cannot validate | `TBD` |
| "Add New Category" on Timeline | Unknown entity | `TBD` |
| Organisation/tenant model — single org or multi-tenant? | Affects the entire schema | `TBD` |

---

# 11. API Requirements

> All endpoints are `PROPOSED` (inferred from screens); none is confirmed to exist. Auth: Bearer JWT unless stated. All list endpoints support `?page&pageSize&search&sort&filters`.

| API ID | Module | Method | Endpoint | Purpose | Request | Response | Auth | Status |
|---|---|---|---|---|---|---|---|---|
| AUTH-API-001 | M01 | POST | /api/auth/login | Sign in | {identifier, password, remember} | {accessToken, refreshToken, user, permissions} | No | PROPOSED |
| AUTH-API-002 | M01 | POST | /api/auth/logout | Sign out | — | 204 | Yes | PROPOSED |
| AUTH-API-003 | M01 | POST | /api/auth/refresh | Refresh token | {refreshToken} | {accessToken} | No | PROPOSED |
| AUTH-API-004 | M01 | POST | /api/auth/forgot-password | Issue OTP | {email} | 202 | No | PROPOSED |
| AUTH-API-005 | M01 | POST | /api/auth/verify-otp | Verify code | {email, code} | {resetToken} | No | PROPOSED |
| AUTH-API-006 | M01 | POST | /api/auth/reset-password | Set password | {resetToken, password} | 204 | No | PROPOSED |
| AUTH-API-007 | M01 | POST | /api/auth/resend-otp | Resend code | {email} | 202 | No | PROPOSED |
| AUTH-API-008 | M01 | POST | /api/auth/accept-invitation | Activate account | {inviteToken, password} | {accessToken} | No | PROPOSED |
| AUTH-API-009 | M01 | GET | /api/auth/me | Current user + permissions | — | {user, permissions} | Yes | PROPOSED |
| USER-API-001 | M16 | GET | /api/users | List users | query | paged users | Yes | PROPOSED |
| USER-API-002 | M16 | POST | /api/users | Create user | user + loginSetup | user | Yes | PROPOSED |
| USER-API-003 | M16 | PATCH | /api/users/{id} | Update user | partial | user | Yes | PROPOSED |
| USER-API-004 | M16 | PATCH | /api/users/{id}/status | Activate/deactivate | {status} | user | Yes | PROPOSED |
| USER-API-005 | M16 | POST | /api/users/import/validate | Validate import file | multipart | {summary, rows[]} | Yes | PROPOSED |
| USER-API-006 | M16 | POST | /api/users/import/commit | Commit import | {importId} | {created, skipped} | Yes | PROPOSED |
| USER-API-007 | M16 | POST | /api/users/invitations | Send/resend invitations | {userIds[]} | {sent} | Yes | PROPOSED |
| USER-API-008 | M16 | POST | /api/users/{id}/temp-password | Generate one-time password | — | {password} (shown once) | Yes | PROPOSED |
| USER-API-009 | M16 | GET | /api/users/import/template | Download template | — | file | Yes | PROPOSED |
| ROLE-API-001 | M17 | GET | /api/roles | List roles + counts | — | roles[] | Yes | PROPOSED |
| ROLE-API-002 | M17 | PUT | /api/roles/{id}/permissions | Save matrix | {module:{action:bool}} | role | Yes | PROPOSED |
| MASTER-API-001 | M18 | GET/POST/PATCH/DELETE | /api/master/brands | Brand CRUD | — | — | Yes | PROPOSED |
| MASTER-API-002 | M18 | GET/POST/PATCH/DELETE | /api/master/product-categories | Category CRUD (filter by brand) | — | — | Yes | PROPOSED |
| MASTER-API-003 | M18 | GET/POST/PATCH/DELETE | /api/master/product-sub-categories | Sub-category CRUD | — | — | Yes | PROPOSED |
| MASTER-API-004 | M18 | GET/POST/PATCH/DELETE | /api/master/models | Model CRUD | — | — | Yes | PROPOSED |
| MASTER-API-005 | M18 | POST | /api/master/{entity}/import/validate | Validate | multipart | {summary, rows[]} | Yes | PROPOSED |
| MASTER-API-006 | M18 | POST | /api/master/{entity}/import/commit | Commit | {importId} | result | Yes | PROPOSED |
| MASTER-API-007 | M18 | GET | /api/master/summary | Hub counts + last updated | — | cards[] | Yes | PROPOSED |
| MASTER-API-008 | M18 | GET | /api/master/departments | Departments | — | list | Yes | PROPOSED |
| TEMPLATE-API-001 | M19 | GET/PUT | /api/templates/project-fields | Detail template | fields[] | fields[] | Yes | PROPOSED |
| TEMPLATE-API-002 | M19 | GET/PUT | /api/templates/team-roles | Team template | roles[] | roles[] | Yes | PROPOSED |
| TEMPLATE-API-003 | M19 | GET/PUT | /api/templates/approval-levels | Approval template | levels[] | levels[] | Yes | PROPOSED |
| TEMPLATE-API-004 | M19 | GET | /api/templates/schedule?grade= | Resolve WBS for a grade | — | stages[activities[subactivities[]]] | Yes | PROPOSED |
| TEMPLATE-API-005 | M19 | POST/PATCH/DELETE | /api/templates/stages | Stage CRUD | — | — | Yes | PROPOSED |
| TEMPLATE-API-006 | M19 | POST/PATCH/DELETE | /api/templates/activities | Activity CRUD | — | — | Yes | PROPOSED |
| TEMPLATE-API-007 | M19 | POST/PATCH/DELETE | /api/templates/sub-activities | Sub-activity CRUD | — | — | Yes | PROPOSED |
| TEMPLATE-API-008 | M19 | POST | /api/templates/publish | Publish a draft template | {templateId} | version | Yes | PROPOSED |
| PROJECT-API-001 | M04 | POST | /api/projects | Create draft | header fields | project | Yes | PROPOSED |
| PROJECT-API-002 | M04 | PUT | /api/projects/{id}/team | Save team | members[] | team | Yes | PROPOSED |
| PROJECT-API-003 | M04 | PUT | /api/projects/{id}/schedule | Save schedule | activities[] | schedule | Yes | PROPOSED |
| PROJECT-API-004 | M04 | PUT | /api/projects/{id}/approvers | Save approvers | levels[] | approval | Yes | PROPOSED |
| PROJECT-API-005 | M04 | POST | /api/projects/{id}/submit | Submit for approval | — | project | Yes | PROPOSED |
| PROJECT-API-006 | M05 | GET | /api/projects | List/portfolio | query | paged | Yes | PROPOSED |
| PROJECT-API-007 | M06 | GET | /api/projects/{id} | Project detail | — | project | Yes | PROPOSED |
| PROJECT-API-008 | M06 | PATCH | /api/projects/{id} | Update details | partial | project | Yes | PROPOSED |
| PROJECT-API-009 | M05 | POST | /api/projects/{id}/drop | Request drop | {reason} | approvalRequest | Yes | PROPOSED |
| PROJECT-API-010 | M06 | GET | /api/projects/{id}/timeline | Timeline buckets | ?from&to | weeks[] | Yes | PROPOSED |
| PROJECT-API-011 | M13 | GET | /api/projects/{id}/logs | Activity feed | query | paged | Yes | PROPOSED |
| PROJECT-API-012 | M12 | GET | /api/projects/{id}/files | File register | query | paged | Yes | PROPOSED |
| ACTIVITY-API-001 | M08 | GET | /api/projects/{id}/activities | Schedule tree | — | stages[] | Yes | PROPOSED |
| ACTIVITY-API-002 | M08 | GET | /api/activities/{id} | Activity detail | — | activity | Yes | PROPOSED |
| ACTIVITY-API-003 | M08 | PATCH | /api/activities/{id} | Update (dates, owner, status) | partial | activity | Yes | PROPOSED |
| ACTIVITY-API-004 | M08 | POST | /api/activities/{id}/complete | Complete | {comment} | activity + successor | Yes | PROPOSED |
| ACTIVITY-API-005 | M08 | POST | /api/activities/{id}/reassign | Reassign | {userId} | activity | Yes | PROPOSED |
| ACTIVITY-API-006 | M08 | POST/PATCH/DELETE | /api/activities/{id}/sub-activities | Sub-activity CRUD | — | — | Yes | PROPOSED |
| ACTIVITY-API-007 | M21 | POST | /api/activities/{id}/reopen | Reopen | {reason} | activity | Yes | PROPOSED |
| ACTIVITY-API-008 | M21 | POST | /api/activities/restore | Restore soft-deleted | {ids[], reason} | result | Yes | PROPOSED |
| EVAL-API-001 | M09 | GET | /api/activities/{id}/evaluation | Get self+final | — | evaluation | Yes | PROPOSED |
| EVAL-API-002 | M09 | PUT | /api/activities/{id}/evaluation/self | Save self evaluation | items[] | evaluation | Yes | PROPOSED |
| EVAL-API-003 | M09 | PUT | /api/activities/{id}/evaluation/final | Save final evaluation | items[] | evaluation | Yes | PROPOSED |
| APPROVAL-API-001 | M10 | POST | /api/approvals | Create request | {subjectType, subjectId, levels[]} | approvalRequest | Yes | PROPOSED |
| APPROVAL-API-002 | M10 | GET | /api/approvals/my | My pending approvals | — | list | Yes | PROPOSED |
| APPROVAL-API-003 | M10 | POST | /api/approvals/{id}/decide | Approve/Reject | {decision, comment} | approvalRequest | Yes | PROPOSED |
| APPROVAL-API-004 | M10 | GET | /api/approvals/{subjectType}/{subjectId}/history | History | — | rounds[] | Yes | PROPOSED |
| APPROVAL-API-005 | M21 | POST | /api/approvals/{id}/replace-approver | Replace | {oldUserId, newUserId, reason} | approvalRequest | Yes | PROPOSED |
| APPROVAL-API-006 | M10 | POST | /api/approvals/delegations | Set delegation | {proxyUserId, from, to} | delegation | Yes | PROPOSED |
| REVISION-API-001 | M11 | POST | /api/projects/{id}/revisions | Open revision draft | — | revision | Yes | PROPOSED |
| REVISION-API-002 | M11 | PUT | /api/revisions/{id} | Save revised schedule | activities[] | revision | Yes | PROPOSED |
| REVISION-API-003 | M11 | POST | /api/revisions/{id}/submit | Submit for approval | {approvers[], documentId} | approvalRequest | Yes | PROPOSED |
| REVISION-API-004 | M11 | GET | /api/projects/{id}/revisions | Revision history | — | list | Yes | PROPOSED |
| ADMIN-API-001 | M21 | POST | /api/admin/projects/{id}/change-manager | Change PM | {newUserId, effectiveFrom, reason} | project | Yes | PROPOSED |
| ADMIN-API-002 | M21 | POST | /api/admin/projects/{id}/replace-member | Replace member | {roleId, oldUserId, newUserId, reason} | team | Yes | PROPOSED |
| TICKET-API-001 | M15 | GET | /api/tickets | List by status | query | paged + counts | Yes | PROPOSED |
| TICKET-API-002 | M15 | POST | /api/tickets | Raise ticket | multipart | ticket | Yes | PROPOSED |
| TICKET-API-003 | M15 | GET | /api/tickets/{id} | Detail + timeline | — | ticket | Yes | PROPOSED |
| TICKET-API-004 | M15 | POST | /api/tickets/{id}/resolve | Resolve | {summary} | ticket | Yes | PROPOSED |
| TICKET-API-005 | M15 | POST | /api/tickets/{id}/escalate | Escalate | {escalatedTo, reason} | ticket | Yes | PROPOSED |
| TICKET-API-006 | M15 | POST | /api/tickets/{id}/comments | Comment | multipart | comment | Yes | PROPOSED |
| SETTINGS-API-001..006 | M20 | GET/PUT | /api/settings/{general\|project\|task\|approval\|notification\|id-format} | Read/write settings groups | key/values | settings | Yes | PROPOSED |
| FILE-API-001 | M12 | POST | /api/files | Upload | multipart | {id, name, size, mime, url} | Yes | PROPOSED |
| FILE-API-002 | M12 | GET | /api/files/{id} | Download (signed URL) | — | redirect/stream | Yes | PROPOSED |
| FILE-API-003 | M12 | DELETE | /api/files/{id} | Delete | — | 204 | Yes | PROPOSED |
| COMMENT-API-001 | M08 | POST | /api/comments | Add comment to subject | {subjectType, subjectId, body, attachments[]} | comment | Yes | PROPOSED |
| NOTIF-API-001 | M14 | GET | /api/notifications | List | query | paged | Yes | PROPOSED |
| NOTIF-API-002 | M14 | POST | /api/notifications/read | Mark read | {ids[]} | 204 | Yes | PROPOSED |
| DASH-API-001 | M02 | GET | /api/dashboard/pm | PM dashboard payload | — | widgets | Yes | PROPOSED |
| DASH-API-002 | M02 | GET | /api/dashboard/admin | Admin dashboard payload | — | widgets | Yes | PROPOSED |
| DASH-API-003 | M03 | GET | /api/me/todo | To-do + approvals + attention | — | groups | Yes | PROPOSED |
| SEARCH-API-001 | M23 | GET | /api/search?q= | Global search | — | grouped results | Yes | PROPOSED — scope `TBD` |
| REPORT-API-001 | M22 | GET | /api/reports/... | Reports | — | — | Yes | `TBD` |

---

# 12. Business Rules

| Rule ID | Module | Rule | Trigger | Expected Behaviour | Source |
|---|---|---|---|---|---|
| BR-001 | M04 | Schedule contents are determined by the project's Development Grade | Entering wizard step 3 | Only template activities whose grade set includes the project grade are materialised | `FIGMA CONFIRMED` |
| BR-002 | M04 | Project ID is system-generated from the configured ID format | Project creation | `PRJ-#####` with configured padding and sequence start | `FIGMA CONFIRMED` |
| BR-003 | M04 | Submitting a project locks the schedule baseline | Submit for Approval | Direct schedule edits are refused; changes require a Revision | `INFERRED` |
| BR-004 | M08 | An activity cannot be completed while an approval is outstanding | Mark as Completed | Show "Not Approved yet" and refuse | `FIGMA CONFIRMED` |
| BR-005 | M08 | Completing an activity automatically starts its successor | Activity completed | Successor status → started; owner notified | `FIGMA CONFIRMED` |
| BR-006 | M08 | Mandatory sub-activities must be complete before the parent completes | Mark as Completed | Refuse with message | `INFERRED` |
| BR-007 | M19 | A mandatory activity blocks stage closure | Stage close | "Stage cannot close until completed" | `FIGMA CONFIRMED` |
| BR-008 | M10 | Sequential mode activates level *n+1* only after level *n* is satisfied | Level satisfied | Next level's rows move to Pending | `FIGMA CONFIRMED` |
| BR-009 | M10 | Parallel mode notifies all approvers simultaneously | Submission, when enabled | All levels active at once | `FIGMA CONFIRMED` (setting) |
| BR-010 | M10 | A level is satisfied when its Required Approvers count of approvals is met | Each decision | Level status resolves | `FIGMA CONFIRMED` |
| BR-011 | M10 | Rejection requires a comment when the setting is on | Reject | Block until comment supplied | `FIGMA CONFIRMED` |
| BR-012 | M10 | Approval reminders fire after N days; auto-escalation after M days | Elapsed time | Notify / escalate | `FIGMA CONFIRMED` (3 / 7 default) |
| BR-013 | M11 | Post-baseline schedule changes require an approved Revision Request | Edit attempt | Route through revision flow | `FIGMA CONFIRMED` |
| BR-014 | M11 | A rejected revision leaves the prior baseline in force | Rejection | No schedule change | `FIGMA CONFIRMED` |
| BR-015 | M05 | Dropping a project requires a reason and approval | Drop action | Create approval request; status unchanged until approved | `FIGMA CONFIRMED` |
| BR-016 | M21 | Admin interventions require a mandatory reason and confirmation | Change PM / Replace member / Replace approver / Reopen / Restore | Persist reason; write audit record; annotate row | `FIGMA CONFIRMED` |
| BR-017 | M21 | Replaced rows are permanently annotated "Replaced By Admin" | Replacement | Visible in Team and Approval tables | `FIGMA CONFIRMED` |
| BR-018 | M16 | Employee ID and email must be unique | User create/import | Reject duplicates | `INFERRED` |
| BR-019 | M16 | Import commits only after an explicit validate step | Import | Two-phase validate → commit | `FIGMA CONFIRMED` |
| BR-020 | M18 | Master data is strictly hierarchical | Selection | Sub-category ⊂ category ⊂ brand; model ⊂ sub-category | `FIGMA CONFIRMED` |
| BR-021 | M20 | Project delay is flagged past the configured threshold (default 14 days) | Nightly / on view | Status shows `Delay` | `FIGMA CONFIRMED` |
| BR-022 | M20 | Completed projects archive after N days (default 90) when enabled | Scheduled job | Project archived | `FIGMA CONFIRMED` |
| BR-023 | M20 | Reopening is permitted only when the corresponding setting is enabled | Reopen attempt | Refuse when disabled | `FIGMA CONFIRMED` |
| BR-024 | M09 | Final evaluation may override self evaluation | Final decision | Both retained and displayed side by side | `FIGMA CONFIRMED` |
| BR-025 | M14 | Notification delivery honours the per-event, per-channel matrix | Any event | Dispatch only on enabled channels | `FIGMA CONFIRMED` |
| BR-026 | M17 | A permission-less module is hidden and its APIs refuse the call | Any request | 403 | `RECOMMENDED` |
| BR-027 | M18 | Master-data records referenced by projects cannot be hard-deleted | Delete | Deactivate instead | `RECOMMENDED` |
| BR-028 | M19 | Template edits must not retroactively alter live projects | Template save | Version the template; live projects keep their version | `RECOMMENDED` — **decision required** |
| BR-029 | M15 | Escalation requires an escalation target and a reason | Escalate | Block otherwise | `FIGMA CONFIRMED` |
| BR-030 | M01 | Passwords must satisfy ≥8 chars, 1 uppercase, 1 number, 1 special | Set/reset password | Enforce and show live feedback | `FIGMA CONFIRMED` |

---

# 13. Validation Requirements

| Rule ID | Module | Field / Object | Rule | Trigger | Expected Behaviour |
|---|---|---|---|---|---|
| VR-001 | M01 | Email | RFC-valid format | blur/submit | Inline error |
| VR-002 | M01 | Password | ≥8, 1 upper, 1 number, 1 special | keystroke | Live checklist; submit disabled until met |
| VR-003 | M01 | Confirm Password | Must equal New Password | blur | Inline error |
| VR-004 | M01 | OTP | Exactly 6 numeric digits | input | Auto-advance per box; submit disabled until complete |
| VR-005 | M04 | Project Name | Required, 3–150 chars, unique per org `RECOMMENDED` | submit | Inline error |
| VR-006 | M04 | Product Category/Sub-Category/Model | Required; must form a valid hierarchy chain | change | Downstream dropdowns reset and refilter |
| VR-007 | M04 | Start / Due Date | Both required; Due ≥ Start | change | Inline error |
| VR-008 | M04 | Development Grade | Required, ∈ {Grade 1..5} | submit | Inline error |
| VR-009 | M04 | RFQ Document | Required; PDF/DOCX/XLSX; ≤25 MB | on select | Reject with reason |
| VR-010 | M04 | Team roles | Every mandatory role filled; members within min/max | Next | Block progression |
| VR-011 | M04 | Duration (Days) | Integer ≥ 1 | blur | Inline error |
| VR-012 | M04 | Approvers | Count per level ≥ Required Approvers; approver role ∈ allowed roles; no duplicate approver on a level | Submit | Block with message |
| VR-013 | M08 | Completion comment | Required when "Require Completion Comment" enabled | Complete | Block |
| VR-014 | M08 | Mandatory sub-activities | All complete | Complete | Block |
| VR-015 | M09 | Evaluation items | All items evaluated before completion | Complete | Block |
| VR-016 | M09 | Score | Numeric, within scale (`TBD`) | blur | Inline error |
| VR-017 | M10 | Rejection comment | Required when setting enabled | Reject | Block |
| VR-018 | M11 | Revision | At least one change made; approvers set; justification per policy | Submit | Block |
| VR-019 | M05 | Drop reason | Required, min 10 chars `RECOMMENDED` | Submit | Block |
| VR-020 | M16 | Employee ID | Required, unique, matches configured format | submit | Inline error |
| VR-021 | M16 | Email (user) | Required, unique, valid | submit | Inline error |
| VR-022 | M16 | Phone | Optional; E.164 or configured pattern `TBD` | blur | Inline error |
| VR-023 | M16 | Role / Department / Company | Required | submit | Inline error |
| VR-024 | M16/M18 | Import file | XLSX or CSV; ≤25 MB; required columns present | on upload | Reject with reason |
| VR-025 | M16/M18 | Import rows | Per-row: required fields, FK existence, duplicate detection | Validate | Row marked Invalid with error text |
| VR-026 | M18 | Brand/Category/Sub-Category/Model codes | Required, unique, format-conformant | submit | Inline error |
| VR-027 | M18 | Category → Brand link | Category requires a Brand | submit | Inline error |
| VR-028 | M19 | Field Name | Required, unique within template | submit | Inline error |
| VR-029 | M19 | Custom dropdown options | ≥1 option when Data Source = Custom | submit | Block |
| VR-030 | M19 | Min/Max Members | 1 ≤ Min ≤ Max | submit | Inline error |
| VR-031 | M19 | Stage Order | Positive integer, unique | submit | Inline error |
| VR-032 | M19 | Previous Activity | Must be in the same stage or an earlier one; no cycles | submit | Block with cycle message |
| VR-033 | M19 | Grades | ≥1 grade selected (or All Grades) | submit | Block |
| VR-034 | M20 | Numeric settings (thresholds, days, padding) | Positive integers within sane bounds | Save | Inline error |
| VR-035 | M20 | Logo | PNG/SVG; ≤2 MB; recommended 256×256 | on select | Reject with reason |
| VR-036 | M20 | ID formats | Must contain a sequence placeholder; unique prefix per entity | Save | Inline error |
| VR-037 | M15 | Ticket fields | Category, Priority, Send To, Title, Description required | Submit | Block |
| VR-038 | M15 | Ticket attachment | PDF/DOCX/XLSX ≤25 MB | on select | Reject |
| VR-039 | M21 | Intervention reason | Required on Change PM / Replace / Reopen / Restore | Submit | Block |
| VR-040 | M21 | New PM / member / approver | Must differ from current; must hold the required role | Submit | Block |
| VR-041 | Global | Destructive actions | Confirmation dialog before delete/remove/restore/reopen | Action | Modal shown |
| VR-042 | Global | Concurrent edit | Optimistic-lock version check `RECOMMENDED` | Save | 409 with reload prompt |

---

# 14. Loading / Empty / Error State Matrix

`F` = present in Figma · `R` = RECOMMENDED (must be built, not designed) 

| Screen | Loading | Empty | Error | Offline | Permission Denied | Success |
|---|---|---|---|---|---|---|
| SCR-001 Login | R | n/a | R (F: field-error frame exists) | R | n/a | n/a |
| SCR-006 Forgot Password | R | n/a | R | R | n/a | R |
| SCR-008 Verify Code | R | F (empty boxes) | R | R | n/a | R |
| SCR-010 Reset Password | R | F | F (policy checklist) | R | n/a | F (SCR-013) |
| SCR-020 Create Project · Details | R | F | R | R | R | F (upload success) |
| SCR-024 Teams | R | F | R | R | R | R |
| SCR-028 Schedule | R | R | R | R | R | R |
| SCR-032 Timeline | R | R | R | R | R | n/a |
| SCR-034 Approval | R | F | R | R | R | F (SCR-040 toast) |
| SCR-050 Dashboard | R | R | R | R | R | n/a |
| SCR-055 To-Do List | R | R | R | R | R | n/a |
| SCR-060 Project List | R | R | R | R | R | F (toast) |
| SCR-070 Project Details | R | n/a | R | R | R | R |
| SCR-072 Schedule tab | R | R | R | R | R | F (SCR-096) |
| SCR-074 Recent Logs | R | R | R | R | R | n/a |
| SCR-075 Files | R | R | R | R | R | R |
| SCR-076 Revision | R | R | R | R | R | F |
| SCR-090 Activity detail | R | R | F (SCR-097 blocked) | R | R | F (SCR-095) |
| SCR-109 Self Evaluation | R | F | R | R | R | F (SCR-110) |
| SCR-124 Approval decision | R | n/a | R | R | R | F (SCR-057/058) |
| SCR-137 Revision approval | R | n/a | R | R | R | F (SCR-138) |
| SCR-150 User Management | R | R | R | R | R | F (SCR-158/159) |
| SCR-156 Import Users | R | F | R (F: per-row invalid) | R | R | F |
| SCR-170 Roles | R | R | R | R | R | R |
| SCR-171 Permission matrix | R | n/a | R | R | R | R |
| SCR-180 Settings | R | n/a | R | R | R | F (SCR-187) |
| SCR-190 Master Data hub | R | R | R | R | R | n/a |
| SCR-191 Brands list | R | R | R | R | R | F (SCR-203) |
| SCR-193 Import | R | F | R (F: per-row invalid) | R | R | F |
| SCR-210 Detail Template | R | F (near-empty) | R | R | R | R |
| SCR-223 Stages | R | F (near-empty) | R | R | R | R |
| SCR-226 Activities | R | R | R | R | R | R |
| SCR-240 Admin Projects | R | R | R | R | R | F (SCR-245) |
| SCR-280 Tickets | R | R | R | R | R | R |
| SCR-283 Ticket detail | R | R | R | R | R | R |
| **Global 404 / 500** | — | — | **R** | — | — | — |
| **Session expired** | — | — | **R** | — | — | — |

**Finding:** across 168 screens, Figma contains **zero** dedicated loading, offline, permission-denied, 404 or 500 states, and only a handful of true empty states. This is the single largest design gap.

---

# 15. Responsive Requirements

## 15.1 What Figma confirms

| Aspect | Finding |
|---|---|
| Artboard widths | 1440px and 1444px only |
| Artboard heights | 720px and 900px |
| Tablet designs | **None** |
| Mobile designs | **None** |
| Sidebar | 240px expanded, 72px collapsed — `FIGMA CONFIRMED` (two variants) |
| Content column | 1152px fixed inside a 1200px content area |
| Tables | Fixed-width columns, horizontal-scroll implied by 1280px-wide timeline grids |
| Typography | Ramp from Type@9 to Type@36 — no responsive scaling defined |

## 15.2 Recommended responsive strategy `RECOMMENDED`

| Breakpoint | Behaviour |
|---|---|
| ≥1440px (design target) | As drawn; content max-width 1152px centred |
| 1280–1439px | Sidebar auto-collapses to 72px; tables gain horizontal scroll with sticky first column |
| 1024–1279px | Sidebar becomes an overlay drawer; wizard step tabs scroll; two-column forms → one column |
| 768–1023px (tablet) | Tables switch to a card/list presentation for the primary columns with a "details" expander; timeline switches to a vertical stage list |
| <768px (mobile) | Only a *subset* of the product should be supported: login, To-Do, approvals (approve/reject), activity completion, ticket raise. Full project creation, template configuration and the timeline should be desktop-only. |

## 15.3 Component-level responsive rules `RECOMMENDED`

- **Tables:** sticky header; sticky ID/Name column; horizontal scroll; column-visibility control below 1280px.
- **Modals:** max-width 640px (matches design); full-screen sheet below 768px.
- **Wizard:** step strip becomes a compact "Step 3 of 5" indicator below 1024px.
- **Timeline/Gantt:** horizontal scroll with a pinned activity column; below 1024px offer list view only.
- **Dashboard:** 4-up KPI grid → 2-up → 1-up.

## 15.4 Decision required

**Is mobile in scope at all?** If yes, mobile artboards must be designed before frontend work starts on those modules. If no, the product must state a minimum supported width and show a graceful "best viewed on desktop" notice below it.

---

# 16. Access Control Matrix

The matrix below reflects the **modules and actions the design defines**. Cell values marked `TBD` are those the Figma design does not decide — the permission screens exist but are drawn with an unreadable/unset tick state, so the *default* per role must be confirmed by the client.

| Role | Module | View | Create | Edit | Delete | Approve |
|---|---|---|---|---|---|---|
| **Admin** | Dashboard | ✔ | — | — | — | — |
| Admin | Projects | ✔ | ✔ | ✔ | ✔ | ✔ |
| Admin | Task & Activities | ✔ | ✔ | ✔ | ✔ | ✔ |
| Admin | Approvals | ✔ | ✔ | ✔ | ✔ | ✔ |
| Admin | Users Management | ✔ | ✔ | ✔ | ✔ | — |
| Admin | Roles & Permissions | ✔ | ✔ | ✔ | ✔ | — |
| Admin | Master Data | ✔ | ✔ | ✔ | ✔ | — |
| Admin | System Settings | ✔ | ✔ | ✔ | ✔ | — |
| **CXO** | Dashboard | ✔ | — | — | — | — |
| CXO | Projects | ✔ | `TBD` | `TBD` | ✘ | `TBD` |
| CXO | Task & Activities | ✔ | ✘ | ✘ | ✘ | `TBD` |
| CXO | Approvals | ✔ | ✘ | ✘ | ✘ | ✔ `INFERRED` |
| CXO | Users Management | `TBD` | ✘ | ✘ | ✘ | — |
| CXO | Roles & Permissions | `TBD` | ✘ | ✘ | ✘ | — |
| CXO | Master Data | `TBD` | ✘ | ✘ | ✘ | — |
| CXO | System Settings | `TBD` | ✘ | ✘ | ✘ | — |
| **Project Manager** | Dashboard | ✔ | — | — | — | — |
| Project Manager | Projects | ✔ | ✔ | ✔ | `TBD` | `TBD` |
| Project Manager | Task & Activities | ✔ | ✔ | ✔ | ✔ | ✔ |
| Project Manager | Approvals | ✔ | ✔ | `TBD` | ✘ | ✔ |
| Project Manager | Users Management | ✘ | ✘ | ✘ | ✘ | — |
| Project Manager | Roles & Permissions | ✘ | ✘ | ✘ | ✘ | — |
| Project Manager | Master Data | ✔ (read for pickers) | ✘ | ✘ | ✘ | — |
| Project Manager | System Settings | `TBD` | ✘ | ✘ | ✘ | — |
| **Project Lead** | Dashboard | ✔ | — | — | — | — |
| Project Lead | Projects | ✔ | ✘ | `TBD` | ✘ | ✘ |
| Project Lead | Task & Activities | ✔ | ✔ | ✔ | `TBD` | `TBD` |
| Project Lead | Approvals | ✔ | ✔ | ✘ | ✘ | `TBD` |
| Project Lead | Users/Roles/Master/Settings | ✘ | ✘ | ✘ | ✘ | — |
| **Engineer** | Dashboard | ✔ | — | — | — | — |
| Engineer | Projects | ✔ (own only) | ✘ | ✘ | ✘ | ✘ |
| Engineer | Task & Activities | ✔ (assigned) | `TBD` | ✔ (own) | ✘ | ✘ |
| Engineer | Approvals | ✔ (own requests) | ✔ | ✘ | ✘ | ✘ |
| Engineer | Users/Roles/Master/Settings | ✘ | ✘ | ✘ | ✘ | — |

**Additional access rules `RECOMMENDED`:**
- Record-level scoping: a user who is not an Admin/CXO sees only projects where they are the owner, a team member, or an approver.
- The "Approve" action must additionally check that the user is a *named approver on the active level*, not merely that their role has Approvals.Approve.
- Admin governance actions (Change PM, Replace, Reopen, Restore) should be a distinct permission, not implied by Projects.Edit. `RECOMMENDED`
- Export is not modelled anywhere; if reports/exports are built, an Export action must be added to the matrix.

---

# 17. Non-Functional Requirements

## Performance
- `REQUIRED` List screens (projects, users, tickets, master data) shall return the first page in ≤500 ms server time for 100k records, with server-side pagination, filtering and sorting.
- `REQUIRED` The schedule tree for a project of up to 500 activities shall render in ≤2 s.
- `RECOMMENDED` Timeline/Gantt shall virtualise rows and week columns.
- `RECOMMENDED` Time-to-interactive ≤3 s on a 10 Mbps connection.

## Security
- `REQUIRED` Passwords stored with a modern adaptive hash (Argon2id or bcrypt cost ≥12). **This conflicts with the "Reveal Password" screen — see FR-094; must be resolved.**
- `REQUIRED` All traffic over TLS 1.2+; HSTS.
- `REQUIRED` Server-side authorisation on every endpoint; never rely on hidden UI.
- `REQUIRED` OTP codes: 6 digits, single-use, short TTL, rate-limited issuance and verification, constant-time comparison.
- `REQUIRED` File uploads: MIME sniffing (not extension trust), size caps, antivirus scan, storage outside the web root, signed time-limited download URLs.
- `REQUIRED` Protection against OWASP Top 10; parameterised queries; output encoding; CSRF protection on cookie-based sessions.
- `RECOMMENDED` MFA for Admin accounts.
- `RECOMMENDED` Password history and expiry policy (`TBD` by client).

## Authentication & Authorization
- `REQUIRED` JWT access tokens (short-lived) + rotating refresh tokens, or server sessions; explicit logout invalidation.
- `REQUIRED` Permission claims resolved server-side per request from the role matrix.
- `REQUIRED` Invitation and reset tokens: single-use, expiring, cryptographically random.

## Accessibility
- `REQUIRED` WCAG 2.1 AA: keyboard operability for every action including tables and modals; visible focus (the button component already defines a focus variant); form labels and error association; ARIA for modals, tabs, menus and toasts.
- `REQUIRED` Colour is not the only status carrier — the schedule uses colour for To do / Progress / Completed / Delay and **must** add text or icon indicators.
- `RECOMMENDED` Contrast audit of the palette; minimum 14px body text (the ramp goes down to Type@9, which is too small for body copy).

## Compatibility
- `REQUIRED` Latest two versions of Chrome, Edge, Firefox and Safari on desktop.
- `TBD` Mobile/tablet support (see §15).

## Logging, Monitoring, Auditability
- `REQUIRED` Immutable audit log for: authentication events, permission changes, settings changes, template changes, master-data changes, all approvals, and every Admin intervention (with actor, timestamp, before/after, reason).
- `REQUIRED` Structured application logs with correlation IDs; no PII or secrets in logs.
- `RECOMMENDED` Error monitoring (Sentry-class) and uptime/synthetic checks.

## Data Privacy
- `REQUIRED` Personal data limited to name, email, phone, department, company; documented retention; deletion/anonymisation process for departed employees while preserving project history integrity.
- `RECOMMENDED` Data-residency decision (`TBD`) — the design defaults to `(GMT+5:30) Kolkata` and INR, implying India.

## API Security
- `REQUIRED` Rate limiting on auth and import endpoints; request-size limits; idempotency keys on submit/commit endpoints.
- `RECOMMENDED` OpenAPI specification published and contract-tested.

## Scalability & Availability
- `RECOMMENDED` Stateless application tier behind a load balancer; background workers for imports, notifications, reminders, escalation and archiving jobs.
- `RECOMMENDED` 99.5% availability target; RPO ≤ 1 hour, RTO ≤ 4 hours; nightly encrypted backups with restore drills.

## Internationalisation
- `REQUIRED` The design exposes Default Language, Date Format, Time Format, Currency, Time Zone and Weeks-Start-On — all must genuinely drive rendering, not just be stored.
- `RECOMMENDED` All UI strings externalised from day one (note: the design contains multiple English typos — *"Comapnay Email"*, *"Base Moda; ID Format"*, *"Employess ID"*, *"Responsibilty"*, *"Perpare"*, *"Ssamples"*, *"Narket Data"*, *"Impor MOdesl"*, *"Reolving Ticket"*, *"Submit Ticketl"*, *"Finalcial"*, *"Acitivity"*, *"Thresold"* — these must be corrected during copy review, not carried into code).

---

# 18. Technical Requirements

> Per instruction, technology is not chosen blindly; these are the capabilities the product demands. No existing codebase was supplied for inspection.

## Frontend must support
- Complex, editable data grids with grouping, expand/collapse, inline editing, multi-select, bulk actions and sticky headers.
- A horizontally-scrolling week-bucketed timeline/Gantt with virtualisation.
- A dynamic form engine that renders from the Project Detail Template (field types, placeholders, defaults, required flags, master-data-bound and custom dropdowns).
- Multi-step wizard with per-step validation and draft persistence.
- Client-side routing with permission-aware route guards.
- File upload with drag-and-drop, type/size validation and progress.
- Rich-text-lite editor for descriptions and comments.
- Toast/modal/confirmation primitives, and a design-system component library matching the Figma variants (button 20 variants, chips, toggles, tabs, pagination).
- Optimistic UI with rollback for grid edits `RECOMMENDED`.

## Backend must support
- Role-and-record-level authorisation.
- A template engine that resolves Stage→Activity→Sub-Activity by grade, with template versioning.
- A dependency-aware scheduling calculator (duration, predecessor, target date, delay).
- A generic, multi-level approval state machine reusable across four subject types.
- Revision/versioning with baseline snapshots and diff.
- Two-phase bulk import (validate → commit) with per-row error reporting, for 5 entity types.
- Configurable, gapless ID sequence generation per entity.
- A settings service with typed keys and change auditing.
- Scheduled jobs: reminders, auto-escalation, overdue detection, archiving.
- Full audit trail.

## Database
- Relational (PostgreSQL-class) with strong FK integrity for the master-data hierarchy and approvals; JSONB for custom field values and revision snapshots.
- Indices for list-screen filters (status, priority, owner, dates, codes) and full-text search on names/codes.
- Soft-delete support with restore.

## File storage
- Object storage (S3-class) with server-side encryption, lifecycle rules, signed URLs, and virus scanning on ingest.

## Notifications
- In-app store + email transport; **SMS transport is required by the settings matrix** and needs a provider decision `TBD`.
- Template-driven message bodies per event.

## Search
- Global search across projects, activities and people, permission-filtered. Start with database full-text; move to a search engine if latency targets are missed. Scope `TBD`.

## Reporting & Analytics
- The PM dashboard shows Financial Performance, Revision Performance, Market Share, Geographical Performance, Marketing Spend, Reach, CSAT, NPS, Open Tickets, Avg Response Time, Defect Rate, Launch Date Adherence — **none of these has a data source anywhere else in the design.** Either they are static/placeholder, or an integration/ETL scope exists that is entirely undocumented. **This is a major open question.**

## Integration requirements
- `TBD` Email provider, SMS provider, SSO/LDAP, ERP/PLM for master data, BI source for dashboard KPIs.

## Environments & delivery
- `RECOMMENDED` dev / staging / production; CI with automated tests; database migrations under version control; feature flags for phased rollout.

---

# 19. MVP Scope (Phase 1)

**Objective:** one Project Manager can take an RFQ to an approved, executing project, and an Admin can configure the system to make that possible.

| Priority | Included |
|---|---|
| P0 | M01 Authentication (login, forgot/reset password, invitation acceptance) |
| P0 | M16 User Management (create, list, invite, activate/deactivate) — import may slip to P1 |
| P0 | M17 Roles & Permissions (matrix + server-side enforcement) |
| P0 | M18 Master Data CRUD (Brand, Category, Sub-Category, Model) |
| P0 | M19 Project Configuration — Detail, Team, Approval and Schedule templates |
| P0 | M20 System Settings — General, Project, Task & Activity, Approval, ID & Format |
| P0 | M04 Project Creation Wizard (all 5 steps) |
| P0 | M05 Project List |
| P0 | M06 Project Workspace — Details, Team, Schedule tabs |
| P0 | M07 Schedule (list view) |
| P0 | M08 Activities & Sub-Activities (complete, attach, comment, reassign) |
| P0 | M10 Approvals engine (sequential, levels, approve/reject with comments, history) |
| P0 | M12 File upload/download |
| P0 | M13 Activity log |
| P0 | M03 To-Do list (my tasks + my approvals) |
| P0 | Cross-cutting: loading/empty/error states, audit log, RBAC enforcement |

**Explicitly excluded from MVP:** Timeline/Gantt, Revisions, Evaluations, Tickets, Notifications beyond email-on-approval, Dashboards, Reports, Global search, bulk imports, Admin governance interventions.

**MVP definition of done:** a real project of each grade can be created, approved, executed to completion and audited, by real users, with permissions enforced server-side.

# 20. Phase 2 Scope

| Priority | Included |
|---|---|
| P1 | M07 Timeline / Gantt view + list⇄timeline toggle |
| P1 | M11 Revision control (request, approve, history, numbering) |
| P1 | M09 Self & Final Evaluation with scoring |
| P1 | M14 Notification engine (in-app + email) with the full preference matrix |
| P1 | M16/M18 Bulk import with validation for users and all master data |
| P1 | M21 Admin governance (change PM, replace member/approver, reopen, restore) |
| P1 | M15 Ticket desk (raise, queue, resolve, escalate) |
| P1 | M02 Dashboards (PM + Admin) using data the system actually owns |
| P1 | Project drop-with-approval; project archiving job; overdue detection job |
| P2 | Approval delegation; parallel approval mode; approval reminders/escalation jobs |
| P2 | Global search |

# 21. Future Enhancements

| Priority | Item |
|---|---|
| P2 | M22 Reports module (once defined) with export to XLSX/PDF |
| P2 | External KPI integrations feeding the market/financial dashboard widgets |
| P2 | Budget tracking (required to make the budget-threshold notification real) |
| P2 | Timesheets (required to make the "Timesheet entry" completion rule real) |
| P3 | Recurring tasks |
| P3 | Mobile app or responsive mobile subset |
| P3 | SSO / LDAP / SCIM provisioning |
| P3 | SMS channel |
| P3 | Template import/export between environments |
| P3 | Portfolio-level resource capacity planning |
| P3 | Customer-facing portal for RFQ submission |

---

# 22. Dependencies

| Dependency | Depends On | Blocking? | Reason |
|---|---|---|---|
| Project creation wizard | Project Detail Template | **Yes** | Step 1 renders from the template |
| Project creation wizard | Team Template | **Yes** | Step 2 lists required roles |
| Project creation wizard | Schedule Template + Grades | **Yes** | Step 3 is generated, not authored |
| Project creation wizard | Approval Template | **Yes** | Step 5 levels/roles come from it |
| Project creation wizard | Master data (Brand→Model) | **Yes** | Cascading pickers |
| Project creation wizard | ID format settings | **Yes** | Project ID generation |
| Any screen | Authentication + RBAC | **Yes** | All screens are behind login |
| Team assembly | User Management + Departments | **Yes** | Members must exist |
| Schedule dates | Dependency/duration calculator | **Yes** | Target dates and delay |
| Activity completion | Approval engine | **Yes** | Completion blocked by pending approval |
| Evaluation | Activity model | **Yes** | Evaluations hang off activities |
| Revision | Approval engine + schedule baseline | **Yes** | Revision is an approval subject |
| Drop project | Approval engine | **Yes** | Drop is approval-gated |
| Notifications | Notification settings + email provider | **Yes** | Channel matrix drives dispatch |
| SMS notifications | SMS provider contract | **Yes** | Not selected — `TBD` |
| Dashboard KPI widgets | External data sources | **Yes** | No internal source exists |
| Reports module | Requirements definition | **Yes** | Undefined |
| Global search | Search scope decision | **Yes** | Undefined |
| Budget alert | Budget data model | **Yes** | Does not exist |
| Timesheet completion rule | Timesheet feature | **Yes** | Does not exist |
| Bulk import | File storage + background workers | Yes | Large files processed async |
| Admin interventions | Audit log | **Yes** | Reason + before/after must be retained |
| Live project integrity | Template versioning | **Yes** | Otherwise template edits corrupt live projects |
| Frontend build | Design tokens + component library | Yes | 20-variant button set etc. must exist first |
| Mobile/tablet delivery | Responsive designs | **Yes** | None exist |
| Production launch | Loading/empty/error state designs | **Yes** | None exist |

---

# 23. Risks

| ID | Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|---|
| RSK-01 | "Reveal Password" implies reversible password storage | High | **Critical** (security) | Replace with generate-once temporary password; resolve with client in week 1 |
| RSK-02 | Template edits silently corrupt in-flight projects | High | **Critical** (data) | Implement template versioning; live projects pin their version |
| RSK-03 | Grade→activity resolution rules are undefined at the edges (e.g. grade changed mid-project) | High | High | Define rules before sprint 1; treat as a blocking clarification |
| RSK-04 | Approval state machine ambiguity (rejection semantics, partial-level replacement, parallel mode) | High | High | Produce a formal state diagram and sign it off before building the engine |
| RSK-05 | Dashboard KPIs have no data source | High | High | Confirm whether widgets are placeholder; descope from MVP; define integrations separately |
| RSK-06 | No loading/empty/error/offline designs | Certain | Medium-High | Design a system-state kit early; budget 1 sprint |
| RSK-07 | No responsive designs; mobile expectation unclear | High | Medium-High | Get an explicit desktop-only decision or commission mobile designs |
| RSK-08 | Reports module in nav with zero definition | High | Medium | Descope to Phase 3; remove from nav until built |
| RSK-09 | Date/dependency arithmetic (working days? holidays? calendars?) undefined | High | High | Define calendar rules; they affect every target date in the product |
| RSK-10 | Schedule scale — 6 stages × ~12 activities × sub-activities per project, plus timeline rendering | Medium | Medium | Virtualise; paginate; performance-test with worst-case data early |
| RSK-11 | Partial-import semantics undefined | Medium | Medium | Decide skip-invalid vs all-or-nothing before building importers |
| RSK-12 | Copy quality — many typos in the design | Certain | Low-Medium | Full copy review before string externalisation |
| RSK-13 | ID scheme inconsistency (`MT-###` vs `ACT-#####`, `Rev 1` vs `Rev 1.1`) | High | Medium | Standardise in the ID & Format settings; single source of truth |
| RSK-14 | Two navigation shells (operational + admin) double the layout/permission work | Certain | Medium | Build one shell with a permission-driven nav config |
| RSK-15 | Audit/compliance expectations unstated but implied by governance features | Medium | Medium | Confirm retention and immutability requirements early |
| RSK-16 | Registration link with no registration flow | Medium | Low | Remove the link or design the flow |
| RSK-17 | Concurrent editing of schedules/templates by multiple admins | Medium | Medium | Optimistic locking + conflict UI |
| RSK-18 | Sub-activity duration vs activity duration consistency not defined | Medium | Medium | Define whether sub-activity durations roll up or are advisory |

---

# 24. OpenProject Epic Structure

Recommended OpenProject project hierarchy:

```
OpenProject Project: "Isler — NPD Platform"
├── Subproject: Isler Platform (Core)      ← all delivery work packages
├── Subproject: Isler Design               ← design debt / missing screens
└── Subproject: Isler Ops                  ← infra, CI/CD, environments
```

Work-package **types** to enable: `Epic`, `Feature`, `User story`, `Task`, `Bug`, `Milestone`, `Risk`, `Decision`.

Custom fields to add to work packages: `Figma Screen ID` (text, e.g. SCR-020), `FR ID` (text), `Confidence` (list: Figma Confirmed / Inferred / Recommended / TBD), `Module` (list M01–M23), `API ID` (text).

## Epic list

| Epic ID | Title | Module | Priority | Est. (SP) | Depends on |
|---|---|---|---|---|---|
| EPIC-001 | Foundations, Design System & App Shell | cross | P0 | 55 | — |
| EPIC-002 | Authentication & Account Lifecycle | M01 | P0 | 34 | EPIC-001 |
| EPIC-003 | Users, Roles & Permissions | M16, M17 | P0 | 55 | EPIC-002 |
| EPIC-004 | Master Data Management | M18 | P0 | 34 | EPIC-003 |
| EPIC-005 | System Settings | M20 | P0 | 34 | EPIC-003 |
| EPIC-006 | Project Configuration & Templates | M19 | P0 | 89 | EPIC-004, EPIC-005 |
| EPIC-007 | Project Creation Wizard | M04 | P0 | 89 | EPIC-006 |
| EPIC-008 | Project Portfolio & Workspace | M05, M06 | P0 | 55 | EPIC-007 |
| EPIC-009 | Schedule Engine & Activities | M07, M08 | P0 | 89 | EPIC-007 |
| EPIC-010 | Approvals Engine | M10 | P0 | 89 | EPIC-007 |
| EPIC-011 | Files & Activity Log | M12, M13 | P0 | 34 | EPIC-008 |
| EPIC-012 | My Work / To-Do | M03 | P0 | 21 | EPIC-009, EPIC-010 |
| EPIC-013 | Timeline / Gantt | M07 | P1 | 55 | EPIC-009 |
| EPIC-014 | Revision Control | M11 | P1 | 55 | EPIC-010 |
| EPIC-015 | Evaluation & Scoring | M09 | P1 | 34 | EPIC-009 |
| EPIC-016 | Notification Engine | M14 | P1 | 34 | EPIC-005 |
| EPIC-017 | Bulk Import Framework | M16, M18 | P1 | 34 | EPIC-004 |
| EPIC-018 | Admin Governance Interventions | M21 | P1 | 55 | EPIC-010 |
| EPIC-019 | Support Ticket Desk | M15 | P1 | 55 | EPIC-003 |
| EPIC-020 | Dashboards | M02 | P1 | 34 | EPIC-008 |
| EPIC-021 | Global Search | M23 | P2 | 21 | EPIC-008 |
| EPIC-022 | Reports | M22 | P2 | `TBD` | requirements |
| EPIC-023 | Non-Functional Hardening (security, a11y, perf, audit) | cross | P0 | 55 | ongoing |
| EPIC-024 | Design Debt: system states & responsive | cross | P0 | 34 | design team |

Total estimated P0 + P1: **~1,050 story points**. At a velocity of 40 SP/sprint for two squads, ≈ 26 sprints ≈ 12 months. `ASSUMPTION` — recalibrate after sprint 3.

---

# 25. OpenProject Feature / User Story / Task Backlog

> Every work package below carries: ID, Title, Description, Type, Parent, Priority, Estimate, Dependencies, Acceptance Criteria and Definition of Done. A common **Definition of Done** applies to all:
>
> **DoD (global):** code reviewed and merged · unit tests ≥80% on new logic · integration test for the endpoint · loading/empty/error states implemented · permissions enforced server-side · a11y keyboard + label check passed · matches Figma at 1440px · audit entry written where applicable · documented in Nextcloud · demoed and accepted by PO.

## EPIC-001 — Foundations, Design System & App Shell

**FEATURE-001 — Design system component library** · P0 · 21 SP · depends: Figma tokens
- **STORY-001** As a developer, I want a reusable component library matching Figma, so that screens are consistent and fast to build.
  - AC: *Given* the Figma button component with 20 variants, *when* the library is built, *then* primary/secondary/outline/ghost × default/hover/pressed/focus/disabled are all available and visually match; icon-left, icon-right, icon-only and text-only layouts are supported.
  - TASK-001 Extract design tokens (colour, spacing, radius, shadow) from Figma variables
  - TASK-002 Implement typography ramp Type@9 → Type@36
  - TASK-003 Implement Button (20 variants) + 4 content layouts
  - TASK-004 Implement Input, Dropdown (searchable), Date picker, Textarea, Toggle, Radio, Checkbox, Chip (3 states)
  - TASK-005 Implement DataTable (sticky header, sortable, selectable, expandable, pagination)
  - TASK-006 Implement Modal, ConfirmDialog, Toast, Tabs, Breadcrumb, FileDropzone
  - TASK-007 Storybook + visual regression tests

**FEATURE-002 — Application shell & navigation** · P0 · 13 SP
- **STORY-002** As a user, I want a persistent navigation shell that reflects my permissions, so that I only see what I can use.
  - AC: *Given* an Engineer, *when* they log in, *then* Admin-only nav items are absent; *given* the collapse control is used, *then* the sidebar renders at 72px and the state persists across sessions.
  - TASK-008 Layout shell (sidebar 240/72, header bar with search, bell, avatar)
  - TASK-009 Permission-driven nav configuration (operational vs admin nav sets)
  - TASK-010 Route guards + 403 page
  - TASK-011 Global 404 and 500 pages `RECOMMENDED — no Figma design`

**FEATURE-003 — System state kit** · P0 · 8 SP · depends: EPIC-024
- **STORY-003** As a user, I want clear feedback while data loads, is missing, or fails, so that I am never staring at a blank screen.
  - TASK-012 Skeleton loaders for table, form, card, detail
  - TASK-013 Empty-state component with illustration, message and primary action
  - TASK-014 Inline + page-level error components with retry
  - TASK-015 Offline detection banner

**FEATURE-004 — Backend scaffolding** · P0 · 13 SP
- TASK-016 Project structure, config, environments
- TASK-017 Database schema migration framework
- TASK-018 Central error handling + structured logging with correlation IDs
- TASK-019 OpenAPI specification skeleton
- TASK-020 Audit-log service (actor, action, subject, before/after, reason)
- TASK-021 CI pipeline (lint, test, build, migrate, deploy to dev)

## EPIC-002 — Authentication & Account Lifecycle

**FEATURE-005 — Sign in** · P0 · 8 SP · maps SCR-001..005, FR-001
- **STORY-004** As a user, I want to sign in with my email or username and password, so that I can access my work.
  - AC: valid credentials → session + role-appropriate dashboard; invalid → non-enumerating error; 5 failures → temporary lockout.
  - TASK-022 Login UI (SCR-001) with Remember Password
  - TASK-023 Client-side validation + error display (SCR-003)
  - TASK-024 AUTH-API-001 implementation with Argon2id verification
  - TASK-025 JWT issue/refresh/revoke (AUTH-API-002/003)
  - TASK-026 Rate limiting + lockout policy
  - TASK-027 Loading state on submit
  - TASK-028 Unit + integration tests

**FEATURE-006 — Password recovery** · P0 · 13 SP · maps SCR-006..013, FR-002/003/004
- **STORY-005** As a user who forgot my password, I want to reset it via an emailed code, so that I can regain access without an administrator.
  - AC: *Given* a registered email, *when* Send Code is pressed, *then* a 6-digit single-use code is emailed with a short TTL and the user reaches the verification step. *Given* an incorrect code, *then* an error is shown and no reset token is issued. *Given* a new password meeting all four policy rules and matching its confirmation, *then* the password is changed, all sessions are invalidated, and the success screen is shown.
  - TASK-029 Forgot-password screen (SCR-006/007)
  - TASK-030 OTP entry with 6-box input, auto-advance, paste support (SCR-008/009)
  - TASK-031 Resend with cooldown
  - TASK-032 Create-new-password screen with live policy checklist (SCR-010/011/012)
  - TASK-033 Success screen (SCR-013)
  - TASK-034 AUTH-API-004/005/006/007
  - TASK-035 Email template for OTP
  - TASK-036 Security tests (replay, brute force, timing)

**FEATURE-007 — Invitation acceptance** · P0 · 8 SP · `RECOMMENDED — screen missing`
- **STORY-006** As an invited user, I want to activate my account from an email link, so that I can set my own password.
  - TASK-037 **Design required** — activation screen (reuse SCR-010 pattern)
  - TASK-038 AUTH-API-008 with single-use expiring token
  - TASK-039 Expired/used-link error state
  - TASK-040 Invitation email template

**FEATURE-008 — Session management** · P0 · 5 SP
- TASK-041 Idle timeout + session-expired interception with re-login modal
- TASK-042 Logout everywhere on password change
- TASK-043 AUTH-API-009 /me with permissions payload

## EPIC-003 — Users, Roles & Permissions

**FEATURE-009 — User list & filters** · P0 · 8 SP · maps SCR-150..153, 161..164, FR-090
- **STORY-007** As an Admin, I want to search and filter users, so that I can find and manage accounts quickly.
  - AC: search matches name, email and employee ID; department and status filters combine; page size and pagination behave; the count label is accurate.
  - TASK-044 List UI with table + filters + pagination
  - TASK-045 USER-API-001 with server-side search/filter/sort/page
  - TASK-046 Row action menu (edit, deactivate, view password, resend invite)
  - TASK-047 Bulk selection bar with count ("45 Users Selected")

**FEATURE-010 — Create user & credentials** · P0 · 13 SP · maps SCR-154/155/158, FR-091
- **STORY-008** As an Admin, I want to create a user and choose how they receive credentials, so that onboarding fits our policy.
  - AC: *Given* "Send Invitation Email" is chosen with a validity period, *when* the user is created, *then* an invitation is sent and the account status is Pending with invitation status Sent. *Given* "Temporary Password" is chosen, *then* a one-time password is generated, displayed once, stored only as a hash, and the user must change it at first login.
  - TASK-048 Add User form (SCR-154)
  - TASK-049 Login-setup selector component (SCR-155, 3 variants)
  - TASK-050 USER-API-002 + uniqueness validation
  - TASK-051 USER-API-007 invitations (single + bulk)
  - TASK-052 USER-API-008 one-time password generation **(replaces the Reveal Password design — see RSK-01)**
  - TASK-053 Success modal (SCR-158) + toast (SCR-159)
  - TASK-054 **DECISION work package**: resolve Reveal Password vs one-time password with the client

**FEATURE-011 — Deactivate / reactivate** · P0 · 3 SP · FR-095
- TASK-055 Status toggle with confirmation; blocked login for Inactive; history preserved

**FEATURE-012 — Roles & permission matrix** · P0 · 21 SP · maps SCR-170..175, FR-100/101
- **STORY-009** As an Admin, I want to control what each role can do per module, so that access follows our governance policy.
  - AC: *Given* Create is enabled without View, *when* Save is pressed, *then* View is enforced automatically or a validation error is raised. *Given* permissions are saved, *then* a user of that role is refused the corresponding API call with 403 within one session refresh.
  - TASK-056 Roles list UI with counts (SCR-170)
  - TASK-057 Permission matrix UI, 8 modules × 5 actions, Select All (SCR-171)
  - TASK-058 ROLE-API-001/002
  - TASK-059 Server-side permission middleware on every endpoint
  - TASK-060 Frontend permission hooks + conditional rendering
  - TASK-061 Lock-out protection for the Admin role
  - TASK-062 **DECISION**: are custom roles creatable? (`TBD`)
  - TASK-063 Record-level scoping rules (own projects vs all)

## EPIC-004 — Master Data Management

**FEATURE-013 — Master data hub** · P0 · 5 SP · SCR-190
- TASK-064 Hub cards with total/active counts and last-updated (MASTER-API-007)

**FEATURE-014 — Brand CRUD** · P0 · 8 SP · SCR-191/192/203
- **STORY-010** As an Admin, I want to manage brands, so that projects reference approved brands only.
  - AC: code auto-generated in `BRD-#####`; duplicate names rejected; deletion blocked when referenced by a project (deactivate instead).
  - TASK-065 List + search + status filter · TASK-066 Add/Edit form · TASK-067 MASTER-API-001 · TASK-068 Referential-integrity guard

**FEATURE-015 — Product Category CRUD** · P0 · 8 SP · SCR-194/195 — as above, brand-linked
**FEATURE-016 — Product Sub-Category CRUD** · P0 · 8 SP · SCR-197/198 — category-linked
**FEATURE-017 — Model CRUD** · P0 · 8 SP · SCR-200/201 — sub-category-linked
**FEATURE-018 — Cascading lookup API** · P0 · 5 SP
- TASK-069 Filtered lookups used by the project wizard; contract-tested

## EPIC-005 — System Settings

**FEATURE-019 — Settings framework** · P0 · 8 SP
- TASK-070 Typed settings service with change auditing; SETTINGS-API-001..006
- TASK-071 Settings hub UI (SCR-180)

**FEATURE-020 — General Settings** · P0 · 8 SP · SCR-181 · FR-130
- TASK-072 Org profile form · TASK-073 Logo upload (PNG/SVG ≤2 MB) · TASK-074 Localisation fields actually driving formatting

**FEATURE-021 — Project Settings** · P0 · 5 SP · SCR-182 · FR-131
**FEATURE-022 — Task & Activity Settings** · P0 · 5 SP · SCR-183 · FR-132
- TASK-075 **DECISION**: Timesheet-entry and Recurring-tasks settings have no feature — hide or descope

**FEATURE-023 — Approval Settings** · P0 · 5 SP · SCR-184 · FR-133
**FEATURE-024 — ID & Format Settings** · P0 · 8 SP · SCR-186 · FR-135
- TASK-076 Sequence generator with concurrency safety; format validation
**FEATURE-025 — Notification Settings** · P1 · 5 SP · SCR-185 · FR-134

## EPIC-006 — Project Configuration & Templates

**FEATURE-026 — Project Detail Template** · P0 · 21 SP · SCR-210..214 · FR-120
- **STORY-011** As an Admin, I want to define the fields on the project Details form, so that the product adapts to our process without code changes.
  - AC: *Given* a required Dropdown field bound to Master Data → Product Category, *when* a PM opens the wizard, *then* the field renders with live category options and blocks submission when empty.
  - TASK-077 Field list UI with search, type filter, reorder (drag handle)
  - TASK-078 Add/Edit Field form (name, type, placeholder, default, required)
  - TASK-079 Data-source selector (Master Data vs Custom Options) + option manager
  - TASK-080 TEMPLATE-API-001
  - TASK-081 Dynamic form renderer consuming the template
  - TASK-082 Inline row-add interaction (SCR-211)

**FEATURE-027 — Team Template** · P0 · 8 SP · SCR-215..218 · FR-121
- TASK-083 Role list · TASK-084 Add Role form (mandatory, min/max) · TASK-085 TEMPLATE-API-002

**FEATURE-028 — Approval Template** · P0 · 13 SP · SCR-219..221 · FR-122
- TASK-086 Level list with required-approver counts · TASK-087 Role multi-select picker · TASK-088 Add Level form incl. Comments Required · TASK-089 TEMPLATE-API-003

**FEATURE-029 — Schedule Template: Stages** · P0 · 8 SP · SCR-222..225 · FR-123
- TASK-090 Stage list with per-grade counts · TASK-091 Add Stage form (name, order) · TASK-092 TEMPLATE-API-005

**FEATURE-030 — Schedule Template: Activities** · P0 · 21 SP · SCR-226..230 · FR-124
- **STORY-012** As an Admin, I want to define activities per stage with grade applicability and dependencies, so that schedules generate correctly for each product grade.
  - AC: *Given* an activity assigned Grades 1–3, *when* a Grade 4 project is created, *then* the activity is not generated. *Given* a Previous Activity selection that would create a cycle, *when* saved, *then* the save is rejected with a cycle error.
  - TASK-093 Activity list with search and filters
  - TASK-094 Grade multi-select with All Grades and partial states (SCR-227/228/235)
  - TASK-095 Add Activity form (owner role, duration, previous activity, mandatory)
  - TASK-096 Cycle detection on dependency graph
  - TASK-097 TEMPLATE-API-006

**FEATURE-031 — Schedule Template: Sub-Activities** · P0 · 13 SP · SCR-231..233 · FR-125
- TASK-098 Sub-activity list · TASK-099 Add form (owner role, duration, mandatory, reference document) · TASK-100 Reference-document upload · TASK-101 Save as Draft · TASK-102 TEMPLATE-API-007

**FEATURE-032 — Template versioning** · P0 · 13 SP · `RECOMMENDED` · RSK-02
- **STORY-013** As a Project Manager, I want my in-flight project to keep the template it was created from, so that admin edits never corrupt my schedule.
  - AC: *Given* a project created against template v3, *when* an Admin publishes v4, *then* the project's schedule is unchanged and its detail view records "template v3".
  - TASK-103 Version model + publish flow (TEMPLATE-API-008) · TASK-104 Pin version on project creation · TASK-105 Version indicator in UI · TASK-106 **DECISION** work package with client

## EPIC-007 — Project Creation Wizard

**FEATURE-033 — Wizard shell & draft persistence** · P0 · 13 SP · FR-010
- **STORY-014** As a PM, I want a guided 5-step creation flow that saves my progress, so that I never lose work.
  - AC: forward navigation blocked on invalid step; refresh mid-wizard restores the draft. *(Draft behaviour is `TBD` — see TASK-110.)*
  - TASK-107 Step strip + Previous/Next · TASK-108 Per-step validation orchestration · TASK-109 Draft persistence (PROJECT-API-001) · TASK-110 **DECISION**: is Save-as-Draft required on the wizard?

**FEATURE-034 — Step 1: Details** · P0 · 13 SP · SCR-020..023 · FR-011/012
- TASK-111 Template-driven form render · TASK-112 Cascading master-data pickers · TASK-113 Date pickers with Due ≥ Start · TASK-114 Description editor · TASK-115 RFQ dropzone with type/size validation + success card + replace · TASK-116 Import-template download · TASK-117 Project ID generation

**FEATURE-035 — Step 2: Teams** · P0 · 13 SP · SCR-024..027 · FR-013
- TASK-118 Role rows from Team Template · TASK-119 Member search picker showing name + department · TASK-120 Part/Full-time selector · TASK-121 Bulk select + Remove + confirmation (SCR-039) · TASK-122 Min/max and mandatory-role validation · TASK-123 PROJECT-API-002

**FEATURE-036 — Step 3: Schedule generation** · P0 · 21 SP · SCR-028..031 · FR-014 · **highest-risk feature**
- **STORY-015** As a PM, I want the schedule generated from the template for my project's grade, so that I don't build a WBS by hand.
  - AC: *Given* Grade 3, *then* only Grade-3-applicable activities appear, grouped by stage in stage order, with owner defaulted from the team member holding the activity's owner role. *Given* a duration change, *then* the target date recalculates and dependent successors shift according to the agreed calendar rules.
  - TASK-124 TEMPLATE-API-004 grade resolution
  - TASK-125 Editable grouped grid with expand/collapse
  - TASK-126 Date/duration calculator honouring dependencies
  - TASK-127 **DECISION**: working days vs calendar days, holidays, week start
  - TASK-128 Remove activity + confirmation (SCR-031); block removal of mandatory activities
  - TASK-129 PROJECT-API-003
  - TASK-130 Performance test at 500 activities

**FEATURE-037 — Step 4: Timeline preview** · P1 · 13 SP · SCR-032 · FR-015 *(may be deferred out of MVP)*
- TASK-131 Week-bucketed grid with Today marker · TASK-132 Status colouring + non-colour indicator · TASK-133 Virtualised scroll · TASK-134 **DECISION**: what is "Add New Category"?

**FEATURE-038 — Step 5: Approval setup** · P0 · 13 SP · SCR-033..036 · FR-016
- TASK-135 Level rows from Approval Template · TASK-136 Approver picker restricted to allowed roles · TASK-137 Comment per approver · TASK-138 Remove approver + confirmation (SCR-038) · TASK-139 Required-approver-count validation · TASK-140 PROJECT-API-004

**FEATURE-039 — Submit for approval** · P0 · 8 SP · SCR-037/040 · FR-017
- TASK-141 Confirmation modal · TASK-142 PROJECT-API-005 (status change, baseline lock, approval creation, notifications) · TASK-143 Success toast + redirect

## EPIC-008 — Project Portfolio & Workspace

**FEATURE-040 — Project list** · P0 · 13 SP · SCR-060..066 · FR-020
- TASK-144 Table with all columns · TASK-145 Search, status/category/priority filters · TASK-146 Sorting + page size + pagination with total · TASK-147 Row action menu · TASK-148 PROJECT-API-006 · TASK-149 Status chip component covering all 10 statuses

**FEATURE-041 — Project status state machine** · P0 · 8 SP · FR-021
- TASK-150 **DECISION**: define permitted transitions · TASK-151 Implement guarded transitions · TASK-152 Audit every transition

**FEATURE-042 — Project workspace shell & tabs** · P0 · 8 SP · SCR-070..076 · FR-022
- TASK-153 Tabbed layout with permission-aware tab visibility · TASK-154 PROJECT-API-007

**FEATURE-043 — Details & Team tabs** · P0 · 8 SP · SCR-070/071
- TASK-155 Read/edit details honouring the template · TASK-156 Team roster with Add Team Member · TASK-157 PROJECT-API-008

**FEATURE-044 — Drop project** · P1 · 8 SP · SCR-062/063 · FR-023
- TASK-158 Drop modal with mandatory reason · TASK-159 PROJECT-API-009 creating an approval request · TASK-160 Status update on approval

## EPIC-009 — Schedule Engine & Activities

**FEATURE-045 — Schedule tab** · P0 · 13 SP · SCR-072/079/080 · FR-030
- TASK-161 Grouped expandable table · TASK-162 Status colouring + delay computation · TASK-163 List/Timeline toggle · TASK-164 ACTIVITY-API-001

**FEATURE-046 — Activity detail** · P0 · 21 SP · SCR-090..094/099 · FR-031
- TASK-165 Metadata panel · TASK-166 Sub-activity table · TASK-167 Document chips + preview + download · TASK-168 Comment thread + composer · TASK-169 Add Team Member to activity · TASK-170 Reassign + confirmation (SCR-094) · TASK-171 ACTIVITY-API-002/003/005

**FEATURE-047 — Sub-activities** · P0 · 13 SP · SCR-093 · FR-032
- TASK-172 Add/edit/delete sub-activity · TASK-173 Mandatory flag + document requirement enforcement · TASK-174 ACTIVITY-API-006

**FEATURE-048 — Complete activity & auto-start successor** · P0 · 21 SP · SCR-095..098 · FR-033 · BR-004/005/006
- **STORY-016** As an activity owner, I want completing my activity to automatically start the next one, so that the schedule moves without manual coordination.
  - AC: *Given* all mandatory sub-activities complete, required documents attached, no pending approval, and a completion comment when required, *when* I complete, *then* the success modal appears, the schedule shows the successor as started, and the successor's owner is notified. *Given* a pending approval, *then* completion is refused with the "Not Approved yet" dialog.
  - TASK-175 Pre-condition validation service · TASK-176 Completion modal + toast · TASK-177 Blocked-state dialog · TASK-178 Successor activation + notification · TASK-179 ACTIVITY-API-004 · TASK-180 Edge-case tests (parallel successors, terminal activity, reopened predecessor)

**FEATURE-049 — Overdue & delay tracking** · P1 · 8 SP · FR-036 · BR-021
- TASK-181 Nightly job computing delay days · TASK-182 Delay status + threshold from settings · TASK-183 Escalation path dispatch

## EPIC-010 — Approvals Engine

**FEATURE-050 — Approval domain model & state machine** · P0 · 21 SP · FR-050 · BR-008/009/010
- **STORY-017** As the system, I need one approval engine serving projects, activities, revisions and drops, so that behaviour is consistent and testable.
  - AC: a formal state diagram is documented and implemented; sequential and parallel modes both pass their test suites; a level resolves exactly when its required-approver count is met.
  - TASK-184 **DECISION**: formal state diagram sign-off (rejection semantics, re-submission, partial levels)
  - TASK-185 Data model (request/level/decision) · TASK-186 Sequential engine · TASK-187 Parallel mode · TASK-188 APPROVAL-API-001

**FEATURE-051 — Approve / Reject UI & API** · P0 · 13 SP · SCR-056/057/058/124 · FR-051
- TASK-189 Decision screens and modals · TASK-190 Comment requirement enforcement · TASK-191 APPROVAL-API-003 · TASK-192 Idempotency (double-click, double-submit)

**FEATURE-052 — Approval tables & history** · P0 · 13 SP · SCR-100..108, SCR-255..257 · FR-052
- TASK-193 Level-grouped approver table with status, decided-on, comments · TASK-194 Approval History tab · TASK-195 APPROVAL-API-004

**FEATURE-053 — My approvals queue** · P0 · 5 SP · APPROVAL-API-002
**FEATURE-054 — Reminders & auto-escalation** · P1 · 8 SP · FR-053 · BR-012
- TASK-196 Scheduled reminder job · TASK-197 Escalation job · TASK-198 **DECISION**: escalation target
**FEATURE-055 — Delegation** · P2 · 8 SP · FR-054 · `RECOMMENDED — design missing`
- TASK-199 **Design required** · TASK-200 APPROVAL-API-006

## EPIC-011 — Files & Activity Log

**FEATURE-056 — File service** · P0 · 13 SP · FR-024
- TASK-201 Upload with MIME sniffing, size cap, AV scan · TASK-202 Object storage + signed URLs · TASK-203 FILE-API-001/002/003
**FEATURE-057 — Project Files tab** · P0 · 8 SP · SCR-075 — table with activity/sub-activity provenance, uploader, date, size
**FEATURE-058 — Activity log / Recent Logs** · P0 · 13 SP · SCR-074 · FR-025
- TASK-204 Event capture across domains · TASK-205 Feed UI with search · TASK-206 PROJECT-API-011

## EPIC-012 — My Work / To-Do

**FEATURE-059 — To-Do page** · P0 · 13 SP · SCR-053/055 · groups: Project Approval, Activity Approvals, Due tasks
- AC: each group shows an accurate count; items deep-link to the correct screen; approve/reject can be actioned inline.
- TASK-207 Grouped list UI · TASK-208 DASH-API-003 · TASK-209 Inline approve/reject · TASK-210 Empty state
**FEATURE-060 — Need Your Attention widget** · P1 · 5 SP · SCR-054
**FEATURE-061 — Calendar view** · P2 · 8 SP · SCR-068

## EPIC-013 — Timeline / Gantt  *(P1)*
**FEATURE-062** Timeline rendering · 21 SP · SCR-073/261 — virtualised weeks, Today marker, status bars, pinned activity column, PROJECT-API-010
**FEATURE-063** List⇄Timeline toggle & shared state · 5 SP
**FEATURE-064** Timeline performance hardening · 8 SP

## EPIC-014 — Revision Control  *(P1)*
**FEATURE-065** Request revision + intent confirmation · 8 SP · SCR-130/132 · REVISION-API-001
**FEATURE-066** Revision draft editing without touching the baseline · 13 SP · SCR-133 · REVISION-API-002
**FEATURE-067** Revision approver selection + justification upload · 8 SP · SCR-134/135/140/141 · REVISION-API-003
**FEATURE-068** Revision approval outcome & baseline swap · 13 SP · SCR-136..139, SCR-265
**FEATURE-069** Revision history & numbering · 8 SP · SCR-076/264 · REVISION-API-004 · TASK: **DECISION** on the numbering scheme

## EPIC-015 — Evaluation & Scoring  *(P1)*
**FEATURE-070** Self evaluation · 13 SP · SCR-109/110 · EVAL-API-002
**FEATURE-071** Final evaluation with self/final comparison · 13 SP · SCR-111/112 · EVAL-API-003
**FEATURE-072** Scoring rules · 8 SP · **DECISION**: scale, weighting, pass threshold

## EPIC-016 — Notification Engine  *(P1)*
**FEATURE-073** Event bus + dispatcher honouring the preference matrix · 13 SP · FR-070/BR-025
**FEATURE-074** Email transport + templates for all 7 events · 8 SP
**FEATURE-075** In-app notification centre · 8 SP · `RECOMMENDED — design missing`
**FEATURE-076** SMS transport · P2 · 5 SP · **DECISION**: provider

## EPIC-017 — Bulk Import Framework  *(P1)*
**FEATURE-077** Generic two-phase import service (validate → commit) with per-row errors · 13 SP · FR-092/112
**FEATURE-078** User import UI · 8 SP · SCR-156/157
**FEATURE-079** Master-data import UI ×4 · 13 SP · SCR-193/196/199/202 → 204..207
**FEATURE-080** Import templates for download ·  3 SP · **DECISION**: partial-import policy

## EPIC-018 — Admin Governance  *(P1)*
**FEATURE-081** Admin project list & workspace · 13 SP · SCR-240..242, 246..249, 261..264
**FEATURE-082** Change Project Manager · 8 SP · SCR-243..245 · ADMIN-API-001
**FEATURE-083** Replace Team Member · 8 SP · SCR-252/253/247/248 · ADMIN-API-002
**FEATURE-084** Replace Approver · 8 SP · SCR-254..257 · APPROVAL-API-005
**FEATURE-085** Reopen Activity · 8 SP · SCR-258..260 · ACTIVITY-API-007
**FEATURE-086** Restore Activity (soft-delete) · 8 SP · SCR-250/251/267 · ACTIVITY-API-008
**FEATURE-087** Intervention audit trail & "Replaced By Admin" annotations · 5 SP · BR-016/017

## EPIC-019 — Support Ticket Desk  *(P1)*
**FEATURE-088** Raise ticket · 8 SP · SCR-282 · TICKET-API-002
**FEATURE-089** Ticket queue with status tabs and counts · 8 SP · SCR-280/281/286/287 · TICKET-API-001
**FEATURE-090** Ticket detail: comments, attachments, timeline · 13 SP · SCR-283..285 · TICKET-API-003/006
**FEATURE-091** Resolve · 8 SP · SCR-288/290 · TICKET-API-004
**FEATURE-092** Escalate · 8 SP · SCR-289 · TICKET-API-005

## EPIC-020 — Dashboards  *(P1)*
**FEATURE-093** PM dashboard with internally-sourced widgets only · 13 SP · SCR-050
**FEATURE-094** Admin dashboard (Projects Overview, To-Do, User Activity) · 13 SP · SCR-266
**FEATURE-095** **DECISION**: market/financial KPI data sources · 8 SP · RSK-05

## EPIC-023 — Non-Functional Hardening
**FEATURE-096** Security hardening & pen-test remediation · 21 SP
**FEATURE-097** Accessibility conformance to WCAG 2.1 AA · 13 SP
**FEATURE-098** Performance budget & load testing · 13 SP
**FEATURE-099** Audit log completeness review · 8 SP

## EPIC-024 — Design Debt
**FEATURE-100** System-state designs (loading, empty, error, 403, 404, 500, offline) · 13 SP · **design team**
**FEATURE-101** Responsive designs or an explicit desktop-only decision · 13 SP · **design team**
**FEATURE-102** Missing screens: invitation acceptance, notification centre, delegation, registration decision, search results · 8 SP · **design team**

---

# 26. Development Milestones

| Milestone | Target | Contents | Exit criteria |
|---|---|---|---|
| **M0 — Discovery closed** | Week 2 | All `TBD` decisions in §30 answered; approval state diagram signed; template-versioning decision made | Zero blocking TBDs for MVP scope |
| **M1 — Foundations** | Week 6 | EPIC-001, EPIC-002 | A user can log in; design system published in Storybook; CI deploying to dev |
| **M2 — Governance core** | Week 12 | EPIC-003, EPIC-004, EPIC-005 | Admin can create users, set permissions, seed master data, configure settings; RBAC enforced server-side |
| **M3 — Templates ready** | Week 18 | EPIC-006 | An Admin can define the full Stage→Activity→Sub-Activity library with grades, and template versioning works |
| **M4 — Project creation** | Week 24 | EPIC-007 | A PM can create a Grade-N project end-to-end and submit it for approval |
| **M5 — MVP feature complete** | Week 30 | EPIC-008, 009, 010, 011, 012 | A project can be approved, executed to completion and audited |
| **M6 — MVP hardened / UAT** | Week 34 | EPIC-023 + defect burn-down | Security review passed; a11y AA; performance budget met; UAT sign-off |
| **M7 — MVP live** | Week 36 | Production release | Go-live, monitoring green for 2 weeks |
| **M8 — Phase 2a** | Week 44 | EPIC-013, 014, 015 | Timeline, revisions and evaluations live |
| **M9 — Phase 2b** | Week 52 | EPIC-016, 017, 018, 019, 020 | Notifications, imports, governance, tickets and dashboards live |
| **M10 — Phase 3** | `TBD` | EPIC-021, 022 + future enhancements | Search and reports defined and delivered |

`ASSUMPTION` Two squads (≈8 engineers), 2-week sprints, velocity 40 SP/sprint combined. Recalibrate after sprint 3.

---

# 27. QA Test Plan

Test levels: unit → integration (API contract) → E2E (critical journeys) → exploratory → accessibility → performance → security. Regression suite runs on every merge to main.

| Test ID | Requirement | Scenario | Expected Result | Priority |
|---|---|---|---|---|
| TC-001 | FR-001 | Login with valid credentials | Session created; role-appropriate dashboard loads | P0 |
| TC-002 | FR-001 | Login with wrong password | Non-enumerating error; no session | P0 |
| TC-003 | FR-001 | 5 consecutive failures | Account temporarily locked | P0 |
| TC-004 | FR-001 | Login as Inactive user | Access refused with a clear message | P0 |
| TC-005 | FR-002 | Forgot password with registered email | OTP emailed; verification screen shown | P0 |
| TC-006 | FR-002 | Forgot password with unknown email | Same generic response; no enumeration | P0 |
| TC-007 | FR-003 | Correct OTP | Advance to reset screen | P0 |
| TC-008 | FR-003 | Expired OTP | Error; no reset token issued | P0 |
| TC-009 | FR-003 | Reuse of a consumed OTP | Rejected | P0 |
| TC-010 | FR-004 | Password missing a special character | Checklist marks the rule unmet; submit disabled | P0 |
| TC-011 | FR-004 | Confirm password mismatch | Inline error; submit blocked | P0 |
| TC-012 | FR-004 | Successful reset | Success screen; old password no longer works; other sessions invalidated | P0 |
| TC-013 | FR-090 | User search by employee ID | Only matching rows returned | P1 |
| TC-014 | FR-090 | Department + status filter combined | Intersection returned; count accurate | P1 |
| TC-015 | FR-091 | Create user with duplicate email | Rejected with a field error | P0 |
| TC-016 | FR-091 | Create user with invitation | Invitation sent; status Pending / Not-Sent→Sent | P0 |
| TC-017 | FR-091 | Create user with temporary password | One-time password shown once; forced change at first login | P0 |
| TC-018 | FR-092 | Import 45 rows with 5 invalid | Summary "40 of 45 …"; per-row errors match | P1 |
| TC-019 | FR-092 | Import a 30 MB file | Rejected on size | P1 |
| TC-020 | FR-092 | Import a .docx | Rejected on type | P1 |
| TC-021 | FR-093 | Bulk send invitations to 45 selected users | 45 invitations queued; UI reports the count | P1 |
| TC-022 | FR-100 | Grant Create without View | View auto-enabled or validation error | P0 |
| TC-023 | FR-101 | Engineer calls an admin endpoint directly | 403 regardless of UI | P0 |
| TC-024 | FR-101 | Permission revoked mid-session | Next call refused per the documented refresh rule | P0 |
| TC-025 | FR-110 | Create sub-category under the wrong category | Rejected | P1 |
| TC-026 | FR-113 | Delete a brand referenced by a project | Blocked; deactivation offered | P1 |
| TC-027 | FR-120 | Add a required custom field | Field appears in the wizard and blocks empty submit | P0 |
| TC-028 | FR-120 | Dropdown bound to Master Data | Options reflect live master data | P0 |
| TC-029 | FR-124 | Activity dependency cycle | Save rejected with a cycle error | P0 |
| TC-030 | FR-126 | Publish template v4 while a project sits on v3 | Project schedule unchanged | P0 |
| TC-031 | FR-011 | Submit Details with Due < Start | Inline error; blocked | P0 |
| TC-032 | FR-011 | Category→Sub-category cascade | Sub-category list filtered; changing category resets downstream | P0 |
| TC-033 | FR-012 | Upload a 26 MB PDF | Rejected on size | P0 |
| TC-034 | FR-012 | Upload a .png as RFQ | Rejected on type | P0 |
| TC-035 | FR-012 | Replace an uploaded RFQ | Old file replaced; new metadata shown | P1 |
| TC-036 | FR-013 | Leave a mandatory role unfilled | Next blocked with a message | P0 |
| TC-037 | FR-013 | Exceed maximum members for a role | Rejected | P1 |
| TC-038 | FR-014 | Create a Grade 3 project | Only Grade-3 activities generated | P0 |
| TC-039 | FR-014 | Change a duration | Target date recalculates; successors shift per calendar rules | P0 |
| TC-040 | FR-014 | Remove a mandatory activity | Blocked | P1 |
| TC-041 | FR-014 | Remove a non-mandatory activity | Confirmation shown; removal only on confirm | P0 |
| TC-042 | FR-016 | Fewer approvers than required for a level | Submit blocked | P0 |
| TC-043 | FR-016 | Approver whose role is not allowed at that level | Not selectable | P0 |
| TC-044 | FR-017 | Submit a complete project | Toast, redirect, status `Under Approval`, approval requests created | P0 |
| TC-045 | FR-017 | Edit the schedule after submission | Direct edit refused; revision flow offered | P0 |
| TC-046 | FR-050 | Sequential 2-level approval, level 1 approves | Level 2 activated and notified | P0 |
| TC-047 | FR-050 | Parallel mode enabled | All approvers notified at once | P1 |
| TC-048 | FR-050 | Required approvers = 2, one approves | Level remains pending | P0 |
| TC-049 | FR-051 | Reject with comment-required on | Blocked until a comment is supplied | P0 |
| TC-050 | FR-051 | Approve twice (double-click) | Single decision recorded (idempotent) | P0 |
| TC-051 | FR-051 | Non-approver attempts a decision | 403 | P0 |
| TC-052 | FR-052 | View approval history after a re-submission | Both rounds visible and ordered | P1 |
| TC-053 | FR-053 | Approval pending past the reminder threshold | Reminder dispatched once | P1 |
| TC-054 | FR-055 | Admin replaces a pending approver | New approver can act; old cannot; row annotated | P1 |
| TC-055 | FR-031 | Open an activity | All metadata, sub-activities, documents and comments render | P0 |
| TC-056 | FR-033 | Complete with an incomplete mandatory sub-activity | Refused with a specific message | P0 |
| TC-057 | FR-033 | Complete with a pending approval | "Not Approved yet" dialog | P0 |
| TC-058 | FR-033 | Complete successfully | Success modal; successor started; owner notified | P0 |
| TC-059 | FR-033 | Complete a terminal activity | No successor; stage closes if all mandatory items done | P1 |
| TC-060 | FR-034 | Reassign an activity | Confirmation shown; assignment changes; log entry written | P1 |
| TC-061 | FR-035 | Auto-complete enabled, all children complete | Parent auto-completes | P1 |
| TC-062 | FR-036 | Activity past due | Delay days computed; status shows Delay | P1 |
| TC-063 | FR-040 | Save a partial self evaluation | Draft retained; completion blocked until all items evaluated | P1 |
| TC-064 | FR-041 | Final evaluation differs from self | Both retained and displayed side by side | P1 |
| TC-065 | FR-060 | Request a revision | Intent confirmation shown; baseline untouched until approved | P1 |
| TC-066 | FR-061 | Revision rejected | Prior baseline remains active | P1 |
| TC-067 | FR-061 | Revision approved | New baseline applied; revision number incremented | P1 |
| TC-068 | FR-062 | Open the Revision tab | Full history with submitter, date and outcome | P1 |
| TC-069 | FR-023 | Drop a project | Approval request created; status unchanged until approved | P1 |
| TC-070 | FR-023 | Drop without a reason | Blocked | P1 |
| TC-071 | FR-140 | Change PM with a reason | Owner changes; both notified; audit records before/after | P1 |
| TC-072 | FR-140 | Change PM to the same person | Blocked | P2 |
| TC-073 | FR-142 | Reopen while the setting is disabled | Refused | P1 |
| TC-074 | FR-142 | Reopen with a reason | Activity reopens; audit entry written | P1 |
| TC-075 | FR-143 | Restore two deleted activities | Both restored after confirmation | P1 |
| TC-076 | FR-080 | Raise a ticket with an attachment | Ticket created with `TKT-` code; attachment stored | P1 |
| TC-077 | FR-082 | Resolve a ticket | Status Resolved; Resolved On stamped; timeline updated | P1 |
| TC-078 | FR-082 | Escalate without a target | Blocked | P1 |
| TC-079 | FR-070 | Disable email for "Task Overdue" | No email sent; in-app still delivered | P1 |
| TC-080 | FR-020 | 120 projects, page size 10 | 12 pages; label "1 - 10 of 120 Projects" | P1 |
| TC-081 | FR-135 | Change the project ID format | Next project uses the new format; existing IDs unchanged | P1 |
| TC-082 | FR-135 | Two projects created concurrently | Unique, non-colliding IDs | P0 |
| TC-083 | NFR-perf | Project list with 100k rows | First page ≤500 ms server time | P1 |
| TC-084 | NFR-perf | Schedule with 500 activities | Renders ≤2 s | P1 |
| TC-085 | NFR-a11y | Keyboard-only project creation | Every control reachable and operable; focus visible | P0 |
| TC-086 | NFR-a11y | Screen reader on the schedule table | Status conveyed by text, not colour alone | P0 |
| TC-087 | NFR-sec | Direct object reference to another user's project | 403 | P0 |
| TC-088 | NFR-sec | Upload an executable renamed to .pdf | Rejected by MIME sniffing | P0 |
| TC-089 | NFR-sec | Expired session action | Re-authentication required; no data leaked | P0 |
| TC-090 | States | Every list screen with zero records | A designed empty state, never a blank page | P1 |
| TC-091 | States | API returns 500 on a list screen | Error state with retry | P1 |
| TC-092 | States | Network offline mid-form | Offline banner; data not silently lost | P2 |
| TC-093 | Cross | Two admins edit the same template concurrently | Conflict detected; no silent overwrite | P1 |
| TC-094 | Cross | Time zone set to GMT+5:30 | All dates render in that zone consistently | P1 |
| TC-095 | Cross | Date format DD/MM/YYYY | Applied everywhere, including exports | P1 |

**Coverage summary:** 95 documented scenarios covering all P0 functional requirements, the state matrix, and the non-functional gates. Expand to per-field validation cases (VR-001..VR-042) during test design — one negative case per validation rule, giving ≈42 further cases.

---

# 28. Traceability Matrix

> Format: Figma Screen → Requirement → User Story → OpenProject Work Package → API → Test Case. Abbreviated to the primary chain per screen group; the full row-level matrix lives in `Traceability-Matrix.md`.

| Figma Screen | Requirement | User Story | Work Package | API | Test Case |
|---|---|---|---|---|---|
| SCR-001..005 | FR-001 | STORY-004 | FEATURE-005 / TASK-022..028 | AUTH-API-001/002/003 | TC-001..004 |
| SCR-006..009 | FR-002, FR-003 | STORY-005 | FEATURE-006 / TASK-029..031, 034 | AUTH-API-004/005/007 | TC-005..009 |
| SCR-010..013 | FR-004 | STORY-005 | FEATURE-006 / TASK-032..034 | AUTH-API-006 | TC-010..012 |
| *(missing)* | FR-091 invite accept | STORY-006 | FEATURE-007 / TASK-037..040 | AUTH-API-008 | TC-016 |
| SCR-020..023 | FR-011, FR-012 | STORY-014 | FEATURE-034 / TASK-111..117 | PROJECT-API-001, MASTER-API-001..004, FILE-API-001 | TC-031..035 |
| SCR-024..027 | FR-013 | STORY-014 | FEATURE-035 / TASK-118..123 | PROJECT-API-002 | TC-036, TC-037 |
| SCR-028..031 | FR-014 | STORY-015 | FEATURE-036 / TASK-124..130 | TEMPLATE-API-004, PROJECT-API-003 | TC-038..041 |
| SCR-032 | FR-015 | STORY-014 | FEATURE-037 / TASK-131..134 | PROJECT-API-010 | TC-084 |
| SCR-033..036 | FR-016 | STORY-014 | FEATURE-038 / TASK-135..140 | PROJECT-API-004 | TC-042, TC-043 |
| SCR-037..040 | FR-017 | STORY-014 | FEATURE-039 / TASK-141..143 | PROJECT-API-005 | TC-044, TC-045 |
| SCR-050..054 | FR-150 (dash) | — | FEATURE-093 | DASH-API-001 | TC-090 |
| SCR-055, SCR-053 | FR-020, FR-050 | — | FEATURE-059 / TASK-207..210 | DASH-API-003, APPROVAL-API-002 | TC-046 |
| SCR-056..058 | FR-051 | STORY-017 | FEATURE-051 / TASK-189..192 | APPROVAL-API-003 | TC-049..051 |
| SCR-060..066 | FR-020, FR-021, FR-023 | — | FEATURE-040/041/044 | PROJECT-API-006/009 | TC-069, TC-070, TC-080 |
| SCR-070..071 | FR-022 | — | FEATURE-042/043 | PROJECT-API-007/008 | TC-055 |
| SCR-072, 079, 080 | FR-030 | — | FEATURE-045 / TASK-161..164 | ACTIVITY-API-001 | TC-084 |
| SCR-073 | FR-015 | — | FEATURE-062 | PROJECT-API-010 | TC-084 |
| SCR-074 | FR-025 | — | FEATURE-058 / TASK-204..206 | PROJECT-API-011 | TC-090 |
| SCR-075 | FR-024 | — | FEATURE-056/057 | PROJECT-API-012, FILE-API-002 | TC-088 |
| SCR-076..078 | FR-060..062 | — | FEATURE-065..069 | REVISION-API-001..004 | TC-065..068 |
| SCR-090..094, 099 | FR-031, FR-034 | — | FEATURE-046 / TASK-165..171 | ACTIVITY-API-002/003/005 | TC-055, TC-060 |
| SCR-093 | FR-032 | — | FEATURE-047 / TASK-172..174 | ACTIVITY-API-006 | TC-056 |
| SCR-095..098 | FR-033 | STORY-016 | FEATURE-048 / TASK-175..180 | ACTIVITY-API-004 | TC-056..059 |
| SCR-100..108 | FR-050, FR-052 | STORY-017 | FEATURE-050/052 | APPROVAL-API-001/004 | TC-046..048, TC-052 |
| SCR-109..114 | FR-040, FR-041 | — | FEATURE-070..072 | EVAL-API-001..003 | TC-063, TC-064 |
| SCR-120..124 | FR-050, FR-051 | STORY-017 | FEATURE-051 | APPROVAL-API-003 | TC-046..051 |
| SCR-130..142 | FR-060..062 | — | FEATURE-065..069 | REVISION-API-001..004 | TC-065..068 |
| SCR-150..153, 161..164 | FR-090 | STORY-007 | FEATURE-009 / TASK-044..047 | USER-API-001 | TC-013, TC-014 |
| SCR-154, 155, 158..160 | FR-091, FR-094 | STORY-008 | FEATURE-010 / TASK-048..054 | USER-API-002/007/008 | TC-015..017 |
| SCR-156, 157 | FR-092 | — | FEATURE-077/078 | USER-API-005/006/009 | TC-018..020 |
| SCR-170..175 | FR-100, FR-101 | STORY-009 | FEATURE-012 / TASK-056..063 | ROLE-API-001/002 | TC-022..024 |
| SCR-180..187 | FR-130..135 | — | FEATURE-019..025 | SETTINGS-API-001..006 | TC-081, TC-082, TC-094, TC-095 |
| SCR-190..203 | FR-110, FR-111 | STORY-010 | FEATURE-013..018 | MASTER-API-001..004/007 | TC-025, TC-026 |
| SCR-193, 196, 199, 202, 204..207 | FR-112 | — | FEATURE-079/080 | MASTER-API-005/006 | TC-018..020 |
| SCR-210..214 | FR-120 | STORY-011 | FEATURE-026 / TASK-077..082 | TEMPLATE-API-001 | TC-027, TC-028 |
| SCR-215..218 | FR-121 | — | FEATURE-027 / TASK-083..085 | TEMPLATE-API-002 | TC-036, TC-037 |
| SCR-219..221 | FR-122 | — | FEATURE-028 / TASK-086..089 | TEMPLATE-API-003 | TC-042, TC-043 |
| SCR-222..225 | FR-123 | — | FEATURE-029 / TASK-090..092 | TEMPLATE-API-005 | TC-038 |
| SCR-226..230, 234, 235 | FR-124 | STORY-012 | FEATURE-030 / TASK-093..097 | TEMPLATE-API-006 | TC-029, TC-038 |
| SCR-231..233 | FR-125 | — | FEATURE-031 / TASK-098..102 | TEMPLATE-API-007 | TC-056 |
| *(no screen)* | FR-126 | STORY-013 | FEATURE-032 / TASK-103..106 | TEMPLATE-API-008 | TC-030 |
| SCR-240..242, 246..249, 261..264 | FR-144 | — | FEATURE-081 | PROJECT-API-006/007 | TC-087 |
| SCR-243..245 | FR-140 | — | FEATURE-082 | ADMIN-API-001 | TC-071, TC-072 |
| SCR-247, 248, 252, 253 | FR-141 | — | FEATURE-083 | ADMIN-API-002 | TC-071 |
| SCR-254..257 | FR-055 | — | FEATURE-084 | APPROVAL-API-005 | TC-054 |
| SCR-258..260 | FR-142 | — | FEATURE-085 | ACTIVITY-API-007 | TC-073, TC-074 |
| SCR-250, 251, 267 | FR-143 | — | FEATURE-086 | ACTIVITY-API-008 | TC-075 |
| SCR-265 | FR-061 | — | FEATURE-068 | REVISION-API-003 | TC-066, TC-067 |
| SCR-266 | FR-150 | — | FEATURE-094 | DASH-API-002 | TC-090 |
| SCR-280..291 | FR-080..082 | — | FEATURE-088..092 | TICKET-API-001..006 | TC-076..078 |
| CMP-01..CMP-16 | design system | STORY-001 | FEATURE-001 / TASK-001..007 | — | TC-085, TC-086 |
| *(no screen)* | FR-071 notif centre | — | FEATURE-075 | NOTIF-API-001/002 | TC-079 |
| *(no screen)* | FR-151 search | — | EPIC-021 | SEARCH-API-001 | `TBD` |
| *(no screen)* | FR-150 reports | — | EPIC-022 | REPORT-API-001 | `TBD` |

**Traceability health:** 168 screens → 60 functional requirements → 102 features → ~210 tasks → 76 APIs → 95 test cases. Five requirements have **no Figma screen** (invitation acceptance, notification centre, delegation, search results, reports) and are flagged as design debt in EPIC-024.

---

# 29. Nextcloud Documentation Structure

Recommended structure under a Nextcloud group folder named **`Isler — Project Documentation`**, shared with the delivery team (edit) and the client (comment):

```
Isler — Project Documentation/
│
├── 00_Index/
│   ├── README.md                     ← what lives where, ownership, update cadence
│   └── Document_Register.md          ← doc ID, owner, version, last review date
│
├── 01_Product/
│   ├── PRODUCT-REQUIREMENTS-DOCUMENT.md   ← THE source of truth
│   ├── Product_Overview.md
│   ├── User_Personas.md
│   └── Glossary.md                   ← NPD terms: N1, DVP, SKD BOM, PFMEA, GRN, RFQ, PI/PO
│
├── 02_UX_UI/
│   ├── Screen_Inventory.md
│   ├── User_Flows.md
│   ├── Design_Requirements.md        ← states, responsive, accessibility
│   ├── Design_System.md              ← tokens, components, variants
│   └── assets/                       ← exported Figma frames, PNG/SVG
│
├── 03_Functional_Requirements/
│   ├── Functional-Requirements.md
│   ├── Business_Rules.md
│   └── Validation_Rules.md
│
├── 04_Technical/
│   ├── Architecture.md
│   ├── API-Requirements.md
│   ├── Data-Model.md
│   ├── Security_and_Privacy.md
│   └── Integrations.md
│
├── 05_Project_Management/
│   ├── OpenProject-Backlog.md
│   ├── Milestones.md
│   ├── Dependencies.md
│   ├── Risk_Register.md
│   └── Decision_Log.md               ← every TBD, who decided, when, why
│
├── 06_QA/
│   ├── QA-Test-Plan.md
│   ├── Traceability-Matrix.md
│   └── Defect_Triage_Policy.md
│
└── 07_Meetings/
    ├── Discovery_Workshops/
    └── Sprint_Reviews/
```

**Nextcloud conventions to adopt:**
- Enable **file versioning** and set retention to at least 90 days on this folder.
- Keep the consolidated PRD as the single authoritative document; satellite files expand detail and must link back to their PRD section.
- Use Nextcloud **Talk** for a `#isler-docs` channel and **Deck** only for documentation chores — all delivery work lives in OpenProject, never duplicated here.
- Add a **Decision_Log.md** entry for every `TBD` resolved; reference the entry ID from the OpenProject DECISION work packages.
- Do **not** overwrite existing documents — check contents first, then add a new version with an incremented revision-history row.

**Cross-system linking convention:**
- OpenProject work package descriptions link to the Nextcloud document anchor, e.g. `…/01_Product/PRODUCT-REQUIREMENTS-DOCUMENT.md#fr-014-schedule-generation-from-template`
- Figma frames are referenced by node ID (`12:16380`) and SCR ID together so either system can resolve the other.

---

# 30. Open Questions / TBD

> These are ordered by how much they block delivery. Items marked **BLOCKING** must be resolved before the sprint that touches them.

| # | Question | Area | Blocks | Owner |
|---|---|---|---|---|
| Q-01 | **"Reveal Password" implies reversible password storage. Confirm we replace it with a generate-once temporary password.** | Security | **BLOCKING** — EPIC-003 | Client + Security |
| Q-02 | **Do template edits affect in-flight projects, or do projects pin a template version?** | Templates | **BLOCKING** — EPIC-006 | Product |
| Q-03 | **Formal approval state machine: what happens on rejection at level 2 — full reset, or return to level 2 after resubmission? Can a level be partially replaced?** | Approvals | **BLOCKING** — EPIC-010 | Product |
| Q-04 | **Date arithmetic: calendar days or working days? Which holiday calendar? Does "Weeks Start On" affect scheduling or only display?** | Scheduling | **BLOCKING** — EPIC-007/009 | Product |
| Q-05 | **If the Development Grade changes after the schedule is generated, does the schedule regenerate, merge, or stay fixed?** | Scheduling | **BLOCKING** — EPIC-007 | Product |
| Q-06 | Does completing an activity with multiple successors start all of them? | Scheduling | EPIC-009 | Product |
| Q-07 | Are custom platform roles creatable, or are the five fixed? | RBAC | EPIC-003 | Product |
| Q-08 | Record-level scoping: can a PM see projects they don't own? Can an Engineer see the whole schedule or only their activities? | RBAC | EPIC-003 | Product |
| Q-09 | Is the operational "System Settings" nav item the same screen as the Admin one, or personal preferences? | Navigation | EPIC-001 | Product |
| Q-10 | Can an Admin also operate as a PM (switch shells), or is Admin strictly a console? | Navigation | EPIC-001 | Product |
| Q-11 | **Reports module: what reports, what filters, what export formats, scheduled or on-demand?** | Reports | EPIC-022 | Client |
| Q-12 | **Global search: what is searchable, how are results grouped, is it permission-filtered?** | Search | EPIC-021 | Product |
| Q-13 | **Dashboard KPIs (CSAT, NPS, Market Share, Marketing Spend, Geographical Performance, Defect Rate, Reach, Financial/Revision Performance) — where does this data come from?** | Dashboards | EPIC-020 | Client |
| Q-14 | **Budget: the notification matrix has a budget-threshold alert and activities reference budget approval, but no budget field exists. Is budget in scope?** | Data model | EPIC-016 | Client |
| Q-15 | **Timesheets: "Timesheet entry" is a task-completion requirement with no supporting feature. In scope?** | Data model | EPIC-005 | Client |
| Q-16 | "Enable Recurring Tasks" setting has no supporting UI. In scope? | Features | EPIC-005 | Client |
| Q-17 | Registration: the login screen links to "Register here!" but no flow exists. Remove the link, or design self-registration? | Auth | EPIC-002 | Product |
| Q-18 | Partial import: are valid rows committed while invalid rows are skipped, or is it all-or-nothing? | Imports | EPIC-017 | Product |
| Q-19 | Revision numbering: `Rev 1` vs `Rev 1.1` vs `Rev 2.2` — what is the scheme, and does a minor revision mean something different? | Revisions | EPIC-014 | Product |
| Q-20 | Activity ID scheme: schedules use `MT-###`, settings define `ACT-#####`. Which is authoritative? | ID formats | EPIC-005 | Product |
| Q-21 | Evaluation scoring: what is the scale, is it weighted, is there a pass threshold, does a failed gate block the stage? | Evaluation | EPIC-015 | Product |
| Q-22 | What is "Add New Category" on the Timeline view? | Timeline | EPIC-013 | Design |
| Q-23 | Sub-activity durations: do they roll up into the activity duration or are they advisory? | Scheduling | EPIC-009 | Product |
| Q-24 | Is the platform single-organisation or multi-tenant? General Settings has one Organisation Profile, which suggests single. | Architecture | **BLOCKING** — schema | Client |
| Q-25 | Approval escalation target: who does an auto-escalated approval go to? | Approvals | EPIC-010 | Product |
| Q-26 | Delegation: no configuration screen exists. Is it in scope, and who sets it — the approver or an Admin? | Approvals | EPIC-010 | Product |
| Q-27 | Notification centre: the bell exists but no panel is designed. Required for MVP? | Notifications | EPIC-016 | Design |
| Q-28 | SMS channel: which provider, and is SMS actually required at launch? | Notifications | EPIC-016 | Client |
| Q-29 | Mobile/tablet: in scope at all? If yes, which modules and when? | Responsive | **BLOCKING** — EPIC-024 | Client |
| Q-30 | When a member is replaced, are their open activities auto-reassigned to the replacement? | Governance | EPIC-018 | Product |
| Q-31 | "Effective From" on Change PM — is the change scheduled for that date or applied immediately? | Governance | EPIC-018 | Product |
| Q-32 | Reopening an activity: what happens to successors that already started? | Governance | EPIC-018 | Product |
| Q-33 | Data residency and retention policy; anonymisation of departed employees. | Compliance | EPIC-023 | Client + Legal |
| Q-34 | Does the "Approve" permission alone grant approval rights, or must the user also be a named approver? (We assume the latter.) | RBAC | EPIC-010 | Product |
| Q-35 | Session/idle timeout duration and "Remember Password" persistence period. | Auth | EPIC-002 | Client |
| Q-36 | Are there SLAs on tickets, and does escalation follow an SLA breach? | Tickets | EPIC-019 | Client |
| Q-37 | Is there an existing codebase, ERP or PLM to integrate with for master data? | Integrations | Architecture | Client |
| Q-38 | Localisation: is a second language actually required, or is "Default Language" cosmetic? | i18n | EPIC-005 | Client |

---

# 31. Assumptions

| # | Assumption | Risk if wrong |
|---|---|---|
| A-01 | The platform is single-organisation (one Organisation Profile in General Settings). | Schema rework if multi-tenant |
| A-02 | Platform roles gate screens; project team roles gate activity ownership. | Permission model rework |
| A-03 | Target Date = Start Date + Duration, with successors following predecessors. | Every date in the product is wrong |
| A-04 | Activity deletion is a soft delete (because Restore exists). | Restore is unimplementable |
| A-05 | Approval "Required Approvers" means *N of the listed approvers must approve*, not *all*. | Approval engine behaves incorrectly |
| A-06 | Rejection returns the subject to the submitter for correction and resubmission. | Approval engine behaves incorrectly |
| A-07 | Submitting a project locks the schedule, which is why the Revision flow exists. | Revision feature loses its purpose |
| A-08 | Mandatory sub-activities block parent completion. | Governance intent lost |
| A-09 | Evaluation score is 0–100 (the design shows 80). | Validation wrong |
| A-10 | The 25 MB limit and PDF/DOCX/XLSX types apply to all document uploads; XLSX/CSV to imports; PNG/SVG ≤2 MB to the logo. | Upload rules inconsistent |
| A-11 | Dashboard market/financial widgets are placeholder content, not committed scope. | Major undocumented integration scope |
| A-12 | Desktop-only at 1440px is acceptable for v1. | Responsive rework |
| A-13 | Email is the only notification channel required at launch; SMS is Phase 2+. | Provider procurement delay |
| A-14 | The five roles are fixed; no custom-role builder is required. | Feature gap |
| A-15 | Departments are a managed master-data list (they appear in filters and user records). | Missing CRUD screen |
| A-16 | The project "Industry" and "PO Type" columns in the Admin list are project fields defined via the Project Detail Template, not hard-coded. | Template model incomplete |
| A-17 | "Under Registration", "Under Approval" and "Under Approved" are distinct statuses, not typos for one another. | State machine wrong |
| A-18 | Global search returns projects, activities and people, permission-filtered. | Scope wrong |
| A-19 | One RFQ document per project (a single upload slot is shown). | Data model wrong |
| A-20 | Approval levels are capped at a configurable maximum; the design demonstrates up to 4. | Engine limits wrong |

---

# 32. Final Development Readiness Assessment

## Scores

| Dimension | Score | Rationale |
|---|---|---|
| **Design Completeness** | **68 / 100** | Happy paths and exception/governance flows are unusually thorough (168 screens). Loses heavily for zero loading/empty/error/403/404/offline states, zero responsive variants, and five features referenced in navigation or settings with no screens at all. |
| **Requirement Completeness** | **74 / 100** | Modules, entities, business rules and validations are recoverable in detail from the design. Loses for the undefined scheduling calendar, approval state machine edge cases, grade-change behaviour, scoring rules, and the entirely undefined Reports and Search modules. |
| **Development Readiness** | **70 / 100** | Roughly 70% of screens could enter build after a two-week discovery closure. The five BLOCKING questions (Q-01 to Q-05, plus Q-24) gate the highest-value epics. |
| **Backend / API Readiness** | **62 / 100** | The entity model is confidently inferable and 76 endpoints are specified — but none is confirmed, no API contract exists, no schema has been agreed, and three settings (budget, timesheet, recurring tasks) reference data that does not exist. |
| **QA Readiness** | **66 / 100** | 95 scenarios are derivable and traceable, but negative-path and state testing cannot be fully specified until the missing states are designed and the approval state machine is signed off. |
| **Overall** | **68 / 100** | A strong, unusually complete design for a first pass — held back by system states, responsive strategy, and a handful of load-bearing undefined rules. |

## What is ready for development

- The **entire Admin console**: User Management, Roles & Permissions, Master Data (4 entities with CRUD + import), System Settings (6 groups), Project Configuration (4 template types). These are drawn in detail, internally consistent, and behaviourally unambiguous.
- **Authentication** except invitation acceptance.
- The **project creation wizard** steps 1, 2 and 5 (Details, Teams, Approval setup).
- The **project workspace** tab structure and the Details, Team, Files and Recent Logs tabs.
- **Activity and sub-activity execution**, including the completion rules, which are unusually well specified.
- The **ticket desk**, end to end.
- **Admin governance interventions** — the best-specified part of the design: every intervention has a reason field, a confirmation dialog and a visible audit annotation.
- The **design system**: a 20-variant button set, typography ramp, icon set, table, chip, toggle and pagination components are all defined.

## What is missing

1. **Every system state.** No loading, empty, error, offline, 403, 404 or 500 screen exists across 168 frames.
2. **Every responsive variant.** Desktop 1440px only; no tablet, no mobile.
3. **Five referenced-but-undesigned features:** Reports (in the nav), Global Search results (search box in every header), Notification centre (bell in every header), Invitation acceptance / first-login password set, Approval delegation (enabled by a setting).
4. **A registration flow** that the login screen links to.
5. **Template versioning**, without which admin edits will corrupt live projects.
6. **Three orphaned settings**: budget threshold, timesheet entry, recurring tasks — each enables behaviour with no supporting data model or UI.
7. **The scheduling calendar definition** — the single most load-bearing undefined rule in the product.

## What must be clarified with the product/client team

Run a **two-week discovery closure** before sprint 1, structured as four workshops:

1. **Security & identity** — Q-01 (reveal password), Q-17 (registration), Q-24 (tenancy), Q-33 (privacy), Q-35 (sessions).
2. **Scheduling & templates** — Q-02 (versioning), Q-04 (calendar), Q-05 (grade change), Q-06, Q-19, Q-20, Q-23.
3. **Approvals & governance** — Q-03 (state machine), Q-25, Q-26, Q-30, Q-31, Q-32, Q-34.
4. **Scope boundaries** — Q-11 (reports), Q-12 (search), Q-13 (dashboard data), Q-14 (budget), Q-15 (timesheets), Q-16, Q-28, Q-29 (mobile), Q-36, Q-37.

Every answer becomes an entry in `Decision_Log.md` and closes its corresponding DECISION work package in OpenProject.

## What should be added to Figma

**Priority 1 (blocks production readiness):**
- A **system-state kit**: skeleton loaders (table, form, card, detail), empty states with illustration + action, inline and page-level error states with retry, 403, 404, 500, offline banner, session-expired modal.
- **Invitation acceptance / set-your-password** screen.
- Inline **field-error states** on all forms (only the login screen hints at one).

**Priority 2 (blocks Phase 2):**
- **Notification centre** panel.
- **Global search results** screen.
- **Approval delegation** configuration screen.
- **Registration** screen, or removal of the link.
- **Department management** screens (departments are referenced everywhere but never managed).

**Priority 3 (scope-dependent):**
- **Reports** module screens.
- **Responsive** breakpoints for tablet and the mobile subset.
- **Budget** and **timesheet** screens, if those settings are to be honoured.

**Also worth adding:** a documented design-token set, and a full copy review — the file contains at least fifteen visible typos which must not reach production strings.

## What backend APIs are required

76 endpoints across 20 groups (full table in §11). The build-order priority is:

1. `AUTH-API-001..009` — nothing works without identity.
2. `ROLE-API-001/002` + the permission middleware — nothing is safe without authorisation.
3. `USER-API-001..004` — users must exist before teams do.
4. `MASTER-API-001..004, 007, 008` — the wizard's pickers depend on these.
5. `SETTINGS-API-001..006` — ID formats and defaults gate project creation.
6. `TEMPLATE-API-001..008` — the wizard is generated from templates.
7. `PROJECT-API-001..008` — project creation and workspace.
8. `ACTIVITY-API-001..006` + `APPROVAL-API-001..004` — execution and governance.
9. `FILE-API-001..003`, `COMMENT-API-001`, `PROJECT-API-011` — attachments and audit.
10. Everything else follows the Phase 2 epic order.

## What OpenProject work packages should be created first

Create these **in week 1**, in this order:

| Order | Work Package | Type | Why first |
|---|---|---|---|
| 1 | TASK-054, TASK-106, TASK-127, TASK-184, TASK-150 + Q-24 | **Decision** | The five BLOCKING questions; nothing safe can be built around them |
| 2 | FEATURE-100, FEATURE-101, FEATURE-102 (EPIC-024) | Feature | Design debt has a long lead time — start the design team immediately |
| 3 | TASK-001..007 (design system) | Task | Every screen depends on the component library |
| 4 | TASK-016..021 (backend scaffolding, audit log, CI) | Task | Foundation for all APIs |
| 5 | TASK-008..011 (app shell + permission-driven nav) | Task | Frame for every screen |
| 6 | TASK-022..028 (login) | Task | First demonstrable slice |
| 7 | TASK-056..063 (roles, matrix, permission middleware) | Task | Authorisation must exist before any business feature |
| 8 | TASK-044..055 (user management) | Task | Users precede teams |
| 9 | FEATURE-013..018 (master data) | Feature | Wizard dependency |
| 10 | FEATURE-019..024 (settings) | Feature | ID formats gate project creation |

Also create in week 1, as tracking artefacts: the **Risk Register** (RSK-01..18 as `Risk` work packages) and a **Milestone** work package for each of M0–M10.

---

*End of document. This PRD is the primary source of truth; the satellite documents in the same folder expand individual sections and must be kept consistent with it.*
