# Contributing

TODO: no CONTRIBUTING file, code style guide or CHANGELOG exists in the repo; the process is undocumented.

What the repo shows:
- **CI** (`.github/workflows/ci.yml`, on push to `main` and on PRs, ubuntu-24.04), 12 jobs:
  - `test`: Debug + Release × {gcc-14, clang-18 libstdc++, clang-18 libc++, clang-19 libstdc++, clang-19 libc++} (clang-19 installed from apt.llvm.org): configure, build, ctest, `cmake --install`.
  - `sanitizers`: g++-14 Debug with `-fsanitize=address,undefined`.
  - `benchmarks`: informational, `continue-on-error: true`; builds `quaternion_bench` (Release, `QUATERNION_BUILD_BENCHMARKS=ON`) and uploads `bench.json`/`bench.txt` as the `benchmark-results` artifact.
- Tests (`tests/`, minimal framework in `test_framework.hpp`): `core`, `math`, `io`, `special`, `special2`, `annexg`, plus `example_basic`. `tests/realaxis_refs.inc` (366 mpmath references, regenerate with `tests/gen/gen_realaxis.py`) is checked at 64 ε on every standard library (test `real_axis_mpmath_all_libraries`), so libc++ gets the same real-axis coverage as libstdc++. `bessel_near_zeros_and_small_k` (in `test_special2.cpp`) checks 92 mpmath references for J at and next to zeros ≤ 16 and 36 for K at |w| ≤ 8. `test_annexg.cpp` checks every Annex G table entry for float, double and long double. Annex G behaviour is only guaranteed without `-ffast-math`-style flags. They build with `-Werror`, so warnings must be fixed.
- Version lives in `CMakeLists.txt` (`project(Quaternion VERSION 1.0.0)`).
- Benchmarks: `cmake -B build-bench -DCMAKE_BUILD_TYPE=Release -DQUATERNION_BUILD_BENCHMARKS=ON`, then run `quaternion_bench` (`--min-time`, `--filter`, `--json`). CI timings come from shared runners and are indicative only.
