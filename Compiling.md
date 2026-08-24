# Compilation

FEMaster uses CMake presets for the supported build configurations on Windows, Linux/WSL, and macOS.

## 1. Clone FEMaster

```bash
git clone https://github.com/Luecx/FEMaster.git
cd FEMaster
```

## 2. Dependencies

### Required dependencies

| Component | Requirement | Installation |
|---|---|---|
| Git | Required to clone FEMaster and its dependencies | [Git](https://git-scm.com/downloads) |
| CMake | Version 3.24 or newer | [CMake](https://cmake.org/download/) |
| C++ compiler | C++17 support | Platform-specific |
| Eigen | 5.0.1 | [Eigen](https://gitlab.com/libeigen/eigen) |
| Spectra | 1.0.1 | [Spectra](https://github.com/yixuan/spectra) |
| argparse | 3.2 | [argparse](https://github.com/p-ranav/argparse) |

Eigen, Spectra, and argparse are header-only dependencies. The versions used by FEMaster can be installed with:

```bash
cmake -E make_directory deps/include

git clone --depth 1 --branch 5.0.1 https://gitlab.com/libeigen/eigen.git deps/eigen
cmake -E copy_directory deps/eigen/Eigen deps/include/Eigen
cmake -E copy_directory deps/eigen/unsupported deps/include/unsupported

git clone --depth 1 --branch v1.0.1 https://github.com/yixuan/spectra.git deps/spectra
cmake -E copy_directory deps/spectra/include/Spectra deps/include/Spectra

git clone --depth 1 --branch v3.2 https://github.com/p-ranav/argparse.git deps/argparse
cmake -E copy_directory deps/argparse/include/argparse deps/include/argparse
```

This creates:

```text
deps/
└── include/
    ├── Eigen/
    ├── Spectra/
    ├── argparse/
    └── unsupported/
```

### Optional dependencies

Optional dependencies are only required when the corresponding build preset is used.

<details>
<summary><strong>Ninja</strong></summary>

Ninja is used by the Ninja-based CMake presets.

**Platforms:** Linux, Windows, macOS

Download:

[Ninja Releases](https://github.com/ninja-build/ninja/releases)

On macOS:

```bash
brew install ninja
```

</details>

<details>
<summary><strong>OpenMP</strong></summary>

OpenMP enables parallel FEMaster CPU loops.

**Platforms:** Linux, Windows, macOS

On Linux, OpenMP is usually provided by the selected compiler.

On Windows, OpenMP support depends on the selected MSVC or IntelLLVM toolchain.

On macOS, Apple Clang requires an external OpenMP runtime:

```bash
brew install libomp
```

</details>

<details>
<summary><strong>Intel oneAPI / oneMKL</strong></summary>

Intel oneMKL provides the MKL/PARDISO sparse and dense solver backend.

**Platforms:** Linux, Windows

Download:

[Intel oneAPI Toolkit](https://www.intel.com/content/www/us/en/developer/tools/oneapi/oneapi-toolkit-download.html)

Before configuring an MKL build, initialize the oneAPI environment.

Linux:

```bash
source /opt/intel/oneapi/setvars.sh
```

Windows:

```cmd
call "C:\Program Files (x86)\Intel\oneAPI\setvars.bat"
```

</details>

<details>
<summary><strong>NVIDIA CUDA Toolkit</strong></summary>

The NVIDIA CUDA Toolkit is required for CUDA-enabled FEMaster builds.

**Platforms:** Linux, Windows

Download:

[CUDA Toolkit](https://developer.nvidia.com/cuda-downloads)

</details>

<details>
<summary><strong>NVIDIA cuDSS</strong></summary>

NVIDIA cuDSS provides the GPU sparse direct solver backend.

**Platforms:** Linux, Windows

Download:

[cuDSS](https://developer.nvidia.com/cudss-downloads)

Set `CUDSS_DIR` to the cuDSS installation before configuring.

Linux:

```bash
export CUDSS_DIR=/path/to/cudss
```

Windows PowerShell:

```powershell
$env:CUDSS_DIR = "C:\path\to\cudss"
```

</details>

<details>
<summary><strong>Visual Studio</strong></summary>

Visual Studio provides the MSVC compiler and Windows build tools.

**Platform:** Windows

Download:

[Visual Studio](https://visualstudio.microsoft.com/downloads/)

Install the **Desktop development with C++** workload.

</details>

<details>
<summary><strong>Apple Accelerate</strong></summary>

Apple Accelerate provides optimized linear algebra routines for macOS.

**Platform:** macOS

Accelerate is included with macOS and the Apple SDK and requires no additional installation.

Documentation:

[Apple Accelerate](https://developer.apple.com/documentation/accelerate)

</details>

---

## 3. Compile FEMaster

<details>
<summary><strong>Windows</strong></summary>

### Windows compilation

| Preset | Compiler | OpenMP | oneMKL | CUDA | cuDSS |
|---|---|:---:|:---:|:---:|:---:|
| `windows-msvc` | MSVC | — | — | — | — |
| `windows-msvc-cuda` | MSVC | — | — | ✓ | — |
| `windows-msvc-cuda-cudss` | MSVC | — | — | ✓ | ✓ |
| `windows-intel` | IntelLLVM | — | — | — | — |
| `windows-intel-mkl` | IntelLLVM | — | ✓ | — | — |
| `windows-intel-mkl-omp` | IntelLLVM | ✓ | ✓ | — | — |

Configure and build with:

```powershell
cmake --preset <preset> `
    -DFEMASTER_DEPS_INCLUDE_DIR="$PWD\deps\include"

cmake --build --preset <preset>
```

For Intel oneMKL presets, initialize the oneAPI environment first:

```cmd
call "C:\Program Files (x86)\Intel\oneAPI\setvars.bat"
```

For cuDSS presets, define `CUDSS_DIR` before configuring:

```powershell
$env:CUDSS_DIR = "C:\path\to\cudss"
```

</details>

<details>
<summary><strong>Linux / WSL</strong></summary>

### Linux compilation

The same Linux presets can be used on native Linux systems and inside WSL.

| Preset | OpenMP | oneMKL | CUDA | cuDSS |
|---|:---:|:---:|:---:|:---:|
| `linux` | — | — | — | — |
| `linux-omp` | ✓ | — | — | — |
| `linux-profile` | — | — | — | — |
| `linux-mkl` | — | ✓ | — | — |
| `linux-mkl-omp` | ✓ | ✓ | — | — |
| `linux-cuda` | — | — | ✓ | — |
| `linux-cuda-cudss` | — | — | ✓ | ✓ |
| `linux-cuda-mkl` | — | ✓ | ✓ | — |
| `linux-cuda-mkl-omp` | ✓ | ✓ | ✓ | — |
| `linux-full` | ✓ | ✓ | ✓ | ✓ |

Configure and build with:

```bash
cmake --preset <preset> \
    -DFEMASTER_DEPS_INCLUDE_DIR="$PWD/deps/include"

cmake --build --preset <preset>
```

For Intel oneMKL presets, initialize the oneAPI environment first:

```bash
source /opt/intel/oneapi/setvars.sh
```

For cuDSS presets, define `CUDSS_DIR` before configuring:

```bash
export CUDSS_DIR=/path/to/cudss
```

</details>

<details>
<summary><strong>macOS</strong></summary>

### MacOS / ARM compilation

| Preset | OpenMP | Accelerate |
|---|:---:|:---:|
| `macos` | — | — |
| `macos-accelerate` | — | ✓ |
| `macos-omp` | ✓ | — |
| `macos-omp-accelerate` | ✓ | ✓ |

Configure and build with:

```bash
cmake --preset <preset> \
    -DFEMASTER_DEPS_INCLUDE_DIR="$PWD/deps/include"

cmake --build --preset <preset>
```

Apple Accelerate is included with macOS and the Apple SDK.

For OpenMP builds, install LLVM `libomp`:

```bash
brew install libomp
```

Then configure the OpenMP runtime:

```bash
LIBOMP_PREFIX="$(brew --prefix libomp)"

cmake --preset <preset> \
    -DFEMASTER_DEPS_INCLUDE_DIR="$PWD/deps/include" \
    -DCMAKE_PREFIX_PATH="$LIBOMP_PREFIX" \
    -DOpenMP_CXX_FLAGS="-Xpreprocessor -fopenmp -I$LIBOMP_PREFIX/include" \
    -DOpenMP_CXX_LIB_NAMES=omp \
    -DOpenMP_omp_LIBRARY="$LIBOMP_PREFIX/lib/libomp.dylib"

cmake --build --preset <preset>
```

For Apple Silicon, the target architecture can additionally be specified with:

```bash
-DCMAKE_OSX_ARCHITECTURES=arm64
```

</details>