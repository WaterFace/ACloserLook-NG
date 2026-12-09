# Building for Skyrim SE/AE 1.7.x

Skyrim 1.7.x (e.g. 1.7.104) ships a new Address Library format. Rebuilding against
**CommonLibSSE-NG 13.1.0** resolves the `FirstPersonState`, `HorseCameraState`, and
`ThirdPersonState` vtable hooks (`Update`, slot `0x3`) on 1.7.x cleanly.

Changes on this branch:

- `CMakeLists.txt`: optional `ACL_COMMONLIB_ROOT` to build against a CommonLibSSE-NG
  source checkout and move generated `version.rc` after `source_group` for out-of-tree
  builds (original vcpkg build unchanged when unset).
- `src/main.cpp`: pass `false` to `SKSE::Init(a_skse, false)` to keep the custom spdlog sink, and cast `kSerializationVersion` / use `{}` placeholders in spdlog error calls for modern fmt compatibility.
- `cmake/cross/directxtkConfig.cmake`: header-only stand-in for `Microsoft::DirectXTK`.

## Cross-compiling on macOS/Linux (clang-cl + xwin), as used for the release DLL

```bash
TC=$PWD/CommonLibSSE-NG/cmake/toolchain-linux-clangcl.cmake
cmake -S ACloserLook-NG -B acl-build -G Ninja -DCMAKE_BUILD_TYPE=Release \
      -DCMAKE_TOOLCHAIN_FILE=$TC -DXWIN_SYSROOT=$PWD/xwin-out \
      -DCMAKE_MSVC_RUNTIME_LIBRARY=MultiThreadedDLL \
      -DACL_COMMONLIB_ROOT=$PWD/CommonLibSSE-NG \
      -Dspdlog_DIR=$PWD/deps-install/lib/cmake/spdlog \
      -Ddirectxtk_DIR=$PWD/ACloserLook-NG/cmake/cross \
      -DDIRECTXTK_INCLUDE_DIR=$PWD/DirectXTK/Inc \
      -DRAPIDCSV_INCLUDE_DIRS=$PWD/rapidcsv/src \
      "-DCMAKE_CXX_FLAGS=-I$PWD/xbyak"
cmake --build acl-build
# -> acl-build/ACloserLook-NG.dll
```

Tested live on Skyrim 1.7.104 with SKSE 2.3.1: loads (`loaded correctly`), installs all
three camera state hooks (`FirstPersonStateEx`, `HorseCameraStateEx`, `ThirdPersonStateEx`),
and registers Papyrus/Input handlers cleanly.
