# 4. Solution Strategy

The key choices are below. Each one links to its ADR.

| Topic | Choice | Why (inferred unless the repo says so) | Decision record |
|-------|--------|-----------------------------------------|-----------------|
| Language and runtime | Python 3, standard library only | One-step setup, no dependency to manage | [ADR-0002](../adr/0002-use-python-standard-library-only.md) |
| Repo layout | One script per problem, in one folder per lab | Each problem is easy to find and run alone | [ADR-0003](../adr/0003-one-script-per-lab-problem.md) |
| Record format | Lists with fixed positions | Matches the manual's sample data | [ADR-0004](../adr/0004-nested-lists-for-lab-records.md) |
| User interface | Console `input()` and `print()` | Runs in any terminal or Colab cell | [ADR-0005](../adr/0005-console-input-and-output-only.md) |
| Decision records | Short ADRs in `docs/adr/` | Keeps reasons next to the code | [ADR-0001](../adr/0001-record-architecture-decisions.md) |
| Verification | Read the output by hand. No automated tests. | (inferred) Suits a small set of lab exercises | [ADR-0002](../adr/0002-use-python-standard-library-only.md), consequences |

## Structure in one sentence

Each lab problem is a standalone script. It reads input, works on sample data written in the file, and prints the result.

Previous: [3. Context and scope](03-context-and-scope.md). Next: [5. Building block view](05-building-block-view.md).
