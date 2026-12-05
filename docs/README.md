# AIUB study repository: documentation

The AIUB study repository is an archive of university course material. It holds slides, handouts, drawings, notes and eleven small standalone lab programs: six in C++ and five in Java.

## The five pillars

| # | Pillar | What it answers | Start here |
|---|--------|-----------------|------------|
| 1 | Docs as Code | How these docs are written, reviewed and kept current | [01-docs-as-code](01-docs-as-code/README.md) |
| 2 | arc42 | The whole architecture, in 12 standard sections | [02-arc42](02-arc42/README.md) |
| 3 | C4 model | Architecture diagrams: context, containers, components, code | [03-c4-model](03-c4-model/README.md) |
| 4 | ADR (MADR) | Why each significant technical decision was made | [04-adr](04-adr/README.md) |
| 5 | RTM | Requirement, design, code and test, and the gaps | [05-rtm](05-rtm/README.md) |

## Where to start

| You are… | Read |
|----------|------|
| New to the repository | [arc42 §1 Introduction](02-arc42/01-introduction-and-goals.md), then [C4 Level 1](03-c4-model/01-system-context.md) and [Level 2](03-c4-model/02-container.md) |
| About to change the files | [Docs as Code guide](01-docs-as-code/README.md) and [ADR index](04-adr/README.md) |
| Reviewing or checking requirements | [Traceability matrix](05-rtm/README.md) |
| Running a program | [arc42 §7 Deployment view](02-arc42/07-deployment-view.md) |

## Other documentation

These files are outside `docs/` and were not written by this documentation set. They stay as they are.

- [README.md](../README.md): repository overview and the list of subject folders.
- [ARCHITECTURE.md](../ARCHITECTURE.md): the directory map and the rules for adding material.
- [CLAUDE.md](../CLAUDE.md): short notes for automated tools (no build or test commands exist).
- Root subject notes: [AIUB_COURSE.md](../AIUB_COURSE.md), [AutoCAD.md](../AutoCAD.md), [CSharp.md](../CSharp.md), [DS_Lab.md](../DS_Lab.md), [Lab_Task.md](../Lab_Task.md), [Math.md](../Math.md), [OOAD.md](../OOAD.md), [SRE.md](../SRE.md).
- Subject folders with course files and no code: `AIUB_COURSE/`, `AutoCAD/`, `C#/`, `Math/`, `OOAD/`, `OS/`, `SRE/`.

## Status

| Generated | Commit | Scope |
|-----------|--------|-------|
| 2026-12-06 | `4264c1e` | Whole repository. Migrated from the 2026-12-05 layout to the five pillars. |
