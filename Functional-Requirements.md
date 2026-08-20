# Functional Requirements — Isler
**Version:** 1.0 · 20 Aug 2026 · **Parent:** `PRODUCT-REQUIREMENTS-DOCUMENT.md` §8, §12, §13

This document is the developer-facing expansion of the PRD's functional requirements, business rules and validation rules. Every requirement is traceable to a Figma screen and to at least one test case.

---

## 1. Requirement register

| FR ID | Module | Feature | Priority | Screens | Confidence |
|---|---|---|---|---|---|
| FR-001 | M01 | User login | P0 | SCR-001..005 | Figma confirmed |
| FR-002 | M01 | Forgot password (OTP) | P0 | SCR-006/007 | Figma confirmed |
| FR-003 | M01 | Verify code | P0 | SCR-008/009 | Figma confirmed |
| FR-004 | M01 | Password policy & reset | P0 | SCR-010..013 | Figma confirmed |
| FR-005 | M01 | Session management | P0 | — | Recommended |
| FR-006 | M01 | Registration | — | — | TBD |
| FR-010 | M04 | Wizard shell | P0 | SCR-020..040 | Figma confirmed |
| FR-011 | M04 | Project header data | P0 | SCR-020 | Figma confirmed |
| FR-012 | M04 | RFQ upload | P0 | SCR-021/022 | Figma confirmed |
| FR-013 | M04 | Team assembly | P0 | SCR-024..027 | Figma confirmed |
| FR-014 | M04 | Schedule generation | P0 | SCR-028..031 | Figma + inferred |
| FR-015 | M04/M07 | Timeline view | P1 | SCR-032/073 | Figma confirmed |
| FR-016 | M04 | Approval routing setup | P0 | SCR-033..036 | Figma confirmed |
| FR-017 | M04 | Submit for approval | P0 | SCR-037/040 | Figma confirmed |
| FR-020 | M05 | Project list | P0 | SCR-060..066 | Figma confirmed |
| FR-021 | M05 | Project statuses | P0 | — | Figma + TBD |
| FR-022 | M06 | Workspace tabs | P0 | SCR-070..076 | Figma confirmed |
| FR-023 | M05 | Drop project | P1 | SCR-062/063 | Figma confirmed |
| FR-024 | M12 | Files register | P0 | SCR-075 | Figma confirmed |
| FR-025 | M13 | Activity log | P0 | SCR-074 | Figma confirmed |
| FR-030 | M07 | Schedule table | P0 | SCR-072/079/080 | Figma confirmed |
| FR-031 | M08 | Activity detail | P0 | SCR-090..092 | Figma confirmed |
| FR-032 | M08 | Sub-activities | P0 | SCR-093 | Figma confirmed |
| FR-033 | M08 | Complete activity | P0 | SCR-095..098 | Figma confirmed |
| FR-034 | M08 | Reassign activity | P1 | SCR-091/094 | Figma confirmed |
| FR-035 | M08 | Auto-complete sub-activities | P1 | SCR-183 setting | Figma confirmed |
| FR-036 | M08 | Overdue tracking | P1 | SCR-183 setting | Figma confirmed |
| FR-040 | M09 | Self evaluation | P1 | SCR-109/110 | Figma confirmed |
| FR-041 | M09 | Final evaluation | P1 | SCR-111/112 | Figma confirmed |
| FR-050 | M10 | Approval lifecycle | P0 | SCR-100..108 | Figma + TBD |
| FR-051 | M10 | Approve / reject | P0 | SCR-056..058/124 | Figma confirmed |
| FR-052 | M10 | Approval history | P0 | SCR-104/255 | Figma confirmed |
| FR-053 | M10 | Reminders & escalation | P1 | SCR-184 setting | Figma confirmed |
| FR-054 | M10 | Delegation | P2 | SCR-184 setting | Recommended |
| FR-055 | M21 | Replace approver | P1 | SCR-254..257 | Figma confirmed |
| FR-060 | M11 | Request revision | P1 | SCR-130..133 | Figma confirmed |
| FR-061 | M11 | Revision approval | P1 | SCR-134..139 | Figma confirmed |
| FR-062 | M11 | Revision history | P1 | SCR-076/264 | Figma confirmed |
| FR-070 | M14 | Notification events | P1 | SCR-185 | Figma confirmed |
| FR-071 | M14 | Notification centre | P1 | — | Recommended |
| FR-080 | M15 | Raise ticket | P1 | SCR-282 | Figma confirmed |
| FR-081 | M15 | Ticket queue | P1 | SCR-280..287 | Figma confirmed |
| FR-082 | M15 | Work a ticket | P1 | SCR-283..290 | Figma confirmed |
| FR-090 | M16 | User list | P0 | SCR-150..153 | Figma confirmed |
| FR-091 | M16 | Create user | P0 | SCR-154/155 | Figma confirmed |
| FR-092 | M16 | Import users | P1 | SCR-156/157 | Figma confirmed |
| FR-093 | M16 | Invitations | P0 | SCR-152/153 | Figma confirmed |
| FR-094 | M16 | Temporary password | P0 | SCR-160 | Figma — **security conflict** |
| FR-095 | M16 | Activate / deactivate | P0 | SCR-150 | Figma confirmed |
| FR-100 | M17 | Permission matrix | P0 | SCR-170..175 | Figma confirmed |
| FR-101 | M17 | Server-side enforcement | P0 | — | Recommended (mandatory) |
| FR-102 | M17 | Role CRUD | — | — | TBD |
| FR-110 | M18 | Master-data hierarchy | P0 | SCR-190..202 | Figma confirmed |
| FR-111 | M18 | Master-data CRUD | P0 | SCR-191..202 | Figma confirmed |
| FR-112 | M18 | Master-data import | P1 | SCR-193..207 | Figma confirmed |
| FR-113 | M18 | Referential integrity | P0 | — | Recommended |
| FR-120 | M19 | Project Detail Template | P0 | SCR-210..214 | Figma confirmed |
| FR-121 | M19 | Team Template | P0 | SCR-215..218 | Figma confirmed |
| FR-122 | M19 | Approval Template | P0 | SCR-219..221 | Figma confirmed |
| FR-123 | M19 | Schedule Template — Stages | P0 | SCR-222..225 | Figma confirmed |
| FR-124 | M19 | Schedule Template — Activities | P0 | SCR-226..230 | Figma confirmed |
| FR-125 | M19 | Schedule Template — Sub-Activities | P0 | SCR-231..233 | Figma confirmed |
| FR-126 | M19 | Template versioning | P0 | — | Recommended (critical) |
| FR-130 | M20 | General Settings | P0 | SCR-181 | Figma confirmed |
| FR-131 | M20 | Project Settings | P0 | SCR-182 | Figma confirmed |
| FR-132 | M20 | Task & Activity Settings | P0 | SCR-183 | Figma confirmed |
| FR-133 | M20 | Approval Settings | P0 | SCR-184 | Figma confirmed |
| FR-134 | M20 | Notification Settings | P1 | SCR-185 | Figma confirmed |
| FR-135 | M20 | ID & Format Settings | P0 | SCR-186 | Figma confirmed |
| FR-140 | M21 | Change Project Manager | P1 | SCR-243..245 | Figma confirmed |
| FR-141 | M21 | Replace Team Member | P1 | SCR-252/253 | Figma confirmed |
| FR-142 | M21 | Reopen Activity | P1 | SCR-258..260 | Figma confirmed |
| FR-143 | M21 | Restore Activity | P1 | SCR-250/251 | Figma confirmed |
| FR-144 | M21 | Admin project oversight | P1 | SCR-240..268 | Figma confirmed |
| FR-150 | M22 | Reports | — | — | TBD |
| FR-151 | M23 | Global search | — | — | TBD |

