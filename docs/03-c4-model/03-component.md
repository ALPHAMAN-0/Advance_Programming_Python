# C4 Level 3: Component, inside Lab 05 Scripts

This diagram zooms into the Lab 05 Scripts container. It is the only lab with functions. Lab 02, Lab 03 and Lab 04 are flat scripts that run top to bottom, so they have no component diagram. The resource tracker and the marks investigator are separate files. Each has its own functions and the same demo driver pattern, and they are drawn together here.

```mermaid
flowchart TB
    learner(["<b>Learner</b><br/>[Person]<br/>Reads the printed output"])
    subgraph lab5 ["Lab 05 Scripts [Container: Python 3]"]
        driver["<b>Demo Driver</b><br/>[Component: module-level code]<br/>Calls the functions and prints the headings"]
        recs[("<b>Sample Records</b><br/>[Data: module-level lists]<br/>Resource and student records as literals")]
        disp["<b>Resource Display</b><br/>[Component: functions]<br/>show_resource, display_resources"]
        search["<b>Resource Search</b><br/>[Component: functions]<br/>search_by_category, find_unavailable, find_by_id"]
        check["<b>Mark Check</b><br/>[Component: function]<br/>check_marks"]
        avg["<b>Average Calculation</b><br/>[Component: function]<br/>calculate_average"]
        cls["<b>Performance Classification</b><br/>[Component: function]<br/>classify_performance"]
        report["<b>Report Display</b><br/>[Component: function]<br/>display_report"]
    end

    learner -->|"Reads output from<br/>[Console]"| driver
    recs -->|"Supplies records to<br/>[Python call]"| driver
    driver -->|"Asks for resource output using<br/>[Python call]"| disp
    driver -->|"Asks for searches using<br/>[Python call]"| search
    driver -->|"Asks for the marks report using<br/>[Python call]"| report
    search -->|"Shows matching resources using<br/>[Python call]"| disp
    report -->|"Validates each record using<br/>[Python call]"| check
    report -->|"Computes the mean using<br/>[Python call]"| avg
    report -->|"Labels the average using<br/>[Python call]"| cls

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    class learner c4person
    class recs c4container
    class driver,disp,search,check,avg,cls,report c4component
    style lab5 fill:none,stroke:#444444,stroke-dasharray:5 5
```

## Elements

| Element | Type | Technology | Responsibility | Source path |
|---------|------|------------|----------------|-------------|
| Demo Driver | Component | Module-level code | Prints the headings and calls each function with sample or test data | `Mid_Term/Lab_05/problem1_campus_resource_tracker.py`, `Mid_Term/Lab_05/problem2_student_marks_investigator.py` |
| Sample Records | Data | Python lists | Holds the resource and student records as literals | Same two files |
| Resource Display | Component | Python functions | `show_resource` prints one resource, and `display_resources` prints all of them or "No resources found" | `Mid_Term/Lab_05/problem1_campus_resource_tracker.py` |
| Resource Search | Component | Python functions | `search_by_category` matches category ignoring case, `find_unavailable` returns quantity 0, `find_by_id` returns the record or `None` | `Mid_Term/Lab_05/problem1_campus_resource_tracker.py` |
| Mark Check | Component | Python function | `check_marks` returns "OK", "No marks found" or "Invalid mark" with the value | `Mid_Term/Lab_05/problem2_student_marks_investigator.py` |
| Average Calculation | Component | Python function | `calculate_average` returns the mean of a list of marks | `Mid_Term/Lab_05/problem2_student_marks_investigator.py` |
| Performance Classification | Component | Python function | `classify_performance` returns Excellent, Good, Satisfactory or Needs Improvement | `Mid_Term/Lab_05/problem2_student_marks_investigator.py` |
| Report Display | Component | Python function | `display_report` checks each record and prints one line per student, or the error line | `Mid_Term/Lab_05/problem2_student_marks_investigator.py` |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Sample Records | Demo Driver | Supplies the records | Python call |
| Demo Driver | Resource Display | Prints all resources and the unavailable ones | Python call |
| Demo Driver | Resource Search | Searches by category, finds unavailable records and finds by ID | Python call |
| Resource Search | Resource Display | Shows the matching resources | Python call |
| Demo Driver | Report Display | Prints the marks report | Python call |
| Report Display | Mark Check | Validates each student's marks | Python call |
| Report Display | Average Calculation | Computes the average of valid marks | Python call |
| Report Display | Performance Classification | Labels the average | Python call |
| Learner | Demo Driver | Reads the printed output | Console |

`find_by_id` is called only by the Test 1 case (unknown ID 999) in the demo driver. It is the function that the manual's unknown-ID test exercises.

**Evidence:** `Mid_Term/Lab_05/problem1_campus_resource_tracker.py`, `Mid_Term/Lab_05/problem2_student_marks_investigator.py`
