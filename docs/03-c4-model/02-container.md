# C4 Level 2: Container, Data Structure Solutions

This diagram zooms into the collection. It shows its two containers, the solution files and the test program, and how they relate to the compiler and to the people who use them. It is for technical readers.

```mermaid
flowchart TB
    learner(["<b>Learner</b><br/>[Person]"])
    maintainer(["<b>Maintainer</b><br/>[Person]"])
    gpp["<b>C++ Compiler (g++)</b><br/>[External System: GCC]"]
    subgraph boundary ["Data Structure Solutions [Software System]"]
        solutions["<b>Solution Files</b><br/>[Container: C++ source files]<br/>One standalone .cpp file per problem"]
        tests["<b>Test Program</b><br/>[Container: C++17 program]<br/>Runs checks on 46 solution files"]
    end

    learner -->|"Reads and runs one file using<br/>[g++ and terminal]"| solutions
    maintainer -->|"Runs the checks using<br/>[g++ -std=c++17]"| tests
    tests -->|"Includes each tested file in its own namespace<br/>[C++ #include]"| solutions
    gpp -->|"Compiles the files using<br/>[g++ command line]"| solutions
    gpp -->|"Compiles the test program using<br/>[g++ command line]"| tests

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class learner,maintainer c4person
    class solutions,tests c4container
    class gpp c4external
    style boundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Solution Files | Container | C++ source files, C++ standard library | One problem per file, with a comment block and, in 19 files, a demo `main()` |
| Test Program | Container | C++17 program built with `g++ -std=c++17` | Includes 46 solution files and counts the checks that pass |
| Learner | Person | Not applicable | Compiles and runs one solution file |
| Maintainer | Person | Not applicable | Edits solution files and runs the test program |
| C++ Compiler (g++) | External system | GCC | Builds the files into executables |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Learner | Solution Files | Compiles and runs one file | g++ and terminal |
| Maintainer | Test Program | Builds and runs the checks | g++ `-std=c++17` |
| Test Program | Solution Files | Includes each tested file in its own namespace | C++ `#include` |
| C++ Compiler (g++) | Solution Files | Compiles each file on its own | g++ command line |
| C++ Compiler (g++) | Test Program | Compiles the test program | g++ command line |

The solution files have no data store and no network connection. Their input and output are function parameters and `std::cout` (see [arc42 §8](../02-arc42/08-crosscutting-concepts.md)).

**Evidence:** `Array/`, `Hashing/Easy/`, `tests/solutions_tests.cpp`, `README.md`
