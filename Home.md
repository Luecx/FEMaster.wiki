<div align="center">

# FEMaster

**A C++17 finite-element solver for structural mechanics**

[Repository](https://github.com/Luecx/FEMaster) ·
[Releases](https://github.com/Luecx/FEMaster/releases) ·
[Issues](https://github.com/Luecx/FEMaster/issues) ·
[[Compilation]]

</div>

<br>

## Features

- Linear and geometrically nonlinear static analysis
- Eigenfrequency and linear buckling analysis
- Implicit Newmark time integration
- Beam, shell, solid, truss, and point-mass elements
- Supports, couplings, connectors, ties, equations, and nonlinear contact
- Eigen-based CPU solvers
- Optional Intel oneMKL / PARDISO acceleration
- Optional NVIDIA CUDA and cuDSS solver backends
- Apple Accelerate support on macOS
- Abaqus-like input decks
- FRD, and FEMaster result output
- More things I probably missed in this list.

<br>

## Getting started

### Download FEMaster

Precompiled binaries are available from the repository releases:

**[Download the latest release](https://github.com/Luecx/FEMaster/releases/latest)**

<br>

### Compile FEMaster

FEMaster can be compiled on:

| Platform | Supported configurations |
|---|---|
| **Linux / WSL** | CPU, OpenMP, oneMKL, CUDA, cuDSS |
| **Windows** | MSVC, IntelLLVM, oneMKL, CUDA, cuDSS |
| **macOS** | Apple Clang, OpenMP, Apple Accelerate |

For dependencies, build presets, and platform-specific instructions, see:

### → [[Compilation]]

<br>

## Running FEMaster

FEMaster accepts an input deck as its positional argument:

```bash
FEMaster model.inp
```

The number of CPU threads can be specified with:

```bash
FEMaster model.inp --ncpus 8
```

An explicit output file can be selected with:

```bash
FEMaster model.inp --output results.res
```

<br>

## Input documentation

FEMaster contains built-in documentation for its input-deck keywords.

List the available documentation entries:

```bash
FEMaster --document --doc-list
```

Show the documentation for a keyword:

```bash
FEMaster --document --doc-show LOADCASE
```

Search the documentation:

```bash
FEMaster --document --doc-search shell
```

<br>

## Examples

Example models are available in the repository:

**[FEMaster examples](https://github.com/Luecx/FEMaster/tree/master/examples)**

They can be used as starting points for FEMaster input decks and for testing a local build.

<br>

## Wiki

| Page | Description |
|---|---|
| [[Compilation]] | Dependencies, CMake presets, and compilation on Linux/WSL, Windows, and macOS |

Additional pages covering the input format, elements, analyses, constraints, and solver backends can be added here as the wiki grows.

<br>

## Contributing

Bug reports, feature requests, and implementation discussions are handled through GitHub Issues:

**[Open an issue](https://github.com/Luecx/FEMaster/issues)**

Contributions can be submitted through pull requests to the main repository.

<br>

## License

FEMaster is distributed under the **MIT License**.

See the [LICENSE](https://github.com/Luecx/FEMaster/blob/master/LICENSE.txt) and [third-party notices](https://github.com/Luecx/FEMaster/blob/master/THIRD_PARTY_NOTICES.txt) for details.