# QA Test Plan — Isler
**Version:** 1.0 · 20 Aug 2026 · **Parent:** `PRODUCT-REQUIREMENTS-DOCUMENT.md` §27

---

## 1. Scope and approach

| Level | What it covers | Owner | When |
|---|---|---|---|
| Unit | Domain logic: date arithmetic, grade filtering, approval state transitions, validation rules | Developers | Every commit |
| Integration / contract | Every endpoint against the OpenAPI spec, including permission negatives | Developers | Every merge |
| End-to-end | The 16 journeys (JRN-01..16) as automated flows | QA | Nightly + pre-release |
| Exploratory | Session-based charters per module | QA | Each sprint |
| Accessibility | WCAG 2.1 AA: keyboard, screen reader, contrast, non-colour status | QA + a11y specialist | Per milestone |
| Performance | List and schedule load, timeline rendering, import throughput | QA + backend | M5, M6 |
| Security | Authn/authz, IDOR, upload safety, rate limiting, penetration test | Security | M6 |
| UAT | Business acceptance by PM, Lead, Engineer, Admin and CXO personas | Client | M6 |

**Entry criteria for test:** work package meets Definition of Ready; API stubbed; test data seeded.
**Exit criteria for release:** zero open P0/P1 defects; all P0 test cases pass; a11y, performance and security gates passed; UAT signed.

---

## 2. Test data requirements

| Data set | Purpose |
|---|---|
| 5 users per platform role, plus 1 Inactive and 1 Pending-invitation | Permission and lifecycle testing |
| 14 departments matching the design | Filters and user records |
| Master data: 8 brands, 45 categories, 125 sub-categories, 540 models | Cascading pickers and import scale |
| Templates: 6 stages, ~12 activities per stage, sub-activities, all five grades | Schedule generation across grades |
| Projects: one per status (10 statuses), one per grade (5), one at 500 activities | State machine and performance |
| Approvals: 1-level, 2-level, 4-level; sequential and parallel; partially approved | Engine coverage |
| Import files: valid, 5-invalid-of-45, oversize, wrong type, zero rows, malformed | Import framework |
| Tickets: one per status | Ticket lifecycle |

---

## 3. Test case register

The 95 primary scenarios (TC-001 … TC-095) with Requirement, Scenario, Expected Result and Priority are in **PRD §27**. Coverage by area:

| Area | Test IDs | Count | Priority mix |
|---|---|---|---|
| Authentication & recovery | TC-001..012 | 12 | all P0 |
| User management & import | TC-013..021 | 9 | P0/P1 |
| Roles & permissions | TC-022..024 | 3 | P0 |
| Master data | TC-025..026 | 2 | P1 |
| Templates & versioning | TC-027..030 | 4 | P0 |
| Project creation wizard | TC-031..045 | 15 | mostly P0 |
| Approvals engine | TC-046..054 | 9 | P0/P1 |
| Activities & completion | TC-055..062 | 8 | P0/P1 |
| Evaluation | TC-063..064 | 2 | P1 |
| Revisions | TC-065..068 | 4 | P1 |
| Drop & governance | TC-069..075 | 7 | P1/P2 |
| Tickets | TC-076..078 | 3 | P1 |
| Notifications | TC-079 | 1 | P1 |
| Lists, IDs, settings | TC-080..082 | 3 | P0/P1 |
| Performance | TC-083..084 | 2 | P1 |
| Accessibility | TC-085..086 | 2 | P0 |
| Security | TC-087..089 | 3 | P0 |
| System states | TC-090..092 | 3 | P1/P2 |
| Cross-cutting | TC-093..095 | 3 | P1 |

**Plus:** one negative case per validation rule VR-001..VR-042 (≈42 additional cases), authored during test design.

---

## 4. Per-feature test dimensions

Every feature is tested across these nine dimensions, per the analysis brief:

| Dimension | What to prove |
|---|---|
| Happy path | The intended flow completes and persists |
| Negative path | Wrong data, wrong order, wrong state are refused clearly |
| Validation | Every field rule fires with the right message |
| Permission | Each of the five roles gets the correct allow/deny, verified at the API |
| Error | Server 4xx/5xx surfaces a usable error with retry |
| Empty state | Zero records renders a designed empty state, never a blank page |
| Loading state | A skeleton or spinner appears; no layout jump on load |
| Boundary | Min/max: 1 activity vs 500; 0 vs 25 MB; 1 vs 4 approval levels; page 1 vs page 12 |
| Responsive | Behaviour at 1440px confirmed; below 1280px per the agreed strategy |

---

## 5. Highest-risk test areas

Prioritise automation here — these carry the most business risk and the most undefined behaviour:

1. **Schedule generation by grade (TC-038..041)** — wrong output silently corrupts every downstream date.
2. **Activity completion preconditions and successor auto-start (TC-056..059)** — five interacting rules plus a side effect.
3. **Approval engine, sequential and parallel (TC-046..054)** — four subject types, multiple levels, replacement mid-flight.
4. **Template versioning (TC-030)** — the failure mode is silent corruption of live projects.
5. **Permission enforcement at the API (TC-023, TC-087)** — hidden UI is not access control.
6. **ID sequence generation under concurrency (TC-082)** — duplicates are unrecoverable in a governed system.
7. **Import validate-then-commit (TC-018..020)** — partial-commit semantics are still undefined.
8. **Revision baseline swap (TC-065..068)** — must never mutate the live baseline before approval.

---

## 6. Blocked test areas

These cannot be fully specified until the corresponding decision is made:

| Area | Blocked by |
|---|---|
| Loading / empty / error / 403 / 404 / offline states | No designs exist (EPIC-024) |
| Responsive behaviour below 1440px | No breakpoint strategy agreed (Q-29) |
| Date arithmetic edge cases (weekends, holidays) | Q-04 |
| Approval rejection/resubmission semantics | Q-03 |
| Grade-change behaviour | Q-05 |
| Partial import | Q-18 |
| Evaluation pass/fail | Q-21 |
| Reports and search | Q-11, Q-12 |
| Dashboard KPI accuracy | Q-13 |
| Grade B/C/D role-name verification in the grade → team roles → schedule flow | Q-49 — fixed in source 2026-08-24, blocked on the live DB being reseeded/backfilled with the new role names before this can be tested |

---

## 7. Defect severity

| Severity | Definition | Target fix |
|---|---|---|
| P0 Critical | Data loss/corruption, security hole, cannot log in, cannot create or approve a project | Immediate; blocks release |
| P1 High | A core journey is broken with no workaround; permission leak | Within the sprint |
| P2 Medium | A journey works with a workaround; state or copy issues | Next sprint |
| P3 Low | Cosmetic, minor copy, non-blocking inconsistency | Backlog |

**Note:** the Figma file contains at least fifteen copy errors (e.g. "Comapnay Email", "Employess ID", "Responsibilty", "Base Moda; ID Format", "Narket Data", "Reolving Ticket", "Thresold"). These must be raised as P3 defects during copy review **before** strings are externalised, not discovered in production.
