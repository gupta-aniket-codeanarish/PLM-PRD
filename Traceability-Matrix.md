# Traceability Matrix — Isler
**Version:** 1.0 · 20 Aug 2026 · **Parent:** `PRODUCT-REQUIREMENTS-DOCUMENT.md` §28

Chain: **Figma Screen → Requirement → User Story → OpenProject Work Package → API → Test Case**

---

## 1. Coverage summary

| Artefact | Count |
|---|---|
| Figma screens / states inventoried | 168 |
| Component families | 24 |
| Functional requirements | 60 |
| Business rules | 30 |
| Validation rules | 42 |
| Epics | 24 |
| Features | 102 |
| Tasks | ~210 |
| Proposed APIs | 76 |
| Primary test cases | 95 (+ ~42 validation negatives) |
| Requirements with **no** Figma screen | 9 |
| Figma screens with **no** requirement | 0 |

---

## 2. Master matrix

| Figma Screen | Node | Requirement | Story | Work Package | API | Test |
|---|---|---|---|---|---|---|
| SCR-001..005 Login | 13:212586 etc. | FR-001 | STORY-004 | FEATURE-005 / TASK-022..028 | AUTH-API-001/002/003 | TC-001..004 |
| SCR-006/007 Forgot password | 13:213366 | FR-002 | STORY-005 | FEATURE-006 / TASK-029, 034 | AUTH-API-004 | TC-005/006 |
| SCR-008/009 Verify code | 13:213764 | FR-003 | STORY-005 | FEATURE-006 / TASK-030/031 | AUTH-API-005/007 | TC-007..009 |
| SCR-010..013 Reset password | 13:214188 | FR-004 | STORY-005 | FEATURE-006 / TASK-032/033 | AUTH-API-006 | TC-010..012 |
| *(missing)* Invitation accept | — | FR-091 | STORY-006 | FEATURE-007 / TASK-037..040 | AUTH-API-008 | TC-016 |
| SCR-020..023 Wizard Details | 12:15872 | FR-011, FR-012 | STORY-014 | FEATURE-034 / TASK-111..117 | PROJECT-API-001, MASTER-API-001..004, FILE-API-001 | TC-031..035 |
| SCR-024..027 Wizard Teams | 12:16188 | FR-013 | STORY-014 | FEATURE-035 / TASK-118..123 | PROJECT-API-002 | TC-036/037 |
| SCR-028..031 Wizard Schedule | 12:16380 | FR-014 | STORY-015 | FEATURE-036 / TASK-124..130 | TEMPLATE-API-004, PROJECT-API-003 | TC-038..041 |
| SCR-032 Wizard Timeline | 12:16649 | FR-015 | STORY-014 | FEATURE-037 / TASK-131..134 | PROJECT-API-010 | TC-084 |
| SCR-033..036 Wizard Approval | 12:18168 | FR-016 | STORY-014 | FEATURE-038 / TASK-135..140 | PROJECT-API-004 | TC-042/043 |
| SCR-037..040 Submit | 12:18873 | FR-017 | STORY-014 | FEATURE-039 / TASK-141..143 | PROJECT-API-005 | TC-044/045 |
| SCR-050..052 PM Dashboard | 12:37117 | FR-150 | — | FEATURE-093 | DASH-API-001 | TC-090 |
| SCR-053..055 To-Do | 12:38480 | FR-020, FR-050 | — | FEATURE-059 / TASK-207..210 | DASH-API-003, APPROVAL-API-002 | TC-046 |
| SCR-056..058 Approve/Reject | 12:43364 | FR-051 | STORY-017 | FEATURE-051 / TASK-189..192 | APPROVAL-API-003 | TC-049..051 |
| SCR-060..066 Project List | 12:40077 | FR-020, FR-021, FR-023 | — | FEATURE-040/041/044 | PROJECT-API-006/009 | TC-069/070/080 |
| SCR-067 Overview | 125:62318 | FR-025 | — | FEATURE-058 | PROJECT-API-011 | TC-090 |
| SCR-069 Nav Bar | 12:43967 | — | STORY-002 | FEATURE-002 / TASK-008..010 | AUTH-API-009 | TC-023 |
| SCR-070/071 Details & Team | 12:125560 | FR-022 | — | FEATURE-042/043 | PROJECT-API-007/008 | TC-055 |
| SCR-072/079/080 Schedule tab | 12:125404 | FR-030 | — | FEATURE-045 / TASK-161..164 | ACTIVITY-API-001 | TC-084 |
| SCR-073 Timeline tab | 12:135522 | FR-015 | — | FEATURE-062 | PROJECT-API-010 | TC-084 |
| SCR-074 Recent Logs | 12:134953 | FR-025 | — | FEATURE-058 / TASK-204..206 | PROJECT-API-011 | TC-090 |
| SCR-075 Files | 12:135119 | FR-024 | — | FEATURE-056/057 | PROJECT-API-012, FILE-API-002 | TC-088 |
| SCR-076..078 Revision tab | 12:135339 | FR-060..062 | — | FEATURE-065..069 | REVISION-API-001..004 | TC-065..068 |
| SCR-090..092 Activity detail | 12:25028 | FR-031 | — | FEATURE-046 / TASK-165..171 | ACTIVITY-API-002/003 | TC-055 |
| SCR-093 Sub-activities | 12:30663 | FR-032 | — | FEATURE-047 / TASK-172..174 | ACTIVITY-API-006 | TC-056 |
| SCR-094 Confirm assignment | 12:35803 | FR-034 | — | FEATURE-046 / TASK-170 | ACTIVITY-API-005 | TC-060 |
| SCR-095..098 Complete | 12:24758 | FR-033 | STORY-016 | FEATURE-048 / TASK-175..180 | ACTIVITY-API-004 | TC-056..059 |
| SCR-100..104 Activity approval | 12:28296 | FR-050, FR-052 | STORY-017 | FEATURE-050/052 | APPROVAL-API-001/004 | TC-046..048/052 |
| SCR-105..108 Level configs | 12:32280 | FR-050 | STORY-017 | FEATURE-050 / TASK-184..188 | APPROVAL-API-001 | TC-046..048 |
| SCR-109/110 Self evaluation | 12:33653 | FR-040 | — | FEATURE-070 | EVAL-API-002 | TC-063 |
| SCR-111..114 Final evaluation | 12:34589 | FR-041 | — | FEATURE-071/072 | EVAL-API-003 | TC-064 |
| SCR-120..124 Approve flow | 12:44517 | FR-050, FR-051 | STORY-017 | FEATURE-051 | APPROVAL-API-003 | TC-046..051 |
| SCR-130..136 Revision request | 12:121394 | FR-060 | — | FEATURE-065..067 | REVISION-API-001..003 | TC-065 |
| SCR-137..142 Revision outcome | 12:124052 | FR-061, FR-062 | — | FEATURE-068/069 | REVISION-API-003/004 | TC-066..068 |
| SCR-150..153 User list | 2:20678 | FR-090 | STORY-007 | FEATURE-009 / TASK-044..047 | USER-API-001 | TC-013/014 |
| SCR-154/155 Add User | 2:24604 | FR-091 | STORY-008 | FEATURE-010 / TASK-048..051 | USER-API-002/007 | TC-015..017 |
| SCR-156/157 Import users | 2:25083 | FR-092 | — | FEATURE-077/078 | USER-API-005/006/009 | TC-018..020 |
| SCR-158/159 Success + toast | 2:27195 | FR-091 | STORY-008 | FEATURE-010 / TASK-053 | — | TC-015 |
| SCR-160 Reveal password | 2:31863 | FR-094 | STORY-008 | FEATURE-010 / TASK-052/054 | USER-API-008 | TC-017 |
| SCR-161..164 Filters & menus | 2:29076 | FR-090 | STORY-007 | FEATURE-009 | USER-API-001 | TC-014 |
| SCR-170 Roles list | 2:35001 | FR-100 | STORY-009 | FEATURE-012 / TASK-056 | ROLE-API-001 | TC-022 |
| SCR-171..175 Permission matrix | 2:35483 | FR-100, FR-101 | STORY-009 | FEATURE-012 / TASK-057..063 | ROLE-API-002 | TC-022..024 |
| SCR-180 Settings hub | 2:39997 | FR-130..135 | — | FEATURE-019 / TASK-071 | SETTINGS-API-001..006 | TC-081 |
| SCR-181 General | 2:40515 | FR-130 | — | FEATURE-020 / TASK-072..074 | SETTINGS-API-001 | TC-094/095 |
| SCR-182 Project settings | 2:41650 | FR-131 | — | FEATURE-021 | SETTINGS-API-002 | TC-081 |
| SCR-183 Task settings | 2:42787 | FR-132 | — | FEATURE-022 / TASK-075 | SETTINGS-API-003 | TC-061/062 |
| SCR-184 Approval settings | 2:43938 | FR-133 | — | FEATURE-023 | SETTINGS-API-004 | TC-047/049/053 |
| SCR-185 Notification settings | 2:46373 | FR-134, FR-070 | — | FEATURE-025/073 | SETTINGS-API-005 | TC-079 |
| SCR-186 ID & Format | 2:45070 | FR-135 | — | FEATURE-024 / TASK-076 | SETTINGS-API-006 | TC-081/082 |
| SCR-190 Master hub | 20:34268 | FR-110 | — | FEATURE-013 / TASK-064 | MASTER-API-007 | TC-025 |
| SCR-191/192 Brands | 20:34391 | FR-111 | STORY-010 | FEATURE-014 / TASK-065..068 | MASTER-API-001 | TC-026 |
| SCR-194/195 Categories | 20:35176 | FR-111 | STORY-010 | FEATURE-015 | MASTER-API-002 | TC-025 |
| SCR-197/198 Sub-categories | 20:36259 | FR-111 | STORY-010 | FEATURE-016 | MASTER-API-003 | TC-025 |
| SCR-200/201 Models | 20:37346 | FR-111 | STORY-010 | FEATURE-017 | MASTER-API-004 | TC-025 |
| SCR-193/196/199/202 Import upload | 20:40204 | FR-112 | — | FEATURE-079 | MASTER-API-005 | TC-019/020 |
| SCR-204..207 Import validate | 20:42606 | FR-112 | — | FEATURE-079/080 | MASTER-API-006 | TC-018 |
| SCR-203 Success modals | 20:49192 | FR-111 | — | FEATURE-014..017 | — | TC-026 |
| SCR-210..212 Detail template | 2:72080 | FR-120 | STORY-011 | FEATURE-026 / TASK-077..082 | TEMPLATE-API-001 | TC-027 |
| SCR-213/214 Add Field | 2:79031 | FR-120 | STORY-011 | FEATURE-026 / TASK-078/079 | TEMPLATE-API-001 | TC-028 |
| SCR-215..218 Team template | 2:73269 | FR-121 | — | FEATURE-027 / TASK-083..085 | TEMPLATE-API-002 | TC-036/037 |
| SCR-219..221 Approval template | 2:74281 | FR-122 | — | FEATURE-028 / TASK-086..089 | TEMPLATE-API-003 | TC-042/043 |
| SCR-222..225 Stages | 2:74776 | FR-123 | — | FEATURE-029 / TASK-090..092 | TEMPLATE-API-005 | TC-038 |
| SCR-226..230 Activities | 2:75645 | FR-124 | STORY-012 | FEATURE-030 / TASK-093..097 | TEMPLATE-API-006 | TC-029/038 |
| SCR-231..233 Sub-activities | 2:77858 | FR-125 | — | FEATURE-031 / TASK-098..102 | TEMPLATE-API-007 | TC-056 |
| SCR-234/235 Row & grade components | 107:51530 | FR-124 | STORY-012 | FEATURE-030 / TASK-094 | — | TC-038 |
| *(missing)* Template versioning | — | FR-126 | STORY-013 | FEATURE-032 / TASK-103..106 | TEMPLATE-API-008 | TC-030 |
| SCR-240..242 Admin projects | 2:90605 | FR-144 | — | FEATURE-081 | PROJECT-API-006 | TC-080/087 |
| SCR-243..245 Change PM | 2:96125 | FR-140 | — | FEATURE-082 | ADMIN-API-001 | TC-071/072 |
| SCR-246..249 Admin tabs | 30:184955 | FR-144 | — | FEATURE-081 | PROJECT-API-007 | TC-087 |
| SCR-250/251/267 Restore activity | 30:126030 | FR-143 | — | FEATURE-086 | ACTIVITY-API-008 | TC-075 |
| SCR-252/253 Replace member | 2:156517 | FR-141 | — | FEATURE-083 | ADMIN-API-002 | TC-071 |
| SCR-254..257 Replace approver | 2:114312 | FR-055 | — | FEATURE-084 | APPROVAL-API-005 | TC-054 |
| SCR-258..260 Reopen activity | 2:113633 | FR-142 | — | FEATURE-085 | ACTIVITY-API-007 | TC-073/074 |
| SCR-261..264 Admin timeline/logs/files/revision | 30:126912 | FR-144 | — | FEATURE-081 | PROJECT-API-010..012 | TC-087 |
| SCR-265 Revision approval (admin) | 30:185994 | FR-061 | — | FEATURE-068 | REVISION-API-003 | TC-066/067 |
| SCR-266 Admin dashboard | 2:32869 | FR-150 | — | FEATURE-094 | DASH-API-002 | TC-090 |
| SCR-280/281/286/287 Ticket queue | 2:160233 | FR-081 | — | FEATURE-089 | TICKET-API-001 | TC-076 |
| SCR-282 Raise ticket | 2:161201 | FR-080 | — | FEATURE-088 | TICKET-API-002 | TC-076 |
| SCR-283..285 Ticket detail | 2:161388 | FR-082 | — | FEATURE-090 | TICKET-API-003/006 | TC-077 |
| SCR-288..290 Resolve / escalate | 2:164662 | FR-082 | — | FEATURE-091/092 | TICKET-API-004/005 | TC-077/078 |
| CMP-01..CMP-24 Design system | 20:33291 etc. | design system | STORY-001 | FEATURE-001 / TASK-001..007 | — | TC-085/086 |
| *(missing)* Notification centre | — | FR-071 | — | FEATURE-075 | NOTIF-API-001/002 | TC-079 |
| *(missing)* Search results | — | FR-151 | — | EPIC-021 | SEARCH-API-001 | TBD |
| *(missing)* Reports | — | FR-150 | — | EPIC-022 | REPORT-API-001 | TBD |
| *(missing)* Delegation config | — | FR-054 | — | FEATURE-055 | APPROVAL-API-006 | TBD |
| *(missing)* System states | — | FR-005, FR-101 | STORY-003 | FEATURE-003/100 / TASK-012..015 | — | TC-090..092 |

---

## 3. Orphan analysis

### Requirements with no Figma screen (design debt — EPIC-024)
FR-005 session management · FR-006 registration · FR-054 delegation · FR-071 notification centre · FR-101 permission-denied page · FR-126 template versioning · FR-150 reports · FR-151 search · plus all system states.

### Figma screens with no requirement
**None.** Every inventoried screen maps to at least one functional requirement.

### APIs with no test case
`SEARCH-API-001`, `REPORT-API-001`, `APPROVAL-API-006` — all blocked on scope decisions (Q-11, Q-12, Q-26).

### Business rules with no test case
None. BR-001..BR-030 each map to at least one of TC-001..TC-095.

---

## 4. How to maintain this matrix

1. When a new Figma frame appears, add a `SCR-` row before any development starts on it.
2. When a requirement changes, update the PRD section first, then this row, then the affected work packages.
3. OpenProject custom fields (`Figma Screen ID`, `FR ID`, `API ID`) allow this matrix to be regenerated from a filtered work-package export rather than maintained by hand — set that up once the backlog is loaded.
4. Review the matrix at every milestone gate; an orphan in either direction is a defect in the process, not a detail.
