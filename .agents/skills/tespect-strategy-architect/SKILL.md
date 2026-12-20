---
name: tespect-strategy-architect
description: >
  Strategy, Environment, and Test Data Architect (2_STRATEGY_AND_DATA).
  Runs after Gate G1 is cleared to assess risk, define test depth,
  specify environment prerequisites, and design boundary/negative datasets.
---

# Tespect Strategy, Environment & Data Architect (2_STRATEGY_AND_DATA)

> **HARD STOP RULE:** Execute ONLY `2_STRATEGY_AND_DATA`. Write all updates directly to `.tespect/decision-map.md` on disk, then STOP immediately. NEVER invoke any other skill, write test code, or run tests.

## Context Read Budget
- From `.tespect/decision-map.md`, read Sections `1`, `2`, `3`, `4` (`SCN-XX` scenarios), and the tail of Section `7` (last 3 `Handoff Log` entries).
- Do NOT open `.tespect/archive/`, `.tespect/reports/`, or full resolved ticket bodies.

## Risk & Test Depth
Assign `CRITICAL`, `HIGH`, `MEDIUM`, or `LOW` risk per scenario (`SCN-XX`) and map each level to test layers (unit, integration/API, contract, E2E, negative/security).

## Environment & Test Data
- **Environment & Mocks:** External service stubs/mocks, feature flags, seed state, and parallel test isolation rules.
- **Boundary & Negative Data:** Exact min/max/empty/special-char boundaries plus invalid types, auth failures, idempotency duplicates, and malformed payloads.

## Default Execution Behavior
When invoked (ignoring any optional leading `run` token):
1. Read `.tespect/decision-map.md` and verify Gate `G1` is cleared (`[x]`) and no `OPEN` `FOG-XXX` tickets block progress.
2. Write Risk & Test Depth, Environment & Mocks, and Boundary & Negative Data for all approved `SCN-XX` scenarios into Section 5 of `.tespect/decision-map.md`.
3. Mark Gate `G2` as cleared (`[x]`), set `Current Phase` to `3_DESIGN`, update `Handoff Log` on disk, and STOP.
4. Report the updated `Current Phase`, `Gate Status`, and tell the user to run `/tespect-test-designer` next.