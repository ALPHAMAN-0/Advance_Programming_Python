# 2. Architecture Constraints

This section lists the technical, organisational and coding constraints that the scripts must keep.

## Technical constraints

| Constraint | Background / evidence |
|------------|-----------------------|
| Language: Python 3, no version pinned | No version file in the repo. The README gives no version. |
| Minimum version: Python 3.6 | Lab 05 uses f-strings, which need Python 3.6 or newer (inferred from the syntax used). |
| Standard library only | The only imports are `sys`, `platform` and `math`. See [ADR-0002](../04-adr/0002-use-python-standard-library-only.md). |
| Console interface | Input with `input()`, output with `print()`. See [ADR-0005](../04-adr/0005-console-input-and-output-only.md). |
| Records as lists | Lab 05 records are lists with fixed positions. See [ADR-0004](../04-adr/0004-nested-lists-for-lab-records.md). |
| No external systems | No database, no network call, no file read, no environment variable. Checked by reading all 15 scripts. |

## Organisational constraints

| Constraint | Background / evidence |
|------------|-----------------------|
| Course problems and order | The problem order, names and sample data come from the lab manual. |
| Course context | CSC 4162 Programming in Python, Fall 2026-27, according to the lab manual cover. |
| One script per problem | See [ADR-0003](../04-adr/0003-one-script-per-lab-problem.md). |

## Conventions

| Convention | Background / evidence |
|------------|-----------------------|
| File names give the problem number and topic | Files sit in folders named `Lab_NN` under `Mid_Term/`. |
| Lab 02 to Lab 04 scripts are flat | They run top to bottom at module level. |
| Lab 05 scripts define functions first | They then call the functions at module level to print demo output. |
| Names are `snake_case` | Variables and functions in all 15 scripts. |
| No comments and no docstrings | None of the 15 scripts has a comment or a docstring (inferred from reading them). |
| Docs are Markdown with Mermaid diagrams | The rules are in [docs/README.md](../README.md) and the [Docs as Code guide](../01-docs-as-code/README.md). |

Previous: [1. Introduction and goals](01-introduction-and-goals.md). Next: [3. Context and scope](03-context-and-scope.md).

**Evidence:** `Mid_Term/Lab_02/problem1_check_python_installation.py`, `Mid_Term/Lab_03/problem2_distance_between_two_points.py`, `Mid_Term/Lab_05/problem2_student_marks_investigator.py`, `.gitignore`, `README.md`
