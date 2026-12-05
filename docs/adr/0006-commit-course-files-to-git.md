# ADR-0006: Commit course files to git

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is
unknown.

## Context
The repository holds 110 files. Most are course files. Many are binary: PDF, PPTX, DOCX, DWG (AutoCAD),
and JPEG images. The `.gitignore` file ignores only `node_modules`. No gitattributes file
exists, so Git LFS is not set up.

## Decision
We keep the original course files, binary or not, in the repository itself.

## Alternatives Considered
### Alternative 1: Git LFS for binary files
- **Pros**: Keeps the repository small as files grow.
- **Cons**: Extra setup. Each clone needs LFS.
- **Why not**: (inferred) No LFS configuration exists, and the repository does not state a size limit.

### Alternative 2: Keep course files outside the repository
- **Pros**: Only code and notes are versioned.
- **Cons**: The notes would point to files that are not in the repository.
- **Why not**: (inferred) The root notes link to course files in the same folder.

## Consequences
### Positive
- One clone has all the material.

### Negative
- The repository grows with each binary file. Old versions of binaries stay in history.

### Risks
- Course documents may contain personal data or copyrighted material. See [§11](../architecture/11-risks-and-technical-debt.md), R-03.
