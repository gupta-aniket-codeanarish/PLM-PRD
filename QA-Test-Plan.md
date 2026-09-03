# QA Test Plan & Validation Strategy — Isler PLM
**Version:** 2.0 · Updated September 2026 · **Parent:** `PRODUCT-REQUIREMENTS-DOCUMENT.md` §27  
**System Scope:** NestJS + Prisma Backend, Next.js Frontend, OpenProject Integration, Nextcloud DMS.  
**Reconciliation Reference:** [`PROJECT-AUDIT.md`](file:///f:/PLM/PROJECT-AUDIT.md)

---

## 1. Scope & Test Methodology

| Test Level | Coverage Area | Tools / Framework | Frequency |
|---|---|---|---|
| **Unit Testing** | Service business logic (schedule resolution, date arithmetic, BOM diff engine, ECR state transitions) | Jest (`*.spec.ts`) | Every commit / PR |
| **Integration / Contract** | NestJS controller endpoints, JWT auth guards, DTO validation pipes, Prisma database transactions | Supertest + Jest | Every merge to main |
| **OpenProject Sync** | Project provisioning, team membership addition/removal, work package bulk updates, role href resolution | Live API / Mock server | Nightly CI |
| **Nextcloud DMS** | Document upload, download proxying, version tracking, deletion | WebDAV integration tests | Nightly CI |
| **End-to-End (E2E)** | Key user journeys (Project creation $\rightarrow$ schedule materialization $\rightarrow$ approval $\rightarrow$ activity execution) | Playwright / Cypress | Pre-release |
| **Security Audit** | JWT guard verification, RBAC role-permission negative tests, directory leak prevention | OWASP ZAP / Automated scripts | Continuous |

---

## 2. Test Data Fixtures & Environment

- **Organizations & Workspaces:** Default tenant profile with configured system settings.
- **User Directory:** 5 users per platform role (`Admin`, `CXO`, `Project Manager`, `Project Lead`, `Engineer`), plus test designations (`QA Tester`, `Thermal/CFD Engineer`, `Hardware/PCB Engineer`).
- **Master Data:** Complete hierarchy: Brands, Categories, Sub-Categories, Models, Customers, and Development Grades 1–5.
- **Templates:** Master stages (`Proposal`, `Sample PO`, `N1`, `Mass Production`) with associated activity and sub-activity templates.
- **OpenProject Sandbox:** Live test instance configured with API v3 token.
- **Nextcloud Sandbox:** Local/staging WebDAV storage folder configured.

---

## 3. Core Test Scenarios & Audit Cases

### 3.1 Security & Access Control (Priority 🔴 Critical)
| Test ID | Test Scenario | Expected Outcome | Audit Ref |
|---|---|---|---|
| **TC-SEC-01** | Hit `UsersController` (`GET/POST /users`) without `Authorization` header | Must return `401 Unauthorized` (Fix verified) | Issue #1 |
| **TC-SEC-02** | Hit `OpenprojectController` (`GET/POST /openproject/work-packages`) without auth | Must return `401 Unauthorized` (Fix verified) | Issue #2 |
| **TC-SEC-03** | Call `/auth/users`, `/auth/designations`, `/auth/departments` anonymously | Must be refused or guarded; no employee directory leak | Issue #3 |
| **TC-SEC-04** | Engineer account attempts Admin-only action (e.g. `POST /templates/stages`) | Must return `403 Forbidden` via `RolesGuard` | Issue #4 |
| **TC-SEC-05** | Send malformed / unexpected payload to controller endpoint | Must return `400 Bad Request` via global `ValidationPipe` | Issue #5 |

---

### 3.2 Project Creation & OpenProject Synchronization (Priority 🔴 Critical)
| Test ID | Test Scenario | Expected Outcome |
|---|---|---|
| **TC-PRJ-01** | Create project via 5-step wizard with Grade 3 | Materializes correct activities mapped to Grade 3 in `GradeActivity`. |
| **TC-PRJ-02** | Save project team members | Adds user memberships to OpenProject project with correct role href. |
| **TC-PRJ-03** | Remove team member from project roster | Removes membership in OpenProject; verifies bidirectional sync. |
| **TC-PRJ-04** | Project schedule generation | Work packages provisioned in OpenProject with start/end dates matching duration math. |
| **TC-PRJ-05** | Submit project for multi-level approval | Project transitions to `UNDER_APPROVAL`; Level 1 approvers notified. |

---

### 3.3 Bill of Materials (BOM) & Diff Engine (Priority 🟠 High)
| Test ID | Test Scenario | Expected Outcome |
|---|---|---|
| **TC-BOM-01** | Create BOM Revision `Rev 1` (DRAFT) and add component lines | Lines persist with quantity, UOM, and reference designators. |
| **TC-BOM-02** | Transition BOM status from `DRAFT` to `RELEASED` | Validates lines; revision timestamp locked; status becomes `RELEASED`. |
| **TC-BOM-03** | Create `Rev 2`, modify quantity of part A, remove part B, add part C | `GET /bom/compare` returns diff: Part A modified, Part B deleted, Part C added. |

---

### 3.4 Engineering Change Control (ECR & ECO) (Priority 🟠 High)
| Test ID | Test Scenario | Expected Outcome |
|---|---|---|
| **TC-CHG-01** | Submit ECR for review | Status moves to `SUBMITTED`; approvers can vote. |
| **TC-CHG-02** | Approve ECR | Status moves to `APPROVED`. |
| **TC-CHG-03** | Convert approved ECR to ECO | `POST /ecr/:id/convert-to-eco` auto-creates linked `ECO` in `PENDING` status. |
| **TC-CHG-04** | Complete ECO checklist items and submit | Validates all checklist items completed; status advances to `RELEASED`. |

---

### 3.5 Nextcloud DMS File Integration (Priority 🟡 Medium)
| Test ID | Test Scenario | Expected Outcome |
|---|---|---|
| **TC-DMS-01** | Upload CAD/document to project via `POST /projects/:id/documents` | File saved in Nextcloud folder; record created in `ProjectDocument`. |
| **TC-DMS-02** | Download project file via signed proxy | File stream returned with correct MIME type. |
| **TC-DMS-03** | Delete project document | File removed from Nextcloud storage and database link removed. |

---

### 3.6 Master Data & CSV Bulk Import (Priority 🟡 Medium)
| Test ID | Test Scenario | Expected Outcome |
|---|---|---|
| **TC-IMP-01** | Upload CSV with 40 valid rows and 5 duplicate codes to `/master-data/import/validate` | Returns validation summary: 40 valid, 5 invalid with row numbers and errors. |
| **TC-IMP-02** | Commit valid import rows | Inserts 40 valid records; returns exact count of committed vs failed rows. |

---

## 4. Defect Severity & Exit Criteria

| Severity | Criteria | Resolution SLA |
|---|---|---|
| **P0 — Blocker** | Security bypass, data corruption, auth failure, OpenProject sync failure | Fix immediately; blocks deployment |
| **P1 — High** | Core workflow broken (BOM compare failure, ECR transition error, approval deadlock) | Fix within current sprint |
| **P2 — Medium** | Partial UI event failure, missing non-critical validation message | Fix in next sprint |
| **P3 — Low** | Cosmetic misalignment, copy typo | Backlog |

**Release Exit Criteria:**
- 100% of P0 test cases pass.
- All backend controllers protected with `JwtAuthGuard` and `RolesGuard`.
- Zero automated security vulnerabilities in npm dependencies.
- OpenProject bidirectional synchronization verified on staging.
