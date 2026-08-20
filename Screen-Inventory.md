# Screen Inventory — Isler
**Source:** Figma `kyQ5AtepSoHff7XcHOHPYZ` · Pages: `Product manager` (0:1), `Admin` (1:2)
**Version:** 1.0 · 20 Aug 2026 · Status: Draft
**Parent document:** `PRODUCT-REQUIREMENTS-DOCUMENT.md` §5

---

## 1. How the file is organised in Figma

| Page | Section | Node | Screens | Notes |
|---|---|---|---|---|
| Product manager | Isler → Creating a project | 12:15871 | 26 | 5-step project creation wizard + modals |
| Product manager | Isler → Task View and Sub Tasks | 12:24599 | 47 | Activity execution, approvals, evaluation |
| Product manager | Isler → Dashboard / Project / Todo list | 12:37116 | 25 | Dashboard, to-do, portfolio |
| Product manager | Isler → Approve flow | 12:44132 | 13 | Approver's read-only journey |
| Product manager | Isler → Login Page | 13:212585 | 14 | Auth + recovery |
| Product manager | Isler → Revision Flow | 12:120369 | 21 | Schedule revision + approval |
| Product manager | Isler → Project Schedule Pages | 12:125371 | 20 | Project workspace tabs |
| Admin | Admin → Admin User Management | 2:20677 | 21 | Users, import, invitations |
| Admin | Admin → Roles and permissions | 2:35000 | 8 | Role matrix per role |
| Admin | Admin → System Settings | 2:39996 | 10 | 6 settings groups |
| Admin | Admin → Master data | 20:34208 | 39 | 4 entities × list/add/import/validate |
| Admin | Admin → Project Configuration | 2:72079 | 35 | 4 template types |
| Admin | Admin → Admin Projects | 2:88720 | 40 | Oversight + interventions |
| Admin | Admin → Admin Ticket | 2:160232 | 10 | Ticket desk |
| Admin | Components | 20:33186 | — | Design system |

**Canvas dimensions:** every screen frame is 1440×720, 1444×720, 1440×900 or 1444×900. No other artboard sizes exist.

---

## 2. Full screen list

> See `PRODUCT-REQUIREMENTS-DOCUMENT.md` §5.1–§5.15 for the complete tabular inventory with Purpose, Role, Entry Point, Actions, Next Screen and UI State for all 168 screens (SCR-001 → SCR-291).

### Quick index by ID range

| Range | Module | Count |
|---|---|---|
| SCR-001 – SCR-013 | M01 Authentication | 13 |
| SCR-020 – SCR-040 | M04 Project Creation Wizard | 21 |
| SCR-050 – SCR-069 | M02/M03/M05 Dashboard, To-Do, Portfolio | 20 |
| SCR-070 – SCR-080 | M06/M07 Project Workspace | 11 |
| SCR-090 – SCR-114 | M08/M09 Activities, Sub-activities, Evaluation | 25 |
| SCR-120 – SCR-124 | M10 Approve Flow | 5 |
| SCR-130 – SCR-142 | M11 Revision Flow | 13 |
| SCR-150 – SCR-164 | M16 User Management | 15 |
| SCR-170 – SCR-175 | M17 Roles & Permissions | 6 |
| SCR-180 – SCR-187 | M20 System Settings | 8 |
| SCR-190 – SCR-207 | M18 Master Data | 18 |
| SCR-210 – SCR-235 | M19 Project Configuration | 26 |
| SCR-240 – SCR-268 | M21 Admin Projects & Governance | 29 |
| SCR-280 – SCR-291 | M15 Support Tickets | 12 |
| CMP-01 – CMP-16 | Shared components | 16 families |

---

## 3. Screens that are visually similar but functionally distinct

Per the analysis brief, these were **not** collapsed:

| Group | Screens | What differs |
|---|---|---|
| Login | SCR-001..005 | Default / focus / validation error / filled / alt |
| Teams (wizard) | SCR-024, 025, 026 | Empty / picker open / selection with bulk remove |
| Schedule (wizard) | SCR-028, 029, 030 | Default / 2 rows selected / fully expanded table |
| Approval (wizard) | SCR-034, 035, 036 | Empty / populated levels / selection |
| Activity detail | SCR-090, 091, 092 | Assigned / reassignment / send-for-approval |
| Activity approval | SCR-100..104 | Build / select / submit / pending / decided |
| Approval configurations | SCR-105..108 | 1 level / L1+L2 decided / L1+L2 pending / up to L4 |
| Self evaluation | SCR-109..112 | Empty / completed / self+final pending / approved |
| User list | SCR-150..153 | Default / searched / invitation-not-sent / bulk selection |
| Import (users + 4 master entities) | SCR-156/157, 193/204, 196/205, 199/206, 202/207 | Upload step vs validation-result step, per entity |
| Project Config templates | SCR-210/211/212, 215/216/217, 222/223/224, 226/227/228/229 | Near-empty / inline-add / populated / picker states |
| Admin approval tab | SCR-255, 256, 257 | Decided / pending / replaced-by-admin |
| Ticket detail | SCR-283, 284, 285 | Open / in progress / resolved |
| Project list | SCR-060, 062, 063 | Default / drop modal / post-drop statuses |
| Revision schedule | SCR-130, 133, 139 | Baseline / editing / post-revision |

