# C4 Level 1: System Context, Lab Exercise Scripts

This diagram shows the Lab Exercise Scripts as one box, the learner who runs it and the two external systems it depends on. It is for everyone, including readers who have not seen the code.

```mermaid
flowchart TB
    learner(["<b>Learner</b><br/>[Person]<br/>Runs the scripts and reads the results"])
    scripts["<b>Lab Exercise Scripts</b><br/>[Software System: Python 3 scripts]<br/>Solves the CSC 4162 lab problems"]
    py["<b>Python 3 interpreter</b><br/>[External System]<br/>Runs each script as a process"]
    std["<b>Python standard library</b><br/>[External System]<br/>Provides sys, platform and math"]

    learner -->|"Types values and reads output using<br/>[Console]"| scripts
    py -->|"Runs scripts using<br/>[Python 3 process]"| scripts
    scripts -->|"Imports functions from<br/>[import]"| std

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class learner c4person
    class scripts c4system
    class py,std c4external
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Learner | Person | Console | Runs each script by its path and types the input |
| Lab Exercise Scripts | Software system | Python 3 | Solves the lab problems from Lab 02 to Lab 05 |
| Python 3 interpreter | External system | CPython or another Python 3 build (inferred) | Runs each script |
| Python standard library | External system | Standard library modules | Gives `sys`, `platform` and `math` |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Learner | Lab Exercise Scripts | Types values and reads output | Console (stdin and stdout) |
| Python 3 interpreter | Lab Exercise Scripts | Runs each script | Python 3 process |
| Lab Exercise Scripts | Python standard library | Imports functions and values | `import` |

The lab manual defines the problems but takes no part at run time, so it is not drawn. The repo has no database, no network call and no environment variable.

**Evidence:** `Mid_Term/Lab_02/problem1_check_python_installation.py`, `Mid_Term/Lab_03/problem2_distance_between_two_points.py`, `Mid_Term/Lab_05/problem1_campus_resource_tracker.py`, `LAB PDF/Python_Lab_Manual_Fall_2026_27 .pdf`