Full narrative for each requirement (preconditions, main flow, alternative flow, validation, error handling, permissions, dependencies, acceptance criteria) is in **PRD §8**.

---

## 2. Business rules — BR-001 … BR-030

See **PRD §12** for the full table. Summary of the rules that most constrain implementation:

| Rule | Statement | Why it matters |
|---|---|---|
| BR-001 | Schedule content is determined by Development Grade | The wizard's step 3 is generated, never authored from scratch |
| BR-003 | Submission locks the schedule baseline | Creates the entire reason for the Revision module |
| BR-004 | Pending approval blocks activity completion | Explicit blocking dialog exists in the design |
| BR-005 | Completion auto-starts the successor | The schedule advances itself; no manual "start" action exists |
| BR-007 | A mandatory activity blocks stage closure | Stage gating is a first-class concept |
| BR-008/009/010 | Sequential vs parallel; a level resolves at its required-approver count | The approval engine must be generic and configurable |
| BR-013 | Post-baseline changes require an approved revision | Change control is enforced, not advisory |
| BR-015 | Dropping a project is approval-gated | Not a simple delete |
| BR-016/017 | Every admin intervention needs a reason, a confirmation and a permanent annotation | Governance is auditable by design |
| BR-019 | Imports are two-phase: validate then commit | Never write directly from an upload |
| BR-028 | Template edits must not mutate live projects | **Requires template versioning — currently missing** |

