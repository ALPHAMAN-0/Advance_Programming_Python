---
status: accepted
date: 2026-10-24
decision-makers: project maintainers
---

# Use only the Python standard library

## Context and Problem Statement

The repo has no requirements file, no package manifest and no lock file. The scripts import only `sys`, `platform` and `math`. The lab manual asks students to install the latest Python from python.org. Each script must run with a plain Python interpreter. The lab problems cover variables, branching, loops, lists and functions, and they need no third-party code. Which libraries may the code use?

## Decision Drivers

* A plain Python 3 install must be enough to run each script (inferred)
* The lab problems need no third-party code (inferred)

## Considered Options

* Python standard library only
* Third-party packages such as pytest for tests
* Notebook environments such as Jupyter Notebook or Google Colab

## Decision Outcome

Chosen option: "Python standard library only", because setup is one step and the lab problems need nothing more (inferred).

### Consequences

* Good, because setup is one step: install Python 3.
* Good, because no third-party package can break or go out of date.
* Bad, because the repo has no test runner or linter.
* Bad, because checks are manual: a reader runs a script and reads the output.

### Confirmation

The import lines of all 15 scripts name only `sys`, `platform` and `math`. A reader can check this by listing the import lines under `Mid_Term/`. A new third-party import would break this decision and needs a new ADR.

## Pros and Cons of the Options

### Third-party packages such as pytest for tests

* Good, because a test runner gives assertions and fixtures.
* Bad, because it is one more install step for every student (inferred).

### Notebook environments such as Jupyter Notebook or Google Colab

* Good, because code runs one cell at a time, and the lab manual names both environments.
* Bad, because the repo holds no notebooks. It holds plain Python files, which run the same way in any terminal (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `Mid_Term/Lab_02/problem1_check_python_installation.py`, `Mid_Term/Lab_03/problem2_distance_between_two_points.py`, and the first Python files in git commit `28814f7` (2026-10-24). The original reasoning was not recorded; points marked (inferred) are reconstructed.
