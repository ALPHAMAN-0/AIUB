# 7. Deployment View

**Last updated:** 2026-12-05

## Hosting

Not applicable: the repository has no server, container, cloud service or
hosting configuration. It is a set of files in a git repository on GitHub.

## Build and run

There is no build file in the repository (no package.json, pom.xml,
CMakeLists.txt, Makefile, Dockerfile or CI workflow). Each program is
built and run by hand. The steps below are inferred from the file types.

| Source | What is needed (inferred) |
|--------|---------------------------|
| The `.cpp` files in `DS Lab` | A C++ compiler with the GCC-style header bits/stdc++.h. Each file is compiled on its own. |
| The `.java` files in `Lab Task` | A Java Development Kit (JDK). Each file has a `main` method. Compile and run the file that holds the `main` you need. |
| Course PDFs, PPTX, DWG, DOCX | A matching viewer or editor. No build step. |

## Environment variables

Not applicable: no file reads environment variables.

## Continuous integration

Not applicable: no CI workflow files exist.

## Artifacts

No build output is committed. `.gitignore` lists only `node_modules`.
