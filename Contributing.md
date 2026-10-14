# Contributing

TODO: no CONTRIBUTING file, code style guide or CHANGELOG exists in the repo; the process is undocumented.

What the repo shows:
- **CI** (`.github/workflows/ci.yml`, on push to `main` and on PRs, ubuntu-24.04):
  - `test`: Debug + Release × {gcc-14, clang-18 libstdc++, clang-18 libc++}: configure, build, ctest, `cmake --install`.
  - `sanitizers`: g++-14 Debug with `-fsanitize=address,undefined`.
- Tests (`tests/`, minimal framework in `test_framework.hpp`): `core`, `math`, `io`, `special`, `special2`, `annexg`, plus `example_basic`. `test_annexg.cpp` checks every Annex G table entry for float, double and long double. Annex G behaviour is only guaranteed without `-ffast-math`-style flags. They build with `-Werror`, so warnings must be fixed.
- Version lives in `CMakeLists.txt` (`project(Quaternion VERSION 1.0.0)`).
