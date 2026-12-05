# Requirements Traceability Matrix

**Last updated:** 2026-12-05

## 1. Sources and legend

The repository has no requirements document and no issue list. The requirements below
come from two places:

- `README.md` and `ARCHITECTURE.md` in the repository root. These state the purpose and conventions.
- Inferred from code. These describe what the code does. They are not written in the repository.

Status legend:

| Status | Meaning |
|--------|---------|
| Implemented | The code or files exist and match the requirement, as read statically. |
| Partial | The code or files exist, but one part of the requirement is missing. |
| Not implemented | The requirement is described or expected, but the code or files do not exist or do not meet it. |
| Unverified | The requirement cannot be checked by reading the code. For example, it needs a compiler run. |

## 2. Main table

| ID | Requirement | Source | Design (arc42 / ADR) | Implementation | Verification | Status |
|----|-------------|--------|----------------------|----------------|--------------|--------|
| FR-01 | Keep study material for each subject in one top-level folder. | `README.md` | [§5](../architecture/05-building-block-view.md), [ADR-0002](../adr/0002-organise-repository-by-course-folder.md) | `AIUB_COURSE`, `AutoCAD`, `C#`, `DS Lab`, `Lab Task`, `Math`, `OOAD`, `OS`, `SRE` | None (no automated test) | Implemented |
| FR-02 | Keep a short root note for each subject. | Inferred from code | [§5](../architecture/05-building-block-view.md), [ADR-0005](../adr/0005-obsidian-style-root-notes.md) | `AIUB_COURSE.md`, `AutoCAD.md`, `CSharp.md`, `DS_Lab.md`, `Lab_Task.md`, `Math.md`, `OOAD.md`, `SRE.md` | None (no automated test) | Partial |
| FR-03 | Insert values at the end of a singly linked list and display the list. | Inferred from code | [§5](../architecture/05-building-block-view.md), [ADR-0004](../adr/0004-hand-written-data-structures-in-cpp.md) | `DS Lab/DS Lab Task 1(Single List).cpp` | None (no automated test) | Implemented |
| FR-04 | Insert and delete at both ends of a doubly linked list, with forward and reverse display. | Inferred from code | [§5](../architecture/05-building-block-view.md), [ADR-0004](../adr/0004-hand-written-data-structures-in-cpp.md) | `DS Lab/DS Lab Task 2(Dubbly List).cpp` | None (no automated test) | Implemented |
| FR-05 | Convert a doubly linked list into a singly linked list by removing the backward links. | Inferred from code | [§5](../architecture/05-building-block-view.md), [ADR-0004](../adr/0004-hand-written-data-structures-in-cpp.md) | `DS Lab/DS Lab Task (Convert Dobbly to Single List).cpp` | None (no automated test) | Implemented |
| FR-06 | Insert and delete by position, move even numbers from a list to a stack, push, pop and sum the stack. | Inferred from code | [§5](../architecture/05-building-block-view.md), [ADR-0004](../adr/0004-hand-written-data-structures-in-cpp.md) | `DS Lab/DS Lab ExamFinal.cpp` | None (no automated test) | Implemented |
| FR-07 | Run a console ticket queue: issue a token per visa type, call the next applicant to a counter, show availability and a summary. Limit each visa type to 25 and all visas to 100 per day. | Inferred from code | [§6](../architecture/06-runtime-view.md), [§8](../architecture/08-crosscutting-concepts.md) | `DS Lab/TicketManagement.cpp` | None (no automated test) | Implemented |
| FR-08 | Keep a doubly linked list with delete by position, a circular queue for course registration, and a binary search tree with three traversals. | Inferred from code | [§5](../architecture/05-building-block-view.md), [ADR-0004](../adr/0004-hand-written-data-structures-in-cpp.md) | One `DS Lab` file. Path omitted to keep personal data out of the docs (see [§11](../architecture/11-risks-and-technical-debt.md), R-02). | None (no automated test) | Implemented |
| FR-09 | Provide Java classes `Account` and `Student` with getters, setters and a display method. | Inferred from code | [§5](../architecture/05-building-block-view.md) | `Lab Task/Lab Task 1/Account.java`, `Lab Task/Lab Task 1/Student.java` | None (no automated test) | Implemented |
| FR-10 | Provide a Java `Book` class that adds and sells copies, and refuses invalid amounts. | Inferred from code | [§5](../architecture/05-building-block-view.md), [§6](../architecture/06-runtime-view.md) | `Lab Task/Lab Task 2/Start.java` | None (no automated test) | Implemented |
| FR-11 | Provide `StoryBook` and `TextBook` classes that share a static discount rate, with a setter and a getter for it. | Inferred from code | [§5](../architecture/05-building-block-view.md) | `Lab Task/Lab Task 3/Start.java` | None (no automated test) | Partial |
| FR-12 | Keep an array of `Book` objects that can be updated and displayed in a loop. | Inferred from code | [§5](../architecture/05-building-block-view.md) | `Lab Task/Lab Task 4/Start.java` | None (no automated test) | Implemented |
| FR-13 | Keep each lab handout next to its Java source files. | `ARCHITECTURE.md` | [§5](../architecture/05-building-block-view.md), [§2](../architecture/02-architecture-constraints.md) | `Lab Task/Lab Task 1/OOP1_CLM_LT_1.pdf`, `Lab Task/Lab Task 1/Account.java` | None (no automated test) | Implemented |
| FR-14 | Keep lecture, study and reference files for OOAD, SRE, C#, Math, OS and AutoCAD. | `README.md` | [§5](../architecture/05-building-block-view.md) | `OOAD/Class Diagram.pdf`, `SRE/SRE_Ch02_Requirements_TOC.md`, `C#/1.1 Module 1.pdf`, `Math/MATH 6/Mid Term/MAT3103_Ch4_Random_Variable_StudyGuide.pdf`, `OS/Mid/Notes/HW3.pdf`, `AutoCAD/1.dwg` | None (no automated test) | Implemented |
| NFR-01 | Each code file has its own `main` and needs no other project file to compile and run. | Inferred from code | [§4](../architecture/04-solution-strategy.md), [ADR-0003](../adr/0003-no-build-system-standalone-source-files.md) | `DS Lab/TicketManagement.cpp`, `Lab Task/Lab Task 4/Start.java` | None (no automated test) | Unverified |
| NFR-02 | Code uses only the standard library. No third-party package is needed. | Inferred from code | [§2](../architecture/02-architecture-constraints.md), [§8](../architecture/08-crosscutting-concepts.md) | `DS Lab/TicketManagement.cpp`, `Lab Task/Lab Task 2/Start.java` | None (no automated test) | Implemented |
| NFR-03 | The code and file names contain no full names, student IDs or local user paths. | Inferred from code (privacy expectation, not stated in the repository) | [§10](../architecture/10-quality-requirements.md) (QS-03), [§11](../architecture/11-risks-and-technical-debt.md) (R-02, R-04) | `Lab Task/Lab Task 1/Account.java`, `Lab Task/Lab Task 1/Student.java`, `Lab Task/Lab Task 2/Start.java`, `Lab Task/Lab Task 3/Start.java`, `Lab Task/Lab Task 4/Start.java`, `DS Lab/DS Lab ExamFinal.cpp` | None (no automated test) | Not implemented |

