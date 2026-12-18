---
name: tespect-execution-reporter
description: >
  Phase 5 & Phase 6 STLC Execution Analyzer, Defect Tracker, and Closure Reporter.
  Runs test suites, triages failures, handles rollback loops for spec gaps or test issues,
  logs product defects, and generates release closure reports.
---

# Tespect Execution Analyzer & Closure Reporter (Phases 5 & 6)

> **HARD STOP RULE:** Execute ONLY the active execution/triage/closure step for this turn. Write all defect/fog tickets and `.tespect/decision-map.md` updates directly to disk, then STOP immediately. NEVER invoke any other skill.

## Failure Triage & Rollback Loops
Classify failures into one of three categories:
1. **`SPEC_GAP`:** Requirement ambiguity caused a test failure or mismatch. Write `.tespect/tickets/grilling/FOG-XXX.md` (`status: OPEN`), uncheck `G1` (`[ ]`), set `Gate Status: BLOCKED`, set `Current Phase: 1_REQ_ANALYSIS`, update `Handoff Log`, and STOP.
2. **`TEST_OR_ENV_ISSUE`:** Flaky test, broken selector, fixture/mock issue, or environment setup problem. Record the root cause in `.tespect/decision-map.md`, set `Current Phase: 3_DESIGN` (so test code/fixtures can be fixed before re-running), update `Handoff Log`, and STOP.
3. **`PRODUCT_DEFECT`:** Application behavior violates expected behavior. Write `.tespect/tickets/defects/BUG-XXX.md` (`status: OPEN`), link `BUG-XXX` in Section 6 (`Traceability Matrix`), record the regression lesson, and either:
   - Set `Release Recommendation: NO_GO` or `CONDITIONAL_GO` in Section 8 and set `Current Phase: 6_CLOSURE` if closing now, OR
   - Keep `Current Phase: 5_EXECUTION` with `Handoff Log` noting `Re-run /tespect-execution-reporter after BUG-XXX fix` if re-verification is pending.

## Closure Report
When all tests pass (or release status is finalized), update `Closure Report` in Section 8 of `.tespect/decision-map.md` with execution counts, scenario/risk coverage, open defects/assumptions, and release recommendation (`GO`, `CONDITIONAL_GO`, or `NO_GO`), set `Current Phase: 6_CLOSURE`, write to disk, and STOP.

## Default Execution Behavior
When invoked (ignoring any optional leading `run` token):
1. Read `.tespect/decision-map.md` and verify Gate `G3` is cleared (`[x]`) (unless in `FAST_TRACK`).
2. Run or evaluate the test suite and update Section 6 (`Traceability Matrix`).
3. If failures occur, apply the Failure Triage & Rollback rule (`SPEC_GAP` -> `1_REQ_ANALYSIS`, `TEST_OR_ENV_ISSUE` -> `3_DESIGN`, `PRODUCT_DEFECT` -> log `BUG-XXX.md` and set status/recommendation).
4. If ready for closure, populate Section 8 (`Closure Report`), set `Current Phase: 6_CLOSURE`, update `Handoff Log` on disk, and STOP.
