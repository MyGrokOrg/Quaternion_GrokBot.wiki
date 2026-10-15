# Setup and Installation

## Requirements
- C++23 compiler + standard library with `<format>`. CI: GCC 14 and Clang 18 and 19 (Clang 19 from apt.llvm.org), each on libstdc++ and libc++, Debug and Release, plus a sanitizer build; on Windows, MSVC 19.51 (Debug and Release) and clang-cl 22.1 (Release) with the MSVC STL on x64 and ARM64, plus `/arch:AVX2` builds; MSVC `/fp:fast` is not supported. See [Supported toolchains](#supported-toolchains-from-readme-e066b5c734ed05) below.
- CMake ≥ 3.20 (optional; header-only).
- Comparisons against `std::` special math functions in tests only run where the library provides them (libstdc++ and the MSVC STL).

## Supported toolchains (from README, e066b5c–734ed05)

| Toolchain | Standard library | CI | Notes |
|---|---|---|---|
| GCC 14 | libstdc++ | Debug, Release, sanitizers, `-march=haswell` | x87 80-bit `long double` |
| Clang 18, 19 | libstdc++, libc++ | Debug, Release; Clang 18 `-march=haswell` | x87 80-bit `long double` |
| MSVC 19.51 (Visual Studio 18, toolset v145), x64 | MSVC STL, Universal CRT | Debug, Release; Release `/arch:AVX2` and `/arch:AVX2 /fp:contract` | `long double` is `double` |
| MSVC 19.51, ARM64 | MSVC STL, Universal CRT | Debug, Release | `long double` is `double` |
| clang-cl 22.1 (Visual Studio's LLVM), x64 and ARM64 | MSVC STL, Universal CRT | Release; x64 also `/arch:AVX2` | `long double` is `double` |
| macOS (Apple Clang) | — | not tested (on hold) | |

**Windows (MSVC and clang-cl).** The CI jobs build with CMake's default Visual Studio generator, x64 on `windows-latest` and ARM64 natively on `windows-11-arm`; `CMAKE_CXX_STANDARD 23` becomes `/std:c++latest` (`LanguageStandard` `stdcpplatest`). Tests and the fuzz evaluator build with `/W4 /WX /permissive- /utf-8` without a warning; the headers themselves need no flags.
* **What works.** All 9 test suites pass in all nine Windows jobs (x64: MSVC Debug and Release, clang-cl, MSVC `/arch:AVX2`, MSVC `/arch:AVX2 /fp:contract`, clang-cl `/arch:AVX2`; ARM64: MSVC Debug and Release, clang-cl): core, math, io (including `std::format`), special, special2, annexg, constexpr, bitident and the example. That includes the comparisons against the MSVC STL's `std::` special math functions, all `constexpr` `static_assert`s (`if consteval` and the `std::bit_cast` helpers, which take the binary64 path for `long double`), and the Annex G special values. The transcendental-free operations give the same bits as on Linux (the glibc golden hashes) in every build that does not contract, except `abs` and `normalize` in double, which call the Universal CRT's `hypot` and have their own hashes (one set for x64, another for ARM64). The nightly fuzz workflow has five Windows builds (double): MSVC, MSVC `/arch:AVX2 /fp:contract` and clang-cl `/arch:AVX2` on x64, MSVC and clang-cl on ARM64. At seed 20261014 with 250 samples per function none has a failure, and every function's worst error is within 1.4× of the plain MSVC build's (largest ratio `expint` in MSVC `/arch:AVX2 /fp:contract`, 9.18 vs 6.68 ε) and within 1.8× of GCC 14's (largest ratio `log`, 1.62 vs 0.907 ε, at z ≈ 1.571 + 0.00057i, the same in all five; also `tgamma` 2.51 vs 2.11 ε, `riemann_zeta` 4.02 vs 4.29 ε, `erf` 10.1 vs 8.65 ε and `cyl_hankel_1` 62.4 vs 70.8 ε for plain MSVC).
* **`long double` is `double`.** MSVC (and clang-cl, which follows its ABI) has no extended type, so `quaternion<long double>` is a binary64 quaternion with double accuracy, and its results equal `quaternion<double>`'s (checked bit for bit by `test_bitident` for the transcendental-free operations). The x87 code paths (Dekker products, x87 `bit_cast` layouts) are compiled out. Tests that compare against long-double references use `std::numeric_limits<T>::epsilon()`, so they run at double tolerances there; the one reference below the binary64 range (1.01e-3005) is skipped as out of range. The fuzz job checks double only on MSVC, because its long double bounds are in x87 ulps.
* **The C library's `hypot`.** The Universal CRT's `hypot` is not correctly rounded: it differs from a correctly rounded one in 370 of 200,000 float and 32,576 of 200,000 double inputs on x64 (also with `/arch:AVX2`), and in 370 and 29,052 on ARM64 (by 1 ulp each; `test_constexpr`, seed 42). Two consequences:
  * The norm ‖v‖ of the vector part, which every elementary and special function uses, is computed on Windows by a correctly rounded three-term norm (`detail::vnorm3`: exact squares, a double-length sum and one Newton step) instead of the nested `std::hypot`. With the CRT's `hypot`, functions at large ‖v‖ inherited ‖v‖ times its error: at seed 20261014 `sinh` at ‖v‖ = 109 was 63.8 ε, `tgamma` at ‖v‖ = 25.6 69.1 ε and `riemann_zeta` at ‖v‖ = 250 486 ε; now 1.75, 2.51 and 4.02 ε. Other platforms keep `std::hypot`, unchanged.
  * `abs` and `normalize` still call `std::hypot` at run time, as on every platform. A `constexpr` `abs` (correctly rounded) differs from the runtime one in 25 of the 256 test values on x64 and 23 on ARM64, by 1 ulp each (glibc: at most 16).
* **FMA contraction (`/arch:AVX2`, ARM64).** Contraction depends on the compiler, not only on the instruction set:
  * MSVC does not contract by default (Visual Studio 2022 and later), not even with `/arch:AVX2`: those builds give exactly the bits of the plain MSVC build. With `/arch:AVX2` the library's exact products (`log` near |z| = 1) use `std::fma`, because MSVC defines `__AVX2__`.
  * MSVC with `/fp:contract` (x64 and ARM64) fuses multiply-adds across statements and inlined calls, which broke the double-length arithmetic of the special functions. Before the fix, at seed 20261014 (250 samples per function, double) the fuzz run had 88 failures on x64 and 89 on ARM64 (`cyl_bessel_j` 1.33e5 and 1.02e5 ε, `sph_bessel` 4.71e4 ε, `riemann_zeta` 1.19e3 ε, `cyl_bessel_j_int` 1.17e3 ε, `cyl_bessel_i` 871 and 968 ε, `airy_bi` 209 ε on ARM64), and 3 test suites failed (281 checks). The headers now compile their own code with `#pragma fp_contract(off)` when `_M_FP_CONTRACT` is defined and turn it back on at their end, so the user's code is still contracted. With it the fuzz runs have 0 failures (`cyl_bessel_j` 24.7, `sph_bessel` 8.13 and 8.88, `riemann_zeta` 4.02, `cyl_bessel_j_int` 64.1, `cyl_bessel_i` 22.8, `airy_bi` 32.7 ε), all 9 suites pass, and the transcendental-free operations match the glibc goldens.
  * clang-cl contracts within an expression by default with `/arch:AVX2` and on ARM64 (as Clang does with `-march=haswell` or on AArch64). The library needs no change there: all 9 suites pass, and the fuzz runs have 0 failures with worst errors within 1.32× of plain MSVC's. The golden hashes are skipped in those builds, as in the Linux FMA builds; with `-ffp-contract=off` they match.
  * `/fp:fast` is not supported (like `-ffast-math`): `test_constexpr`'s `static_assert`s fail to compile with it (C2607).
* **Bit identity on Windows.** The CI jobs *bit-identity (windows x64)* and *bit-identity (windows arm64)* run `tests/bitident/windows.py`, the Windows counterpart of the haswell job. It builds `tests/bitident/dump.cpp` at `/O2` against the pre-constexpr header (91cad1a) and the current one and compares the raw bits, and compares the canonical hashes with the Linux goldens and across builds. Builds: x64 MSVC, MSVC `/arch:AVX2`, MSVC `/arch:AVX2 /fp:contract`, clang-cl, clang-cl `/arch:AVX2`, clang-cl `/arch:AVX2 -ffp-contract=off`; ARM64 MSVC, MSVC `/fp:contract`, clang-cl, clang-cl `-ffp-contract=off`. Results:
  * Old and new header give identical bits in every build except MSVC `/fp:contract`, where the old header's code was contracted and the new header's is not (30 of the 45 hashes differ; that is the fix above, not a change on other compilers).
  * Every non-contracting build matches the glibc goldens (45 hashes per build; double `abs`/`normalize` against the Universal CRT's own hashes). MSVC `/arch:AVX2` and `/arch:AVX2 /fp:contract` are bit-identical to plain MSVC.
  * clang-cl `/arch:AVX2` and clang-cl on ARM64 contract: 30 of the 45 hashes differ from the non-contracting builds (products, division, inverse, dot/cross, integer powers), as on Linux with `-march=haswell`. All other operations, and `abs` and `normalize`, are identical.
* **What is not tested on Windows.** Sanitizers and the benchmark job. Other Windows toolchains (MinGW, 32-bit x86) are not tested. Nothing is tested with `/arch:AVX512` or on ARM64EC.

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
