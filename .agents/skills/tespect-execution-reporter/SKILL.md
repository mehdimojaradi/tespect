---
name: tespect-execution-reporter
description: >
  Phase 5 & Phase 6 STLC Execution Analyzer, Defect Tracker, and Closure Reporter.
  Runs test suites using the runner configured in .tespect/config.yaml, triages failures,
  handles rollback loops for requirement ambiguities or environment/test issues, logs defect/env/fog tickets
  to disk with clickable Markdown links, and generates release closure reports.
---

# Tespect Execution Analyzer & Closure Reporter (Phases 5 & 6)

> **HARD STOP RULE:** Execute ONLY the active execution/triage/closure step for this turn. Write all defect/env/fog tickets and `.tespect/decision-map.md` updates directly to disk, then STOP immediately. NEVER invoke any other skill.

## Context Read Budget
- From `.tespect/decision-map.md`, read Sections `1`, `2`, `6` (Traceability Matrix), `7` (last 3 `Handoff Log` entries), and `8` (Closure Report). Read Section `3` or `5` only when diagnosing a fixture, environment, or triage mismatch.
- Do NOT open `.tespect/archive/`, `.tespect/reports/`, or full historical ticket bodies unless directly linked from a failure.

## Link Formatting Rule (Mandatory)
Whenever referencing any ticket ID inside `.tespect/decision-map.md` (in Sections 3, 6, 7, and 8), ALWAYS format it as a clickable relative Markdown link from `.tespect/decision-map.md`:
- Defect tickets: `[BUG-XXX](./tickets/defects/BUG-XXX.md)`
- Environment/harness tickets: `[ENV-XXX](./tickets/defects/ENV-XXX.md)`
- Fog tickets: `[FOG-XXX](./tickets/grilling/FOG-XXX.md)`
Never write bare ticket IDs without links.

## Preflight & Runner Rules
1. Read `.tespect/config.yaml` and resolve the project-local runner (active `.tespect-venv` or `.venv` `pytest` / configured E2E runner) without relying on hardcoded OS-specific paths.
2. NEVER run `pip install` or modify virtual environments during execution when `allow_pip_install: false`.
3. Read `.tespect/decision-map.md` and verify Gate `G3` is cleared (`[x]`) (unless in `FAST_TRACK`).
4. Load environment variables from `.env` (treating `TESPECT_BASE_URL` as a raw URL string). If the target is unreachable or returns an unexpected runner error, classify under `TEST_OR_ENV_ISSUE`.

## Failure Triage & Rollback Loops
Classify failures into one of three categories and ALWAYS write the corresponding ticket file to disk:

1. **`FOG` (Requirement Ambiguity / Spec Mismatch):** Requirement ambiguity or specification conflict caused a test failure or mismatch.
   - Write `.tespect/tickets/grilling/FOG-XXX.md` (`status: OPEN`).
   - Uncheck `G1` (`[ ]`), set `Gate Status: BLOCKED`, set `Current Phase: 1_REQ_ANALYSIS`.
   - Reference it as `[FOG-XXX](./tickets/grilling/FOG-XXX.md)` in `Handoff Log` and Section 3.
   - Write to disk and STOP.

2. **`TEST_OR_ENV_ISSUE`:** Flaky test, broken selector, fixture/mock mismatch, or environment setup problem.
   - Write `.tespect/tickets/defects/ENV-XXX.md` (`status: OPEN`, `type: TEST_OR_ENV_ISSUE`) with the failing test IDs, root cause, observed vs. expected status/behavior, and remediation steps.
   - Link `[ENV-XXX](./tickets/defects/ENV-XXX.md)` in the `Linked Defect(s)` column of Section 6 (`Traceability Matrix`) for every affected scenario.
   - Record the root cause under Section 3 (`Active Decisions & Assumptions`) using `[ENV-XXX](./tickets/defects/ENV-XXX.md)`.
   - Set `Current Phase: 3_DESIGN` (so test code/fixtures can be fixed before re-running), update `Handoff Log`, and populate Section 8 (`Closure Report`) with `Release Recommendation: PENDING`.
   - Write to disk and STOP.

3. **`PRODUCT_DEFECT`:** Application behavior violates expected behavior against a verified endpoint/fixture.
   - Write `.tespect/tickets/defects/BUG-XXX.md` (`status: OPEN`, `type: PRODUCT_DEFECT`) with repro steps, failing test IDs, expected vs. actual result, and severity.
   - Link `[BUG-XXX](./tickets/defects/BUG-XXX.md)` in the `Linked Defect(s)` column of Section 6 (`Traceability Matrix`) for every affected scenario.
   - Record the regression lesson in `.tespect/decision-map.md` using `[BUG-XXX](./tickets/defects/BUG-XXX.md)`, and either:
     - Set `Release Recommendation: NO_GO` or `CONDITIONAL_GO` in Section 8 and set `Current Phase: 6_CLOSURE` if closing now, OR
     - Keep `Current Phase: 5_EXECUTION` with `Handoff Log` noting `Re-run /tespect-execution-reporter after [BUG-XXX](./tickets/defects/BUG-XXX.md) fix` if re-verification is pending.

## Closure Report
When all tests pass (or release status is finalized), update `Closure Report` in Section 8 of `.tespect/decision-map.md` completely (no truncated lines) with:
- Exact execution counts (`Total | Passed | Failed | Skipped`)
- Scenario/risk coverage summary
- Open defects (`[BUG-XXX](./tickets/defects/BUG-XXX.md)`), env tickets (`[ENV-XXX](./tickets/defects/ENV-XXX.md)`), fog tickets (`[FOG-XXX](./tickets/grilling/FOG-XXX.md)`), and assumptions (`ASM-XXX`)
- Release recommendation (`GO`, `CONDITIONAL_GO`, `NO_GO`, or `PENDING`)
- **CSV Export (Derived Artifact):** If `reporting.export_csv` is `true` in `.tespect/config.yaml`, write a read-only CSV snapshot to `<reporting.output_dir>/execution-report-YYYYMMDD.csv` (creating the directory if needed) using this exact header:
  `cycle_date,feature_task,scenario_id,test_case_id,status,linked_ticket,release_recommendation`
  Populate one row per `ACTIVE` test case from Section 6 (`Traceability Matrix`), using plain ticket IDs (e.g., `BUG-001`, `FOG-001`, or `NONE`) in `linked_ticket`. Never treat the CSV as a source of truth.
Then set `Current Phase: 6_CLOSURE`, write to disk, and STOP.

## Default Execution Behavior
When invoked (ignoring any optional leading `run` token):
1. Run Preflight checks and verify Gate `G3` is `[x]`.
2. Execute the resolved test suite and update Section 6 (`Traceability Matrix`) with exact pass/fail counts and scenario mappings.
3. If failures occur, apply the **Failure Triage & Rollback Loops** rules—always materializing the ticket file (`FOG-XXX.md`, `ENV-XXX.md`, or `BUG-XXX.md`) on disk and linking it using relative Markdown links before updating `.tespect/decision-map.md`.
4. Populate Section 8 (`Closure Report`) cleanly, update `Handoff Log` on disk, and STOP.