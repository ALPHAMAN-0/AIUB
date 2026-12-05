# 4. Solution strategy

This section shows the main choices, how each quality goal is met and where each choice is recorded.

| Goal or problem | Approach | Decision |
|-----------------|----------|----------|
| Find the material for each course | One top-level folder per subject, with a root note that links to it | [ADR-0002](../04-adr/0002-organise-repository-by-course-folder.md), [ADR-0005](../04-adr/0005-obsidian-style-root-notes.md) |
| Run each exercise without setup | One source file per exercise, compiled by hand, no build tool | [ADR-0003](../04-adr/0003-no-build-system-standalone-source-files.md) |
| Teach data structures | Hand-written nodes and pointer code in C++, fixed-size arrays for stacks and queues | [ADR-0004](../04-adr/0004-hand-written-data-structures-in-cpp.md) |
| Keep all material in one clone | Original binary course files committed to git | [ADR-0006](../04-adr/0006-commit-course-files-to-git.md) |
| Record why choices were made | Numbered MADR decision records in `docs/04-adr/` | [ADR-0001](../04-adr/0001-use-markdown-architectural-decision-records.md) |

## How the quality goals are met

- **Portability (goal 1):** each program has its own `main` and no other project file, so one file compiles alone. The Java code uses only the standard library. Two C++ files depend on a GCC-style header, which limits portability (see [§11](11-risks-and-technical-debt.md) R-07). The goal is met for Java and for most C++ files.
- **Security and privacy (goal 2):** the goal is not yet met. Some Java comments and one C++ file name hold a student's name and identifier, and one comment holds a local user path (see [§11](11-risks-and-technical-debt.md) R-02, R-04).
- **Usability and findability (goal 3):** one folder per subject and one root note per subject. The `OS/` folder has no root note (FR-02 is Partial).

## Top-level decomposition

The repository is a collection of folders with no runtime links between them. The programs do not call each other, and the notes only name folders in plain text. The shape is shown in [arc42 §5](05-building-block-view.md) and in the [C4 container view](../03-c4-model/02-container.md).

**Evidence:** `README.md`, `ARCHITECTURE.md`, `DS Lab/`, `Lab Task/`, `docs/04-adr/`
