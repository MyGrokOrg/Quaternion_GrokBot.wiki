# Setup and Installation

## Requirements
- C++23 compiler + standard library with `<format>`. Tested: GCC 14, Clang 18/19 on libstdc++ and libc++.
- CMake ≥ 3.20 (optional; header-only).
- Comparisons against `std::` special math functions in tests only run on libstdc++.

## Build, test, install
```bash
cmake -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build
ctest --test-dir build --output-on-failure
cmake --install build --prefix /your/prefix     # optional
```
Installs headers, `QuaternionTargets`, `QuaternionConfig.cmake` and `QuaternionConfigVersion.cmake` (SameMajorVersion) under `<datadir>/cmake/Quaternion`.

## Consume
```cmake
find_package(Quaternion 1.0 REQUIRED)      # after install
# or: add_subdirectory(Quaternion_GrokBot)
target_link_libraries(app PRIVATE Quaternion::quaternion)
```

## Options
| Option | Default | Meaning |
|---|---|---|
| `QUATERNION_BUILD_EXAMPLES` | ON when top-level | Build `example_basic` |
| `BUILD_TESTING` (CTest) | ON | Tests are built only when the project is top-level |

Tests compile with `-Wall -Wextra -Wpedantic -Wconversion -Werror` (MSVC: `/W4 /permissive- /utf-8`).
