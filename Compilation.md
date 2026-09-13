<p>
  FEMaster uses CMake presets for the supported build configurations on Windows, Linux/WSL, and macOS.
</p>

<br>

<h1>1. Clone FEMaster</h1>

<pre><code>git clone https://github.com/Luecx/FEMaster.git
cd FEMaster</code></pre>

<br>

<h1>2. Dependencies</h1>

<details>

<summary><strong>Required dependencies</strong></summary>
<br>

<div align="center">
<table>
  <thead>
    <tr>
      <th>Component</th>
      <th>Requirement</th>
      <th>Installation</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Git</td>
      <td>Required to clone FEMaster and its dependencies</td>
      <td><a href="https://git-scm.com/downloads">Git</a></td>
    </tr>
    <tr>
      <td>CMake</td>
      <td>Version 3.24 or newer</td>
      <td><a href="https://cmake.org/download/">CMake</a></td>
    </tr>
    <tr>
      <td>C++ compiler</td>
      <td>C++17 support</td>
      <td>Platform-specific</td>
    </tr>
    <tr>
      <td>Eigen</td>
      <td>5.0.1 or higher</td>
      <td><a href="https://gitlab.com/libeigen/eigen">Eigen</a></td>
    </tr>
    <tr>
      <td>Spectra</td>
      <td>1.0.1 or higher</td>
      <td><a href="https://github.com/yixuan/spectra">Spectra</a></td>
    </tr>
    <tr>
      <td>argparse</td>
      <td>3.2 or higher</td>
      <td><a href="https://github.com/p-ranav/argparse">argparse</a></td>
    </tr>
    <tr>
      <td>LZ4</td>
      <td>Development headers and library required for FEMR compression</td>
      <td>Platform-specific; see below</td>
    </tr>
  </tbody>
</table>
</div>

<br>

<p>
  Eigen, Spectra, and argparse are header-only dependencies. Their setup is
  identical on Windows, Linux, and macOS. The versions used by FEMaster can be
  installed with:
</p>

<pre><code># Header-only dependencies — Windows, Linux, and macOS
cmake -E make_directory deps/include

git clone --depth 1 --branch 5.0.1 https://gitlab.com/libeigen/eigen.git deps/eigen
git clone --depth 1 --branch v1.0.1 https://github.com/yixuan/spectra.git deps/spectra
git clone --depth 1 --branch v3.2 https://github.com/p-ranav/argparse.git deps/argparse

cmake -E copy_directory deps/eigen/Eigen deps/include/Eigen
cmake -E copy_directory deps/eigen/unsupported deps/include/unsupported
cmake -E copy_directory deps/spectra/include/Spectra deps/include/Spectra
cmake -E copy_directory deps/argparse/include/argparse deps/include/argparse</code></pre>

<p>This creates:</p>

<pre><code>deps/
└── include/
    ├── Eigen/
    ├── Spectra/
    ├── argparse/
    └── unsupported/</code></pre>

<br>

<p><strong>LZ4</strong></p>

<p>
  LZ4 is a compiled dependency and must be installed separately. FEMaster uses
  the system installation for FEMR field-data compression. Select the
  installation instructions for the target platform below.
</p>

<p><strong>Ubuntu / Debian / WSL</strong></p>

<pre><code># Install the LZ4 development headers and library
sudo apt update
sudo apt install liblz4-dev</code></pre>

<p><strong>macOS</strong></p>

<pre><code># Install LZ4 with Homebrew
brew install lz4</code></pre>

<p><strong>Windows</strong></p>

<p>Run PowerShell as Administrator:</p>

<pre><code># Clone, build, and install LZ4 system-wide
git clone --depth 1 --branch v1.10.0 https://github.com/lz4/lz4.git deps/lz4

