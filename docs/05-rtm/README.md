# Requirements Traceability Matrix

The requirements below come from the root `README.md` and `ARCHITECTURE.md` (what the repository is for and how it is organised), and from behaviour the code clearly implements. They were traced on 2026-12-06 against commit `4264c1e`. Nothing in the repository states them as formal requirements, and no issue list exists. Requirement IDs are never renumbered or reused.

**Status legend:** `Implemented` (code exists and does what the requirement says) · `Partial` (some of it exists) · `Not implemented` (stated but missing in code) · `Unverified` (code exists, but reading it cannot tell whether it works) · `Removed` (dropped, kept for history).

## Functional requirements

| ID | Requirement | Source | Design | Implementation | Verification | Status |
|----|-------------|--------|--------|----------------|--------------|--------|
| FR-01 | Study material for each subject is kept in one top-level folder. | `README.md` | [§5](../02-arc42/05-building-block-view.md), [ADR-0002](../04-adr/0002-organise-repository-by-course-folder.md) | `AIUB_COURSE/`, `AutoCAD/`, `C#/`, `DS Lab/`, `Lab Task/`, `Math/`, `OOAD/`, `OS/`, `SRE/` | None (no automated test) | Implemented |
| FR-02 | Each subject has a short root note that links to its folder. | Inferred from code | [§5](../02-arc42/05-building-block-view.md), [ADR-0005](../04-adr/0005-obsidian-style-root-notes.md) | `AIUB_COURSE.md`, `AutoCAD.md`, `CSharp.md`, `DS_Lab.md`, `Lab_Task.md`, `Math.md`, `OOAD.md`, `SRE.md` | None (no automated test) | Partial |
| FR-03 | Insert values at the end of a singly linked list and display the list. | Inferred from code | [§5](../02-arc42/05-building-block-view.md), [ADR-0004](../04-adr/0004-hand-written-data-structures-in-cpp.md) | `DS Lab/DS Lab Task 1(Single List).cpp` | None (no automated test) | Implemented |
| FR-04 | Insert and delete at both ends of a doubly linked list, with forward and reverse display. | Inferred from code | [§5](../02-arc42/05-building-block-view.md), [§6](../02-arc42/06-runtime-view.md), [ADR-0004](../04-adr/0004-hand-written-data-structures-in-cpp.md) | `DS Lab/DS Lab Task 2(Dubbly List).cpp` | None (no automated test) | Implemented |
| FR-05 | Convert a doubly linked list into a singly linked list by clearing the backward links. | Inferred from code | [§5](../02-arc42/05-building-block-view.md), [ADR-0004](../04-adr/0004-hand-written-data-structures-in-cpp.md) | `DS Lab/DS Lab Task (Convert Dobbly to Single List).cpp` | None (no automated test) | Implemented |
| FR-06 | Insert and delete by position, move even numbers from a list to a stack, push, pop and sum the stack. | Inferred from code | [§5](../02-arc42/05-building-block-view.md), [ADR-0004](../04-adr/0004-hand-written-data-structures-in-cpp.md) | `DS Lab/DS Lab ExamFinal.cpp` | None (no automated test) | Implemented |
| FR-07 | Run a console ticket queue: issue a token per visa type, call the next applicant to a counter, show availability and a summary. Limit each visa type to 25 and all visas to 100 per day. | Inferred from code | [§6](../02-arc42/06-runtime-view.md), [§8](../02-arc42/08-crosscutting-concepts.md) | `DS Lab/TicketManagement.cpp` | None (no automated test) | Implemented |
| FR-08 | Keep a doubly linked list with delete by position, a circular queue for course registration, and a binary search tree with three traversals. | Inferred from code | [§5](../02-arc42/05-building-block-view.md), [ADR-0004](../04-adr/0004-hand-written-data-structures-in-cpp.md) | One C++ file in `DS Lab` (file name withheld: it holds personal data, see NFR-03) | None (no automated test) | Implemented |
| FR-09 | Provide Java classes `Account` and `Student` with getters, setters and a display method. | Inferred from code | [§5](../02-arc42/05-building-block-view.md) | `Lab Task/Lab Task 1/Account.java`, `Lab Task/Lab Task 1/Student.java` | None (no automated test) | Implemented |
| FR-10 | Provide a Java `Book` class that adds and sells copies, and refuses invalid amounts. | Inferred from code | [§5](../02-arc42/05-building-block-view.md), [§6](../02-arc42/06-runtime-view.md) | `Lab Task/Lab Task 2/Start.java` | None (no automated test) | Implemented |
| FR-11 | Provide `StoryBook` and `TextBook` classes, each with a static discount rate, a setter and a getter. | Inferred from code | [§5](../02-arc42/05-building-block-view.md) | `Lab Task/Lab Task 3/Start.java` | None (no automated test) | Partial |
| FR-12 | Keep an array of `Book` objects that can be updated and displayed in a loop. | Inferred from code | [§5](../02-arc42/05-building-block-view.md) | `Lab Task/Lab Task 4/Start.java` | None (no automated test) | Implemented |
| FR-13 | Keep each lab handout in its lab folder, next to the Java source files. | `ARCHITECTURE.md` | [§5](../02-arc42/05-building-block-view.md), [§2](../02-arc42/02-architecture-constraints.md) | `Lab Task/Lab Task 1/OOP1_CLM_LT_1.pdf`, `Lab Task/Lab Task 1/Account.java` | None (no automated test) | Implemented |
| FR-14 | Keep lecture, study and reference files for OOAD, SRE, C#, Math, OS and AutoCAD. | `README.md` | [§5](../02-arc42/05-building-block-view.md) | `OOAD/Class Diagram.pdf`, `SRE/SRE_Ch02_Requirements_TOC.md`, `C#/1.1 Module 1.pdf`, `Math/MATH 6/Mid Term/MAT3103_Ch4_Random_Variable_StudyGuide.pdf`, `OS/Mid/Notes/HW3.pdf`, `AutoCAD/1.dwg` | None (no automated test) | Implemented |
| FR-15 | Keep course-related reports and documents in `AIUB_COURSE/`. | `README.md` | [§5](../02-arc42/05-building-block-view.md), [§3](../02-arc42/03-context-and-scope.md) | `AIUB_COURSE/Offered_Course_Report.csv` | None (no automated test) | Implemented |

