# User Flows — Isler
**Version:** 1.0 · 20 Aug 2026 · **Parent:** `PRODUCT-REQUIREMENTS-DOCUMENT.md` §7

Sixteen journeys (JRN-01 … JRN-16) are specified in full in the PRD. This document adds the flow diagrams, the state machines and the cross-journey interaction rules.

---

## 1. Primary flow — RFQ to executing project

```
Login (SCR-001)
  └─> Dashboard (SCR-050)
        └─> Projects (SCR-060)
              └─> Create New Project
                    ├─ Step 1  Details      (SCR-020)  ── RFQ upload (SCR-021 → SCR-022)
                    ├─ Step 2  Teams        (SCR-024)  ── member picker (SCR-025/027)
                    ├─ Step 3  Schedule     (SCR-028)  ── generated from template × grade
                    ├─ Step 4  Timeline     (SCR-032)
                    └─ Step 5  Approval     (SCR-034 → SCR-035)
                          └─> Submit for Approval (SCR-037)
                                └─> Project List + toast (SCR-040)   status = Under Approval
                                      └─> Approver journey (SCR-120 → SCR-124)
                                            ├─ Approve (SCR-057) ─> next level or ACTIVE
                                            └─ Reject  (SCR-058) ─> back to PM for correction
                                                  └─> project ACTIVE
                                                        └─> Schedule (SCR-072)
                                                              └─> Activity (SCR-090)
                                                                    ├─ sub-activities (SCR-093)
                                                                    ├─ evaluation (SCR-109 → SCR-112)
                                                                    ├─ activity approval (SCR-100 → SCR-104)
                                                                    └─ Complete (SCR-095) ─> successor auto-starts (SCR-096)
```

## 2. Project status state machine `INFERRED — requires sign-off (Q-03, Q-24)`

```
        ┌──────────────┐
        │    Draft     │  (default status, System Settings)
        └──────┬───────┘
               │ wizard in progress
               v
     ┌───────────────────┐
     │ Under Registration│
     └──────┬────────────┘
            │ Submit for Approval
            v
     ┌───────────────────┐   reject    ┌──────────────────┐
     │  Under Approval   │────────────>│ Rejected / back  │
     └──────┬────────────┘             │ to Under Reg.    │
            │ all levels approved      └──────────────────┘
            v
     ┌───────────────────┐
     │    On Track       │<────────────┐
     └──┬────┬───────┬───┘             │ delay cleared
        │    │       │ past threshold  │
        │    │       v                 │
        │    │  ┌──────────┐───────────┘
        │    │  │  Delay   │
        │    │  └──────────┘
        │    │ hold
        │    v
        │ ┌──────────┐  resume
        │ │ On Hold  │──────────> On Track
        │ └──────────┘
        │ drop requested + approved
        v
   ┌──────────┐            ┌────────────┐
   │ Dropped  │            │ Completed  │──> archived after N days
   └──────────┘            └────────────┘
                                 ^
                                 │ all mandatory activities complete
                                 └── reopen (if Allow Project Reopening)
```

**Unresolved:** the relationship between `Under Approved` (seen in the Project List) and `On Track`. Likely `Under Approved` is a transient post-approval state before execution begins. **Confirm — Q-03.**

## 3. Activity status state machine `INFERRED`

```
  To-Do ──start──> In Progress ──send for approval──> Pending Approval
    ^                  │                                   │
    │                  │ all preconditions met             │ approved
    │                  v                                   v
    │             ┌──────────┐<───────────────────────────┘
    │             │ Completed│
    │             └────┬─────┘
    │                  │ Admin reopen (with reason)
    └──────────────────┘
  Any state ──past due──> visually flagged Delay (status overlay, not a separate state)
  Any state ──delete──> soft-deleted ──restore──> previous state
```

**Precondition set for To-Do → Completed (BR-004/006, FR-033):**
1. All mandatory sub-activities complete
2. All required documents attached
3. Completion comment present (if setting enabled)
4. No outstanding approval on the activity
5. Predecessor activity complete

**Post-condition:** successor activity transitions to started and its owner is notified (BR-005).

## 4. Approval state machine `BLOCKING — Q-03`

```
                 submit
   [none] ─────────────────> PENDING (Level 1 active)
                                │
          ┌─────────────────────┼──────────────────────┐
          │ required approvers  │ any approver rejects │
          │ at level n approve  │                      │
          v                     │                      v
   more levels? ── yes ──> Level n+1 active        REJECTED
          │                                            │
          no                                           │ submitter corrects
          v                                            v
      APPROVED                                    resubmit → PENDING (new round)
```

**Parallel mode** (`Allow Parallel Approval` = on): all levels activate simultaneously; the request is APPROVED when every level's required-approver count is satisfied.