cmake -S deps/lz4/build/cmake -B deps/lz4-build `
    -DLZ4_BUILD_CLI=OFF

cmake --build deps/lz4-build --config Release
cmake --install deps/lz4-build --config Release</code></pre>

<p>
  The default Windows installation prefix is <code>C:\Program Files\LZ4</code>.
  When using the shared library, add <code>C:\Program Files\LZ4\bin</code> to
  <code>PATH</code> so that <code>lz4.dll</code> is available when FEMaster starts.
</p>

<br>

</details>

<br>

<details>
<summary><strong>Optional dependencies</strong></summary>

<br>

<p>
  Optional dependencies are only required when the corresponding build preset is used.
</p>

<div align="center">
<table>
  <thead>
    <tr>
      <th>Component</th>
      <th>Used for</th>
      <th>Platforms</th>
      <th>Installation</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Ninja</td>
      <td>Ninja-based CMake builds</td>
      <td>Linux, Windows, macOS</td>
      <td><a href="https://github.com/ninja-build/ninja/releases">Ninja</a></td>
    </tr>
    <tr>
      <td>OpenMP</td>
      <td>Parallel CPU loops</td>
      <td>Linux, Windows, macOS</td>
      <td>Compiler/runtime dependent</td>
    </tr>
    <tr>
      <td>Intel oneAPI / oneMKL</td>
      <td>MKL/PARDISO solver backend</td>
      <td>Linux, Windows</td>
      <td>
        <a href="https://www.intel.com/content/www/us/en/developer/tools/oneapi/oneapi-toolkit-download.html">
          Intel oneAPI
        </a>
      </td>
    </tr>
    <tr>
      <td>NVIDIA CUDA Toolkit</td>
      <td>CUDA solver backends</td>
      <td>Linux, Windows</td>
      <td><a href="https://developer.nvidia.com/cuda-downloads">CUDA Toolkit</a></td>
    </tr>
    <tr>
      <td>NVIDIA cuDSS</td>
      <td>GPU sparse direct solver</td>
      <td>Linux, Windows</td>
      <td><a href="https://developer.nvidia.com/cudss-downloads">cuDSS</a></td>
    </tr>
    <tr>
      <td>Visual Studio</td>
      <td>MSVC compiler and Windows build tools</td>
      <td>Windows</td>
      <td><a href="https://visualstudio.microsoft.com/downloads/">Visual Studio</a></td>
    </tr>
    <tr>
      <td>Apple Accelerate</td>
      <td>Accelerated linear algebra</td>
      <td>macOS</td>
      <td>Included with macOS / Apple SDK</td>
    </tr>
    <tr>
      <td>LLVM libomp</td>
      <td>OpenMP runtime for Apple Clang</td>
      <td>macOS</td>
      <td><code>brew install libomp</code></td>
    </tr>
  </tbody>
</table>
</div>

<br>

<hr>

<br>

<p><strong>Environment setup</strong></p>

<p>
  Some optional solver backends require additional environment configuration before running CMake.
</p>

<br>

<p><strong>Intel oneAPI / oneMKL</strong></p>

<p>
  For oneMKL builds, initialize the Intel oneAPI environment before configuring FEMaster.
</p>

<p><strong>Linux</strong></p>

<pre><code>source /opt/intel/oneapi/setvars.sh</code></pre>

<p><strong>Windows</strong></p>

<pre><code>call "C:\Program Files (x86)\Intel\oneAPI\setvars.bat"</code></pre>

<br>

<p><strong>NVIDIA cuDSS</strong></p>

<p>
  For cuDSS builds, set <code>CUDSS_DIR</code> to the cuDSS installation directory before configuring FEMaster.
</p>

<p><strong>Linux</strong></p>

<pre><code>export CUDSS_DIR=/path/to/cudss</code></pre>

<p><strong>Windows PowerShell</strong></p>

<pre><code>$env:CUDSS_DIR = "C:\path\to\cudss"</code></pre>

<br>

</details>

<br>

<h1>3. Compile FEMaster</h1>

<details>
<summary><strong>Windows</strong></summary>

<br>

<p><strong>Available presets</strong></p>

<div align="center">
<table>
  <thead>
    <tr>
      <th>Preset</th>
      <th>Compiler</th>
      <th>OpenMP</th>
      <th>oneMKL</th>
      <th>CUDA</th>
      <th>cuDSS</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>windows-msvc</code></td>
      <td>MSVC</td>
      <td align="center">—</td>
      <td align="center">—</td>
      <td align="center">—</td>
      <td align="center">—</td>
    </tr>
    <tr>
      <td><code>windows-msvc-cuda</code></td>
      <td>MSVC</td>
      <td align="center">—</td>
      <td align="center">—</td>
      <td align="center">✓</td>
      <td align="center">—</td>
    </tr>
    <tr>
      <td><code>windows-msvc-cuda-cudss</code></td>
      <td>MSVC</td>
      <td align="center">—</td>
      <td align="center">—</td>
      <td align="center">✓</td>
      <td align="center">✓</td>
    </tr>
    <tr>
      <td><code>windows-intel</code></td>
      <td>IntelLLVM</td>
      <td align="center">—</td>
      <td align="center">—</td>
      <td align="center">—</td>
      <td align="center">—</td>
    </tr>
    <tr>
      <td><code>windows-intel-mkl</code></td>
      <td>IntelLLVM</td>
      <td align="center">—</td>
      <td align="center">✓</td>
      <td align="center">—</td>
      <td align="center">—</td>
    </tr>
    <tr>
      <td><code>windows-intel-mkl-omp</code></td>
      <td>IntelLLVM</td>
      <td align="center">✓</td>
      <td align="center">✓</td>
      <td align="center">—</td>
      <td align="center">—</td>
    </tr>
  </tbody>
</table>
</div>

<br>

<p>Configure and build with:</p>

<pre><code>cmake --preset &lt;preset&gt; `
    -DFEMASTER_DEPS_INCLUDE_DIR="$PWD\deps\include"

