---
status: accepted
date: 2026-10-24
decision-makers: project maintainers
---

# Use console input and output only

## Context and Problem Statement

Every script reads user input with `input()` and shows results with `print()`. The scripts use no GUI, no web server, no database and no file. The sample data is written inside each source file, as the lab manual does. How should programs take input and show output?

## Decision Drivers

* The scripts must run in any terminal (inferred)
* GUI, web and file handling are not among the lab topics (inferred)

## Considered Options

* Console input with `input()` and output with `print()`
* A GUI toolkit such as tkinter
* Read the data from a file such as CSV

## Decision Outcome

Chosen option: "Console input with `input()` and output with `print()`", because the lab topics focus on the core language and the scripts then run in any terminal. Sample data stays as literals in the source code.

### Consequences

* Good, because the scripts run in any terminal, and in a notebook cell (inferred).
* Good, because no setup beyond Python is needed.
* Bad, because no data is saved between runs.
* Bad, because the scripts convert input with `int()` or `float()` and have no error handling, so bad input stops a script with a traceback.

### Confirmation

Every script calls `input()` or uses literal data, and none calls `open()`, a GUI library or a network module. A reader can check this by searching `Mid_Term/` for `open(` and for `import` lines.

## Pros and Cons of the Options

### A GUI toolkit such as tkinter

* Good, because it gives windows, buttons and forms.
* Bad, because a GUI is not among the lab topics and adds complexity (inferred).

### Read the data from a file such as CSV

* Good, because data can change without editing the code.
* Bad, because file handling is not among the lab topics, and the manual gives the sample data inline (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: the `input(` and `print(` calls in all 15 scripts under `Mid_Term/`, first added in git commit `28814f7` (2026-10-24). The original reasoning was not recorded; points marked (inferred) are reconstructed.
