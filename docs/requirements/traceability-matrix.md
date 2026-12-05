# Requirements traceability matrix

**Last reviewed:** 2026-12-05

## 1. Sources and status legend

**Sources.** The requirements come from the [README](../../README.md), which describes the collection, the file layout and the steps to build and run it. The rest come from the code itself. Each row says which. "Inferred from code" means that no document states the requirement, and it is read from the files.

**Status legend**

| Status | Meaning |
|--------|---------|
| `Implemented` | The code does what the requirement says, as far as static reading shows. |
| `Partial` | Some of the requirement is met. The gap is described in the row or in section 4. |
| `Not implemented` | The requirement is described, but the code is missing. |
| `Unverified` | Static reading cannot tell whether the requirement holds, for example because it needs a compiler run. |

**Verification.** No test program was built or run for this document. A test file in the Verification column means the test exists, not that it passes.

## 2. Requirements

| ID | Requirement | Source | Design (arc42 / ADR) | Implementation | Verification | Status |
|----|-------------|--------|----------------------|----------------|--------------|--------|
| FR-01 | Solve the 10 basic array problems. | `README.md` | [§5](../architecture/05-building-block-view.md) | `Array/Basic Array DS/` | `tests/solutions_tests.cpp` (7 of 10 files) | Implemented |
| FR-02 | Solve the 29 easy array problems. | `README.md` | [§5](../architecture/05-building-block-view.md), [ADR-0004](../adr/0004-topic-and-difficulty-folders.md) | `Array/EASY/` | `tests/solutions_tests.cpp` (19 of 29 files) | Implemented |
| FR-03 | Solve the 10 medium array problems. | Inferred from code | [§5](../architecture/05-building-block-view.md), [ADR-0004](../adr/0004-topic-and-difficulty-folders.md) | `Array/Medium/` | `tests/solutions_tests.cpp` (9 of 10 files) | Partial: `Array/Medium/Sort a nearly sorted(or k sorted) array.cpp` has no code |
| FR-04 | Solve the 18 easy hashing problems. | `README.md` | [§5](../architecture/05-building-block-view.md), [ADR-0004](../adr/0004-topic-and-difficulty-folders.md) | `Hashing/Easy/` | `tests/solutions_tests.cpp` (11 of 18 files) | Implemented |
| FR-05 | Count the missing numbers of a range in an array. | Inferred from code (file name) | [§5](../architecture/05-building-block-view.md) | `Hashing/Easy/missing elements of a range in an array.cpp` | `tests/solutions_tests.cpp` | Partial: ignores the `start` and `end` arguments |
| FR-06 | Find pairs with a given sum where the two elements are in different rows of a matrix. | Inferred from code (file name) | [§5](../architecture/05-building-block-view.md) | `Hashing/Easy/#Find Pair with Given sum such that elements of pair are in different rows.cpp` | None (no automated test) | Partial: rows are not compared |
| FR-07 | Each solution file is a standalone program with its own `main()`. | `README.md` | [ADR-0003](../adr/0003-one-standalone-file-per-problem.md) | `Array/EASY/Sort an array in wave form.cpp`, `Hashing/Easy/Count maximum points on same line.cpp` | None (no automated test) | Partial: 19 of 67 files have a `main()` |
| FR-08 | Each solution file explains its problem, approach and complexity in a comment block. | Inferred from code | [§8](../architecture/08-crosscutting-concepts.md) | `Array/EASY/Equilibrium Index.cpp` | None (no automated test) | Partial: most files do this, some do not |
| FR-09 | Provide a test program that runs checks on a selection of the solutions. | `README.md` | [ADR-0005](../adr/0005-tests-include-solution-files.md) | `tests/solutions_tests.cpp` | `tests/solutions_tests.cpp` (the program is the test) | Implemented |
| NFR-01 | Build a solution file alone with `g++` (GCC 7 or later recommended). | `README.md` | [ADR-0002](../adr/0002-cpp-standard-library-only.md) | `Array/EASY/Sort an array in wave form.cpp` (one file with a `main()`) | None (no automated test) | Partial: only files with `main()` link into a program |
| NFR-02 | Build the test program with C++17. | `README.md` | [ADR-0005](../adr/0005-tests-include-solution-files.md) | `tests/solutions_tests.cpp` | `tests/solutions_tests.cpp` | Unverified: not built for this document |
| NFR-03 | Use only the C++ standard library. | `README.md` (no other dependency named), inferred | [ADR-0002](../adr/0002-cpp-standard-library-only.md) | `Hashing/Easy/Max Distance Between Two Occurrences.cpp` (bits/stdc++.h), `Hashing/Easy/Count maximum points on same line.cpp` (Boost header and `__gcd`) | None (no automated test) | Partial: exceptions listed in [risks](../architecture/11-risks-and-technical-debt.md), R-10 |
| NFR-04 | State the time and space complexity of each solution. | Inferred from code | [§10](../architecture/10-quality-requirements.md) | `Array/EASY/Duplicate within k distance in an array.cpp` | None (no automated test) | Partial: many files do this, some do not |
| NFR-05 | Solutions read no files, make no network calls and hold no secrets. | Inferred from code | [§8](../architecture/08-crosscutting-concepts.md) | `Array/` and `Hashing/Easy/` (all solution files read) | None (no automated test) | Implemented: static reading found none |

## 3. Coverage summary

- Requirements: 14 in total, 9 functional (FR) and 5 non-functional (NFR).
- Status: 5 `Implemented`, 8 `Partial`, 1 `Unverified`, 0 `Not implemented`.
- Automated tests: 7 requirements have a test file in the Verification column: FR-01, FR-02, FR-03, FR-04, FR-05, FR-09 and NFR-02. None of these tests was run for this document.
- Solution files covered by the test program: 46 of 67.
- Solution files with a `main()`: 19 of 67.

## 4. Gaps

**Requirements without an automated test:** FR-06, FR-07, FR-08, NFR-01, NFR-03, NFR-04 and NFR-05.

**Solution files not covered by the test program (21):**

- `Array/Basic Array DS/`: Kadane's algorithm, generating all subarrays, and array reverse.
- `Array/EASY/`: 10 files. They are the two rearrange-even-odd files, the two distinct-elements files, the two sum-of-subarrays files, the union of two arrays, the missing-number file with the misspelled name, the segregate even and odd file, and the rearrange positive and negative file with the `***` name.
- `Array/Medium/`: the nearly sorted file.
- `Hashing/Easy/`: 7 files. They are the intersection of arrays, the maximum distance between occurrences, the maximum points on one line, the only repeating from 1 to n-1, the two-sum existence check, the pair search in different rows, and the duplicate within k distance.

**Documented features missing from the code:**

- `Array/Medium/Sort a nearly sorted(or k sorted) array.cpp` is in the repository but has no code. See FR-03.
- The [README](../../README.md) says each file has a `main()`. 48 files do not. See FR-07 and R-02 in the [risks](../architecture/11-risks-and-technical-debt.md).
- The "different rows" pair search does not compare rows. See FR-06.
- The range count ignores its bounds. See FR-05.
