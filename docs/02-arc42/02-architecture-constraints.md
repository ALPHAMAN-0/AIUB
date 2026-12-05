# 2. Architecture constraints

This section lists the technical, organisational and convention constraints that limit the repository.

## Technical constraints

| Constraint | Background / evidence |
|------------|-----------------------|
| C++ for the Data Structures programs in `DS Lab/`. | Six `.cpp` files. |
| Java for the object-oriented programs in `Lab Task/`. The JDK version is not stated. | Five `.java` files. |
| Standard library only in the Java code. | `System.out` and the language's own classes; no imports of third-party packages (`Lab Task/`). |
| Two C++ files use `bits/stdc++.h`, which works with GCC-style compilers only. | `DS Lab/DS Lab ExamFinal.cpp` and the multi-structure demo file in `DS Lab` (path withheld, see [§11](11-risks-and-technical-debt.md) R-07). |
| No build system, manifest, lock file or package manager. | No `package.json`, `pom.xml`, `CMakeLists.txt`, `Makefile` or `Dockerfile` is tracked in git. |
| No automated tests. | No test file or test folder is tracked. |

## Organisational constraints

| Constraint | Background / evidence |
|------------|-----------------------|
| Folder names follow the course subjects. | `README.md` lists one folder per subject. |
| Exercise names follow the course outline (`DS Lab Task N`, `Lab Task N`). | File names and handout PDFs such as `Lab Task/Lab Task 1/OOP1_CLM_LT_1.pdf`. |
| Course handouts and slides come from the course, not from this repository. | Inferred: the files are course PDFs and slides. |
| The repository is for educational and personal learning use. | `README.md`, last section. |

## Convention constraints

- Folder and file names contain spaces, parentheses and `#` (for example `DS Lab/DS Lab Task 1(Single List).cpp` and `C#/`). Some tools fail on such paths.
- A new subject gets a top-level folder and a line in `README.md`. This rule is in `ARCHITECTURE.md`.
- A new lab task goes in a new `Lab Task N` folder with its PDF and `.java` files. A new data-structure exercise is a new `.cpp` file in `DS Lab/`. Both rules are in `ARCHITECTURE.md`.
- Course content in `SRE/` follows the chapter naming pattern `SRE - Ch.0N - ...` (`ARCHITECTURE.md`).
- Java names use `PascalCase` for classes and `camelCase` for methods.

**Evidence:** `README.md`, `ARCHITECTURE.md`, `CLAUDE.md`, `DS Lab/`, `Lab Task/`, `.gitignore`
