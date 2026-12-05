# 6. Runtime View

This section follows three scenarios that show how the main scripts run. They were read from the code. None was run during this documentation pass.

## Scenario 1: grade a mark (Lab 03, Problem 5)

The learner gives a mark, and the script picks a grade from an if-elif chain. Marks outside 0 to 100 are rejected.

File: `Mid_Term/Lab_03/problem5_marks_to_grade.py`

```mermaid
sequenceDiagram
    actor Learner
    participant Lab3 as Lab 03 Scripts
    Learner->>Lab3: starts the script
    Lab3->>Learner: asks for marks
    Learner->>Lab3: types a number
    Lab3->>Lab3: converts text to float
    alt marks below 0 or above 100
        Lab3->>Learner: prints Invalid marks
    else marks from 0 to 100
        Lab3->>Learner: prints the grade from the if-elif chain
    end
```

## Scenario 2: search resources by category (Lab 05, Problem 1)

The demo driver asks for the Electronics category. The search compares each category in lower case and shows the matches.

File: `Mid_Term/Lab_05/problem1_campus_resource_tracker.py`

```mermaid
sequenceDiagram
    participant Driver as Demo Driver
    participant Search as Resource Search
    participant Disp as Resource Display
    Driver->>Search: resources and the category Electronics
    loop each resource
        Search->>Search: compare category in lower case
        opt category matches
            Search->>Disp: resource record
            Disp-->>Driver: prints one line
        end
    end
    opt nothing matched
        Search-->>Driver: prints No resources found in category
    end
```

## Scenario 3: student marks report (Lab 05, Problem 2)

For each student, the report checks the marks first. Only valid records get an average and a performance label.

File: `Mid_Term/Lab_05/problem2_student_marks_investigator.py`

```mermaid
sequenceDiagram
    participant Driver as Demo Driver
    participant Report as Report Display
    participant Check as Mark Check
    participant Avg as Average Calculation
    participant Cls as Performance Classification
    Driver->>Report: list of student records
    loop each student
        Report->>Check: marks list
        alt status is not OK
            Report-->>Driver: prints Error line
        else status is OK
            Report->>Avg: marks list
            Avg-->>Report: average
            Report->>Cls: average
            Cls-->>Report: performance label
            Report-->>Driver: prints ID, name, average and performance
        end
    end
```

Notable points:

- The report checks marks before it averages them. This is why `calculate_average` never sees an empty list in the script (see [R-05](11-risks-and-technical-debt.md)).
- Bad input in Scenario 1 stops the script with a `ValueError` traceback, because the `float()` call has no `try` block (see [R-02](11-risks-and-technical-debt.md)).

Previous: [5. Building block view](05-building-block-view.md). Next: [7. Deployment view](07-deployment-view.md).

**Evidence:** `Mid_Term/Lab_03/problem5_marks_to_grade.py`, `Mid_Term/Lab_05/problem1_campus_resource_tracker.py`, `Mid_Term/Lab_05/problem2_student_marks_investigator.py`
