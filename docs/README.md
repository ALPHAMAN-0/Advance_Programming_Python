# Advance_Programming_Python: documentation

Python solutions for the lab problems of CSC 4162 Programming in Python (Fall 2026-27). The scripts use only the Python standard library and the console. The root [README](../README.md) gives the overview.

## The five pillars

| # | Pillar | What it answers | Start here |
|---|--------|-----------------|------------|
| 1 | Docs as Code | How these docs are written, reviewed and kept current | [01-docs-as-code](01-docs-as-code/README.md) |
| 2 | arc42 | The whole architecture, in 12 standard sections | [02-arc42](02-arc42/README.md) |
| 3 | C4 model | Architecture diagrams: context, containers, components, deployment | [03-c4-model](03-c4-model/README.md) |
| 4 | ADR (MADR) | Why each significant technical decision was made | [04-adr](04-adr/README.md) |
| 5 | RTM | Requirement, design, code and test, and the gaps | [05-rtm](05-rtm/README.md) |

## Where to start

| You are... | Read |
|------------|------|
| New to the repo | [arc42 §1 Introduction](02-arc42/01-introduction-and-goals.md), then [C4 Level 1](03-c4-model/01-system-context.md) and [Level 2](03-c4-model/02-container.md) |
| About to change a script | [Docs as Code guide](01-docs-as-code/README.md) and [ADR index](04-adr/README.md) |
| Checking the requirements | [Traceability matrix](05-rtm/README.md) |
| Running a script | [arc42 §7 Deployment view](02-arc42/07-deployment-view.md) |

## Other documentation

Project files outside `docs/`, not written by this documentation set:

- [Root README](../README.md): the repo overview, with a short diagram.
- `LAB PDF/Python_Lab_Manual_Fall_2026_27 .pdf`: the course lab manual, the source of every problem in this repo.

## Status

| Generated | Commit | Scope |
|-----------|--------|-------|
| 2026-12-06 | `fc1db56` | Whole repository. Migrated from the 2026-12-05 layout to the five pillars. |
| 2026-12-05 | `fc1db56` | Whole repository. arc42 in `docs/architecture/`, ADRs in `docs/adr/`, RTM in `docs/requirements/`. |
