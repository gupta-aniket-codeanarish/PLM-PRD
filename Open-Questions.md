# Open Questions & Decision Log — Isler
**Version:** 1.0 · 20 Aug 2026 · **Parent:** `PRODUCT-REQUIREMENTS-DOCUMENT.md` §30, §31

Each question below becomes a `Decision` work package in OpenProject and, once answered, an entry in `05_Project_Management/Decision_Log.md`.

---

## 1. BLOCKING — must be answered before sprint 1

| # | Question | Area | Blocks | Owner | Status |
|---|---|---|---|---|---|
| Q-01 | The "Reveal Password" screen (SCR-160) implies passwords are stored reversibly. Confirm replacement with a generate-once temporary password that is hashed at rest and shown exactly once. | Security | EPIC-003 | Client + Security | Open |
| Q-02 | Do template edits affect projects already created, or does each project pin the template version it was created from? | Templates | EPIC-006 | Product | Open |
| Q-03 | Formal approval state machine. On rejection at Level 2, are Level 1 approvals retained on resubmission or reset? Can a level be partially replaced mid-flight? What ends a round? | Approvals | EPIC-010 | Product | Open |
| Q-04 | Date arithmetic: calendar days or working days? Which holiday calendar? Does "Weeks Start On" affect scheduling or only display? | Scheduling | EPIC-007/009 | Product | Open |
| Q-05 | If the Development Grade changes after the schedule is generated, does the schedule regenerate, merge or stay fixed? | Scheduling | EPIC-007 | Product | Open |
| Q-24 | Is the platform single-organisation or multi-tenant? General Settings shows one Organisation Profile. | Architecture | Schema | Client | Open |
| Q-29 | Are tablet and mobile in scope? If yes, which modules and when? No responsive artboards exist. | Responsive | EPIC-024 | Client | Open |

---

## 2. HIGH — needed before the relevant epic starts

| # | Question | Area | Blocks | Owner |
|---|---|---|---|---|
| Q-06 | Does completing an activity with multiple successors start all of them? | Scheduling | EPIC-009 | Product |
| Q-07 | Are custom platform roles creatable, or are the five fixed? No "Add Role" control exists. | RBAC | EPIC-003 | Product |
| Q-08 | Record-level scoping: can a PM see projects they don't own? Can an Engineer see the whole schedule or only their activities? | RBAC | EPIC-003 | Product |
| Q-11 | Reports module: what reports, filters, export formats; scheduled or on-demand? | Reports | EPIC-022 | Client |
| Q-12 | Global search: what is searchable, how are results grouped, is it permission-filtered? | Search | EPIC-021 | Product |
| Q-13 | Dashboard KPIs (CSAT, NPS, Market Share, Marketing Spend, Geographical Performance, Defect Rate, Reach, Financial and Revision Performance) — where does this data come from? | Dashboards | EPIC-020 | Client |
| Q-14 | Budget: the notification matrix has a budget-threshold alert and activities reference budget approval, but no budget field exists. In scope? | Data model | EPIC-016 | Client |
| Q-15 | Timesheets: "Timesheet entry" is a task-completion requirement with no supporting feature. In scope? | Data model | EPIC-005 | Client |
| Q-18 | Partial import: are valid rows committed while invalid rows are skipped, or is it all-or-nothing? | Imports | EPIC-017 | Product |
| Q-21 | Evaluation scoring: scale, weighting, pass threshold; does a failed gate block the stage? | Evaluation | EPIC-015 | Product |
| Q-30 | When a team member is replaced, are their open activities auto-reassigned to the replacement? | Governance | EPIC-018 | Product |
| Q-32 | Reopening an activity: what happens to successors that already started? | Governance | EPIC-018 | Product |
| Q-34 | Does the "Approve" permission alone grant approval rights, or must the user also be a named approver on the active level? (We assume the latter.) | RBAC | EPIC-010 | Product |

---

## 3. MEDIUM — needed before build of the specific feature

| # | Question | Area | Owner |
|---|---|---|---|
| Q-09 | Is the operational "System Settings" nav item the same screen as the Admin one, or personal preferences? | Navigation | Product |
| Q-10 | Can an Admin also operate as a PM (switch shells), or is Admin strictly a console? | Navigation | Product |
| Q-16 | "Enable Recurring Tasks" has no supporting UI. In scope? | Features | Client |
| Q-17 | Registration: the login screen links to "Register here!" but no flow exists. Remove the link or design self-registration? | Auth | Product |
| Q-19 | Revision numbering: `Rev 1` vs `Rev 1.1` vs `Rev 2.2`. What is the scheme; does a minor revision mean something different? | Revisions | Product |
| Q-20 | Activity ID scheme: schedules use `MT-###`, settings define `ACT-#####`. Which is authoritative? | ID formats | Product |
| Q-22 | What is "Add New Category" on the Timeline view? | Timeline | Design |
| Q-23 | Do sub-activity durations roll up into the activity duration, or are they advisory? | Scheduling | Product |
| Q-25 | Approval escalation target: who does an auto-escalated approval go to? | Approvals | Product |
| Q-26 | Delegation: no configuration screen exists. In scope, and who sets it — the approver or an Admin? | Approvals | Product |
| Q-27 | Notification centre: the bell exists but no panel is designed. Required for MVP? | Notifications | Design |
| Q-28 | SMS channel: which provider, and is SMS required at launch? | Notifications | Client |
| Q-31 | "Effective From" on Change Project Manager — scheduled for that date or applied immediately? | Governance | Product |
| Q-35 | Session/idle timeout duration and "Remember Password" persistence period. | Auth | Client |
| Q-36 | Are there SLAs on tickets, and does escalation follow an SLA breach? | Tickets | Client |
| Q-37 | Is there an existing codebase, ERP or PLM to integrate with for master data? | Integrations | Client |
| Q-38 | Localisation: is a second language actually required, or is "Default Language" cosmetic? | i18n | Client |

