# Building for Skyrim SE/AE 1.7.x

Skyrim 1.7.x (e.g. 1.7.104) ships a new Address Library format. SKSE refuses plugins
built against older CommonLibSSE-NG with *"must be recompiled for new address library"*,
which affects the `keyholepeekmenu.dll` shipped with Take a Peek. Rebuilding against
CommonLibSSE-NG **13.1.0** resolves the UI/Scaleform/Papyrus bindings on 1.7.x.

Changes on this branch:

- `CMakeLists.txt`: optional `KEYHOLE_COMMONLIB_ROOT` to build against a CommonLibSSE-NG
  source checkout (skipping the unused template dependencies `ryml` and `articuno` when
  set) and move generated `version.rc` after `source_group` for out-of-tree builds.
  Without `KEYHOLE_COMMONLIB_ROOT`, the original build is unchanged.
- `src/main.cpp`: replace removed `SKSEAPI` macro with `SKSEPluginLoad(...)`, pass `false`
  to `SKSE::Init(a_skse, false)` so CommonLibSSE-NG 13.x keeps the custom spdlog sink, and
  fix `#include "papyrus.h"` casing for case-sensitive filesystems.
- `src/papyrus.cpp`: fix `#include "papyrus.h"` casing.
- `cmake/cross/directxtkConfig.cmake`: header-only stand-in for `Microsoft::DirectXTK`
  so cross-builds do not need `fxc.exe`.

## With MSVC (Windows)

```powershell
git clone https://github.com/alandtse/CommonLibSSE-NG.git ../CommonLibSSE-NG
git -C ../CommonLibSSE-NG checkout --detach 12d61f3c39f7d4ba1b1ab543df2bca0e613dc747   # v13.1.0
# vcpkg: spdlog, directxtk, rapidcsv (x64-windows-static-md)
cmake -S . -B build/release -DKEYHOLE_COMMONLIB_ROOT=../CommonLibSSE-NG
cmake --build build/release --config Release
```

## Cross-compiling on macOS/Linux (clang-cl + xwin), as used for the release DLL

Tools: LLVM (`clang-cl`, `lld-link`, `llvm-rc`, `llvm-mt`), CMake, Ninja, [xwin](https://github.com/Jake-Shadle/xwin) 0.10.

```bash
xwin --accept-license --arch x86_64 splat --output ./xwin-out \
     --use-winsysroot-style --preserve-ms-arch-notation

git clone https://github.com/alandtse/CommonLibSSE-NG.git
git -C CommonLibSSE-NG checkout --detach 12d61f3c39f7d4ba1b1ab543df2bca0e613dc747
TC=$PWD/CommonLibSSE-NG/cmake/toolchain-linux-clangcl.cmake

# deps
git clone --depth 1 -b v1.17.0 https://github.com/gabime/spdlog
git clone --depth 1 -b v8.92  https://github.com/d99kris/rapidcsv
git clone --depth 1 -b v7.28  https://github.com/herumi/xbyak
git clone --depth 1 https://github.com/microsoft/DirectXTK

# spdlog must be the compiled library: header-only mode pulls <windows.h> into every TU,
# whose macros break CommonLib's REX::W32 headers.
cmake -S spdlog -B spdlog/build -G Ninja -DCMAKE_BUILD_TYPE=Release \
      -DCMAKE_TOOLCHAIN_FILE=$TC -DXWIN_SYSROOT=$PWD/xwin-out \
      -DCMAKE_MSVC_RUNTIME_LIBRARY=MultiThreadedDLL -DSPDLOG_BUILD_EXAMPLE=OFF \
      -DCMAKE_INSTALL_PREFIX=$PWD/deps-install
cmake --build spdlog/build && cmake --install spdlog/build

cmake -S jayserpa-take-a-peek-imenu-ng -B keyhole-build -G Ninja -DCMAKE_BUILD_TYPE=Release \
      -DCMAKE_TOOLCHAIN_FILE=$TC -DXWIN_SYSROOT=$PWD/xwin-out \
      -DCMAKE_MSVC_RUNTIME_LIBRARY=MultiThreadedDLL \
      -DKEYHOLE_COMMONLIB_ROOT=$PWD/CommonLibSSE-NG \
      -Dspdlog_DIR=$PWD/deps-install/lib/cmake/spdlog \
      -Ddirectxtk_DIR=$PWD/jayserpa-take-a-peek-imenu-ng/cmake/cross \
      -DDIRECTXTK_INCLUDE_DIR=$PWD/DirectXTK/Inc \
      -DRAPIDCSV_INCLUDE_DIRS=$PWD/rapidcsv/src \
      "-DCMAKE_CXX_FLAGS=-I$PWD/xbyak"
cmake --build keyhole-build
# -> keyhole-build/keyholepeekmenu.dll
```

Tested on Skyrim 1.7.104 with SKSE 2.3.1: loads (`loaded correctly`), binds Papyrus
functions (`Keyhole.IsKeyholePluginInstalled`, `OpenKeyholeMenu`, `CloseKeyholeMenu`),
and registers the `Keyhole` Scaleform menu. As the CommonLib docs note, a clean clang-cl
build proves the toolchain, not full runtime correctness; report in-game issues.
