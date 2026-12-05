# 3. Context and Scope

## Business context

| Partner | Gives | Receives |
|---------|-------|----------|
| Learner | Types values into the console | Printed results |
| Lab manual | Problem text and sample data | Nothing at run time. It defines what the code must do. |
| Course staff | Reads the solutions | (inferred) Compares results with the manual |

## Technical context

| Channel | Input | Output |
|---------|-------|--------|
| Console (stdin and stdout) | Text typed by the learner | Lines printed by `print()` |
| Local Python 3 interpreter | Script file path | Runs the script |
| Standard library | Calls to `math`, `platform`, `sys` | Values such as square roots and version strings |

```mermaid
flowchart LR
    Learner["Learner"] -->|types values| Scripts["Lab scripts under Mid_Term"]
    Scripts -->|prints results| Learner
    Interp["Local Python 3 interpreter"] -->|runs| Scripts
    Scripts -->|imports| Stdlib["Python standard library"]
    Manual["Lab manual PDF"] -.->|defines the problems| Scripts
```

## Scope

- **In scope**: the 15 scripts, the root README, the `.gitignore` and the lab manual as the source of the problems.
- **Out of scope**: a graphical interface, a web service, a test suite, a build pipeline and any deployment.

Previous: [2. Architecture constraints](02-architecture-constraints.md). Next: [4. Solution strategy](04-solution-strategy.md).
