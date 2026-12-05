# 9. Architecture Decisions

All ADRs live in [`docs/adr/`](../adr/README.md). Their dates are unknown because the repo does not show when the decisions were made. ADRs 0002 to 0005 were reconstructed from the code.

| ADR | Title | Status | Decision in one line |
|-----|-------|--------|----------------------|
| [0001](../adr/0001-record-architecture-decisions.md) | Record architecture decisions | accepted | Decisions are recorded as ADRs in `docs/adr/`. |
| [0002](../adr/0002-use-python-standard-library-only.md) | Use only the Python standard library | accepted | No third-party packages. |
| [0003](../adr/0003-one-script-per-lab-problem.md) | One script per lab problem, grouped by lab | accepted | One Python file per problem, in one folder per lab. |
| [0004](../adr/0004-nested-lists-for-lab-records.md) | Store lab records as nested lists | accepted | Records are lists with fixed positions. |
| [0005](../adr/0005-console-input-and-output-only.md) | Use console input and output only | accepted | `input()` and `print()` only, with data in the source. |

Previous: [8. Crosscutting concepts](08-crosscutting-concepts.md). Next: [10. Quality requirements](10-quality-requirements.md).
