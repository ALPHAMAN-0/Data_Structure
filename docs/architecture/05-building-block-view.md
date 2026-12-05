# 5. Building block view

## Level 1: repository blocks

```mermaid
flowchart TD
  Repo["Data_Structure repository"]
  Array["Array collection"]
  Hashing["Hashing collection"]
  Tests["Test program"]
  Docs["Repository notes and docs"]

  Repo --> Array
  Repo --> Hashing
  Repo --> Tests
  Repo --> Docs
  Tests -->|"includes solution files"| Array
  Tests -->|"includes solution files"| Hashing
```

| Block | Responsibility | Source path |
|-------|----------------|-------------|
| Array collection | 49 standalone solutions for array problems | `Array/` |
| Hashing collection | 18 standalone solutions for hashing problems | `Hashing/Easy/` |
| Test program | Calls functions from 46 solution files and counts passed checks | `tests/solutions_tests.cpp` |
| Repository notes | Overview, usage and root notes | `README.md`, `ARCHITECTURE.md`, `CLAUDE.md`, `Array.md`, `Hashing.md`, `Instruction.md` |
| Ignore rules | Keeps build output and OS files out of git | `.gitignore` |

## Level 2: the array collection and the hashing collection

```mermaid
flowchart TD
  Array["Array topic"]
  Basic["Basic Array DS 10 files"]
  Easy["EASY 29 files"]
  Medium["Medium 10 files"]
  Hashing["Hashing topic"]
  HashEasy["Hashing Easy 18 files"]

  Array --> Basic
  Array --> Easy
  Array --> Medium
  Hashing --> HashEasy
```

| Block | Responsibility | Source path | Techniques seen in the code |
|-------|----------------|-------------|-----------------------------|
| Basic Array DS | Foundational array tasks | `Array/Basic Array DS/` | Kadane's algorithm, two pointers, merge of sorted arrays, subarray enumeration, greedy choice |
| EASY | Easy array tasks | `Array/EASY/` | Hash sets, XOR and sums, prefix and suffix sums, two pointers, sliding window, sorting, stable partition |
| Medium | Medium array tasks | `Array/Medium/` | Binary search on rotated arrays, cycle sort, prefix sums with binary search, sliding window, cycle counting |
| Hashing Easy | Easy hashing tasks | `Hashing/Easy/` | Hash sets and maps for counting, membership and pairs |

The file counts come from the repository listing. The per-folder numbers differ from the [README](../../README.md). See [risks](11-risks-and-technical-debt.md).