---

## 3. Validation rules — VR-001 … VR-042

See **PRD §13** for the full table with trigger and expected behaviour. Grouped summary:

**Authentication (VR-001..004):** email format; password ≥8 chars with uppercase, number and special character; confirm-password match; 6-digit numeric OTP.

**Project creation (VR-005..012):** required header fields; valid master-data hierarchy chain; Due ≥ Start; grade required; RFQ type and size; mandatory roles filled and within min/max; duration ≥ 1; approver counts and role eligibility.

**Execution (VR-013..019):** completion comment when configured; mandatory sub-activities complete; all evaluation items scored; rejection comment when configured; revision must contain a change and approvers; drop reason required.

**Administration (VR-020..036):** unique employee ID and email; import file type/size and per-row FK checks; unique master-data codes; category requires a brand; unique field names; ≥1 custom option; 1 ≤ min ≤ max members; unique positive stage order; acyclic activity dependencies; ≥1 grade; positive numeric settings; logo type/size; ID formats must contain a sequence placeholder.

**Governance and global (VR-039..042):** intervention reason required; new assignee must differ and hold the role; destructive actions confirmed; optimistic locking on concurrent edits.

**Implementation note:** validation must be duplicated client-side (for feedback) and server-side (for enforcement). The server is authoritative; the client must never be the only gate.

---

## 4. Settings that change functional behaviour

These settings are not cosmetic — each one branches application logic and needs its own test coverage.

| Setting | Screen | Behaviour it changes |
|---|---|---|
| Default Approval Workflow (Sequential/Parallel) | SCR-184 | Approval engine mode |
| Required Approval Levels | SCR-184 | Minimum levels on new templates |
| Approval Reminder After / Auto Escalation After | SCR-184 | Scheduled jobs |
| Allow Approval Delegations | SCR-184 | Enables an unbuilt feature |
| Require Comment on Rejection | SCR-184 | Blocks rejection without a comment |
| Allow Parallel Approval | SCR-184 | Overrides sequential ordering |
| Allow Reopen Completed Tasks | SCR-183 | Enables/disables FR-142 |
| Require Completion Comment | SCR-183 | Adds a precondition to FR-033 |
| Auto Complete Sub-Activities | SCR-183 | Parent auto-completion |
| Allow Task Reassignments | SCR-183 | Enables/disables FR-034 |
| Task Completion Requirements | SCR-183 | Adds preconditions (timesheet is unimplementable — Q-15) |
| Enable Overdue Tracking + Escalation Path | SCR-183 | Enables FR-036 |
| Default Due Duration | SCR-183 | Default activity duration |
| Enable Project Archiving / Archive after N | SCR-182 | Scheduled archiving job |
| Allow Project Reopening | SCR-182 | Enables project reopen |
| Project Delay Threshold | SCR-182 | Delay status computation |
| Default Project Status / Owner / Priority | SCR-182 | Wizard defaults |
| ID formats, Auto Numbering, Sequence Start, Padding | SCR-186 | All entity code generation |
| Time Zone, Date/Time Format, Currency, Weeks Start On | SCR-181 | Rendering everywhere; possibly scheduling (Q-04) |
| Notification matrix (7 events × 3 channels) | SCR-185 | Dispatch decisions |

---

## 5. Requirements with no Figma screen (design debt)

| FR | What is missing | Impact |
|---|---|---|
| FR-005 | Session-expired / re-login interaction | Users lose work silently |
| FR-006 | Registration | Dead link on the login screen |
| FR-054 | Delegation configuration | Setting toggles nothing |
| FR-071 | Notification centre | Bell icon is inert |
| FR-101 | 403 permission-denied page | No graceful refusal |
| FR-126 | Template version indicator | Silent data corruption risk |
| FR-150 | Reports | Nav item leads nowhere |
| FR-151 | Search results | Search box is inert |
| — | All loading, empty, error, 404, 500, offline states | Production-blocking |