cmake --build --preset &lt;preset&gt;</code></pre>

<br>

<p>
  For Intel oneMKL presets, initialize the oneAPI environment first:
</p>

<pre><code>call "C:\Program Files (x86)\Intel\oneAPI\setvars.bat"</code></pre>

<br>

<p>
  For cuDSS presets, define <code>CUDSS_DIR</code> before configuring:
</p>

<pre><code>$env:CUDSS_DIR = "C:\path\to\cudss"</code></pre>

<br>

</details>

<br>

<details>
<summary><strong>Linux / WSL</strong></summary>

<br>

<p>
  The same Linux presets can be used on native Linux systems and inside WSL.
</p>

<br>

<p><strong>Available presets</strong></p>

<div align="center">
<table>
  <thead>
    <tr>
      <th>Preset</th>
      <th>OpenMP</th>
      <th>oneMKL</th>
      <th>CUDA</th>
      <th>cuDSS</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>linux</code></td>
      <td align="center">—</td>
      <td align="center">—</td>
      <td align="center">—</td>
      <td align="center">—</td>
    </tr>
    <tr>
      <td><code>linux-omp</code></td>
      <td align="center">✓</td>
      <td align="center">—</td>
      <td align="center">—</td>
      <td align="center">—</td>
    </tr>
    <tr>
      <td><code>linux-profile</code></td>
      <td align="center">—</td>
      <td align="center">—</td>
      <td align="center">—</td>
      <td align="center">—</td>
    </tr>
    <tr>
      <td><code>linux-mkl</code></td>
      <td align="center">—</td>
      <td align="center">✓</td>
      <td align="center">—</td>
      <td align="center">—</td>
    </tr>
    <tr>
      <td><code>linux-mkl-omp</code></td>
      <td align="center">✓</td>
      <td align="center">✓</td>
      <td align="center">—</td>
      <td align="center">—</td>
    </tr>
    <tr>
      <td><code>linux-cuda</code></td>
      <td align="center">—</td>
      <td align="center">—</td>
      <td align="center">✓</td>
      <td align="center">—</td>
    </tr>
    <tr>
      <td><code>linux-cuda-cudss</code></td>
      <td align="center">—</td>
      <td align="center">—</td>
      <td align="center">✓</td>
      <td align="center">✓</td>
    </tr>
    <tr>
      <td><code>linux-cuda-mkl</code></td>
      <td align="center">—</td>
      <td align="center">✓</td>
      <td align="center">✓</td>
      <td align="center">—</td>
    </tr>
    <tr>
      <td><code>linux-cuda-mkl-omp</code></td>
      <td align="center">✓</td>
      <td align="center">✓</td>
      <td align="center">✓</td>
      <td align="center">—</td>
    </tr>
    <tr>
      <td><code>linux-full</code></td>
      <td align="center">✓</td>
      <td align="center">✓</td>
      <td align="center">✓</td>
      <td align="center">✓</td>
    </tr>
  </tbody>
