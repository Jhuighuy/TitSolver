# BlueTit Solver – Agent Instructions

## Project Overview

BlueTit Solver is a multi-language CFD/SPH codebase centered on a C++26 solver
stack and built through a single top-level CMake project.

Agents should use the [unslop skill](https://raw.githubusercontent.com/cursor/plugins/refs/heads/main/pstack/skills/unslop/SKILL.md).

## Build Commands

- Standard build flow:

```bash
./build/build.sh --config Release
./build/build.sh --config Debug
./build/build.sh --config Coverage
```

- Targeted builds:

```bash
./build/build.sh --config Release --target core
./build/build.sh --config Release --target sph
./build/build.sh --config Release --target titwcsph
```

- Tests:

```bash
./build/build.sh --config Release --test
./build/build.sh --config Release --run "tit/core"
./build/build.sh --config Release --run "math" --run "vec"
./build/build.sh --config Release --long
```
