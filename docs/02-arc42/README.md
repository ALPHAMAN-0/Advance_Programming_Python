# Architecture (arc42)

This folder holds the architecture of the Advance_Programming_Python repo in the 12-section arc42 template. The repo is a set of Python exercise solutions for CSC 4162 Programming in Python (Fall 2026-27). It has 15 scripts, one per lab problem from Lab 02 to Lab 05, in four lab folders. The scripts use only the Python standard library and the console. They have no database, no network use and no deployment. Lab 05 is the only lab that defines functions.

| § | Section | Summary for this project |
|---|---------|--------------------------|
| 1 | [Introduction and goals](01-introduction-and-goals.md) | What the scripts solve, and the three quality goals |
| 2 | [Architecture constraints](02-architecture-constraints.md) | Python 3 and the standard library only, console interface, one script per problem |
| 3 | [Context and scope](03-context-and-scope.md) | The learner, the console and the Python interpreter |
| 4 | [Solution strategy](04-solution-strategy.md) | The main choices and the ADR behind each one |
| 5 | [Building block view](05-building-block-view.md) | The four lab containers and the Lab 05 functions |
| 6 | [Runtime view](06-runtime-view.md) | Three scenarios: grade a mark, search resources, marks report |
| 7 | [Deployment view](07-deployment-view.md) | Runs on the learner's machine only |
| 8 | [Crosscutting concepts](08-crosscutting-concepts.md) | Input handling, errors, testing, sample data |
| 9 | [Architecture decisions](09-architecture-decisions.md) | The five ADRs |
| 10 | [Quality requirements](10-quality-requirements.md) | Quality scenarios and their status |
| 11 | [Risks and technical debt](11-risks-and-technical-debt.md) | No tests, traceback on bad input, and the removed injected code |
| 12 | [Glossary](12-glossary.md) | Terms used in the lab problems |

## Quick tour

Read §1, §3, §4 and §5 for a 10-minute overview. For the diagrams, see the [C4 model](../03-c4-model/README.md). For the requirements, see the [traceability matrix](../05-rtm/README.md).
