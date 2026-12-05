# Requirements Traceability Matrix

The requirements below come from the [README](../../README.md), which describes the collection, its layout and the steps to build and run it, and from the code itself where no document states a requirement. They were traced against commit `54faf11` (the last commit that changed code, on 2026-11-25) and against the repository at commit `7368345` (2026-12-05, the commit that added these docs). The matrix was rebuilt on 2026-12-06. Each requirement has an ID that is never renumbered or reused.

**Status legend:** `Implemented` (code exists and does what the requirement says) · `Partial` (some of it exists) · `Not implemented` (stated but missing in code) · `Unverified` (code exists, but reading it cannot tell whether it works) · `Removed` (dropped, kept for history).

## Functional requirements

| ID | Requirement | Source | Design | Implementation | Verification | Status |
|----|-------------|--------|--------|----------------|--------------|--------|
| FR-01 | Solve the 10 basic array problems. | `README.md` | [§5](../02-arc42/05-building-block-view.md), [ADR-0004](../04-adr/0004-topic-and-difficulty-folders.md) | `Array/Basic Array DS/` | `tests/solutions_tests.cpp` (7 of 10 files) | Implemented |
| FR-02 | Solve the 29 easy array problems. | `README.md` | [§5](../02-arc42/05-building-block-view.md), [ADR-0004](../04-adr/0004-topic-and-difficulty-folders.md) | `Array/EASY/` | `tests/solutions_tests.cpp` (19 of 29 files) | Implemented |
| FR-03 | Solve the 10 medium array problems. | Inferred from code | [§5](../02-arc42/05-building-block-view.md), [ADR-0004](../04-adr/0004-topic-and-difficulty-folders.md) | `Array/Medium/` | `tests/solutions_tests.cpp` (9 of 10 files) | Partial |
| FR-04 | Solve the 18 easy hashing problems. | `README.md` | [§5](../02-arc42/05-building-block-view.md), [ADR-0004](../04-adr/0004-topic-and-difficulty-folders.md) | `Hashing/Easy/` | `tests/solutions_tests.cpp` (11 of 18 files) | Implemented |
| FR-05 | Count the missing numbers of a range in an array. | Inferred from code (file name) | [§5](../02-arc42/05-building-block-view.md) | `Hashing/Easy/missing elements of a range in an array.cpp` | `tests/solutions_tests.cpp` | Partial |
| FR-06 | Find pairs with a given sum where the two elements are in different rows of a matrix. | Inferred from code (file name) | [§5](../02-arc42/05-building-block-view.md) | `Hashing/Easy/#Find Pair with Given sum such that elements of pair are in different rows.cpp` | None (no automated test) | Partial |
| FR-07 | Each solution file is a standalone program with its own `main()`. | `README.md` | [ADR-0003](../04-adr/0003-one-standalone-file-per-problem.md) | `Array/EASY/Sort an array in wave form.cpp`, `Hashing/Easy/Count maximum points on same line.cpp` | None (no automated test) | Partial |
| FR-08 | Each solution file explains its problem, approach and complexity in a comment block. | Inferred from code | [§8](../02-arc42/08-crosscutting-concepts.md) | `Array/EASY/Equilibrium Index.cpp` | None (no automated test) | Partial |
| FR-09 | Provide a test program that runs checks on a selection of the solutions. | `README.md` | [ADR-0005](../04-adr/0005-tests-include-solution-files.md) | `tests/solutions_tests.cpp` | `tests/solutions_tests.cpp` (the program is the test) | Implemented |
| FR-10 | Give the steps to clone, compile and run one solution, and to build and run the test program. | `README.md` | [§7](../02-arc42/07-deployment-view.md), [ADR-0002](../04-adr/0002-cpp-standard-library-only.md) | `README.md` | None (no automated test) | Implemented |
| FR-11 | The test program exits with a non-zero status when any check fails, and prints each failed check. | Inferred from code | [§6](../02-arc42/06-runtime-view.md), [§8](../02-arc42/08-crosscutting-concepts.md#testing) | `tests/solutions_tests.cpp` | None (no automated test of the exit status) | Implemented |

## Non-functional requirements

| ID | Requirement | Source | Design | Implementation | Verification | Status |
|----|-------------|--------|--------|----------------|--------------|--------|
| NFR-01 | Build a solution file alone with `g++` (GCC 7 or later recommended). | `README.md` | [ADR-0002](../04-adr/0002-cpp-standard-library-only.md) | `Array/EASY/Sort an array in wave form.cpp` (one file with a `main()`) | None (no automated test) | Partial |
| NFR-02 | Build the test program with C++17. | `README.md` | [ADR-0005](../04-adr/0005-tests-include-solution-files.md) | `tests/solutions_tests.cpp` | `tests/solutions_tests.cpp` | Unverified |
| NFR-03 | Use only the C++ standard library. | `README.md` (no other dependency named), inferred | [ADR-0002](../04-adr/0002-cpp-standard-library-only.md) | `Hashing/Easy/Max Distance Between Two Occurrences.cpp` (GCC-only header), `Hashing/Easy/Count maximum points on same line.cpp` (Boost header and GCC name for gcd) | None (no automated test) | Partial |
| NFR-04 | State the time and space complexity of each solution. | Inferred from code | [§10](../02-arc42/10-quality-requirements.md) | `Array/EASY/Duplicate within k distance in an array.cpp` | None (no automated test) | Partial |
| NFR-05 | Solutions read no files, make no network calls and hold no secrets. | Inferred from code | [§8](../02-arc42/08-crosscutting-concepts.md) | `Array/`, `Hashing/Easy/` (all solution files read) | None (no automated test) | Implemented |

## Coverage summary

| Measure | Count |
|---------|-------|
| Requirements | 16 (11 FR, 5 NFR) |
| With an automated test | 7 |
| Implemented / Partial / Not implemented / Unverified / Removed | 7 / 8 / 0 / 1 / 0 |

Solution files covered by the test program: 46 of 67. Solution files with a `main()`: 19 of 67.

## Gaps

- **No automated test:** FR-06, FR-07, FR-08, FR-10, FR-11, NFR-01, NFR-03, NFR-04 and NFR-05.
- **Stated but not implemented:** none found. The README's "each file has a `main()`" claim is partly unmet (FR-07, NFR-01).
- **Partial:** FR-03 (`Array/Medium/Sort a nearly sorted(or k sorted) array.cpp` has no code) (the nearly sorted file is empty), FR-05 (ignores the `start` and `end` arguments, R-05), FR-06 (rows not compared, R-04), FR-07 and NFR-01 (19 of 67 files have a `main()`, R-02), FR-08 (`Hashing/Easy/Remove minimum elemnts such that no common elements exist in two arrays.cpp` has no comment block), NFR-03 (four files use a non-standard header or name, R-10), NFR-04 (some files give no complexity).
- **Unverified:** NFR-02 (the test program was not built for this document, so its status is `Unverified`).
- **Test gap:** 21 of 67 solution files are not in the test program (risk R-12). They are: 3 in `Array/Basic Array DS/` (Kadane's algorithm, generating all subarrays, array reverse), 10 in `Array/EASY/`, 1 in `Array/Medium/` (the nearly sorted file), and 7 in `Hashing/Easy/`.
- **Changed in this rebuild:** FR-10 and FR-11 are new rows. No existing ID was renumbered or reused.
