# 4. Solution Strategy

This section gives the main choices and the reasons for them. Each choice links to its ADR.

| Goal or problem | Approach | Why (inferred unless the repo says so) | Decision |
|-----------------|----------|----------------------------------------|----------|
| Language and runtime | Python 3, standard library only | One-step setup, no dependency to manage | [ADR-0002](../04-adr/0002-use-python-standard-library-only.md) |
| Repo layout | One script per problem, one folder per lab | Each problem is easy to find and run alone | [ADR-0003](../04-adr/0003-one-script-per-lab-problem.md) |
| Record format | Lists with fixed positions | Matches the manual's sample data | [ADR-0004](../04-adr/0004-nested-lists-for-lab-records.md) |
| User interface | Console `input()` and `print()` | Runs in any terminal | [ADR-0005](../04-adr/0005-console-input-and-output-only.md) |
| Decision records | MADR files in `docs/04-adr/` | Keeps the reasons next to the code | [ADR-0001](../04-adr/0001-use-markdown-architectural-decision-records.md) |
| Verification | Read the output by hand. No automated tests. | Suits a small set of lab exercises (inferred) | [ADR-0002](../04-adr/0002-use-python-standard-library-only.md), consequences |

## Structure in one sentence

Each lab problem is a standalone script. It reads input or uses sample data written in the file, and it prints the result. The Lab 05 scripts also group their logic into functions.

Quality goals from [§1](01-introduction-and-goals.md) are met as follows: portability comes from the standard library only (ADR-0002); functional suitability comes from one script per manual problem (ADR-0003); maintainability comes from simple constructs and the manual's naming (inferred).

Previous: [3. Context and scope](03-context-and-scope.md). Next: [5. Building block view](05-building-block-view.md).

**Evidence:** `docs/04-adr/`, `Mid_Term/`, `README.md`
