---
name: tespect-archive
description: >
  Manages Tespect cycle snapshots and fog ticket archival in .tespect/archive/.
  Use this skill to snapshot the current decision map on demand, archive FOG-*.md
  tickets on demand, or list archived artifacts without altering active phase routing.
---

# Tespect Archive Manager

> **HARD STOP RULE:** You manage `.tespect/archive/` snapshots and fog ticket archival ONLY. NEVER invoke `tespect-orchestrator`, `tespect-req-analyst`, `tespect-strategy-architect`, `tespect-test-designer`, or `tespect-execution-reporter`, NEVER modify test files, NEVER touch `.tespect/reports/` derived CSVs, and NEVER advance STLC phases. Write changes to disk, output the result, and STOP.

## Context Read Budget
- Read only Section `1` (`Feature / Task`) of `.tespect/decision-map.md` for slug derivation unless verifying cycle state.
- In `.tespect/tickets/grilling/`, inspect only `FOG-*.md` filenames (and `status:` when archiving).
- Do NOT read `.tespect/tickets/assumptions/` or `.tespect/reports/` during archive operations.

## Startup Rules
1. Read `.tespect/decision-map.md` and inspect `.tespect/archive/` and `.tespect/tickets/grilling/`.
2. Ignore any optional leading `run` keyword in user arguments.
3. Treat `.tespect/decision-map.md` as the single source of truth for the active cycle.

## Snapshot Naming Rule
- Extract `- **Feature / Task:**` from Section 1 of `.tespect/decision-map.md`.
- Convert the task text to lowercase kebab-case (`[^a-z0-9]+` -> `-`, trimmed `-`, up to 50 chars; fallback `cycle` for decision-map snapshots or `manual` for fog archival if empty or `[Not Assigned]`).
- For decision-map snapshots, format filename as `.tespect/archive/decision-map-YYYYMMDD-<kebab-slug>.md` using the current date.
- For fog ticket archival, format folder path as `.tespect/archive/tickets-YYYYMMDD-<kebab-slug>/` using the current date.
- If a file or directory with that exact path already exists, append `-2`, `-3`, and so on until unique.

## Default Execution Behavior
When invoked:
1. If arguments specify `list`, list all `.md` files and `tickets-*` folders in `.tespect/archive/` (or report that the archive is empty), and STOP.
2. If arguments specify `fogs`:
   - Check `.tespect/tickets/grilling/` for `FOG-*.md` files. If none exist, report that `grilling/` is already empty and STOP.
   - Move all `FOG-*.md` files into `.tespect/archive/tickets-YYYYMMDD-<kebab-slug>/` (leaving `.tespect/tickets/grilling/.gitkeep` and `.tespect/tickets/assumptions/` untouched).
   - Report the archived folder path and moved files, and STOP.
3. Otherwise (default snapshot behavior), verify `.tespect/decision-map.md` has an assigned task (not `[Not Assigned]`), write the snapshot to `.tespect/archive/decision-map-YYYYMMDD-<kebab-slug>.md`, leave `.tespect/decision-map.md` and all other STLC state unchanged, report the saved path, and STOP.