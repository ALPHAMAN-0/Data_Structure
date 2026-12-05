# Architecture (arc42)

The Data_Structure repository is a collection of standalone C++ solutions to array and hashing problems. There is no running application, no server, no database and no external service. Each solution is one `.cpp` file, and one test program can include and check 46 of them. The sections below describe the purpose, the constraints, the folder structure, the runtime behaviour, the build and run steps, the crosscutting concepts, the decisions, the quality goals and the risks seen in the code. The diagrams are in the [C4 model](../03-c4-model/README.md), and the decisions are in the [ADR index](../04-adr/README.md).

## Sections

| § | Section | Summary for this project |
|---|---------|--------------------------|
| 1 | [Introduction and goals](01-introduction-and-goals.md) | A collection of 67 C++ solutions, with the four quality goals: correctness, learnability, self-contained files and easy navigation |
| 2 | [Architecture constraints](02-architecture-constraints.md) | C++ source only, a plain `g++` build, no build system, no external service |
| 3 | [Context and scope](03-context-and-scope.md) | Readers and maintainers who compile the files; no users, accounts or stored data |
| 4 | [Solution strategy](04-solution-strategy.md) | One small file per problem, grouped in topic and difficulty folders, with a single test program |
| 5 | [Building block view](05-building-block-view.md) | The four solution folders and the test program, with their source paths |
| 6 | [Runtime view](06-runtime-view.md) | Compile one solution, run the test program, and one sample algorithm step by step |
| 7 | [Deployment view](07-deployment-view.md) | Not deployed; built and run on the reader's machine with a C++ compiler |
| 8 | [Crosscutting concepts](08-crosscutting-concepts.md) | No persistence, no configuration, sentinel return values, demo output and one test harness |
| 9 | [Architecture decisions](09-architecture-decisions.md) | The five ADRs: records, C++ only, one file per problem, folder layout, test program |
| 10 | [Quality requirements](10-quality-requirements.md) | Quality scenarios for correctness, learnability, self-contained files, portability and navigation |
| 11 | [Risks and technical debt](11-risks-and-technical-debt.md) | Seventeen items found in the code, such as files without a solution, overflow and empty-input reads |
| 12 | [Glossary](12-glossary.md) | Terms of the algorithms and of the repository, sorted alphabetically |

## Quick tour

For a ten-minute overview, read [§1 Introduction and goals](01-introduction-and-goals.md), [§3 Context and scope](03-context-and-scope.md), [§4 Solution strategy](04-solution-strategy.md) and [§5 Building block view](05-building-block-view.md).

Requirements are listed in the [requirements traceability matrix](../05-rtm/README.md).

**Evidence:** `README.md`, `ARCHITECTURE.md`, `git ls-files`
