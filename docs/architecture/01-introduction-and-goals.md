# 1. Introduction and goals

## Purpose

Data_Structure is a collection of solutions to data structure problems, written in C++. The [README](../../README.md) describes it as a curated collection of problems and solutions, organised by topic and difficulty level.

The code base holds 67 solution files:

- 49 files under `Array/`: 10 in `Array/Basic Array DS/`, 29 in `Array/EASY/` and 10 in `Array/Medium/`.
- 18 files under `Hashing/Easy/`.

Each file solves one problem. Some files show more than one approach to the same problem.

## Key features

- Solutions for array problems, grouped by difficulty. See [building block view](05-building-block-view.md).
- Solutions for easy hashing problems, using `std::unordered_set` and `std::unordered_map`.
- Several approaches for some problems. For example, `Array/EASY/Only Repeating Form 1 To n-1.cpp` has six functions, each with a different method.
- Comment blocks at the top of most files that state the problem, the approach and the complexity.
- A test program, `tests/solutions_tests.cpp`, that includes 46 of the 67 solution files and checks their functions. The test program was not run for this documentation set.

## Top quality goals

1. **Correctness.** Each solution returns the right result for its problem. The test program checks 46 files. See [quality requirements](10-quality-requirements.md).
2. **Learnability.** A reader can understand a solution from its comment block and its code alone.
3. **Self-contained files.** A solution file does not depend on other solution files.
4. **Easy to find.** Topic and difficulty folders make each problem easy to locate.

## Stakeholders

| Stakeholder | Interest | Basis |
|-------------|----------|-------|
| Learners and readers | Find, read and run solutions to practise data structures | Inferred from the README wording |
| Repository maintainers | Keep the solutions correct, the docs accurate and the layout consistent | Inferred |
| Contributors who add problems | Know where a new file goes and how to build and test it | `ARCHITECTURE.md` section 7 |
