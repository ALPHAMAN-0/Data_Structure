---
status: accepted
date: 2025-08-04
decision-makers: project maintainers
---

# One standalone file per problem

## Context and Problem Statement

Each problem in the collection solves one task. The [README](../../README.md) says that each file is self-contained and has a `main()` function for testing, and that a reader can compile one file alone. How should the solutions be split into files so that a reader can read and run one problem without opening others?

## Decision Drivers

* A reader can open one file and see the whole problem.
* Files must not depend on each other to build.
* Solutions must be easy to add, one new problem at a time.

## Considered Options

* One `.cpp` file per problem, each with its own demo `main()`
* A header-only library with one test per problem
* One file per topic with many problems

## Decision Outcome

Chosen option: "One `.cpp` file per problem, each with its own demo `main()`", because a reader can open one file and read the problem, its approach and its code in one place.

### Consequences

* Good, because a reader can open and run one problem without setup (for files that have a `main()`).
* Good, because a new problem is one new file.
* Bad, because helpers are repeated between files. For example, the union of two arrays appears in `Array/EASY/` and in `Hashing/Easy/`.
* Bad, because the rule is not met everywhere. 48 of the 67 files have no `main()` and cannot be linked into a program with the README command. See risk R-02 in [arc42 §11](../02-arc42/11-risks-and-technical-debt.md).

### Confirmation

Every solution is one `.cpp` file (67 files, `git ls-files`). No solution file includes another solution file (checked by reading the includes). The test program includes each file it tests on its own (see [ADR-0005](0005-tests-include-solution-files.md)).

## Pros and Cons of the Options

### A header-only library with one test per problem

* Good, because shared helpers live in one place.
* Bad, because a reader must open several files to read one problem (inferred).

### One file per topic with many problems

* Good, because there are fewer files.
* Bad, because helper names clash. Several files define global functions named `reverse`, `merge`, `sort` or `partition`, which would collide if combined (observed).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: the first problem files were added in commit `2a64f67` on 2025-08-04 (`Hashing/`), the `Hashing/Easy/` and `Array/` folders followed in 2025-08-07; `README.md` (the self-contained rule); `Array/EASY/Rearrange positive and negative numbers wiht constant extra space.cpp`, `Array/Medium/Sort an array which contain 1 to n values.cpp` and `Array/EASY/stable binary sort.cpp` (global helper names). The original reasoning was not recorded; points marked (inferred) are reconstructed. Related: [ADR-0004](0004-topic-and-difficulty-folders.md).