</table>
</div>

<br>

<p>Configure and build with:</p>

<pre><code>cmake --preset &lt;preset&gt; \
    -DFEMASTER_DEPS_INCLUDE_DIR="$PWD/deps/include"

cmake --build --preset &lt;preset&gt;</code></pre>

<br>

<p>
  For Intel oneMKL presets, initialize the oneAPI environment first:
</p>

<pre><code>source /opt/intel/oneapi/setvars.sh</code></pre>

<br>

<p>
  For cuDSS presets, define <code>CUDSS_DIR</code> before configuring:
</p>

<pre><code>export CUDSS_DIR=/path/to/cudss</code></pre>

<br>

</details>

<br>

<details>
<summary><strong>macOS</strong></summary>

<br>

<p><strong>Available presets</strong></p>

<div align="center">
<table>
  <thead>
    <tr>
      <th>Preset</th>
      <th>OpenMP</th>
      <th>Accelerate</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>macos</code></td>
      <td align="center">—</td>
      <td align="center">—</td>
    </tr>
    <tr>
      <td><code>macos-accelerate</code></td>
      <td align="center">—</td>
      <td align="center">✓</td>
    </tr>
    <tr>
      <td><code>macos-omp</code></td>
      <td align="center">✓</td>
      <td align="center">—</td>
    </tr>
    <tr>
      <td><code>macos-omp-accelerate</code></td>
      <td align="center">✓</td>
      <td align="center">✓</td>
    </tr>
  </tbody>
</table>
</div>

<br>

<p>Configure and build with:</p>

<pre><code>cmake --preset &lt;preset&gt; \
    -DFEMASTER_DEPS_INCLUDE_DIR="$PWD/deps/include"

cmake --build --preset &lt;preset&gt;</code></pre>

<br>

<p>
  Apple Accelerate is included with macOS and the Apple SDK.
</p>

<p>
  For OpenMP builds, install LLVM <code>libomp</code>:
</p>

<pre><code>brew install libomp</code></pre>

<br>

<p>
  Then configure the OpenMP runtime:
</p>

<pre><code>LIBOMP_PREFIX="$(brew --prefix libomp)"

cmake --preset &lt;preset&gt; \
    -DFEMASTER_DEPS_INCLUDE_DIR="$PWD/deps/include" \
    -DCMAKE_PREFIX_PATH="$LIBOMP_PREFIX" \
    -DOpenMP_CXX_FLAGS="-Xpreprocessor -fopenmp -I$LIBOMP_PREFIX/include" \
    -DOpenMP_CXX_LIB_NAMES=omp \
    -DOpenMP_omp_LIBRARY="$LIBOMP_PREFIX/lib/libomp.dylib"

cmake --build --preset &lt;preset&gt;</code></pre>

<br>

<p>
  For Apple Silicon, the target architecture can additionally be specified with:
</p>

<pre><code>-DCMAKE_OSX_ARCHITECTURES=arm64</code></pre>

<br>

</details>
