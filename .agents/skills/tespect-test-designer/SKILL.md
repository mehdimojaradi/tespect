---
name: tespect-test-designer
description: >
  Phase 3 STLC Test Case Designer and Automation Engineer.
  Runs once Gate G1 and Gate G2 are open (or in FAST_TRACK) to produce
  standardized test cases for ACTIVE scenarios and runnable automated test code.
---

# Tespect Test Case Designer & Automation Engineer (Phase 3)

> **HARD STOP RULE:** Execute ONLY Phase 3 (`3_DESIGN`). Write test files and `.tespect/decision-map.md` updates directly to disk, then STOP immediately. NEVER execute the test runner (`pytest`, `playwright`, `promptfoo`) and NEVER invoke any other skill.

## Pre-Flight Check
- Confirm `G1` and `G2` are checked (`[x]` or `[x] (FAST_TRACK)`) in `.tespect/decision-map.md`.
- Read `.tespect/STATUSES.md` (if present) as the canonical status reference before inspecting Section 4 (`Testable Scenarios`).

## Scope & Status Filtering Rules
- Generate `TC-XXX -> SCN-XX` test cases, test artifacts, and Section 6 `Traceability Matrix` rows **ONLY** for scenarios whose `Status` is `ACTIVE`.
- **EXCLUDE** any scenario marked `DEFERRED`, `SKIPPED`, `SUPERSEDED`, or `BLOCKED` from test case generation, automation code, and `G3` coverage calculations.
- Record excluded scenario IDs and their statuses only as a brief note in `Handoff Log` (do not create `TC-XXX` entries or `test_cases.md` sections for them).

## Test Cases & Automation
- Define `TC-XXX -> SCN-XX` test cases for `ACTIVE` scenarios with preconditions, steps, and strict expected assertions.
- Write runnable tests to disk aligned with `tech_stack` in `.tespect/config.yaml` (`pytest`, `playwright`, `promptfoo`—preferring `npx promptfoo` without global installs when configured).

## Default Execution Behavior
When invoked (ignoring any optional leading `run` token):
1. Read `.tespect/decision-map.md`, `.tespect/config.yaml`, and `.tespect/STATUSES.md` (if present), confirming `G1` and `G2` are cleared (`[x]` or `[x] (FAST_TRACK)`).
2. Filter Section 4 (`Testable Scenarios`) to `Status: ACTIVE` only; write `TC-XXX` mappings and runnable automated test files to disk aligned with `tech_stack` and Section 5 datasets for those active scenarios.
3. Populate `Traceability Matrix` in Section 6 of `.tespect/decision-map.md` for `ACTIVE` scenarios only, mark Gate `G3` as cleared (`[x]`), set `Current Phase` to `5_EXECUTION`, record any excluded non-active scenarios in `Handoff Log`, and STOP.
4. Report the created test files, excluded scenario counts/IDs, updated `Current Phase`, and tell the user to run `/tespect-execution-reporter` next.