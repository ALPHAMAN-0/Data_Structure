# ADR-0003: One standalone file per problem

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context
Each problem stands alone. The [README](../../README.md) says that each file is self-contained and has a `main()` function for testing, and that a reader can compile one file. Files use their own helper names and their own includes. Nothing in the repository links the files into one program.

## Decision
Each problem is one `.cpp` file. The file holds the solution function or class and, by design, a `main()` that shows an example. Solution files do not include each other.

## Alternatives Considered
### Alternative 1: Header-only library with one test per problem
- **Pros**: Reusable code. Shared helpers in one place.
- **Cons**: A reader must open several files to read one problem.
- **Why not**: The goal is that a reader can read one file (inferred).

### Alternative 2: One file per topic with many problems
- **Pros**: Fewer files.
- **Cons**: Helper names clash. Some files define global functions such as `reverse`, `merge` and `sort` (observed).
- **Why not**: Files would need one shared namespace (inferred).

## Consequences
### Positive
- A reader can open and run one problem without setup.

### Negative
- Helpers are repeated between files. For example, the union of two arrays appears in `Array/EASY/` and in `Hashing/Easy/`.

### Risks
- The rule is not met everywhere. 48 of the 67 files have no `main()`, so they cannot be built into a program with the README command. See [risks](../architecture/11-risks-and-technical-debt.md), item R-02. The decision stands. The gap is work to do.
