# OpenProject Backlog — Isler
**Version:** 1.0 · 20 Aug 2026 · **Parent:** `PRODUCT-REQUIREMENTS-DOCUMENT.md` §24–§26

---

## 1. OpenProject setup

### Project structure
```
Isler — NPD Platform                (parent project)
├── Isler Platform (Core)           delivery work packages
├── Isler Design                    design debt, missing screens
└── Isler Ops                       infrastructure, CI/CD, environments
```

### Work package types to enable
`Epic` · `Feature` · `User story` · `Task` · `Bug` · `Milestone` · `Risk` · `Decision`

### Custom fields to create
| Field | Type | Purpose |
|---|---|---|
| Figma Screen ID | Text | e.g. `SCR-020`; enables design ↔ delivery traceability |
| Figma Node ID | Text | e.g. `12:15872`; deep-links to the frame |
| FR ID | Text | e.g. `FR-014` |
| API ID | Text | e.g. `TEMPLATE-API-004` |
| Module | List | M01 … M23 |
| Confidence | List | Figma Confirmed / Inferred / Recommended / TBD |
| Nextcloud Doc | Link | anchor into the PRD section |

### Recommended workflow states
`New → Specified → In Development → In Review → In Test → Blocked → Closed`
Add a `Needs Decision` state for work packages waiting on a §30 answer.

### Versions (sprints) and boards
- Two-week sprints named `S01 … S26`.
- Boards: *Sprint Board* (status), *Epic Board* (by epic), *Decision Board* (open TBDs), *Risk Board*.

---

## 2. Epic register

| Epic | Title | Module | Priority | Est. SP | Depends on | Phase |
|---|---|---|---|---|---|---|
| EPIC-001 | Foundations, Design System & App Shell | cross | P0 | 55 | — | MVP |
| EPIC-002 | Authentication & Account Lifecycle | M01 | P0 | 34 | EPIC-001 | MVP |
| EPIC-003 | Users, Roles & Permissions | M16, M17 | P0 | 55 | EPIC-002 | MVP |
| EPIC-004 | Master Data Management | M18 | P0 | 34 | EPIC-003 | MVP |
| EPIC-005 | System Settings | M20 | P0 | 34 | EPIC-003 | MVP |
| EPIC-006 | Project Configuration & Templates | M19 | P0 | 89 | EPIC-004/005 | MVP |
| EPIC-007 | Project Creation Wizard | M04 | P0 | 89 | EPIC-006 | MVP |
| EPIC-008 | Project Portfolio & Workspace | M05, M06 | P0 | 55 | EPIC-007 | MVP |
| EPIC-009 | Schedule Engine & Activities | M07, M08 | P0 | 89 | EPIC-007 | MVP |
| EPIC-010 | Approvals Engine | M10 | P0 | 89 | EPIC-007 | MVP |
| EPIC-011 | Files & Activity Log | M12, M13 | P0 | 34 | EPIC-008 | MVP |
| EPIC-012 | My Work / To-Do | M03 | P0 | 21 | EPIC-009/010 | MVP |
| EPIC-013 | Timeline / Gantt | M07 | P1 | 55 | EPIC-009 | Phase 2 |
| EPIC-014 | Revision Control | M11 | P1 | 55 | EPIC-010 | Phase 2 |
| EPIC-015 | Evaluation & Scoring | M09 | P1 | 34 | EPIC-009 | Phase 2 |
| EPIC-016 | Notification Engine | M14 | P1 | 34 | EPIC-005 | Phase 2 |
| EPIC-017 | Bulk Import Framework | M16, M18 | P1 | 34 | EPIC-004 | Phase 2 |
| EPIC-018 | Admin Governance Interventions | M21 | P1 | 55 | EPIC-010 | Phase 2 |
| EPIC-019 | Support Ticket Desk | M15 | P1 | 55 | EPIC-003 | Phase 2 |
| EPIC-020 | Dashboards | M02 | P1 | 34 | EPIC-008 | Phase 2 |
| EPIC-021 | Global Search | M23 | P2 | 21 | EPIC-008 | Phase 3 |
| EPIC-022 | Reports | M22 | P2 | TBD | requirements | Phase 3 |
| EPIC-023 | Non-Functional Hardening | cross | P0 | 55 | ongoing | MVP |
| EPIC-024 | Design Debt: system states & responsive | cross | P0 | 34 | design team | MVP |

**Total P0 + P1 ≈ 1,050 SP.** At 40 SP/sprint across two squads ≈ 26 sprints ≈ 12 months. `ASSUMPTION` — recalibrate after sprint 3.