## 3. Coverage summary

- Requirements in total: 17 (14 functional, FR-01 to FR-14; 3 non-functional, NFR-01 to NFR-03).
- With automated tests: 0 of 17. The repository has no test files.
- Implemented: 13. Partial: 2 (FR-02, FR-11). Not implemented: 1 (NFR-03). Unverified: 1 (NFR-01).
- Functional requirements that are not fully implemented: 2 of 14.

## 4. Gaps

**Requirements without automated tests:** all 17. No test file, test folder or test command exists.

**Partial or missing:**

- FR-02: no root note for the `OS` folder.
- FR-11: the `discountRate` field is set and read through its accessors, but no method applies it to a price.
- NFR-02: some C++ files include bits/stdc++.h, which works with GCC-style compilers only (see [§11](../architecture/11-risks-and-technical-debt.md), R-07). The requirement is met for third-party packages, not for portability.
- NFR-03: personal identifiers appear in the Java header comments and in one `DS Lab` file name. A local user path appears in comments in `DS Lab/DS Lab ExamFinal.cpp`.
- NFR-01: no file was compiled for this review. Each file has a `main`, which is what the static check can show.

**Documented or expected features that the code does not show:**

- `Lab Task/Lab Task 5` has a handout (`Lab Task/Lab Task 5/OOP1_CLM_LT_5.pdf`) and no Java file. The handout was not read for this matrix, so the expected work is unknown.
- The `Instruction.md` file at the root holds instructions for an automated agent, not a requirement. It is not in this matrix. See [§11](../architecture/11-risks-and-technical-debt.md), R-05.