## Non-functional requirements

| ID | Requirement | Source | Design | Implementation | Verification | Status |
|----|-------------|--------|--------|----------------|--------------|--------|
| NFR-01 | Each code file has its own `main` and needs no other project file to compile and run. | Inferred from code | [§4](../02-arc42/04-solution-strategy.md), [ADR-0003](../04-adr/0003-no-build-system-standalone-source-files.md) | `DS Lab/TicketManagement.cpp`, `Lab Task/Lab Task 4/Start.java` | None (no automated test) | Unverified |
| NFR-02 | Code uses only the standard library. No third-party package is needed. | Inferred from code | [§2](../02-arc42/02-architecture-constraints.md), [§8](../02-arc42/08-crosscutting-concepts.md) | `DS Lab/TicketManagement.cpp`, `Lab Task/Lab Task 2/Start.java` | None (no automated test) | Implemented |
| NFR-03 | The code and file names contain no full names, student IDs or local user paths. | Inferred from code (privacy expectation, not stated in the repository) | [§10](../02-arc42/10-quality-requirements.md) (QS-03), [§11](../02-arc42/11-risks-and-technical-debt.md) (R-02, R-04) | `Lab Task/Lab Task 1/Account.java`, `Lab Task/Lab Task 2/Start.java`, `Lab Task/Lab Task 3/Start.java`, `Lab Task/Lab Task 4/Start.java`, `DS Lab/DS Lab ExamFinal.cpp` | None (no automated test) | Not implemented |

## Coverage summary

| Measure | Count |
|---------|-------|
| Requirements | 18 (15 FR, 3 NFR) |
| With an automated test | 0 |
| Implemented / Partial / Not implemented / Unverified / Removed | 14 / 2 / 1 / 1 / 0 |

## Gaps

- **No automated test:** all 18 requirements. No test file, test folder or test command exists.
- **Partial:** FR-02, because `OS/` has no root note. FR-11, because each class stores its `discountRate` but no method applies it to a price (the two classes keep separate fields; they do not share one).
- **Portability limit:** NFR-02 is met for third-party packages. Two C++ files use `bits/stdc++.h`, so they depend on a GCC-style compiler (see [§11](../02-arc42/11-risks-and-technical-debt.md) R-07).
- **Not implemented:** NFR-03. Personal identifiers appear in Java header comments and in one `DS Lab` file name, and a local user path appears in a comment of `DS Lab/DS Lab ExamFinal.cpp`.
- **Unverified:** NFR-01. No file was compiled for this review; each file has a `main`, which is what a static check can show.
- **Stated but not in code:** `Lab Task/Lab Task 5/OOP1_CLM_LT_5.pdf` is a handout with no Java file. The handout was not read for this matrix, so the expected work is unknown (see [§11](../02-arc42/11-risks-and-technical-debt.md) R-17).
- **Not requirements:** `Instruction.md` holds instructions for an automated agent, not a requirement, so it is not in this matrix (see [§11](../02-arc42/11-risks-and-technical-debt.md) R-05).
