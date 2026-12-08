The source uses C++20 and CMake (minimum 3.19 in the root CMakeLists), with recursive Git submodules. The official [build workflow](https://github.com/Coder787-source/KytyPlus/blob/main/.github/workflows/build.yml) is the authoritative dependency and packaging recipe. Build from a release tag when reproducing an official binary.

```bash
git clone --recurse-submodules https://github.com/Coder787-source/KytyPlus.git
cd KytyPlus
git submodule update --init --recursive
```

## Windows x64

Install Visual Studio 2022 or Build Tools with Desktop C++ and Clang tools, CMake, Ninja, Qt 6.10.3 (MSVC 2022 x64), and `glslangValidator` (Vulkan SDK or the workflow's vcpkg path). Use an x64 Developer PowerShell with clang-cl on PATH, then configure from the root. Adjust the Qt path if needed.

```powershell
cmake -S . -B _Build/windows -G Ninja `
  -DCMAKE_BUILD_TYPE=Release `
  -DCMAKE_C_COMPILER=clang-cl `
  -DCMAKE_CXX_COMPILER=clang-cl `
  -DCMAKE_PREFIX_PATH='C:/Qt/6.10.3/msvc2022_64' `
  -DBUILD_TESTING=OFF
cmake --build _Build/windows --target launcher --parallel
cmake --install _Build/windows --prefix _Build/windows/install
```

Use `clang-cl` for the Windows configuration shown above. Run `kyty_launcher.exe` from the install tree with its bundled runtime DLLs. If configuration fails, check that `clang-cl`, `ninja` and `glslangValidator` are on PATH and that the Qt prefix contains the CMake package files.

## Linux x64

CI uses Ubuntu 24.04 and Clang. Install dependencies matching the release workflow, plus Git/CMake and Qt 6.10.3 (Linux GCC 64-bit). Example on Ubuntu:

```bash
sudo apt-get update
sudo apt-get install --no-install-recommends --yes \
  git cmake clang glslang-tools libasound2-dev libdbus-1-dev \
  libgl1-mesa-dev libpulse-dev libudev-dev libwayland-dev libx11-dev \
  libxcursor-dev libxext-dev libxfixes-dev libxi-dev libxkbcommon-dev \
  libxrandr-dev libxss-dev libxtst-dev lld ninja-build wayland-protocols \
  libedit-dev libevdev-dev libjack-dev libopenal-dev libpng-dev \
  libsdl2-dev libsndio-dev libssl-dev libvulkan-dev vulkan-validationlayers zlib1g-dev
cmake -S . -B _Build/linux -G Ninja \
  -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_C_COMPILER=clang -DCMAKE_CXX_COMPILER=clang++ \
  -DCMAKE_PREFIX_PATH="$HOME/Qt/6.10.3/gcc_64" -DBUILD_TESTING=OFF
cmake --build _Build/linux --target launcher --parallel
cmake --install _Build/linux --prefix _Build/linux/install
```

Run from the install tree. Qt plugins and runtime libraries are staged there; the official distribution also performs packaging checks.

## macOS x86-64

Install Xcode 26, Git, CMake, Qt 6.10.3 (macOS clang_64), Ninja and glslang. Apple Silicon must be able to execute x86-64 programs through Rosetta 2. Adjust your Qt installation path as necessary.

```bash
brew install glslang ninja
cmake -S . -B _Build/macos -G Ninja \
  -DCMAKE_BUILD_TYPE=Release -DCMAKE_OSX_ARCHITECTURES=x86_64 \
  -DCMAKE_C_COMPILER=clang -DCMAKE_CXX_COMPILER=clang++ \
  -DCMAKE_PREFIX_PATH="$HOME/Qt/6.10.3/macos" -DBUILD_TESTING=OFF
cmake --build _Build/macos --target launcher --parallel
cmake --install _Build/macos --prefix _Build/macos/install
```

The official macOS workflow also bundles MoltenVK, handles application packaging and signs the installed emulator with the project's JIT entitlements after RPATH fixups. A local `cmake --install` alone may not produce an identical release archive. Follow the [current workflow](https://github.com/Coder787-source/KytyPlus/blob/main/.github/workflows/build.yml) for those steps. See [macOS and MoltenVK](https://github.com/Coder787-source/KytyPlus/wiki/macOS-and-MoltenVK).

## Optional developer tests

The platform release jobs configure CMake with `BUILD_TESTING=OFF`. The macOS workflow separately checks its MoltenVK and SPIRV-Cross patches as part of driver preparation. To build and run the four CPU-side shader test targets locally, configure your chosen platform build directory with `-DBUILD_TESTING=ON`, preserving its compiler/architecture options. Example for Linux after the configuration above:

```bash
cmake -S . -B _Build/linux -DBUILD_TESTING=ON
cmake --build _Build/linux --target scalar_provenance_tests resource_materialization_tests resource_tracking_tests shader_vertex_metadata_tests --parallel 2
ctest --test-dir _Build/linux --output-on-failure --no-tests=error \
  -R '^(scalar_provenance|resource_materialization|resource_tracking|shader_vertex_metadata)$'
```

Use `_Build/windows` or `_Build/macos` for the corresponding already-configured platform. The CPU-side tests cover shader logic. For guest rendering changes, also run the affected scene on the target GPU. See [Developer Guide](https://github.com/Coder787-source/KytyPlus/wiki/Developer-Guide).
