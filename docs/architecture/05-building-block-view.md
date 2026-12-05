# 5. Building Block View

**Last updated:** 2026-12-05

## Level 1: subject folders

The repository has one top-level folder per subject. The root also holds
`README.md`, `ARCHITECTURE.md`, `CLAUDE.md`, `.gitignore`, `Instruction.md`
and one short note per subject.

```mermaid
flowchart TD
    root["AIUB repository root"]
    aiub["AIUB_COURSE"]
    autocad["AutoCAD"]
    csharp["C#"]
    dslab["DS Lab"]
    labtask["Lab Task"]
    math["Math"]
    ooad["OOAD"]
    os["OS"]
    sre["SRE"]
    docs["docs (this docs set)"]

    root --> aiub
    root --> autocad
    root --> csharp
    root --> dslab
    root --> labtask
    root --> math
    root --> ooad
    root --> os
    root --> sre
    root --> docs
```

| Block | Responsibility | Source path | Files | Code |
|-------|----------------|-------------|-------|------|
| Course reports | A CSV course report. | `AIUB_COURSE` | 1 | None |
| AutoCAD | DWG drawings and an AutoCAD PDF. | `AutoCAD` | 13 | None |
| C# | Module PDFs and a midterm note. | `C#` | 6 | None |
| DS Lab | Data Structures lab programs in C++. | `DS Lab` | 6 | 6 C++ files |
| Lab Task | Java lab tasks 1 to 5, with handouts. | `Lab Task` | 10 | 5 Java files |
| Math | Math 2 outline and Math 6 midterm material. | `Math` | 10 | None |
| OOAD | Object-oriented analysis and design notes and diagrams. | `OOAD` | 6 | None |
| OS | Operating system slides, lab slides and notes. | `OS` | 18 | None |
| SRE | Software requirements engineering slides, notes, JSON notes and quiz files. | `SRE` | 27 | None |
| docs | Architecture docs for this repository (this set). | `docs` | n/a | None |

## Level 2: DS Lab

`DS Lab` has no subfolders. Each `.cpp` file is one exercise. Each file has its
own `main`.

```mermaid
flowchart LR
    dslab["DS Lab (C++ exercises)"]
    single["Single linked list (Task 1)"]
    doubly["Doubly linked list (Task 2)"]
    convert["Doubly to single conversion"]
    exam["Exam list and stack"]
    ticket["Visa ticket queue"]
    other["Doubly list, circular queue and BST demo"]

    dslab --> single
    dslab --> doubly
    dslab --> convert
    dslab --> exam
    dslab --> ticket
    dslab --> other
```

| Block | Responsibility | Source path |
|-------|----------------|-------------|
| Single linked list | Insert at end and display a singly linked list. | `DS Lab/DS Lab Task 1(Single List).cpp` |
| Doubly linked list | Insert at both ends, delete at both ends, forward and reverse display. | `DS Lab/DS Lab Task 2(Dubbly List).cpp` |
| Doubly to single conversion | Builds a doubly linked list, then clears the `prev` links and the tail. | `DS Lab/DS Lab Task (Convert Dobbly to Single List).cpp` |
| Exam list and stack | Doubly linked list with insert, delete by position, transfer of even numbers to a fixed array stack, push, pop and sum. | `DS Lab/DS Lab ExamFinal.cpp` |
| Visa ticket queue | Console program: issue tickets, call the next applicant to a counter, show availability and a daily summary. | `DS Lab/TicketManagement.cpp` |
| Doubly list, circular queue and BST demo | Doubly linked list with position delete, circular array queue for course registration, and a binary search tree with three traversals. | One file in `DS Lab` (path omitted, see [§11](11-risks-and-technical-debt.md)) |

The exam file keeps its list and stack in one class, `LabExamCSS`.

## Level 2: Lab Task

Each lab folder has a handout PDF and its Java files. Each Java file has its own `main`.

| Block | Responsibility | Source path |
|-------|----------------|-------------|
| Lab 1, Account | Class `Account` with a number, name and balance. Getters, setters and `showInfo`. | `Lab Task/Lab Task 1/Account.java` |
| Lab 1, Student | Class `Student` with name, ID and CGPA. Getters, setters and `showInfo`. | `Lab Task/Lab Task 1/Student.java` |
| Lab 2, Book | Class `Book` with `addQuantity` and `sellQuantity` checks. | `Lab Task/Lab Task 2/Start.java` |
| Lab 3, StoryBook and TextBook | Two classes with a shared static `discountRate`. | `Lab Task/Lab Task 3/Start.java` |
| Lab 4, Book array | `Book` objects in an array, updated and shown in a loop. | `Lab Task/Lab Task 4/Start.java` |
| Lab 5 | Handout only. No Java file exists in the folder. | `Lab Task/Lab Task 5/OOP1_CLM_LT_5.pdf` |

## Non-code blocks

`AutoCAD`, `C#`, `Math`, `OOAD`, `OS`, `SRE` and `AIUB_COURSE` hold course
material only. They contain no code files. The root notes `AutoCAD.md`,
`CSharp.md`, `Math.md`, `OOAD.md`, `SRE.md` and `AIUB_COURSE.md` are short
pointers to their folders. `OS` has no root note.
