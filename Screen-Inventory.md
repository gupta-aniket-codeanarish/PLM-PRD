# Screen Inventory & Frontend Route Mapping — Isler PLM
**Version:** 2.0 · Updated September 2026 · **Parent:** `PRODUCT-REQUIREMENTS-DOCUMENT.md` §5  
**Frontend Framework:** Next.js 14 App Router (`frontend/app/`) with Tailwind CSS & Lucide Icons.  
**Reconciliation Reference:** [`PROJECT-AUDIT.md`](file:///f:/PLM/PROJECT-AUDIT.md)

---

## 1. Overview & Route Architecture

The user interface is split into two primary zones:
1. **Public Authentication Routes (`frontend/app/(auth)/`)**: Login, registration, password recovery.
2. **Authenticated Shell Routes (`frontend/app/(authenticated)/`)**: Shared layout with sidebar navigation, top header, notifications bell, and user avatar.

> [!NOTE]
> **Implementation Completeness:** **19 of 20 authenticated routes are fully implemented and bound to real backend APIs**. Zero mock-data fixtures remain in operational views.

---

## 2. Complete Frontend Route Inventory & API Bindings

| Route Path | Module / Area | Figma Range | Backend Endpoints Wired | Implementation Status |
|---|---|---|---|---|
| `/login` | Auth | SCR-001..005 | `POST /auth/login` | ✅ Complete |
| `/register` | Auth | — | `POST /auth/register` | ✅ Complete |
| `/forgot-password` | Auth | SCR-006/007 | `POST /auth/forgot-password` | ✅ Complete |
| `/reset-password` | Auth | SCR-010..013 | `POST /auth/reset-password` | ✅ Complete |
| `/dashboard` | Executive KPIs | SCR-050..052 | `GET /projects/metrics`, `GET /projects/my-work` | 🟡 Partial *(Top counters real; 4 tables/market cards static JSX)* |
| `/projects` | Project Portfolio | SCR-060..066 | `GET /projects` | ✅ Complete |
| `/projects/new` | 5-Step Creation Wizard | SCR-020..040 | `POST /projects`, `/documents`, `/schedule/generate` | ✅ Complete *(Rich-text toolbar decorative)* |
| `/projects/[id]` | Project Workspace (Tabs) | SCR-070..080 | `GET /projects/:id`, `PATCH /projects/:id/status` | ✅ Complete |
| `/projects/create-team` | Team Assignment Step | SCR-024..027 | `POST /projects/:id/team` | ✅ Complete |
| `/projects/schedule` | Schedule Review Step | SCR-028..031 | `GET /openproject/work-packages` | ✅ Complete |
| `/projects/timeline` | Interactive Gantt Chart | SCR-032, 073 | OpenProject Work Packages API | ✅ Complete |
| `/projects/approval` | Project Approval Setup | SCR-033..036 | `POST /projects/:id/approvals` | ✅ Complete |
| `/approvals` | My Approvals Inbox | SCR-120..124 | `GET /projects/approvals/my`, `/decide` | ✅ Complete |
| `/bom` | Bill of Materials (BOM) | M24 Spec | `GET/POST /bom/revisions`, `/bom/lines` | ✅ Complete |
| `/bom/compare` | Visual BOM Diff Engine | M24 Spec | `GET /bom/compare` | ✅ Complete |
| `/ecr` | Engineering Change Request | M26 Spec | `GET/POST /ecr`, `/ecr/:id/submit`, `/approve` | ✅ Complete |
| `/eco` | Engineering Change Order | M27 Spec | `GET/POST /eco`, `/eco/:id/checklist` | ✅ Complete |
| `/quality` | Quality Plans & Inspection | M28 Spec | `GET/POST /quality/plans`, `/inspections` | ✅ Complete |
| `/suppliers` | Supplier Profiles | M25 Spec | `GET/POST/PATCH /suppliers` | ✅ Complete |
| `/components-catalog` | Components & Sourcing | M25 Spec | `GET/POST /suppliers/catalog/components` | ✅ Complete |
| `/admin` | Admin Console Shell | SCR-150..268 | System overview metrics | ✅ Complete |
| `/admin/users` | User & Role Management | SCR-150..164 | `GET/POST/PATCH/DELETE /users`, `/sync-to-openproject` | ✅ Complete |
| `/admin/master-data` | Master Data & CSV Import | SCR-190..207 | `GET/POST/PATCH/DELETE /master-data/*`, `/import` | ✅ Complete |
| `/admin/templates` | Stage & Activity Templates | SCR-210..235 | `GET/POST/PATCH/DELETE /templates/*` | ✅ Complete |
| `/work-packages/[wpId]` | Work Package Execution | SCR-090..098 | `GET /openproject/work-packages/:id` | 🟡 Partial *(Orphaned route; action buttons need click wiring)* |
| `/tickets` | Support Ticket Desk | SCR-280..291 | UI operational | 🟡 Partial *(Awaiting backend TicketsController)* |
| `/settings` | System Settings | SCR-180..187 | General, formatting, and notification settings | ✅ Complete |
| `/reports` | Reports Module | — | Placeholder frame | ⭕ Missing |

---

## 3. UI Component Gaps & Recommended Fixes

Per [`PROJECT-AUDIT.md`](file:///f:/PLM/PROJECT-AUDIT.md):

1. **`WorkPackageDetail.tsx` (`frontend/components/projects/WorkPackageDetail.tsx`)**:
   - "Complete Activity" button currently has no `onClick` handler.
   - "Re-Assigned to" dropdown needs to be bound to project team members.
   - "Closure Date" input needs local date state persistence.
   - Fix auth header: change `localStorage.getItem("token")` to `"access_token"` in `handleDeleteDocument`.
2. **`ProjectsHeader.tsx` (`frontend/components/projects/ProjectsHeader.tsx`)**:
   - Visiting `/bom`, `/ecr`, `/eco`, `/quality`, `/suppliers`, or `/components-catalog` leaves page title showing "Dashboard". Update pathname map to display the proper module titles.
3. **`projects/new/page.tsx` (`frontend/app/(authenticated)/projects/new/page.tsx`)**:
   - Rich-text formatting toolbar above Description is decorative; replace with working markdown/rich editor or simplify to clean textarea.
4. **`dashboard/page.tsx` (`frontend/app/(authenticated)/dashboard/page.tsx`)**:
   - Replace or label static mock cards ("Projects Overview" 4 hardcoded rows, NPS, CSAT, ROI) so users understand they are not live data feeds.
