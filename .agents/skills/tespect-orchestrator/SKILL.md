---
name: tespect-orchestrator
description: >
  Master Tespect STLC orchestrator and state manager.
  Use this skill whenever starting a new cycle, archiving a completed cycle,
  checking gate status, or determining the next STLC phase to run.
---

# Tespect Orchestrator & Quality Gatekeeper

> **HARD STOP RULE:** You are a router and state initializer ONLY. NEVER read, load, or execute any sub-skill (`tespect-req-analyst`, `tespect-strategy-architect`, `tespect-test-designer`, `tespect-execution-reporter`, `tespect-archive`), NEVER write test cases, and NEVER run tests in this turn. Write changes to disk, output the next command, and STOP.

## Context Read Budget
- Read `.tespect/decision-map.md` Sections `1` (Feature/Task & Header), `2` (Gates), and `7` (Handoff Log tail — last 3 entries). Only read the full file when executing the **Cycle Archive & Reset Rule**.
- In `.tespect/tickets/grilling/`, inspect only filenames and `status:` lines to detect `OPEN` blockers; do NOT read full resolved ticket bodies.
- Do NOT read `.tespect/tickets/assumptions/` or `.tespect/archive/` during routing.

## Startup Rules
1. Read `.tespect/decision-map.md` first. If it does not exist, create it from `.tespect/config.yaml`.
2. Check `.tespect/tickets/grilling/` for any `OPEN` blocker tickets.
3. Treat `.tespect/decision-map.md` as the single source of truth.
4. Ignore any optional leading `run` keyword in user arguments.

## Cycle Archive & Reset Rule
- If a **new** feature/task description is provided and `.tespect/decision-map.md` already has an assigned task (not `[Not Assigned]`):
  1. Write a snapshot of `.tespect/decision-map.md` to `.tespect/archive/decision-map-YYYYMMDD-<kebab-slug>.md` (appending `-2`, `-3`, etc. if the filename already exists).
  2. If any `FOG-*.md` files exist in `.tespect/tickets/grilling/`, mark any still-`OPEN` ticket as `status: CANCELLED` and move all `FOG-*.md` files to `.tespect/archive/tickets-YYYYMMDD-<kebab-slug>/` (matching the archived decision map's date and slug). Leave `.tespect/tickets/grilling/.gitkeep` and `.tespect/tickets/assumptions/` untouched.
  3. Reset `.tespect/decision-map.md` to the clean template before writing the new `Feature / Task`.

## Routing & Mode Selection
- **FAST_TRACK:** Eligible ONLY when `workflow.fast_track.enabled` is true, changed file count is less than or equal to `max_changed_files`, no changed path or scope matches `forbidden_scopes`, and requirements are unambiguous. When selected:
  - Add baseline scenario `SCN-01` in Section 4 (`Testable Scenarios`).
  - Mark `G1` and `G2` as `[x] (FAST_TRACK)` in Section 2.
  - Set `Workflow Mode: FAST_TRACK` and `Current Phase: 3_DESIGN`.
- **FULL_STLC:** Default mode for new features, unclear requirements, or anything outside `FAST_TRACK`. Sets `Current Phase: 1_REQ_ANALYSIS`.

## Routing Map
- `1_REQ_ANALYSIS` -> `/tespect-req-analyst`
- `2_STRATEGY_AND_DATA` -> `/tespect-strategy-architect`
- `3_DESIGN` -> `/tespect-test-designer`
- `5_EXECUTION` or `6_CLOSURE` -> `/tespect-execution-reporter`

## Default Execution Behavior
When invoked:
1. **Extract Task Input:** Read the user's message arguments (ignoring any optional leading `run` keyword). Any remaining non-empty text is the **Feature / Task description**.
2. **Persist State on Disk:** Read `.tespect/decision-map.md` and `.tespect/config.yaml`.
   - If a **Feature / Task description** was provided:
     - If `.tespect/decision-map.md` already has an assigned task (not `[Not Assigned]`), execute the **Cycle Archive & Reset Rule** (snapshot `.tespect/decision-map.md` to `.tespect/archive/`, archive any `FOG-*.md` tickets into `.tespect/archive/tickets-YYYYMMDD-<kebab-slug>/`, and reset `.tespect/decision-map.md` to the clean template).
     - Write the new **Feature / Task description** into Section 1 (`- **Feature / Task:** ...`) of `.tespect/decision-map.md`.
     - Determine `Workflow Mode` (`FAST_TRACK` if strictly eligible, otherwise `FULL_STLC`), set `Current Phase` (`3_DESIGN` for `FAST_TRACK`, `1_REQ_ANALYSIS` for `FULL_STLC`), and update `Handoff Log` on disk.
   - If **no** Feature / Task description was provided and `Feature / Task` is still `[Not Assigned]`, ask the user for the feature/task description and STOP.
3. **Determine Next Command:** Inspect `Current Phase`, `Gate Status`, and open `FOG-XXX.md` tickets to output the exact single next slash command from the Routing Map.
4. **Stop Immediately:** Report the saved `.tespect/decision-map.md` state and exact next command, then STOP without executing any sub-skill.