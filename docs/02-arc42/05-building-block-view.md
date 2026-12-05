# 5. Building block view

This section shows the building blocks of the repository. The diagrams are in the C4 model: [Level 2, containers](../03-c4-model/02-container.md) and [Level 3, components](../03-c4-model/03-component.md).

## Level 1: repository blocks

The whole repository is made of the solution files, the test program and the notes. The [C4 Level 2 page](../03-c4-model/02-container.md) draws these as containers.

| Building block | Responsibility | Source path |
|----------------|----------------|-------------|
| Array collection | 49 standalone solutions for array problems | `Array/` |
| Hashing collection | 18 standalone solutions for hashing problems | `Hashing/Easy/` |
| Test program | Includes 46 solution files, calls their functions and counts passed checks | `tests/solutions_tests.cpp` |
| Repository notes | Overview, usage and root notes | `README.md`, `ARCHITECTURE.md`, `CLAUDE.md`, `Array.md`, `Hashing.md`, `Instruction.md` |
| Ignore rules | Keeps build output and OS files out of git | `.gitignore` |
| Documentation | The five pillars of this documentation | `docs/` |

## Level 2: the array collection and the hashing collection

The solution files are grouped by topic and difficulty. The [C4 Level 3 page](../03-c4-model/03-component.md) draws these folders as components.

| Building block | Responsibility | Source path | Techniques seen in the code |
|----------------|----------------|-------------|-----------------------------|
| Basic Array DS | Foundational array tasks (10 files) | `Array/Basic Array DS/` | Kadane's algorithm, two pointers, merge of sorted arrays, subarray enumeration, greedy choice |
| EASY | Easy array tasks (29 files) | `Array/EASY/` | Hash sets, XOR and sums, prefix and suffix sums, two pointers, sliding window, sorting, stable partition |
| Medium | Medium array tasks (10 files) | `Array/Medium/` | Binary search on rotated arrays, cycle sort, prefix sums with binary search, sliding window, cycle counting |
| Hashing Easy | Easy hashing tasks (18 files) | `Hashing/Easy/` | Hash sets and maps for counting, membership and pairs |

## Level 2: the test program

The test program has three parts: the namespace includes, the main-rename macro and the check counter. They are described in [C4 Level 3, Test Program](../03-c4-model/03-component.md#test-program). The test program calls functions from 46 files. The 21 files it does not include are listed in [risk R-12](11-risks-and-technical-debt.md).

## Important interfaces

- **Function calls from the test program to the solution files.** The test program includes each solution file inside its own namespace and calls its functions directly. The function names are the interface, so renaming a function breaks the test program.
- **No interface between solution files.** No solution file includes another (checked by reading the includes).
- **Standard output.** Demo `main()` functions print their results to `std::cout`.

**Evidence:** `git ls-files`, `tests/solutions_tests.cpp`, `README.md`, `ARCHITECTURE.md`
