# 5. Building block view

This section breaks the repository into its building blocks: the subject folders, and inside the two program folders, the individual exercises.

## Level 1: subject folders (whitebox of the repository)

The repository has one top-level folder per subject, plus the root files. The C4 view of this level is [Level 2: container](../03-c4-model/02-container.md).

| Building block | Responsibility | Source path | Files | Code |
|----------------|----------------|-------------|-------|------|
| Course reports | A CSV course report. | `AIUB_COURSE/` | 1 | None |
| AutoCAD | DWG drawings and an AutoCAD PDF. | `AutoCAD/` | 13 | None |
| C# | Module PDFs and a midterm note. | `C#/` | 6 | None |
| DS Lab | Data Structures lab programs in C++. | `DS Lab/` | 6 | 6 C++ files |
| Lab Task | Java lab tasks 1 to 5, with handouts. | `Lab Task/` | 10 | 5 Java files |
| Math | Math 2 outline and Math 6 midterm material. | `Math/` | 10 | None |
| OOAD | Object-oriented analysis and design notes and diagrams. | `OOAD/` | 6 | None |
| OS | Operating system slides, lab slides and notes. | `OS/` | 18 | None |
| SRE | Software requirements engineering slides, notes, JSON notes and quiz files. | `SRE/` | 27 | None |
| Root files | One short note per subject (for example `DS_Lab.md`), plus `README.md`, `ARCHITECTURE.md`, `CLAUDE.md`, `Instruction.md` and `.gitignore`. | Root of the repository, for example `DS_Lab.md` | 13 | None |
| Docs | This documentation set. | `docs/` | n/a | None |

The root notes are described in [ADR-0005](../04-adr/0005-obsidian-style-root-notes.md). `OS/` has no root note.

## Level 2: DS Lab

The C4 view of this block is [Level 3: component](../03-c4-model/03-component.md#c-lab-programs). `DS Lab/` has no subfolders. Each `.cpp` file is one exercise with its own `main`.

| Building block | Responsibility | Source path |
|----------------|----------------|-------------|
| Singly linked list | Insert at the end and display a singly linked list. | `DS Lab/DS Lab Task 1(Single List).cpp` |
| Doubly linked list | Insert at both ends, delete at both ends, forward and reverse display. | `DS Lab/DS Lab Task 2(Dubbly List).cpp` |
| Doubly to singly conversion | Builds a doubly linked list, then clears the `prev` links and the tail. | `DS Lab/DS Lab Task (Convert Dobbly to Single List).cpp` |
| Exam list and stack | Doubly linked list with insert, delete by position, transfer of even numbers to a fixed array stack, push, pop and sum. The class is `LabExamCSS`. | `DS Lab/DS Lab ExamFinal.cpp` |
| Visa ticket queue | Console program: issue tickets for four visa types, call the next applicant to one of four counters, show availability and a daily summary. | `DS Lab/TicketManagement.cpp` |
| Multi-structure demo | Doubly linked list with delete by position, a circular array queue for course registration, and a binary search tree with three traversals. | One file in `DS Lab` (path withheld: its file name holds personal data, see [§11](11-risks-and-technical-debt.md) R-02) |

## Level 2: Lab Task

The C4 view of this block is [Level 3: component](../03-c4-model/03-component.md#java-lab-programs). Each lab folder has a handout PDF and its Java files. Each Java file has its own `main`.

| Building block | Responsibility | Source path |
|----------------|----------------|-------------|
| Lab 1, Account | Class `Account` with an account number, a holder name and a balance. Getters, setters and `showInfo`. | `Lab Task/Lab Task 1/Account.java` |
| Lab 1, Student | Class `Student` with a name, an ID and a CGPA. Getters, setters and `showInfo`. | `Lab Task/Lab Task 1/Student.java` |
| Lab 2, Book | Class `Book` with `addQuantity` and `sellQuantity`, which refuse amounts of 0 or less and amounts above the stock. | `Lab Task/Lab Task 2/Start.java` |
| Lab 3, StoryBook and TextBook | Two classes. Each has its own static `discountRate` with a setter and getter. The rate is not used in any price calculation. | `Lab Task/Lab Task 3/Start.java` |
| Lab 4, Book array | `Book` objects in an array, updated and shown in a loop. | `Lab Task/Lab Task 4/Start.java` |
| Lab 5 | Handout only. No Java file exists in the folder. | `Lab Task/Lab Task 5/OOP1_CLM_LT_5.pdf` |

## Important interfaces

There are no interfaces between building blocks. Each program is self-contained, and the notes name folders in plain text only.

## Non-code blocks

`AutoCAD/`, `C#/`, `Math/`, `OOAD/`, `OS/`, `SRE/` and `AIUB_COURSE/` hold course material only. They contain no code files.

**Evidence:** `README.md`, `ARCHITECTURE.md`, `DS Lab/`, `Lab Task/`, `AIUB_COURSE/`, `AutoCAD/`, `C#/`, `Math/`, `OOAD/`, `OS/`, `SRE/`
