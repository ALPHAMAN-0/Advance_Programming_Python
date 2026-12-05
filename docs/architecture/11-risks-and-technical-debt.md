# 11. Risks and Technical Debt

| ID | Risk or debt | Evidence in the repo | Suggested mitigation |
|----|--------------|----------------------|----------------------|
| R-01 | No automated tests. A change can break an exercise and nothing reports it. | No test files and no test configuration in the repo. | Add a small test file using the unittest module from the standard library (keeps [ADR-0002](../adr/0002-use-python-standard-library-only.md)). Start with the Lab 05 functions. |
| R-02 | Bad input stops the scripts with a traceback. | `int()` and `float()` are called on raw input in Lab 02 to Lab 04, and in Lab 03 Problems 2 and 5. | Wrap the conversion in `try` and `except ValueError`, then ask again. |
| R-03 | Exponentiation is wrong for negative powers. | `Mid_Term/Lab_04/problem3_exponentiation_of_number.py` loops `range(power)`. A negative power runs zero times and prints 1. | Reject negative powers with a message, or handle them on purpose. |
| R-04 | Positional indexes are easy to get wrong. | `resource[3]` and `student[2]` in the Lab 05 scripts ([ADR-0004](../adr/0004-nested-lists-for-lab-records.md)). | Name the index positions as constants. Use dictionaries once they are covered in the course. |
| R-05 | `calculate_average` divides by zero if called with an empty list. | The function divides the sum of marks by the number of marks, in `Mid_Term/Lab_05/problem2_student_marks_investigator.py`. The script is safe only because `display_report` checks for empty lists first. | Check for an empty list inside `calculate_average`. |
| R-06 | The README describes files the repo does not contain. | The README diagram names "Python study notes" and "Code examples". The repo holds only the scripts and the manual. | Update the diagram, or add the notes. |
| R-07 | Grade bands are not checked against the university's rules. | The manual says "grading criteria of our university". The bands are only in `Mid_Term/Lab_03/problem5_marks_to_grade.py`. | Confirm the bands with course staff and cite the source in the docs. |
| R-08 | `.gitignore` ignores only the node_modules pattern. | The `.gitignore` file has one line. | Add the usual Python and IDE patterns, such as the virtual environment folder (venv) and the IDE settings folder (idea). The manual names PyCharm and Spyder as options. |
| R-09 | The scripts have no comments or docstrings. | None of the 15 scripts has one. | Add a one-line docstring to each function. |
| R-10 | Lab 02 Problem 1 asks for installation steps, but the repo holds none. | The script prints the version, location and OS only. | Add a short written note of the install steps, or state that the script is the demonstration. |

Previous: [10. Quality requirements](10-quality-requirements.md). Next: [12. Glossary](12-glossary.md).
