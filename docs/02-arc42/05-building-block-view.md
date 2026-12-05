# 5. Building Block View

This section shows the building blocks of the repo, from the whole down to the Lab 05 functions.

## Level 1: the repo

The repo holds four lab containers. Each one is a folder of standalone scripts. The lab manual and the root README sit beside them. The whole-system view is [C4 Level 2: Container](../03-c4-model/02-container.md).

| Building block | Responsibility | Source path |
|----------------|----------------|-------------|
| Lab 02 Scripts | Print the Python version, location and OS; print a greeting; read input and print a sum | `Mid_Term/Lab_02/` |
| Lab 03 Scripts | Swap values, distance between two points, even or odd, vowel check, marks to grade | `Mid_Term/Lab_03/` |
| Lab 04 Scripts | Loop over a sequence, countdown, exponentiation, primes below 1000, Fibonacci below N | `Mid_Term/Lab_04/` |
| Lab 05 Scripts | Resource tracker and student marks report, both with functions | `Mid_Term/Lab_05/` |
| Lab manual | Source of the problem text and sample data | `LAB PDF/Python_Lab_Manual_Fall_2026_27 .pdf` |
| Root README | Short overview and one diagram | `README.md` |

## Level 2: inside Lab 05 Scripts

Lab 02, Lab 03 and Lab 04 are flat scripts with no functions, so their blocks are the files in the table above. Lab 05 has the functions. Its components are in [C4 Level 3: Component](../03-c4-model/03-component.md).

### Lab 05: resource tracker

| Function | Responsibility | Source path |
|----------|----------------|-------------|
| `show_resource` | Print one resource. Shows "Invalid" for a negative quantity. | `Mid_Term/Lab_05/problem1_campus_resource_tracker.py` |
| `display_resources` | Print all resources, or "No resources found" for an empty list. | Same file |
| `search_by_category` | Print resources whose category matches, ignoring case. | Same file |
| `find_unavailable` | Return the resources whose quantity is 0. | Same file |
| `find_by_id` | Return the resource with the given ID, or `None`. | Same file |

### Lab 05: marks investigator

| Function | Responsibility | Source path |
|----------|----------------|-------------|
| `check_marks` | Return "OK", "No marks found" or "Invalid mark" with the value. | `Mid_Term/Lab_05/problem2_student_marks_investigator.py` |
| `calculate_average` | Return the mean of a student's marks. | Same file |
| `classify_performance` | Return Excellent, Good, Satisfactory or Needs Improvement. | Same file |
| `display_report` | Print one line per student, or the error line. | Same file |

## Important interfaces

Not applicable: the scripts share no code and expose no interface other than the console. Each file runs on its own.

Previous: [4. Solution strategy](04-solution-strategy.md). Next: [6. Runtime view](06-runtime-view.md).

**Evidence:** `Mid_Term/Lab_02/`, `Mid_Term/Lab_03/`, `Mid_Term/Lab_04/`, `Mid_Term/Lab_05/problem1_campus_resource_tracker.py`, `Mid_Term/Lab_05/problem2_student_marks_investigator.py`
