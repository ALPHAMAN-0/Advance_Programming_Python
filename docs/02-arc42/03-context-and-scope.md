# 3. Context and Scope

This section shows who and what the scripts talk to, and where the boundary of the repo lies.

## Business context

| Actor / partner | What it sends to the system | What it gets back |
|-----------------|-----------------------------|-------------------|
| Learner | Values typed into the console | Printed results |
| Lab manual | Problem text and sample data (at authoring time only) | Nothing at run time. It defines what the code must do. |
| Course staff | Reads the solutions | Compares the results with the manual (inferred) |

## Technical context

| Interface | Protocol / format | Channel |
|-----------|-------------------|---------|
| Console input | Text typed by the learner | `input()` reads stdin |
| Console output | Lines of text | `print()` writes stdout |
| Python 3 interpreter | Script file path | Runs the script as a process |
| Standard library | Calls to `sys`, `platform` and `math` | Values such as the version string and square roots |

Diagram: [C4 Level 1: System Context](../03-c4-model/01-system-context.md).

## Scope

- **In scope**: the 15 scripts under `Mid_Term/`, the root `README.md`, the `.gitignore` and the lab manual as the source of the problems.
- **Out of scope**: a graphical interface, a web service, a test suite, a build pipeline and any deployment.

Previous: [2. Architecture constraints](02-architecture-constraints.md). Next: [4. Solution strategy](04-solution-strategy.md).

**Evidence:** `Mid_Term/`, `README.md`, `.gitignore`, `LAB PDF/Python_Lab_Manual_Fall_2026_27 .pdf`
