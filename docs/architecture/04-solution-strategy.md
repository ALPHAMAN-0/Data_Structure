# 4. Solution strategy

The strategy is to keep each problem small, independent and easy to read. The repository uses the C++ standard library and a plain compiler. Each choice below links to the decision record.

| Area | Choice | Why | Decision record |
|------|--------|-----|-----------------|
| Language | C++ with the standard library | The [README](../../README.md) names a C++ compiler as the prerequisite. No other tool is needed. | [ADR-0002](../adr/0002-cpp-standard-library-only.md) |
| Build | One `g++` command per file, no build system | Each file can be compiled and run alone. | [ADR-0002](../adr/0002-cpp-standard-library-only.md) |
| Unit of code | One `.cpp` file per problem, with a `main()` demo | A reader can open one file and see the whole problem. | [ADR-0003](../adr/0003-one-standalone-file-per-problem.md) |
| Layout | Topic folder, then difficulty folder | Matches the [README](../../README.md) contents table and makes new problems easy to place. | [ADR-0004](../adr/0004-topic-and-difficulty-folders.md) |
| Tests | One harness that includes solution files inside namespaces and renames their `main()` | Tests the code as written, with no test framework and no change to the solution files. | [ADR-0005](../adr/0005-tests-include-solution-files.md) |
| Records | Architecture decisions kept as ADRs | Decisions are reviewed with the code. | [ADR-0001](../adr/0001-record-architecture-decisions.md) |

## Approach inside each solution

- Most solutions show one well-known technique. Examples are two pointers, prefix sums, hash maps, Kadane's algorithm and cycle sort.
- Several problems have two or more approaches in one file, so a reader can compare them.
- Each solution uses the function or class name that the test program expects. Changing a name breaks the test program.
