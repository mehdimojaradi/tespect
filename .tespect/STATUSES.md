# Tespect Status Reference

Single source of truth for scenario lifecycle, ticket, and triage labels across all `.tespect/` artifacts.

## Scenario Lifecycle (`decision-map.md` → Section 4)
Only `ACTIVE` scenarios count toward **G3 (Coverage Approved)**.

| Status | Meaning | Counts for G3? | Notes |
| :--- | :--- | :--- | :--- |
| `ACTIVE` | In scope for the current run. | Yes | Must map to 1+ `TC-XXX` entries. |
| `DEFERRED` | Postponed to a later sprint/release/environment. | No | Add a 1-line reason in Section 7. |
| `SKIPPED` | Excluded from this run (scope trim / mock limit). | No | Add a 1-line reason in Section 7. |
| `SUPERSEDED` | Replaced by a newer or merged scenario. | No | Reference the replacement `SCN-XX`. |
| `BLOCKED` | Waiting on an unresolved dependency or `FOG`. | No | Link the blocking `FOG-XXX` ticket. |

## Ticket States (`FOG-XXX`, `ASM-XXX`)
- `OPEN` — Unresolved; open `FOG` tickets block **G1**.
- `RESOLVED` — Answered and folded into Section 3 of `decision-map.md`.

## Failure & Rollback Triage Labels
- `PRODUCT_DEFECT` — Confirmed SUT bug; log as `BUG-XXX` and link in Section 6.
- `ENV_OR_HARNESS_ISSUE` — Runner, mock, network, or config issue (e.g., `npx promptfoo` setup).
- `SPEC_GAP` — Ambiguity discovered mid-run; triggers rollback to `1_REQ_ANALYSIS`.