---

## 4. Also unresolved — smaller items raised during the audit

| # | Item | Area |
|---|---|---|
| Q-39 | What is the `PO##` code on approver rows (PO23, PO30)? An employee code, or an approval-row identifier? | Data model |
| Q-40 | Is "Under Approved" a distinct status from "On Track", or a typo? | Status machine |
| Q-41 | Departments appear everywhere (users, teams, approvals, filters) but have no management screen. Where are they maintained? | Master data |
| Q-42 | Only one RFQ document slot exists per project. Confirm one document, not many. | Data model |
| Q-43 | Can more than one revision be open on a project at the same time? | Revisions |
| Q-44 | Does the Approval Template cap the number of levels, or is it unbounded? The design shows up to four. | Approvals |
| Q-45 | Are approval levels reusable across subject types, or configured separately for projects, activities and revisions? | Approvals |
| Q-46 | The Sub-Activity template has "Save as Draft" but no other template does. Is draft state a template-wide concept? | Templates |
| Q-47 | Should removal of a template-mandatory activity be blocked during project creation? | Scheduling |
| Q-48 | Retention and immutability requirements for the audit log. | Compliance |
| Q-49 | ~~Grade B/C/D template `ownerRole` names didn't match the specialist titles QA expects.~~ **Resolved 2026-08-24:** the generic titles used only for Grade B/C/D-specific work were renamed to match the test plan (Performance Engineer → Thermal/CFD Engineer, Hardware Engineer → Hardware/PCB Engineer, LQC Incharge → Tooling Incharge, Software Engineer → Firmware Engineer; new designations added for Wireless Certification Specialist, Cloud Engineer, Packaging Engineer, Costing/Procurement Specialist, Warehouse Lead — each seeded with 2 employees). Titles that were already shared with unrelated activities in other grades (e.g. Reliability Engineer's DVT/climate-chamber use in Grade B, OQC Incharge's mass-production sign-off in Grade B) were left alone and only renamed on the specific Grade C/D activities the plan meant. Source changes: `templates.service.ts` `seedDefaultTemplates()`, `seed.ts` designations, `CreateTeamStep.tsx` `DEFAULT_ROLES`, admin `templates/page.tsx` `AVAILABLE_ROLES`. **Not yet applied to the live database** — see follow-up below. | Templates / QA |

---

## 5. Workshop plan to close these

| Workshop | Questions | Attendees | Target |
|---|---|---|---|
| **W1 — Security & identity** | Q-01, Q-17, Q-24, Q-33, Q-35, Q-48 | Client sponsor, security, architect | Week 1 |
| **W2 — Scheduling & templates** | Q-02, Q-04, Q-05, Q-06, Q-19, Q-20, Q-23, Q-46, Q-47 | NPD process owner, PM leads, architect | Week 1 |
| **W3 — Approvals & governance** | Q-03, Q-25, Q-26, Q-30, Q-31, Q-32, Q-34, Q-44, Q-45 | Approvers, admin, architect | Week 2 |
| **W4 — Scope boundaries** | Q-11..Q-16, Q-18, Q-21, Q-27, Q-28, Q-29, Q-36, Q-37, Q-38, Q-41 | Client sponsor, CXO, product | Week 2 |

---

## 6. Assumptions currently in force

Twenty working assumptions (A-01 … A-20) are recorded in **PRD §31**, each with the risk if it proves wrong. The five with the largest blast radius:

| # | Assumption | Risk if wrong |
|---|---|---|
| A-01 | Single-organisation platform | Schema rework across every table |
| A-03 | Target Date = Start Date + Duration, successors follow predecessors | Every date in the product is wrong |
| A-05 | "Required Approvers" means N of the listed approvers, not all of them | The approval engine behaves incorrectly |
| A-07 | Submission locks the schedule, which is why the Revision module exists | The revision feature loses its purpose |
| A-11 | Dashboard market/financial widgets are placeholder, not committed scope | A large undocumented integration scope appears |

---

## 7. Decision log template

Copy this block into `Decision_Log.md` for each answered question:

```
### DEC-000 — <short title>
- Question: Q-00
- Decision:
- Rationale:
- Alternatives considered:
- Decided by:            Date:
- Affected work packages:
- Affected PRD sections:
- Follow-up actions:
```
