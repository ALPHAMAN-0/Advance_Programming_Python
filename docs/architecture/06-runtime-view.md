# 6. Runtime View

Three scenarios show how the main scripts run. They were read from the code. None was run during this documentation pass.

## Scenario 1: grade a mark (Lab 03, Problem 5)

File: `Mid_Term/Lab_03/problem5_marks_to_grade.py`

```mermaid
sequenceDiagram
    actor Learner
    participant Script as Grade script
    Learner->>Script: starts the script
    Script->>Learner: asks for marks
    Learner->>Script: types a number
    Script->>Script: converts text to float
    alt marks below 0 or above 100
        Script->>Learner: prints Invalid marks
    else marks from 0 to 100
        Script->>Learner: prints the grade from the if-elif chain
    end
```

## Scenario 2: search resources by category (Lab 05, Problem 1)

File: `Mid_Term/Lab_05/problem1_campus_resource_tracker.py`

```mermaid
sequenceDiagram
    participant Main as Module level code
    participant Search as search_by_category
    participant Show as show_resource
    Main->>Search: resources and the category Electronics
    loop each resource
        Search->>Search: compare category in lower case
        opt category matches
            Search->>Show: resource record
            Show-->>Main: prints one line
        end
    end
    opt nothing matched
        Search-->>Main: prints No resources found in category
    end
```

## Scenario 3: student marks report (Lab 05, Problem 2)

File: `Mid_Term/Lab_05/problem2_student_marks_investigator.py`

```mermaid
sequenceDiagram
    participant Main as Module level code
    participant Report as display_report
    participant Check as check_marks
    participant Avg as calculate_average
    participant Cls as classify_performance
    Main->>Report: list of student records
    loop each student
        Report->>Check: marks list
        alt status is not OK
            Report-->>Main: prints Error line
        else status is OK
            Report->>Avg: marks list
            Avg-->>Report: average
            Report->>Cls: average
            Cls-->>Report: performance label
            Report-->>Main: prints ID, name, average and performance
        end
    end
```

Previous: [5. Building block view](05-building-block-view.md). Next: [7. Deployment view](07-deployment-view.md).
