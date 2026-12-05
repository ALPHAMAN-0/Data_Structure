# C4 Level 1: System context, Data Structure Solutions

This diagram shows the collection as one box, the two kinds of people who use it, and the external systems it depends on. It is for everyone.

```mermaid
flowchart TB
    learner(["<b>Learner</b><br/>[Person]<br/>Reads, compiles and runs solutions"])
    maintainer(["<b>Maintainer</b><br/>[Person]<br/>Adds solution files and runs the test program"])
    system["<b>Data Structure Solutions</b><br/>[Software System]<br/>Solutions to data structure problems in C++"]
    gpp["<b>C++ Compiler (g++)</b><br/>[External System: GCC]<br/>Compiles solution files and the test program"]
    github["<b>GitHub</b><br/>[External System]<br/>Hosts the repository that readers clone"]

    learner -->|"Reads and runs solutions using<br/>[Terminal]"| system
    maintainer -->|"Adds solution files and runs tests using<br/>[Terminal]"| system
    system -->|"Is compiled by<br/>[g++ command line]"| gpp
    github -->|"Provides the repository to<br/>[git clone over HTTPS]"| learner

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class learner,maintainer c4person
    class system c4system
    class gpp,github c4external
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Learner | Person | Not applicable | Reads, compiles and runs solutions, as in the [README](../../README.md) |
| Maintainer | Person | Not applicable | Adds or edits solution files and runs the test program |
| Data Structure Solutions | Software system | C++ source files | Solutions to 67 data structure problems, grouped by topic and difficulty |
| C++ Compiler (g++) | External system | GCC, C++17 for the test program | Compiles one solution file, or the test program, into an executable |
| GitHub | External system | Git | Hosts the repository; the README gives the clone command |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Learner | Data Structure Solutions | Reads and runs solutions | Terminal |
| Maintainer | Data Structure Solutions | Adds solution files and runs the test program | Terminal |
| Data Structure Solutions | C++ Compiler (g++) | Is compiled by g++ | g++ command line |
| GitHub | Learner | Provides the repository | `git clone` over HTTPS |

No data store is shown. The repository stores no data, and no database or network service is used by the code (see [arc42 §3](../02-arc42/03-context-and-scope.md)).

**Evidence:** `README.md` (prerequisites, clone and build commands), `tests/solutions_tests.cpp` (test build command in its header)
