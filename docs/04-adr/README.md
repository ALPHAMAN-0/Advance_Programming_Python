# Architecture Decision Records

This folder records the significant technical decisions of the Advance_Programming_Python repo in the [MADR](https://adr.github.io/madr/) format: one file per decision, numbered, never deleted. The blank template is [template.md](template.md).

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| [0001](0001-use-markdown-architectural-decision-records.md) | Use Markdown Architectural Decision Records | accepted | 2026-12-05 |
| [0002](0002-use-python-standard-library-only.md) | Use only the Python standard library | accepted | 2026-10-24 |
| [0003](0003-one-script-per-lab-problem.md) | One script per lab problem, grouped by lab | accepted | 2026-10-24 |
| [0004](0004-nested-lists-for-lab-records.md) | Store lab records as nested lists | accepted | 2026-10-24 |
| [0005](0005-console-input-and-output-only.md) | Use console input and output only | accepted | 2026-10-24 |

ADRs 0002 to 0005 were reconstructed from the code. Their dates are the first git commit that shows each decision. ADR-0001 was first written on 2026-12-05.

## Adding a decision

1. Copy [template.md](template.md) to the next free number: `NNNN-short-title.md`. Numbers are never reused.
2. Fill it in with `status: proposed`. Include it in the same commit (or pull request) as the code change.
3. Set `status: accepted` when the change is in `main`. Add a row to this table and to [arc42 §9](../02-arc42/09-architecture-decisions.md).
4. To change an accepted decision, write a new ADR and set the old one's status to `superseded by ADR-NNNN`. Do not edit the old ADR's content.
