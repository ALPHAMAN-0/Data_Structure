# 4. Solution strategy

The strategy is to keep each problem small, independent and easy to read. The repository uses the C++ standard library and a plain compiler. Each choice below links to the decision record.

| Goal or problem | Approach | Decision |
|-----------------|----------|----------|
| Language and tooling | C++ with the standard library. The [README](../../README.md) names a C++ compiler as the only prerequisite. | [ADR-0002](../04-adr/0002-cpp-standard-library-only.md) |
| Build | One `g++` command per file, no build system. Each file can be compiled and run alone. | [ADR-0002](../04-adr/0002-cpp-standard-library-only.md) |
| Unit of code | One `.cpp` file per problem, with a demo `main()` where the file has one. | [ADR-0003](../04-adr/0003-one-standalone-file-per-problem.md) |
| Layout | Topic folder, then difficulty folder. Matches the [README](../../README.md) contents table. | [ADR-0004](../04-adr/0004-topic-and-difficulty-folders.md) |
| Tests | One harness that includes solution files inside namespaces and renames their `main()`. No test framework, and no change to the solution files. | [ADR-0005](../04-adr/0005-tests-include-solution-files.md) |
| Records | Architecture decisions kept as MADR records next to the code. | [ADR-0001](../04-adr/0001-use-markdown-architectural-decision-records.md) |
| Quality goal: correctness | A test program checks 46 files, run by hand. | [§10](10-quality-requirements.md) |
| Quality goal: self-contained files | No solution includes another; each file has its own helpers. | [ADR-0003](../04-adr/0003-one-standalone-file-per-problem.md) |

## Decomposition

The repository is a flat collection, not a layered system. The top level holds the topic folders (`Array/`, `Hashing/`), the test program (`tests/`) and the notes. The [C4 container diagram](../03-c4-model/02-container.md) shows the two containers: the solution files and the test program.

## Approach inside each solution

- Most solutions show one well-known technique. Examples are two pointers, prefix sums, hash maps, Kadane's algorithm and cycle sort.
- Several problems have two or more approaches in one file, so a reader can compare them.
- Each solution uses the function or class name that the test program expects. Changing a name breaks the test program.

**Evidence:** `docs/04-adr/`, `Array/`, `Hashing/Easy/`, `tests/solutions_tests.cpp`
