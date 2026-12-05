# Data_Structure: documentation

Data_Structure is a collection of 67 standalone C++ solutions to array and hashing problems, grouped by topic and difficulty. There is no running application and no service: the files are compiled with `g++`, and one test program checks 46 of them. The documentation below is written for both readers and maintainers.

## The five pillars

| # | Pillar | What it answers | Start here |
|---|--------|-----------------|------------|
| 1 | Docs as Code | How these docs are written, reviewed and kept current | [01-docs-as-code](01-docs-as-code/README.md) |
| 2 | arc42 | The whole architecture, in 12 standard sections | [02-arc42](02-arc42/README.md) |
| 3 | C4 model | Architecture diagrams: context → containers → components → code | [03-c4-model](03-c4-model/README.md) |
| 4 | ADR (MADR) | Why each significant technical decision was made | [04-adr](04-adr/README.md) |
| 5 | RTM | Requirement → design → code → test, and the gaps | [05-rtm](05-rtm/README.md) |

## Where to start

| You are… | Read |
|----------|------|
| New to the project | [arc42 §1 Introduction](02-arc42/01-introduction-and-goals.md), then [C4 Level 1](03-c4-model/01-system-context.md) and [Level 2](03-c4-model/02-container.md) |
| About to change the code | [Docs as Code guide](01-docs-as-code/README.md) and [ADR index](04-adr/README.md) |
| Reviewing or testing | [Traceability matrix](05-rtm/README.md) |
| Running or building it | [arc42 §7 Deployment view](02-arc42/07-deployment-view.md) |

## Other documentation

These files are outside `docs/`. They were in the repository before this documentation set, and this set does not change them.

- [README.md](../README.md): project overview, file counts and how to compile and run solutions. Its counts are out of date (risk R-03 in [arc42 §11](02-arc42/11-risks-and-technical-debt.md)).
- `ARCHITECTURE.md`: a short architecture note in the repository root. It contains unclosed "verify" notes (risk R-16).
- `CLAUDE.md`: notes for coding assistants in the repository root.
- `Array.md` and `Hashing.md`: short component notes in the repository root.
- `Instruction.md`: a setup prompt for an AI tool. It is not project documentation (risk R-15).

## Docs as code

- Docs live in the repository, next to the code.
- Docs are Markdown. Diagrams are Mermaid, so they render on GitHub.
- Docs change in the same commit (or pull request) as the code they describe.
- A new architectural decision gets a new ADR. Never rewrite an accepted ADR. Supersede it with a new ADR and mark the old one as superseded.
- Every new requirement gets a row in the RTM.
- Links between docs files are relative.
- Paths in backticks must exist in the repository.

## Status

| Generated | Commit | Scope |
|-----------|--------|-------|
| 2026-12-06 | `7368345` | Whole repository: five pillars written from the code; ADRs converted from the earlier layout |
