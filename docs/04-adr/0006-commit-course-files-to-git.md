---
status: accepted
date: 2024-12-01
decision-makers: project maintainers
---

# Commit course files to git

## Context and Problem Statement

The repository holds about 110 files, and most are course files. Many are binary: PDF, PPTX, DOCX, DWG (AutoCAD) and JPEG. Should the original course files be stored in the repository, or kept outside it?

## Decision Drivers

* One clone should contain all the material that the notes link to.
* Setup should stay simple.

## Considered Options

* Keep the original course files, binary or not, in the repository
* Git LFS for binary files
* Keep course files outside the repository

## Decision Outcome

Chosen option: "Keep the original course files, binary or not, in the repository", because one clone holds all the material, and the root notes link to course files in the same folder.

### Consequences

* Good, because one clone has all the material.
* Bad, because the repository grows with each binary file, and old versions of binaries stay in history.
* Bad, because course documents may contain personal data or copyrighted material. See [arc42 §11](../02-arc42/11-risks-and-technical-debt.md), R-03.

### Confirmation

`git ls-files` lists the binary course files, and `.gitignore` ignores only `node_modules`. No Git LFS configuration (no `.gitattributes`) exists.

## Pros and Cons of the Options

### Git LFS for binary files

* Good, because the repository stays small as files grow.
* Bad, because each clone needs LFS set up.
* Neutral, because no LFS configuration exists and no size limit is stated (inferred reason for not choosing it).

### Keep course files outside the repository

* Good, because only code and notes are versioned.
* Bad, because the notes would point to files that are not in the repository.

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: the first PDF was committed in `e8a2095` on 2024-12-01; `.gitignore` (which ignores only `node_modules`) was added on 2026-10-27; no `.gitattributes` exists. The original reasoning was not recorded; points marked (inferred) are reconstructed.
