# 8. Crosscutting concepts

This section describes the concepts that cut across the solution files. Each concept is either present in the code or marked not applicable.

## Authentication and authorisation

Not applicable: there are no users, accounts or protected resources.

## Persistence

Not applicable: no data is stored. All data lives in memory, in `std::vector`, `std::unordered_set` and `std::unordered_map` objects during one run.

## Configuration

Not applicable: no configuration file and no environment variable is read.

## Input and output

- Functions take their input as parameters, usually `vector<int>&` or `vector<int>`. Some functions take a raw `int arr[]` with a size.
- Some functions change their input in place, for example the sorting and rearranging functions. Some copy the input first.
- Printing happens only in the `main()` demos, through `std::cout`.
- No file is read or written by any solution.

## Error handling and validation

- Functions do not throw. They signal "no answer" with a sentinel value, such as `-1`, `0`, an empty vector or `false`.
- Input is not validated. Most functions assume a non-empty input and valid values.
- Some functions read the first or last element with no size check. Examples are the Kadane function in `Array/Basic Array DS/`, `maxProduct` in `Array/EASY/Maximum Product Subarray.cpp`, `leaders` in `Array/Basic Array DS/Leaders In an Array.cpp` and `closestToZero` in `Array/EASY/Two Sum Pair Closest to 0.cpp`. With an empty input they read outside the vector. See risk R-08 in [§11](11-risks-and-technical-debt.md).

## Arithmetic limits

Sums and products are computed in `int` in several files. Large inputs overflow (risk R-07 in [§11](11-risks-and-technical-debt.md)).

## Logging

Not applicable: there is no logging. Demo output uses `std::cout`.

## Testing

- One test program, `tests/solutions_tests.cpp`, includes 46 of the 67 solution files.
- It uses a small `CHECK` macro. It counts checks and prints the passed total, and it prints a `FAIL` line for each failed check.
- No test framework and no test runner is used. See [ADR-0005](../04-adr/0005-tests-include-solution-files.md).

## Code style and comments

- Most files start with a block comment that gives the problem, the approach and the complexity.
- No formatter or linter configuration exists in the repository. Style varies between files (inferred from reading the files).
- Names follow the problem title. The test program depends on function and class names, so they must not change.

## Internationalisation

Not applicable: comments and names are in English. Some file names use non-ASCII characters, such as curly apostrophes and an en dash.

## Reuse

Each file is self-contained. Helper functions are repeated between files. For example, the union of two arrays appears in both `Array/EASY/` and `Hashing/Easy/`. See [ADR-0003](../04-adr/0003-one-standalone-file-per-problem.md).

**Evidence:** `Array/`, `Hashing/Easy/`, `tests/solutions_tests.cpp`, `docs/04-adr/0003-one-standalone-file-per-problem.md`
