# ADR-0002: Use C++ with the standard library only and no build system

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context
The repository holds C++ solutions. The [README](../../README.md) names a C++ compiler as the only prerequisite and gives `g++` commands for one file and for the test program. The repository has no package manifest, no CMake file and no Makefile. A reader who wants to run one solution should need no install step beyond a compiler (inferred).

## Decision
We write the solutions in C++ and use the C++ standard library only. Each file is built with a plain `g++` command. We do not use a build system or an external package.

## Alternatives Considered
### Alternative 1: CMake project
- **Pros**: A standard way to build many targets.
- **Cons**: One more tool to install. One target per problem makes the file list long.
- **Why not**: The README uses one command per file (inferred).

### Alternative 2: Python solutions
- **Pros**: Short code and quick to run.
- **Cons**: The language would not match the README.
- **Why not**: The README and the code are in C++ (observed).

### Alternative 3: Third-party libraries such as Boost
- **Pros**: Ready-made helper types and functions.
- **Cons**: The reader must install the library before building.
- **Why not**: Only one file uses Boost, and the README does not mention it (observed). The repository avoids external libraries (inferred).

## Consequences
### Positive
- Each file builds with one command. No setup beyond a compiler is needed.

### Negative
- The rule is not kept everywhere. One file includes a Boost header. Three files include the GCC-only header bits/stdc++.h. One file uses the GCC name `__gcd`.

### Risks
- The GCC-only headers and names can stop some files from building on other compilers. See [risks](../architecture/11-risks-and-technical-debt.md), item R-10.
