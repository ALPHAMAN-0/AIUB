# 2. Architecture Constraints

**Last updated:** 2026-12-05

## Technical constraints

| Constraint | Evidence |
|------------|----------|
| Languages are C++ (lab folder `DS Lab`) and Java (lab folder `Lab Task`). | Source file extensions `.cpp` and `.java`. |
| No build system. There is no package.json, pom.xml, CMakeLists.txt, Makefile or similar file. | Directory listing. `ARCHITECTURE.md` and `CLAUDE.md` state the same. |
| No automated tests. | No test files or test folders exist. |
| Some C++ files use the non-standard header bits/stdc++.h. This header works with GCC-style compilers only. | `DS Lab/DS Lab ExamFinal.cpp` and one other `DS Lab` file. |
| Java code uses only the standard library (`System.out`). | `Lab Task` files. |

## Organisational constraints

| Constraint | Evidence |
|------------|----------|
| Folder names follow the course subjects. | `README.md` lists one folder per subject. |
| Exercises follow the course outline. The names `DS Lab Task N` and `Lab Task N` come from the course. | File names and PDF handouts such as `Lab Task/Lab Task 1/OOP1_CLM_LT_1.pdf`. |
| Course material is not ours to change. Handouts and slides come from the course. | Inferred. The files are course PDFs and slides. |

## Convention constraints

- Folder and file names contain spaces and parentheses (for example `DS Lab/DS Lab Task 1(Single List).cpp`). Tools that do not handle spaces may fail on these paths.
- New subjects get a new top-level folder and a line in `README.md`. This rule is in `ARCHITECTURE.md`.
- New lab tasks go in a new `Lab Task N` folder with a PDF and its `.java` files. New DS exercises go in `DS Lab` as a new `.cpp` file. Both rules are in `ARCHITECTURE.md`.
- Course content in `SRE` follows the chapter naming pattern `SRE - Ch.0N - ...` (`ARCHITECTURE.md`).
