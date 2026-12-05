# ADR-0003: No build system; standalone source files

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is
unknown.

## Context
The repository has no manifest (package.json, pom.xml, CMakeLists.txt or similar), no
CI workflow and no test folder. Each of the six C++ files in `DS Lab` has its own `main`. Each of
the five Java files in `Lab Task` has its own `main`. Each file is an exercise that is compiled by hand.

## Decision
We keep each exercise as one source file that is compiled and run on its own, with no build tool.

## Alternatives Considered
### Alternative 1: Maven or Gradle for the Java files
- **Pros**: Standard layout. Dependencies and tests are managed.
- **Cons**: Adds files and steps for a single-file exercise.
- **Why not**: (inferred) The exercises have no dependencies and are judged one at a time.

### Alternative 2: CMake or a Makefile for the C++ files
- **Pros**: One command builds all exercises.
- **Cons**: Needs a list of targets that grows with each exercise.
- **Why not**: (inferred) Each exercise is separate, so a single build step adds little.

## Consequences
### Positive
- Each file works alone. Nothing else is needed to read or run it.
- Adding an exercise means adding one file.

### Negative
- No automated build or test. Nothing checks that the files compile.

### Risks
- A file can break without anyone noticing. Some files already use non-standard code (see [§11](../architecture/11-risks-and-technical-debt.md)).
