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

Eigen, Spectra, and argparse are header-only dependencies. The versions used by the FEMaster release builds can be installed with:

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

Additional dependencies are required depending on the selected build preset.

| Component | Used for | Platforms | Installation |
|---|---|---|---|
| Ninja | Ninja-based CMake builds | Linux, Windows, macOS | [Ninja](https://github.com/ninja-build/ninja/releases) |
| OpenMP | Parallel CPU loops | Linux, Windows, macOS | Compiler/runtime dependent |
| Intel oneAPI / oneMKL | MKL and PARDISO solver backend | Linux, Windows | [Intel oneAPI](https://www.intel.com/content/www/us/en/developer/tools/oneapi/oneapi-toolkit-download.html) |
| NVIDIA CUDA Toolkit | CUDA solver backends | Linux, Windows | [CUDA Toolkit](https://developer.nvidia.com/cuda-downloads) |
| NVIDIA cuDSS | GPU sparse direct solver | Linux, Windows | [cuDSS](https://developer.nvidia.com/cudss-downloads) |
| Visual Studio | MSVC compiler and Windows build tools | Windows | [Visual Studio](https://visualstudio.microsoft.com/downloads/) |
| Apple Accelerate | Accelerated linear algebra | macOS | Included with macOS / Apple SDK |
| LLVM libomp | OpenMP runtime for Apple Clang | macOS | `brew install libomp` |

---

## 3. Windows

### Available presets

| Preset | Compiler | OpenMP | oneMKL | CUDA | cuDSS |
|---|---|:---:|:---:|:---:|:---:|
| `windows-msvc` | MSVC | — | — | — | — |
| `windows-msvc-cuda` | MSVC | — | — | ✓ | — |
| `windows-msvc-cuda-cudss` | MSVC | — | — | ✓ | ✓ |
| `windows-intel` | IntelLLVM | — | — | — | — |
| `windows-intel-mkl` | IntelLLVM | — | ✓ | — | — |
| `windows-intel-mkl-omp` | IntelLLVM | ✓ | ✓ | — | — |

Configure and build using:

```powershell
cmake --preset <preset> `
    -DFEMASTER_DEPS_INCLUDE_DIR="$PWD\deps\include"

cmake --build --preset <preset>
```

For Intel oneMKL builds, initialize the oneAPI environment first:

```cmd
call "C:\Program Files (x86)\Intel\oneAPI\setvars.bat"
```

For cuDSS builds, define the installation directory before configuring:

```powershell
$env:CUDSS_DIR = "C:\path\to\cudss"
```

---

## 4. Linux / WSL

The same Linux presets can be used on native Linux systems and inside WSL.

### Available presets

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

Configure and build using:

```bash
cmake --preset <preset> \
    -DFEMASTER_DEPS_INCLUDE_DIR="$PWD/deps/include"

cmake --build --preset <preset>
```

For Intel oneMKL builds, initialize the oneAPI environment first:

```bash
source /opt/intel/oneapi/setvars.sh
```

For cuDSS builds, define the installation directory before configuring:

```bash
export CUDSS_DIR=/path/to/cudss
```

---

## 5. macOS

### Available presets

| Preset | OpenMP | Accelerate |
|---|:---:|:---:|
| `macos` | — | — |
| `macos-accelerate` | — | ✓ |
| `macos-omp` | ✓ | — |
| `macos-omp-accelerate` | ✓ | ✓ |

Configure and build using:

```bash
cmake --preset <preset> \
    -DFEMASTER_DEPS_INCLUDE_DIR="$PWD/deps/include"

cmake --build --preset <preset>
```

Apple Accelerate is part of macOS and the Apple SDK and requires no additional installation.

OpenMP with Apple Clang requires LLVM `libomp`:

```bash
brew install libomp
```

For OpenMP presets, configure with the Homebrew `libomp` installation:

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