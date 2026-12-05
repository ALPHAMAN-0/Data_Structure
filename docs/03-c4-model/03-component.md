# C4 Level 3: Component, inside the two containers

This page zooms into the two containers of [Level 2](02-container.md). The solution files are grouped by topic and difficulty folder. The test program is made of a few parts. It is for maintainers.

## Solution Files

```mermaid
flowchart TB
    subgraph solutionsBoundary ["Solution Files [Container: C++ source files]"]
        basic["<b>Basic Array DS</b><br/>[Component: folder of 10 files]<br/>Foundational array problems"]
        easy["<b>Array EASY</b><br/>[Component: folder of 29 files]<br/>Easy array problems"]
        medium["<b>Array Medium</b><br/>[Component: folder of 10 files]<br/>Medium array problems"]
        hashing["<b>Hashing Easy</b><br/>[Component: folder of 18 files]<br/>Easy hashing problems"]
    end

    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    class basic,easy,medium,hashing c4component
    style solutionsBoundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

### Elements

| Element | Type | Technology | Responsibility | Source path |
|---------|------|------------|----------------|-------------|
| Basic Array DS | Component | C++ source files | Foundational array problems: Kadane's algorithm, merging, subarrays, greedy choices | `Array/Basic Array DS/` |
| Array EASY | Component | C++ source files | Easy array problems: hash sets, sums, prefix sums, two pointers, sorting | `Array/EASY/` |
| Array Medium | Component | C++ source files | Medium array problems: rotated arrays, cycle sort, prefix sums with binary search | `Array/Medium/` |
| Hashing Easy | Component | C++ source files | Easy hashing problems: hash sets and maps for counting and pairs | `Hashing/Easy/` |

### Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Basic Array DS | Solution Files | Is one folder of the collection | File system |
| Array EASY | Solution Files | Is one folder of the collection | File system |
| Array Medium | Solution Files | Is one folder of the collection | File system |
| Hashing Easy | Solution Files | Is one folder of the collection | File system |

The four folders are independent: no file includes a file from another folder, so each folder can be read alone.

**Evidence:** `git ls-files` (folder listing), `Array/`, `Hashing/Easy/`

## Test Program

```mermaid
flowchart TB
    subgraph testBoundary ["Test Program [Container: C++17 program]"]
        includes["<b>Namespace Includes</b><br/>[Component: C++ #include blocks]<br/>Include 46 solution files, one namespace each"]
        renamer["<b>Main Rename</b><br/>[Component: macro]<br/>Renames each demo main() so only the test program's main() runs"]
        checker["<b>Check Counter</b><br/>[Component: CHECK macro]<br/>Counts passed and failed checks"]
    end
    solutions["<b>Solution Files</b><br/>[Container: C++ source files]"]

    includes -->|"Reads the code of<br/>[C++ #include]"| solutions
    renamer -->|"Renames main in<br/>[preprocessor]"| solutions
    checker -->|"Records each result of<br/>[CHECK macro]"| includes

    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    class solutions c4container
    class includes,renamer,checker c4component
    style testBoundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

### Elements

| Element | Type | Technology | Responsibility | Source path |
|---------|------|------------|----------------|-------------|
| Namespace Includes | Component | C++ `#include` | Includes 46 solution files, each in its own namespace, so their names do not clash | `tests/solutions_tests.cpp` |
| Main Rename | Component | `#define main solutionDemoMain` | Renames each demo `main()` so that only the test program's own `main()` is the entry point | `tests/solutions_tests.cpp` |
| Check Counter | Component | `CHECK` macro | Counts each check and prints the passed total; failed checks print a line to standard error | `tests/solutions_tests.cpp` |

### Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Namespace Includes | Solution Files | Includes the code of each tested file | C++ `#include` |
| Main Rename | Solution Files | Renames the demo `main()` of each included file | Preprocessor |
| Check Counter | Namespace Includes | Records the result of each call to a solution function | `CHECK` macro |

**Evidence:** `tests/solutions_tests.cpp`
