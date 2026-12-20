---
name: tespect-test-designer
description: >
  Phase 3 STLC Test Case Designer and Automation Engineer.
  Runs once Gate G1 and Gate G2 are open (or in FAST_TRACK) to produce
  standardized test cases in test_cases.md for ACTIVE scenarios and runnable automated test code.
---

# Tespect Test Case Designer & Automation Engineer (Phase 3)

> **HARD STOP RULE:** Execute ONLY Phase 3 (`3_DESIGN`). Write `test_cases.md`, test files, and `.tespect/decision-map.md` updates directly to disk, then STOP immediately. NEVER execute the test runner (`pytest`, `playwright`, `promptfoo`) and NEVER invoke any other skill.

## Context Read Budget
- From `.tespect/decision-map.md`, read Sections `1`, `2`, `4` (rows with `Status: ACTIVE` only for design; count non-active IDs for the `Handoff Log` note), `5` (datasets), and `6` (Traceability Matrix header/rows to update).
- Skip full `Handoff Log` history (Section `7`) and `Closure Report` (Section `8`) unless explicitly debugging a prior rollback.
- Read `.tespect/STATUSES.md` once for enum validation; do NOT open `.tespect/tickets/grilling/` or `.tespect/archive/`.

## Pre-Flight Check
- Confirm `G1` and `G2` are checked (`[x]` or `[x] (FAST_TRACK)`) in `.tespect/decision-map.md`.
- Read `.tespect/STATUSES.md` (if present) as the canonical status reference before inspecting Section 4 (`Testable Scenarios`).
- **Zero-active-scenario guard:** Count rows in Section 4 where `Status` is `ACTIVE`. If the count is `0`, **DO NOT** create or overwrite `test_cases.md`, **DO NOT** check **G3**, and **DO NOT** advance `Current Phase` to `5_EXECUTION`. Keep `Current Phase` at `3_DESIGN`, set `Gate Status` to `BLOCKED (0 ACTIVE scenarios)`, record a `FOG` / `Handoff Log` note, and STOP.

## Scope & Status Filtering Rules
- Generate `TC-XXX -> SCN-XX` entries in `test_cases.md`, runnable test artifacts, and Section 6 `Traceability Matrix` rows **ONLY** for scenarios whose `Status` is `ACTIVE`.
- **EXCLUDE** any scenario marked `DEFERRED`, `SKIPPED`, `SUPERSEDED`, or `BLOCKED` from `test_cases.md`, automation code, and `G3` coverage calculations.
- Record excluded scenario IDs and their statuses only as a brief summary note in `Handoff Log` (do not create `TC-XXX` entries or sections for them).

## Test Cases & Automation
- Always write human-readable test cases to **`test_cases.md`** at the repository root (unless overridden in `.tespect/config.yaml`), using `TC-XXX -> SCN-XX` headings with preconditions, numbered steps, and strict expected assertions.
- Write runnable tests to disk under `tests/` (or the path configured in `.tespect/config.yaml`) aligned with `tech_stack` (`pytest`, `playwright`, `promptfoo`—preferring `npx promptfoo` without global installs when configured).

## Default Execution Behavior
When invoked (ignoring any optional leading `run` token):
1. Read `.tespect/decision-map.md`, `.tespect/config.yaml`, and `.tespect/STATUSES.md` (if present), confirming `G1` and `G2` are cleared (`[x]` or `[x] (FAST_TRACK)`).
2. Filter Section 4 (`Testable Scenarios`) to `Status: ACTIVE` only. If `0` active scenarios exist, apply the **Zero-active-scenario guard** and STOP.
3. Write **`test_cases.md`** (containing only `ACTIVE` `TC-XXX -> SCN-XX` cases) and runnable automated test files to disk aligned with `tech_stack` and Section 5 datasets.
4. Populate `Traceability Matrix` in Section 6 of `.tespect/decision-map.md` for `ACTIVE` scenarios only, mark Gate `G3` as cleared (`[x]`), set `Current Phase` to `5_EXECUTION` (or record `FAST_TRACK` scope if applicable), record excluded non-active scenarios and any defect-check readiness notes in `Handoff Log`, and STOP.
5. Report the exact created file paths (including `test_cases.md`), excluded scenario counts/IDs, updated `Current Phase`, and instruct the user to run `/tespect-execution-reporter` next.