# 7. Deployment view

This section describes where the programs run and how to build and run them by hand. The C4 deployment diagram is in [C4 deployment](../03-c4-model/05-deployment.md).

## Infrastructure

Not applicable: the repository has no server, container, cloud service or hosting configuration. It is a set of files in a git repository on GitHub (inferred from the git history).

## Environments

| Environment | Where | How the parts are reached |
|-------------|-------|---------------------------|
| Canonical copy | Git host (inferred) | Git clone or pull |
| Developer computer | Local machine | Editor, console, C++ compiler and JDK run by hand |
| Production | Not applicable | No hosting exists |

## Build and run

There is no build file in the repository. Each program is built and run by hand. The steps below are inferred from the file types and the program sources.

| Source | What is needed (inferred) |
|--------|---------------------------|
| The `.cpp` files in `DS Lab/` | A C++ compiler. Two files need the GCC-style header `bits/stdc++.h`. Each file is compiled on its own. |
| The `.java` files in `Lab Task/` | A Java Development Kit. Each file has a `main` method. Compile and run the file that holds the `main` you need. |
| Course PDFs, PPTX, DWG, DOCX | A matching viewer or editor. No build step. |

## Environment variables

Not applicable: no file reads environment variables.

## Continuous integration

Not applicable: no CI workflow files exist (no `.github/` folder is tracked).

## Artifacts

No build output is committed. `.gitignore` lists only `node_modules`.

**Evidence:** `.gitignore`, `DS Lab/`, `Lab Task/`, `ARCHITECTURE.md`, `CLAUDE.md`
