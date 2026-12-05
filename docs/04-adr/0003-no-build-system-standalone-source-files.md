---
status: accepted
date: 2024-12-01
decision-makers: project maintainers
---

# No build system; standalone source files

## Context and Problem Statement

The repository has no manifest (such as `package.json`, `pom.xml` or `CMakeLists.txt`), no CI workflow and no test folder. Each C++ and Java exercise is a single file with its own `main`. How should these exercises be built and run?

## Decision Drivers

* Each exercise must be readable and runnable on its own.
* The exercises have no third-party dependencies.

## Considered Options

* No build tool; one source file per exercise, compiled by hand
* Maven or Gradle for the Java files
* CMake or a Makefile for the C++ files

## Decision Outcome

Chosen option: "No build tool; one source file per exercise, compiled by hand", because each exercise is judged on its own, has no dependencies, and adding an exercise then means adding one file.

### Consequences

* Good, because each file works alone. Nothing else is needed to read or run it.
* Good, because adding an exercise means adding one file.
* Bad, because there is no automated build or test. Nothing checks that the files compile.
* Bad, because a file can break without anyone noticing. Some files already use non-standard code (see [arc42 §11](../02-arc42/11-risks-and-technical-debt.md)).

### Confirmation

No build file exists at the repository root or in the code folders (`DS Lab/`, `Lab Task/`). Each of the six C++ files and five Java files contains its own `main` function.

## Pros and Cons of the Options

### Maven or Gradle for the Java files

* Good, because the layout is standard, and dependencies and tests are managed.
* Bad, because it adds files and steps for a single-file exercise.

### CMake or a Makefile for the C++ files

* Good, because one command builds all exercises.
* Bad, because the list of targets grows with each exercise.
* Neutral, because each exercise is separate, so one build step adds little (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: the first code file was added in `Lab Task/Lab Task 1/Account.java` on 2024-12-01; the root has no build file (`ls` of the root and of `DS Lab/` and `Lab Task/`). The original reasoning was not recorded; points marked (inferred) are reconstructed.
