# Tespect Decision Map

> **Status Reference:** Allowed lifecycle, ticket, and triage labels are defined in [STATUSES.md](./STATUSES.md). Only `ACTIVE` scenarios count toward **G3** coverage.

## 1. Current State
- **Feature / Task:** [Not Assigned]
- **Workflow Mode:** `FULL_STLC`
- **Current Phase:** `1_REQ_ANALYSIS`
- **Gate Status:** `OPEN`
- **Blocking Reason:** None

## 2. Quality Gates
- [ ] **G1 (Fog Cleared):** 0 open tickets in `.tespect/tickets/grilling/` (`OPEN` tickets block G1)
- [ ] **G2 (Risk & Data Ready):** Risk matrix, environment prereqs, and boundary/negative datasets recorded
- [ ] **G3 (Coverage Approved):** 100% of `ACTIVE` scenarios (`SCN-XX`) mapped to test cases (`TC-XXX`); `DEFERRED`, `SKIPPED`, and `SUPERSEDED` rows are excluded

## 3. Active Decisions & Assumptions
- None yet.

## 4. Testable Scenarios
| ID | Scenario Summary | Type (Happy/Edge/Neg/Auth/Failure) | Status |
| :--- | :--- | :--- | :--- |
| - | - | - | - |

## 5. Strategy, Environment & Test Data
- **Risk & Depth Summary:** Pending Phase 2.
- **Environment & Mocks:** Pending Phase 4A.
- **Boundary & Negative Data:** Pending Phase 4B.

## 6. Traceability Matrix
| Scenario | Test Case(s) | Test Artifact / Spec | Linked Defect(s) |
| :--- | :--- | :--- | :--- |
| - | - | - | - |

## 7. Handoff Log (Session Memory)
<!-- Keep at most 5 recent entries (matching storage.retention.max_handoff_entries) -->
- **Last Skill Run:** None
- **Summary:** Initialized `.tespect` workspace with canonical status rules ([STATUSES.md](./STATUSES.md)).
- **Next Action:** Run `/tespect-orchestrator <feature or user story>`.

## 8. Closure Report
- **Execution Summary:** Total: 0 | Passed: 0 | Failed: 0 | Skipped: 0
- **Residual Risk & Open Defects:** None (`PRODUCT_DEFECT` and `ENV_OR_HARNESS_ISSUE` triaged per [STATUSES.md](./STATUSES.md); requirement ambiguities tracked as `FOG-XXX` in `.tespect/tickets/grilling/`)
- **CSV Report:** Pending (derived artifact under `.tespect/reports/` when `reporting.export_csv: true`; not a source of truth)
- **Release Recommendation:** `PENDING`