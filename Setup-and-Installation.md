# Setup and Installation

## Requirements
- C++23 compiler + standard library with `<format>`. CI: GCC 14 and Clang 18 and 19 (Clang 19 from apt.llvm.org), each on libstdc++ and libc++, Debug and Release, plus a sanitizer build.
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
| `QUATERNION_BUILD_BENCHMARKS` | OFF | Build `quaternion_bench` (`bench/bench.cpp`) |
| `BUILD_TESTING` (CTest) | ON | Tests are built only when the project is top-level |

## Benchmarks

**Benchmarks.** `-DQUATERNION_BUILD_BENCHMARKS=ON` builds `quaternion_bench`, a self-contained suite with no dependencies. It covers core operations, elementary functions, and special functions, including Bessel and ζ at small and large arguments and orders. Each case is repeated until `--min-time` seconds (default 0.2) have passed, and the report gives the mean ns per call. `--filter SUBSTR` selects cases by `group/case/type`, and `--json FILE` writes the results. CI runs the suite in a non-gating job and uploads `bench.json`/`bench.txt` as the `benchmark-results` artifact. The timings come from shared runners, so treat them as indicative only.

```bash
cmake -B build-bench -DCMAKE_BUILD_TYPE=Release -DQUATERNION_BUILD_BENCHMARKS=ON
cmake --build build-bench --target quaternion_bench
./build-bench/quaternion_bench --filter bessel --json bessel.json
```

Tests compile with `-Wall -Wextra -Wpedantic -Wconversion -Werror` (MSVC: `/W4 /permissive- /utf-8`).
