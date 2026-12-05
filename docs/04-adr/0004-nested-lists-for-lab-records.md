---
status: accepted
date: 2026-10-24
decision-makers: project maintainers
---

# Store lab records as nested lists

## Context and Problem Statement

The Lab 05 manual says each resource has an ID, a name, a category and an available quantity. Each student record has an ID, a name and marks from three assessments. The manual allows "a list" or "a list of dictionaries if dictionaries have already been covered". The sample data in both Lab 05 scripts is a list of lists, and the functions read fields by position, for example `resource[3]` for the quantity. How should a record be represented?

## Decision Drivers

* The code must match the manual's sample data
* Only topics covered before Lab 05 may be used (lists, indexing, loops) (inferred)

## Considered Options

* Each record is a list with fixed positions
* A list of dictionaries
* Classes with attributes

## Decision Outcome

Chosen option: "Each record is a list with fixed positions", because it matches the manual's sample data and uses only lists, indexing and loops, which the Lab 05 topics cover.

For a resource, index 0 is the ID, 1 the name, 2 the category and 3 the quantity. For a student, index 0 is the ID, 1 the name and 2 the list of marks.

### Consequences

* Good, because the code matches the manual's sample data.
* Good, because the structure is simple for beginners to read.
* Bad, because positional indexes such as `resource[3]` are hard to read.
* Bad, because changing the field order breaks every function that reads the record.
* Bad, because a wrong index gives wrong output and no error.

### Confirmation

The functions in `Mid_Term/Lab_05/problem1_campus_resource_tracker.py` and `Mid_Term/Lab_05/problem2_student_marks_investigator.py` read `resource[0]` to `resource[3]` and `student[0]` to `student[2]`. A new record type should follow the same pattern, or a new ADR should replace this one.

## Pros and Cons of the Options

### A list of dictionaries

* Good, because fields have names, for example `resource["quantity"]`.
* Bad, because the manual allows it only when dictionaries are already covered, and the Lab 05 topics list lists, indexing and loops (inferred).

### Classes with attributes

* Good, because fields are named and methods can sit with the data.
* Bad, because classes are not among the Lab 05 topics (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `Mid_Term/Lab_05/problem1_campus_resource_tracker.py`, `Mid_Term/Lab_05/problem2_student_marks_investigator.py`, first added in git commit `983169d` (2026-10-24); the lab manual, Lab 05 sample data. The original reasoning was not recorded; points marked (inferred) are reconstructed.
