# 1. Introduction and goals

This section says what the repository is for, what it contains, and which qualities matter most.

## Purpose

Data_Structure is a collection of solutions to data structure problems, written in C++. The [README](../../README.md) describes it as a curated collection of problems and solutions, organised by topic and difficulty level.

The code base holds 67 solution files:

- 49 files under `Array/`: 10 in `Array/Basic Array DS/`, 29 in `Array/EASY/` and 10 in `Array/Medium/`.
- 18 files under `Hashing/Easy/`.

Each file solves one problem. Some files show more than one approach to the same problem.

## Requirements overview

The system does the following. The full list, with IDs, sources and status, is in the [RTM](../05-rtm/README.md).

- Solves 49 array problems and 18 hashing problems (FR-01 to FR-04).
- Runs checks on 46 of the solution files with one test program (FR-09).
- Shows, in each file, the problem, the approach and the complexity (FR-08).
- Gives the steps to clone, compile and run a solution, and the test program (FR-10).

## Key features

- Solutions for array problems, grouped by difficulty. See the [building block view](05-building-block-view.md).
- Solutions for easy hashing problems, using `std::unordered_set` and `std::unordered_map`.
- Several approaches for some problems. For example, `Array/EASY/Only Repeating Form 1 To n-1.cpp` has six functions, each with a different method.
- Comment blocks at the top of most files that state the problem, the approach and the complexity.
- A test program, `tests/solutions_tests.cpp`, that includes 46 of the 67 solution files and checks their functions. This documentation set did not build or run it.

## Top quality goals

| Priority | Quality goal | Motivation | Related requirement |
|----------|--------------|------------|---------------------|
| 1 | Correctness (ISO 25010: functional suitability) | Each solution returns the right result. The test program checks 46 files. The motivation is inferred from the test program and the README purpose. | FR-09; NFR-02 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| 2 | Learnability (usability) | A reader understands a solution from its comment block and its code alone. Inferred from the comment blocks in most files. | FR-08; NFR-04 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| 3 | Self-contained files (maintainability) | A solution file does not depend on other files. Inferred from ADR-0003. | NFR-01 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| 4 | Portability (portability) | Files use only the C++ standard library, so they build on any standard compiler. Stated as a goal in [ADR-0002](../04-adr/0002-cpp-standard-library-only.md); not met for four files. | NFR-03 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| 5 | Easy to find (navigability, a design goal) | Topic and difficulty folders make each problem easy to locate. No NFR row; see [ADR-0004](../04-adr/0004-topic-and-difficulty-folders.md). | FR-02 to FR-04 ([RTM](../05-rtm/README.md#functional-requirements)) |

## Stakeholders

| Role | Expectation | Basis |
|------|-------------|-------|
| Learner (reader) | Find, read and run solutions to practise data structures | Inferred from the README wording |
| Maintainer | Keep the solutions correct, the docs accurate and the layout consistent | Inferred |
| Contributor who adds a problem | Know where a new file goes and how to build and test it | `ARCHITECTURE.md` section 7 |

**Evidence:** `README.md`, `ARCHITECTURE.md`, `git ls-files`, `tests/solutions_tests.cpp`, `docs/04-adr/0003-one-standalone-file-per-problem.md`
