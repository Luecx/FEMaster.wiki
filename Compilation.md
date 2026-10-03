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
      <td>C/C++ compiler</td>
      <td>C support for LZ4 and C++17 support for FEMaster</td>
      <td>Platform-specific</td>
    </tr>
    <tr>
      <td>Eigen</td>
      <td>5.0.1, fetched by CMake</td>
      <td><a href="https://gitlab.com/libeigen/eigen">Eigen</a></td>
    </tr>
    <tr>
      <td>Spectra</td>
      <td>1.2.0, fetched by CMake</td>
      <td><a href="https://github.com/yixuan/spectra">Spectra</a></td>
    </tr>
    <tr>
      <td>argparse</td>
      <td>3.2, fetched by CMake</td>
      <td><a href="https://github.com/p-ranav/argparse">argparse</a></td>
    </tr>
    <tr>
      <td>LZ4</td>
      <td>1.10.0, fetched and built by CMake for FEMR compression</td>
      <td>No separate installation required</td>
    </tr>
  </tbody>
</table>
</div>

<br>

<p>
  CMake downloads the pinned Eigen, Spectra, argparse, and LZ4 sources through
  FetchContent during configuration. Eigen, Spectra, and argparse are header-only;
  LZ4 is built as a static library with FEMaster. No manual cloning, copying,
  system LZ4 installation, or LZ4 runtime DLL is required.
</p>

<p>
  The first configuration needs network access. Dependencies are stored under
  <code>build/&lt;preset&gt;/_deps</code> by default and reused on subsequent
  configurations. The exact versions for the checked-out revision are defined
  in <code>CMakeLists.txt</code>. GoogleTest is fetched only when
  <code>FEMASTER_BUILD_TESTS=ON</code>.
</p>

<p>
  For predownloaded source trees, use FetchContent overrides. For example:
</p>

<pre><code>cmake --preset &lt;preset&gt; -DFETCHCONTENT_SOURCE_DIR_EIGEN=/path/to/eigen</code></pre>

<p>
  Equivalent overrides are available for <code>SPECTRA</code>,
  <code>ARGPARSE</code>, <code>LZ4</code>, and <code>GOOGLETEST</code>.
  Supply every required source tree when configuring without network access.
  <code>FETCHCONTENT_BASE_DIR</code> changes the dependency download directory.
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

<pre><code>cmake --preset &lt;preset&gt;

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

<pre><code>cmake --preset &lt;preset&gt;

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

<pre><code>cmake --preset &lt;preset&gt;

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

<br>

<h1>4. Build output and version</h1>

<p>
  Preset builds place the executable in <code>build/&lt;preset&gt;/bin/FEMaster</code>
  (or <code>FEMaster.exe</code> on Windows). Multi-configuration builds use a
  configuration subdirectory, such as <code>bin/Release</code>.
</p>

<p>
  CMake reads the project version directly from <code>src/core/version.h</code>.
  The automatic patch-version workflow updates this header; manual version
  changes also belong there. CMake reconfigures when the header changes, keeping
  the build summary and executable version in sync.
</p>

<p>
  With <code>FEMASTER_STATIC_RUNTIME=ON</code>, Windows builds use the same static
  compiler runtime for FEMaster and its compiled dependencies. No separate
  runtime setting is needed for LZ4 or GoogleTest.
</p>