---

## 3. Feature and task breakdown

The full decomposition — 102 features, ~210 tasks, each with description, parent, priority, estimate, dependencies and acceptance criteria — is in **PRD §25**.

### Global Definition of Done (applies to every work package)

- [ ] Code reviewed and merged to main
- [ ] Unit tests ≥80% coverage on new logic
- [ ] Integration/contract test for every touched endpoint
- [ ] Loading, empty and error states implemented
- [ ] Permissions enforced **server-side**, verified by a negative test
- [ ] Accessibility: keyboard operable, labels associated, focus visible
- [ ] Matches the Figma frame at 1440px
- [ ] Audit entry written where the action is auditable
- [ ] Documented in the Nextcloud folder and linked from the work package
- [ ] Demoed to and accepted by the Product Owner

### Definition of Ready (before a work package enters a sprint)

- [ ] Linked to an FR ID and a Figma Screen ID
- [ ] No unresolved `Needs Decision` dependency
- [ ] Acceptance criteria written in Given/When/Then
- [ ] API contract agreed and stubbed
- [ ] Estimated by the team

---

## 4. Sprint-1 work packages — create these first

| # | Work package | Type | Epic | Why first |
|---|---|---|---|---|
| 1 | Resolve Q-01 password storage | Decision | EPIC-003 | Security-blocking |
| 2 | Resolve Q-02 template versioning | Decision | EPIC-006 | Data-integrity-blocking |
| 3 | Resolve Q-03 approval state machine | Decision | EPIC-010 | Engine design blocked |
| 4 | Resolve Q-04 calendar/date arithmetic | Decision | EPIC-007 | Every date depends on it |
| 5 | Resolve Q-05 grade change behaviour | Decision | EPIC-007 | Schedule generation |
| 6 | Resolve Q-24 tenancy model | Decision | Architecture | Schema-blocking |
| 7 | FEATURE-100 system-state designs | Feature | EPIC-024 | Long design lead time |
| 8 | FEATURE-101 responsive decision | Feature | EPIC-024 | Long design lead time |
| 9 | FEATURE-102 missing screens | Feature | EPIC-024 | Long design lead time |
| 10 | TASK-001..007 design system | Task | EPIC-001 | Every screen depends on it |
| 11 | TASK-016..021 backend scaffolding, audit, CI | Task | EPIC-001 | Foundation for all APIs |
| 12 | TASK-008..011 app shell + permission nav | Task | EPIC-001 | Frame for every screen |
| 13 | TASK-022..028 login | Task | EPIC-002 | First demonstrable slice |
| 14 | RSK-01..RSK-18 | Risk | — | Risk register must exist from day one |
| 15 | M0..M10 | Milestone | — | Delivery skeleton |

---

## 5. Milestones

| Milestone | Week | Contents | Exit criteria |
|---|---|---|---|
| M0 Discovery closed | 2 | All blocking TBDs answered | Zero blocking decisions open for MVP |
| M1 Foundations | 6 | EPIC-001, 002 | Login works; design system in Storybook; CI deploying |
| M2 Governance core | 12 | EPIC-003, 004, 005 | Users, permissions, master data, settings live; RBAC enforced |
| M3 Templates ready | 18 | EPIC-006 | Full Stage→Activity→Sub-Activity library with grades and versioning |
| M4 Project creation | 24 | EPIC-007 | A PM can create and submit a Grade-N project |
| M5 MVP feature complete | 30 | EPIC-008, 009, 010, 011, 012 | Project approved, executed, audited |
| M6 MVP hardened / UAT | 34 | EPIC-023 + defects | Security, a11y and performance gates passed; UAT signed |
| M7 MVP live | 36 | Production release | Go-live; monitoring green for two weeks |
| M8 Phase 2a | 44 | EPIC-013, 014, 015 | Timeline, revisions, evaluations |
| M9 Phase 2b | 52 | EPIC-016..020 | Notifications, imports, governance, tickets, dashboards |
| M10 Phase 3 | TBD | EPIC-021, 022 | Search and reports |

---

## 6. Working agreements

- **Every work package links to Figma and Nextcloud.** No orphan tickets.
- **No work package enters a sprint with an open `Needs Decision` dependency.** Park it instead.
- **Decisions are work packages.** Each one closes with an entry in `05_Project_Management/Decision_Log.md`.
- **Design debt is tracked as delivery work**, not as an informal to-do list, because it blocks production readiness.
- **Bugs found in UAT** are linked to the failing Test ID from `QA-Test-Plan.md`.
