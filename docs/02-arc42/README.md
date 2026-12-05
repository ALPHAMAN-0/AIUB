# arc42: the architecture of the AIUB study repository

The AIUB study repository is an archive of university course material. It holds lecture slides, handouts, drawings, notes and a small number of standalone lab programs: eleven source files, six in C++ (`DS Lab/`) and five in Java (`Lab Task/`). Nothing runs as a service, and there is no build system, no test suite and no deployment. The sections below describe that structure, the rules for adding material, the decisions behind it and the gaps a reviewer should know about. [arc42](https://arc42.org) is the template used.

| § | Section | Summary for this project |
|---|---------|--------------------------|
| 1 | [Introduction and goals](01-introduction-and-goals.md) | Study archive for several AIUB courses; quality goals are portability, privacy and findability |
| 2 | [Architecture constraints](02-architecture-constraints.md) | No build files; C++ and Java only; course folder names; `bits/stdc++.h` in two files |
| 3 | [Context and scope](03-context-and-scope.md) | Maintainer commits files; readers read them and compile programs by hand; no network calls |
| 4 | [Solution strategy](04-solution-strategy.md) | One folder per subject, standalone files, hand-written data structures, binaries in git |
| 5 | [Building block view](05-building-block-view.md) | One folder per subject; the two program groups are broken down by exercise |
| 6 | [Runtime view](06-runtime-view.md) | Three console scenarios: visa tickets, a doubly linked list, a Book class |
| 7 | [Deployment view](07-deployment-view.md) | No hosting; the programs are built and run on a local computer |
| 8 | [Crosscutting concepts](08-crosscutting-concepts.md) | In-memory data, console output, input checks, no persistence or authentication |
| 9 | [Architecture decisions](09-architecture-decisions.md) | Six accepted ADRs in `docs/04-adr/` |
| 10 | [Quality requirements](10-quality-requirements.md) | Quality tree and scenarios tied to the NFR IDs in the RTM |
| 11 | [Risks and technical debt](11-risks-and-technical-debt.md) | Personal data and a token-named file in the public repository; no tests; C++ memory and bounds issues |
| 12 | [Glossary](12-glossary.md) | Terms used in the programs (visa type, token, counter) and in these docs |

## Quick tour

For a ten-minute overview, read §1 (purpose and goals), then the [C4 system context](../03-c4-model/01-system-context.md) and [C4 container diagram](../03-c4-model/02-container.md), and finally §5 (building blocks) and the [requirements matrix](../05-rtm/README.md).

**Evidence:** `README.md`, `ARCHITECTURE.md`, `CLAUDE.md`, `DS Lab/`, `Lab Task/`
