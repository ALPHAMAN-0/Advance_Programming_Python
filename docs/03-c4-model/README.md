# C4 Model

The C4 model shows the architecture as maps at different zoom levels, like a map app: a whole-system view first, then each part in more detail. The diagrams here are the single source. arc42 links to them instead of copying them.

| Level | Page | Shows | Audience |
|-------|------|-------|----------|
| 1 | [01-system-context.md](01-system-context.md) | The system as one box, its user and the systems it talks to | Everyone |
| 2 | [02-container.md](02-container.md) | The four lab containers and the external systems they use | Technical readers |
| 3 | [03-component.md](03-component.md) | The functions inside the Lab 05 container | Developers |
| 4 | [04-code.md](04-code.md) | Code-level model | Not applicable here |
| + | [05-deployment.md](05-deployment.md) | Where the scripts run | Developers |

## Legend

```mermaid
flowchart LR
    p(["<b>Person</b>"])
    s["<b>Software system</b><br/>this one"]
    c["<b>Container</b>"]
    k["<b>Component</b>"]
    x["<b>External system</b>"]
    d[("<b>Data store</b>")]
    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class p c4person
    class s c4system
    class c,d c4container
    class k c4component
    class x c4external
```

## Notation rules

1. Every element shows its name, its type in brackets, its technology (for containers and components) and a one-line responsibility.
2. Every arrow points one way and has a label: a verb phrase and the protocol or channel.
3. Every diagram has a heading that gives its level and scope.
4. A diagram has at most about 15 to 20 elements. Split by area if it grows.
5. The same names are used everywhere: in C4, arc42, the ADRs and the RTM.
6. Only what exists. Every element and arrow is backed by code. The Python interpreter and the standard library are external systems because the scripts call the standard library directly.

## Names used on every page

| Name | Level | Type |
|------|-------|------|
| Learner | 1 | Person |
| Lab Exercise Scripts | 1 | Software system |
| Python 3 interpreter | 1 | External system |
| Python standard library | 1 | External system |
| Lab 02 Scripts, Lab 03 Scripts, Lab 04 Scripts, Lab 05 Scripts | 2 | Containers |
| Demo Driver, Sample Records, Resource Display, Resource Search, Mark Check, Average Calculation, Performance Classification, Report Display | 3 | Components of Lab 05 Scripts |

Evidence: `Mid_Term/Lab_02/`, `Mid_Term/Lab_03/`, `Mid_Term/Lab_04/`, `Mid_Term/Lab_05/`, `README.md`
