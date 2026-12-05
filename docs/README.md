# Data_Structure docs

This folder holds the project documentation for the Data_Structure repository.
The repository is a collection of C++ solutions to data structure exercises, grouped by topic and difficulty.

## What is here

| Folder or file | What it holds |
|----------------|---------------|
| [architecture/](architecture/README.md) | arc42 architecture documentation, one file per section (12 sections) |
| [adr/](adr/README.md) | Architecture Decision Records (ADRs), the index and the blank template |
| [requirements/traceability-matrix.md](requirements/traceability-matrix.md) | Requirements traceability matrix (RTM): requirements, design, code, tests and status |

## Existing files outside docs/

These files were already in the repository root. This docs set does not change them.

- [README.md](../README.md): project overview, file counts and how to compile and run solutions.
- `ARCHITECTURE.md`: a short architecture note in the repository root.
- `CLAUDE.md`: notes for coding assistants in the repository root.
- `Array.md` and `Hashing.md`: short component notes in the repository root.
- `Instruction.md`: a setup prompt for an AI tool. It is not project documentation.

## Docs as code

The rules for documentation in this repository are:

- Docs live in the repository, next to the code.
- Docs are Markdown. Diagrams are Mermaid, so they render on GitHub.
- Docs change in the same pull request as the code they describe.
- A new architectural decision gets a new ADR. Never rewrite an accepted ADR. Supersede it with a new ADR and mark the old one as superseded.
- Every new requirement gets a row in the RTM.
- Links between docs files are relative.
- Paths in backticks must exist in the repository.
