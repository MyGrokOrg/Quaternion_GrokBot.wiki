# Setup and Installation

## Requirements
- C++23 compiler + standard library with `<format>`. CI: GCC 14 and Clang 18 and 19 (Clang 19 from apt.llvm.org), each on libstdc++ and libc++, Debug and Release, plus a sanitizer build; on Windows, MSVC 19.51 (Debug and Release) and clang-cl 22.1 (Release) with the MSVC STL. See [Supported toolchains](#supported-toolchains-from-readme-e066b5cfec8d7f) below.
- CMake ≥ 3.20 (optional; header-only).
- Comparisons against `std::` special math functions in tests only run where the library provides them (libstdc++ and the MSVC STL).

## Supported toolchains (from README, e066b5c–fec8d7f)

| Toolchain | Standard library | CI | Notes |
|---|---|---|---|
| GCC 14 | libstdc++ | Debug, Release, sanitizers, `-march=haswell` | x87 80-bit `long double` |
| Clang 18, 19 | libstdc++, libc++ | Debug, Release; Clang 18 `-march=haswell` | x87 80-bit `long double` |
| MSVC 19.51 (Visual Studio 18, toolset v145), x64 | MSVC STL, Universal CRT | Debug, Release | `long double` is `double` |
| clang-cl 22.1 (Visual Studio's LLVM), x64 | MSVC STL, Universal CRT | Release | `long double` is `double` |
| macOS (Apple Clang) | — | not tested (on hold) | |

**Windows (MSVC and clang-cl).** The CI jobs build with CMake's default Visual Studio generator on `windows-latest`; `CMAKE_CXX_STANDARD 23` becomes `/std:c++latest` (`LanguageStandard` `stdcpplatest`). Tests and the fuzz evaluator build with `/W4 /WX /permissive- /utf-8` without a warning; the headers themselves need no flags.
* **What works.** All 9 test suites pass in all three Windows jobs: core, math, io (including `std::format`), special, special2, annexg, constexpr, bitident and the example. That includes the comparisons against the MSVC STL's `std::` special math functions, all `constexpr` `static_assert`s (`if consteval` and the `std::bit_cast` helpers, which take the binary64 path for `long double`), and the Annex G special values. The transcendental-free operations give the same bits as on Linux (the glibc golden hashes), except `abs` and `normalize` in double, which call the Universal CRT's `hypot` and have their own hashes. The nightly fuzz job has an MSVC build (double); at seed 20261014 with 250 samples per function it has no failures, and every function's worst error is within 1.5× of GCC 14's at the same seed (largest ratio `atan`, 1.56 vs 1.07 ε; also `tgamma` 2.51 vs 2.11 ε, `riemann_zeta` 4.02 vs 4.29 ε, `erf` 10.1 vs 8.65 ε, `cyl_hankel_1` 62.4 vs 70.8 ε).
* **`long double` is `double`.** MSVC (and clang-cl, which follows its ABI) has no extended type, so `quaternion<long double>` is a binary64 quaternion with double accuracy, and its results equal `quaternion<double>`'s (checked bit for bit by `test_bitident` for the transcendental-free operations). The x87 code paths (Dekker products, x87 `bit_cast` layouts) are compiled out. Tests that compare against long-double references use `std::numeric_limits<T>::epsilon()`, so they run at double tolerances there; the one reference below the binary64 range (1.01e-3005) is skipped as out of range. The fuzz job checks double only on MSVC, because its long double bounds are in x87 ulps.
* **The C library's `hypot`.** The Universal CRT's `hypot` is not correctly rounded: it differs from a correctly rounded one in 370 of 200,000 float and 32,576 of 200,000 double inputs (by 1 ulp each; `test_constexpr`, seed 42). Two consequences:
  * The norm ‖v‖ of the vector part, which every elementary and special function uses, is computed on Windows by a correctly rounded three-term norm (`detail::vnorm3`: exact squares, a double-length sum and one Newton step) instead of the nested `std::hypot`. With the CRT's `hypot`, functions at large ‖v‖ inherited ‖v‖ times its error: at seed 20261014 `sinh` at ‖v‖ = 109 was 63.8 ε, `tgamma` at ‖v‖ = 25.6 69.1 ε and `riemann_zeta` at ‖v‖ = 250 486 ε; now 1.75, 2.51 and 4.02 ε. Other platforms keep `std::hypot`, unchanged.
  * `abs` and `normalize` still call `std::hypot` at run time, as on every platform. A `constexpr` `abs` (correctly rounded) differs from the runtime one in 25 of the 256 test values, by 1 ulp each (glibc: at most 16).
* **What is not tested on Windows.** Sanitizers, the benchmark job, FMA/AVX2 builds (`/arch:AVX2`) and the bit-identity comparison with the pre-constexpr header (Linux only). Other Windows toolchains (MinGW, 32-bit x86, ARM64) are not tested.

**Benchmarks.** `-DQUATERNION_BUILD_BENCHMARKS=ON` builds `quaternion_bench`, a self-contained suite with no dependencies. It covers core operations, elementary functions, and special functions, including Bessel and ζ at small and large arguments and orders. Each case is repeated until `--min-time` seconds (default 0.2) have passed, and the report gives the mean ns per call. `--filter SUBSTR` selects cases by `group/case/type`, and `--json FILE` writes the results. CI runs the suite in a non-gating job and uploads `bench.json`/`bench.txt` as the `benchmark-results` artifact. The timings come from shared runners, so treat them as indicative only.

**Nightly mpmath fuzz.** `.github/workflows/fuzz.yml` runs every night at 06:17 UTC and can also be started by hand (Actions → *Nightly mpmath fuzz* → *Run workflow*, with optional `seed` and `samples`). It is a separate workflow, so it never blocks a merge. `fuzz/fuzz.py` samples 22 special functions and the 17 elementary functions (`exp` … `atanh`) with exact binary inputs, including:
* points exactly on the real axis, and |z| from 10⁻¹² to 400;
* small, negative, half-integer and large (20–100) Bessel orders;
* ζ next to s = 0 and s = 1, and Li_s with s next to an integer;
* for the elementary functions, a tiny vector part (10⁻³⁰⁰ to 10⁻⁶, where the vector part of the result must stay relatively accurate) and points next to ±1, 0, π/2 and π.

Each point is put on a random axis ±i, ±j, ±k, or (for a quarter of the points) on the oblique axis (2, 3, 6)/7, which also exercises the axis reduction. The C++ evaluator `fuzz/fuzz_eval.cpp` (target `quaternion_fuzz_eval`, built with the tests) computes the values, and the script compares them with mpmath at 40 digits. The bounds are in `BOUNDS` in `fuzz/fuzz.py`: 16 ε for the elementary functions (64 ε for `pow`), 64 ε for most special functions, 16 ε for Lambert W, 128 ε for Γ(a, z) and the Airy functions, 512 ε for Li_s, 64·|s| ε for Hurwitz ζ, and 2048 ε for Bessel orders ≥ 20. They are relative, except where this README documents absolute accuracy: oscillatory J/Y/I/K/Airy near their zeros are measured against the envelope, and Hurwitz ζ(s, a) with Re a < 0 against its largest term |a + n|^−s. Results within a factor 2¹² of the largest finite value are not compared, because Bessel intermediates can overflow there first (e.g. Y_ν at ν ≈ 85, |z| ≈ 0.014, where Y ≈ 1.9e307 comes out as ±inf). Any excess fails the job and is listed with its exact hex inputs. The seed is printed and written to the job summary, and `python3 fuzz/fuzz.py --exe build/quaternion_fuzz_eval --seed S --n N` reproduces a run locally. It runs with GCC 14 (libstdc++), Clang 18 (libc++), and two FMA builds, GCC 14 and Clang 19 with `-march=haswell` (the job first checks that the runner has FMA and AVX2). `log` and `log10` next to |z| = 1 are listed in the report but not failed (see [FMA audit](#fma-audit)). A further job, *fma-audit*, runs `fuzz/fma_audit.py` (described there) and writes its tables to the job summary; it is informational and never fails.

```bash
cmake -B build-bench -DCMAKE_BUILD_TYPE=Release -DQUATERNION_BUILD_BENCHMARKS=ON
cmake --build build-bench --target quaternion_bench
./build-bench/quaternion_bench --filter bessel --json bessel.json
```

Consume it with CMake:

```cmake
find_package(Quaternion 1.0 REQUIRED)            # after install
# or: add_subdirectory(Quaternion_GrokBot)
target_link_libraries(app PRIVATE Quaternion::quaternion)
```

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