**Open sub-questions:**
- On rejection at Level 2, are Level 1 approvals retained on resubmission, or reset? *(assumption: reset — new round)*
- Can an Admin replace an approver at a level that is already partially approved? *(design implies yes — SCR-257)*
- Does an auto-escalation change the approver, or only notify someone? *(Q-25)*

## 5. Approval subjects

The same engine serves four subject types — this is why it must be built generically:

| Subject | Trigger screen | Levels source | Outcome on approve |
|---|---|---|---|
| Project | SCR-037 Submit for Approval | Approval Template + PM's selection | Project becomes active; schedule baseline locked |
| Activity | SCR-098 Send For Approval | Owner's selection at SCR-100 | Activity may be completed |
| Schedule Revision | SCR-141 | PM's selection at SCR-134 | Revised schedule becomes the new baseline |
| Project Drop | SCR-062 Submit Request | `TBD` | Project status → Dropped |

## 6. Revision flow

```
Approved schedule (baseline vN)
   └─ Request revision
        └─ "Are you sure you want revision?" (SCR-132)
             └─ Editable draft (SCR-133)          ← baseline vN untouched
                  └─ Choose approvers + justification (SCR-134/135)
                       └─ Submit (SCR-141) → toast (SCR-136)
                            ├─ Approved (SCR-138) ─> baseline becomes vN+1, history updated
                            └─ Rejected (SCR-078) ─> baseline stays vN, draft archived
```

## 7. Admin intervention flows — common shape

Every governance action follows an identical five-step pattern. Build it once as a reusable interaction:

```
1. Row action menu on a table
2. Full-page form: read-only context + New value picker + mandatory Reason textarea
3. Confirmation modal
4. Success toast
5. Persistent annotation on the affected row ("Replaced By Admin") + audit entry
```

| Intervention | Form | Confirm | Annotation |
|---|---|---|---|
| Change Project Manager | SCR-243 | SCR-244 | project owner changes; audit |
| Replace Team Member | SCR-252 | SCR-253 | SCR-248 "Replaced By Admin" |
| Replace Approver | SCR-254 | SCR-253 | SCR-257 "Replaced By Admin" |
| Reopen Activity | SCR-258 | SCR-259 | activity status change; audit |
| Restore Activity | SCR-250 (bulk) | SCR-251 | rows restored; audit |

## 8. Import flow — common shape (5 entities)

```
List screen ──"Import X"──> Upload (dropzone, XLSX/CSV ≤25 MB, Download Import Template)
                                 └─"Validate X"──> Validation result
                                                     │ summary: "N of M previewed rows valid · K require attention"
                                                     │ per-row Status = Valid | Invalid, Error = human-readable
                                                     ├─"Reupload" ──> back to Upload
                                                     └─"Import X" ──> Success modal ──> List refreshed
```

Applies to: Users (SCR-156→157), Brands (193→204), Product Category (196→205), Product Sub-Category (199→206), Models (202→207).

**Confirmed error strings:** "Department not found", "Brand code missing", "Code is required", "Brand is required", "Product category is required".

## 9. Ticket lifecycle

```
Raise Ticket (SCR-282)
   └─> OPEN (SCR-283)
         ├─ comment ──> IN PROGRESS (SCR-284)
         │                 ├─ Resolve (SCR-288/290) ──> RESOLVED (SCR-285)
         │                 └─ Escalate (SCR-289: Escalated To + Reason) ──> ESCALATED (SCR-286)
         │                                                                     └─ Resolve ──> RESOLVED
         └─ Escalate directly ──> ESCALATED
```

Event timeline entries confirmed in the design: *Ticket created by X → Admin View the ticket → Admin Started working on the issue → Ticket resolved by Admin*.

## 10. Cross-journey interaction rules

| Rule | Effect |
|---|---|
| A project cannot be edited structurally while an approval is pending | Revision flow becomes the only route |
| An activity cannot be completed while its approval is pending | SCR-097 blocks it |
| Replacing a team member should reassign their open activities | `Q-30 — confirm` |
| Reopening an activity affects successors already started | `Q-32 — confirm` |
| Deleting master data referenced by a project | Must be blocked or soft-deactivated (BR-027) |
| Editing a template while projects are live | Must not mutate them (BR-028, Q-02) |
| A user deactivated mid-project | Their assignments must remain visible and be reassignable |

## 11. Notification triggers mapped to flows

| Event | Fired from | Recipients |
|---|---|---|
| New Project Assigned | Project created / PM changed | New PM, team members |
| New Task Assigned | Schedule generated; activity reassigned | Activity owner |
| Task Overdue | Nightly overdue job | Owner, PM, escalation path |
| Approval Requested | Project/Activity/Revision/Drop submitted | Active-level approvers |
| Project Approved | Final level approves | Submitter, team |
| Project Rejected | Any level rejects | Submitter |
| Budget Threshold Reached | `TBD — no budget data model` | PM, CXO |
