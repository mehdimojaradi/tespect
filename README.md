# Tespect

**Tespect** (*Test* + *Spec* + *Respect*) is a state-driven Software Testing Life Cycle (STLC) agent framework that eliminates requirement ambiguity (**Fog**) before writing test cases or automation code.

Instead of relying on single-session chat context, Tespect persists decisions, open questions, assumptions, risk matrices, and traceability on disk inside `.tespect/decision-map.md` and enforces hard **Quality Gates** (`G1`–`G3`).

## How It Works

Large testing and QA tasks rarely fit cleanly in a single prompt. Tespect breaks work into focused phases backed by `.agents/skills/tespect-*` skill definitions and a shared decision ledger:

1. **Dissect & De-Fog (`tespect-req-analyst`):** Breaks requirements into actors, states, inputs/outputs, and failure modes. Logs blocker ambiguities as `.tespect/tickets/grilling/FOG-XXX.md`, records non-blocking assumptions in `.tespect/tickets/assumptions/ASM-XXX.md`, and blocks downstream work until resolved.
2. **Architect Risk, Env & Data (`tespect-strategy-architect`):** Scores scenario risk, defines test layers, specifies environment/mock requirements, and builds boundary and negative datasets (`2_STRATEGY_AND_DATA`).
3. **Design & Automate (`tespect-test-designer`):** Maps `ACTIVE` scenarios (`SCN-XX`) to traceable test cases (`TC-XXX`) and generates tests aligned with `.tespect/config.yaml` (`pytest`, `playwright`, `promptfoo`). Non-active statuses (`DEFERRED`, `SKIPPED`, `SUPERSEDED`, `BLOCKED`) are documented in `.tespect/STATUSES.md` and excluded from `G3` coverage.
4. **Execute, Triage & Close (`tespect-execution-reporter`):** Evaluates test runs, classifies failures (`PRODUCT_DEFECT`, `TEST_OR_ENV_ISSUE`, `FOG`), routes rollbacks when needed (`1_REQ_ANALYSIS` or `3_DESIGN`), logs defects in `.tespect/tickets/defects/`, and writes the release recommendation.
5. **Archive & Inspect Cycles (`tespect-archive`):** Takes on-demand snapshots of `.tespect/decision-map.md` (`/tespect-archive`), archives `FOG-*.md` tickets on demand (`/tespect-archive fogs`), or lists prior archived cycles (`/tespect-archive list`).

## Workflow & Quality Gates

```mermaid
flowchart LR
    Start(["/tespect-orchestrator"]) --> Map[(".tespect/\ndecision-map.md")]
    Map -->|"FULL_STLC"| Req["1. /tespect-req-analyst"]
    Map -.->|"FAST_TRACK"| Design["3. /tespect-test-designer"]
    Req <-->|"G1: Clear Fog"| Grill["FOG-XXX / ASM-XXX"]
    Req --> Strat["2. /tespect-strategy-architect"]
    Strat -->|"G2"| Design
    Design -->|"G3"| Exec["5 & 6. /tespect-execution-reporter"]
    Exec -.->|"FOG"| Req
    Exec -.->|"TEST_OR_ENV_ISSUE"| Design
    Exec --> Done(["Release"])
    Map -.->|"Snapshot / Fogs / List"| Arch["/tespect-archive"]
```

## Quick Start

1. Initialize a cycle with your coding agent and run Phase 1 requirement analysis:

```text
/tespect-orchestrator <feature or user story>
/tespect-req-analyst
```

2. **Resolve Fog (`Gate G1`) if blocked:** If `tespect-req-analyst` logs blocker tickets in `.tespect/tickets/grilling/FOG-XXX.md` and sets `Gate Status: BLOCKED`, answer the open questions (either directly in the ticket file or in chat) and re-run `tespect-req-analyst`:

```text
/tespect-req-analyst FOG-001: <your answer or clarification>
```

   Once `0` open `FOG-XXX.md` tickets remain, `G1` unlocks (`[x]`) and `Current Phase` advances to `2_STRATEGY_AND_DATA`.

3. Advance through the remaining gates one phase per turn (see `.tespect/STATUSES.md` before trimming or deferring scenarios in `decision-map.md`):

```text
/tespect-strategy-architect
/tespect-test-designer
/tespect-execution-reporter
```

4. **Archive or start a subsequent cycle:**
   - Snapshot the current decision map anytime with `/tespect-archive`, archive active `FOG-*.md` tickets on demand with `/tespect-archive fogs`, or inspect saved cycles with `/tespect-archive list`.
   - Running `/tespect-orchestrator <next feature or user story>` after an active or completed cycle automatically archives the previous `.tespect/decision-map.md` to `.tespect/archive/`, moves cycle `FOG-*.md` tickets into `.tespect/archive/tickets-YYYYMMDD-<kebab-slug>/` (marking any still-`OPEN` tickets `CANCELLED`), leaves `.tespect/tickets/assumptions/` persistent across cycles, and resets `.tespect/decision-map.md` for the new task.

## Repository & Workspace Layout

```text
# Framework repository
├── README.md
├── LICENSE
└── .gitignore

# Initialized inside a target project after running setup.sh
.tespect/
├── config.yaml               # Tech stack, fast-track rules, and quality gates
├── decision-map.md           # Shared state, scenarios, matrix, and handoff log
├── STATUSES.md               # Single source of truth for labels
├── archive/                  # Archived decision maps & cycle fog ticket folders
├── reports/                  # Derived CSV execution reports
└── tickets/
    ├── grilling/             # Active cycle blocking ambiguities (FOG-XXX.md)
    ├── assumptions/          # Persistent non-blocking assumptions (ASM-XXX.md)
    └── defects/              # Triaged defects & regression notes (BUG-XXX.md, ENV-XXX.md)

.agents/skills/
├── tespect-orchestrator/
├── tespect-req-analyst/
├── tespect-strategy-architect/
├── tespect-test-designer/
├── tespect-execution-reporter/
└── tespect-archive/
```

## License

MIT License — see [LICENSE](LICENSE).