# Tespect Status Reference

## Scenario Lifecycle (Section 4 — only `ACTIVE` counts for G3)
- `ACTIVE`: In current run; must map to >=1 `TC-XXX`.
- `DEFERRED`: Postponed; 1-line reason in Section 7.
- `SKIPPED`: Excluded this run; 1-line reason in Section 7.
- `SUPERSEDED`: Replaced; cite target `SCN-XX`.
- `BLOCKED`: Waiting on dependency/`FOG`; link `FOG-XXX`.

## Ticket States (`FOG-XXX`, `ASM-XXX`, `ENV-XXX`, `BUG-XXX`)
- `OPEN`: Active blocker/item; open `FOG` blocks `G1`.
- `RESOLVED`: Closed/folded into Section 3 or archive index.

## Triage & Rollback
- `FOG` / requirement ambiguity -> `FOG-XXX.md` -> rollback to `1_REQ_ANALYSIS`.
- `ENV_OR_HARNESS_ISSUE` (alias: `TEST_OR_ENV_ISSUE`) -> `ENV-XXX.md` -> rollback to `3_DESIGN`, `Release: PENDING`.
- `PRODUCT_DEFECT` -> `BUG-XXX.md` -> link in Section 6; `NO_GO` / `CONDITIONAL_GO` or keep `5_EXECUTION`.