---

## 4. Screens that DO NOT exist and must be designed

| Missing screen | Referenced by | Priority |
|---|---|---|
| Invitation acceptance / first-login password set | Add User → "Send Invitation Email" | P1 |
| Registration | Login → "Register here!" | P1 (or remove link) |
| Notification centre panel | Bell icon in every header | P1 |
| Global search results | Search box in every header | P1 |
| Reports (all screens) | "Reports" nav item | P2 |
| Approval delegation configuration | Approval Settings → "Allow Approval Delegations" | P2 |
| Department management | Departments referenced in users, teams, approvals, filters | P2 |
| Budget entry/tracking | Notification Settings → "Budget Threshold Reached" | P2 |
| Timesheet entry | Task Settings → "Timesheet entry" completion requirement | P2 |
| Recurring task configuration | Task Settings → "Enable Recurring Tasks" | P3 |
| Loading skeletons (all screens) | — | **P0** |
| Empty states (most list screens) | — | **P0** |
| Error states (inline + page) | — | **P0** |
| 403 / 404 / 500 / offline / session-expired | — | **P0** |
| Tablet and mobile layouts | — | P1 (scope decision needed) |

---

## 5. Component inventory

| ID | Component | Node | Variants | Notes |
|---|---|---|---|---|
| CMP-01 | Button | 20:33291 | 20 | 4 types × 5 states |
| CMP-02 | Button content | 20:33221/224/227/230 | 4 | text, left icon, right icon, icon-only |
| CMP-03 | Nav Bar | 2:88636 | 2 | Nav (240px) / Collapse (72px) |
| CMP-04 | Table header/body cell | many | — | fixed widths, hidden-column variants present |
| CMP-05 | Pagination | 12:59350, 2:157186, 2:169810 | — | "Show N Entries" + page numbers + Next |
| CMP-06 | Field type | 12:142119 | 3 | Text / Dropdown / Date editor |
| CMP-07 | Field with label | 12:142157 | 3 | Text Field / Dropdown Field / Date Editor |
| CMP-08 | Chip | 107:53124 | 3 | Default / Selected / Partial |
| CMP-09 | Grade selector | 135:63734 | 3 | Default / Not Selected / Partially Selected |
| CMP-10 | Toggle | 12:125557, 2:47040 | 2 | on/off |
| CMP-11 | Radio button | 13:215148 | — | login "Remember Password" |
| CMP-12 | Password option card | 2:20666 | 2 | Selected / Not selected |
| CMP-13 | Credential option | 2:34414 | 3 | Default / Temporary PWD / Send Invitation |
| CMP-14 | Toast | 2:24598, 2:47119, 2:103310 | — | success |
| CMP-15 | Icon set | 20:33232 | ~25 | Phosphor-style: Plus, FloppyDisk, Export, ArrowLeft, ArrowCounterClockwise, ClockCounterClockwise, ChartBarHorizontal, ListDashes, DotsThreeVertical, UserSwitch, Caret×4, CalendarBlank, CalendarDots, Trash, Play, ArrowUpRight, Check, X, ChartBar, CheckCircle, Warning, Paperclip, Minus |
| CMP-16 | Typography ramp | 20:33274 | 16 | Type@9 → Type@36 |
| CMP-17 | Dashboard member card | 12:60005 | 3 | One member / Two members / Variant3 |
| CMP-18 | Schedule table | 12:182879 | 6 | Expandable ×3 / Collapsable ×3 |
| CMP-19 | Activity open/close row | 2:85361, 107:51530 | 4 | Row Opened / Start Filling / Grades Selected / Filled |
| CMP-20 | KPI card | 2:160203 | 4 instances | Total Projects etc. |
| CMP-21 | Ticket tile | 12:56317 | 2 | Default / Variant2 |
| CMP-22 | Approval-when-creating block | 12:165326 | 3 | level scaffolds |
| CMP-23 | Team member block | 12:84528 | 5 | Add Member / Filled / variants |
| CMP-24 | Structured variants legend | 20:33187/197/209 | — | documents States and Button Types |

---

## 6. Design-system observations

- **Layout grid:** 240px sidebar + 1200px content area, with a 1152px inner content column and 24px gutters.
- **Header bar:** 52px tall, containing global search (529px), notification bell and avatar.
- **Modal widths:** 500px, 640px and 1152px/1192px for large in-page panels.
- **Table row heights:** 41px, 44px, 55px, 77px and 80px are all in use — **inconsistent; standardise to a 3-density scale.**
- **Typography floor:** the ramp descends to Type@9, which is too small for accessible body text; restrict ≤11px to decorative use only.
- **Status colours:** To do / Progress / Completed / Delay are colour-only in the schedule and timeline — must add a non-colour indicator for WCAG conformance.
