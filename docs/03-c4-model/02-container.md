# C4 Level 2: Container, Lab Exercise Scripts

This diagram zooms into the Lab Exercise Scripts box. Each lab is one container: a group of Python 3 scripts that run one at a time from the console. It is for technical readers.

```mermaid
flowchart TB
    learner(["<b>Learner</b><br/>[Person]<br/>Runs the scripts and reads the results"])
    py["<b>Python 3 interpreter</b><br/>[External System]<br/>Runs each script as a process"]
    std["<b>Python standard library</b><br/>[External System]<br/>sys, platform, math"]

    subgraph boundary ["Lab Exercise Scripts [Software System]"]
        l2["<b>Lab 02 Scripts</b><br/>[Container: Python 3 scripts]<br/>Install check, greeting, input and output"]
        l3["<b>Lab 03 Scripts</b><br/>[Container: Python 3 scripts]<br/>Swap, distance, even or odd, vowel, grade"]
        l4["<b>Lab 04 Scripts</b><br/>[Container: Python 3 scripts]<br/>Loops, countdown, power, primes, Fibonacci"]
        l5["<b>Lab 05 Scripts</b><br/>[Container: Python 3 scripts]<br/>Resource tracker and marks report, with functions"]
    end

    learner -->|"Types values and reads output using<br/>[Console]"| l2
    learner -->|"Types values and reads output using<br/>[Console]"| l3
    learner -->|"Types values and reads output using<br/>[Console]"| l4
    learner -->|"Types values and reads output using<br/>[Console]"| l5
    py -->|"Runs as a process using<br/>[CLI]"| l2
    py -->|"Runs as a process using<br/>[CLI]"| l3
    py -->|"Runs as a process using<br/>[CLI]"| l4
    py -->|"Runs as a process using<br/>[CLI]"| l5
    l2 -->|"Imports sys and platform using<br/>[import]"| std
    l3 -->|"Imports math using<br/>[import]"| std

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class learner c4person
    class l2,l3,l4,l5 c4container
    class py,std c4external
    style boundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

## Elements

| Element | Type | Technology | Responsibility | Source path |
|---------|------|------------|----------------|-------------|
| Lab 02 Scripts | Container | Python 3 scripts | Print the Python version, a greeting, and read and add two numbers | `Mid_Term/Lab_02/` |
| Lab 03 Scripts | Container | Python 3 scripts | Swap values, distance, even or odd, vowel check, marks to grade | `Mid_Term/Lab_03/` |
| Lab 04 Scripts | Container | Python 3 scripts | Loops, countdown, exponentiation, primes below 1000, Fibonacci below N | `Mid_Term/Lab_04/` |
| Lab 05 Scripts | Container | Python 3 scripts with functions | Resource tracker and student marks report | `Mid_Term/Lab_05/` |
| Learner | Person | Console | Runs scripts and reads output | Not applicable |
| Python 3 interpreter | External system | Python 3 | Runs scripts | Not applicable |
| Python standard library | External system | `sys`, `platform`, `math` | Provides modules | Not applicable |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Learner | Lab 02 to Lab 05 Scripts | Types values and reads output | Console (stdin and stdout) |
| Python 3 interpreter | Lab 02 to Lab 05 Scripts | Runs each script | Python 3 process |
| Lab 02 Scripts | Python standard library | Imports `sys` and `platform` | `import` |
| Lab 03 Scripts | Python standard library | Imports `math` | `import` |

No container has a database or a server. Lab 04 uses no import. Lab 05 uses no import, so its data lives in each file.

**Evidence:** `Mid_Term/Lab_02/problem1_check_python_installation.py`, `Mid_Term/Lab_03/problem2_distance_between_two_points.py`, `Mid_Term/Lab_04/problem1_for_loop_over_sequence.py`, `Mid_Term/Lab_05/problem1_campus_resource_tracker.py`, `Mid_Term/Lab_05/problem2_student_marks_investigator.py`
