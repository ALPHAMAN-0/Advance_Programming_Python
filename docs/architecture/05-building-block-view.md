# 5. Building Block View

## Level 1: the repo

```mermaid
flowchart TB
    Repo["Advance_Programming_Python repo"]
    Repo --> L2["Lab 02 install check and first programs"]
    Repo --> L3["Lab 03 variables and branching"]
    Repo --> L4["Lab 04 loops"]
    Repo --> L5["Lab 05 functions and lists"]
    Repo --> Manual["LAB PDF lab manual"]
    Repo --> Readme["README.md overview"]
```

| Block | Responsibility | Source path |
|-------|----------------|-------------|
| Lab 02 install check | Print the Python version, location and OS | `Mid_Term/Lab_02/problem1_check_python_installation.py` |
| Lab 02 greeting | Print a fixed greeting | `Mid_Term/Lab_02/problem2_first_program_hello_world.py` |
| Lab 02 input and output | Print sample variables, read two numbers, print their sum | `Mid_Term/Lab_02/problem3_basic_input_output.py` |
| Lab 03 swap | Swap two input values | `Mid_Term/Lab_03/problem1_swap_two_variables.py` |
| Lab 03 distance | Distance between two points from input | `Mid_Term/Lab_03/problem2_distance_between_two_points.py` |
| Lab 03 even or odd | Check if a number is even | `Mid_Term/Lab_03/problem3_even_or_odd.py` |
| Lab 03 vowel | Check if a character is a vowel | `Mid_Term/Lab_03/problem4_vowel_or_not.py` |
| Lab 03 grade | Map marks from 0 to 100 to a letter grade | `Mid_Term/Lab_03/problem5_marks_to_grade.py` |
| Lab 04 for loops | Loop over a list, a string, `enumerate` and `range` | `Mid_Term/Lab_04/problem1_for_loop_over_sequence.py` |
| Lab 04 countdown | Count down from a number to zero with `while` | `Mid_Term/Lab_04/problem2_countdown_while_loop.py` |
| Lab 04 exponentiation | Raise a base to a power with a loop | `Mid_Term/Lab_04/problem3_exponentiation_of_number.py` |
| Lab 04 primes | Sum the primes below 1000 | `Mid_Term/Lab_04/problem4_sum_of_primes_below_1000.py` |
| Lab 04 Fibonacci | Print Fibonacci numbers below N | `Mid_Term/Lab_04/problem5_fibonacci_below_n.py` |
| Lab 05 resource tracker | Display, search and filter resource records | `Mid_Term/Lab_05/problem1_campus_resource_tracker.py` |
| Lab 05 marks investigator | Average, classify and report student marks | `Mid_Term/Lab_05/problem2_student_marks_investigator.py` |
| Lab manual | Source of the problem text and sample data | `LAB PDF/Python_Lab_Manual_Fall_2026_27 .pdf` |
| Root README | Short overview and one diagram | `README.md` |

## Level 2: Lab 05

Level 2 is given only for Lab 05. It is the only folder where scripts define functions. Lab 02 to Lab 04 are flat scripts.

### Lab 05 resource tracker

```mermaid
flowchart TB
    Main1["Module level code and demo output"] --> DispAll["display_resources"]
    Main1 --> Search["search_by_category"]
    Main1 --> Unav["find_unavailable"]
    Main1 --> FindId["find_by_id"]
    DispAll --> Show["show_resource"]
    Search --> Show
```

| Function | Responsibility |
|----------|----------------|
| `show_resource` | Print one resource. Shows "Invalid" for a negative quantity. |
| `display_resources` | Print all resources, or "No resources found" for an empty list. |
| `search_by_category` | Print resources whose category matches, ignoring case. |
| `find_unavailable` | Return the resources whose quantity is 0. |
| `find_by_id` | Return the resource with the given ID, or `None`. |

### Lab 05 marks investigator

```mermaid
flowchart TB
    Main2["Module level code and demo output"] --> Report["display_report"]
    Report --> Check["check_marks"]
    Report --> Avg["calculate_average"]
    Report --> Cls["classify_performance"]
```

| Function | Responsibility |
|----------|----------------|
| `check_marks` | Return "OK", "No marks found" or "Invalid mark" with the value. |
| `calculate_average` | Return the mean of a student's marks. |
| `classify_performance` | Return Excellent, Good, Satisfactory or Needs Improvement. |
| `display_report` | Print one line per student, or the error line. |

Previous: [4. Solution strategy](04-solution-strategy.md). Next: [6. Runtime view](06-runtime-view.md).
