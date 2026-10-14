# Contributing

TODO: no CONTRIBUTING file or code style guide exists in the repo; the process is undocumented. Changes are recorded in `CHANGELOG.md` (see [[Changelog]]).

What the repo shows:
- **CI** (`.github/workflows/ci.yml`, on push to `main` and on PRs, ubuntu-24.04), 12 jobs:
  - `test`: Debug + Release × {gcc-14, clang-18 libstdc++, clang-18 libc++, clang-19 libstdc++, clang-19 libc++} (clang-19 installed from apt.llvm.org): configure, build, ctest, `cmake --install`.
  - `sanitizers`: g++-14 Debug with `-fsanitize=address,undefined`.
  - `benchmarks`: informational, `continue-on-error: true`; builds `quaternion_bench` (Release, `QUATERNION_BUILD_BENCHMARKS=ON`) and uploads `bench.json`/`bench.txt` as the `benchmark-results` artifact.
- Tests (`tests/`, minimal framework in `test_framework.hpp`): `core`, `math`, `io`, `special`, `special2`, `annexg`, plus `example_basic`. `tests/realaxis_refs.inc` (366 mpmath references, regenerate with `tests/gen/gen_realaxis.py`) is checked at 64 ε on every standard library (test `real_axis_mpmath_all_libraries`), so libc++ gets the same real-axis coverage as libstdc++. `bessel_near_zeros_and_small_k` (in `test_special2.cpp`) checks 92 mpmath references for J at and next to zeros ≤ 16 and 36 for K at |w| ≤ 8. `test_annexg.cpp` checks every Annex G table entry for float, double and long double. Annex G behaviour is only guaranteed without `-ffast-math`-style flags. They build with `-Werror`, so warnings must be fixed.
- Version lives in `CMakeLists.txt` (`project(Quaternion VERSION 1.0.0)`).
- Benchmarks: `cmake -B build-bench -DCMAKE_BUILD_TYPE=Release -DQUATERNION_BUILD_BENCHMARKS=ON`, then run `quaternion_bench` (`--min-time`, `--filter`, `--json`). CI timings come from shared runners and are indicative only.
- **Nightly mpmath fuzz** (`.github/workflows/fuzz.yml`, 4078ad7): runs every night at 06:17 UTC and on manual dispatch (Actions → *Nightly mpmath fuzz* → *Run workflow*, optional `seed` and `samples`; dispatch default 250 samples). It is a separate workflow and never blocks a merge, and it runs with GCC 14 (libstdc++) and Clang 18 (libc++).
  - `fuzz/fuzz.py` samples 22 special functions with exact binary inputs: points exactly on the real axis, \|z\| from 10⁻¹² to 400, small, negative, half-integer and large (20–100) Bessel orders (−5.5 to 100), ζ next to s = 0 and 1, and Li_s with s next to an integer. Each point goes on a random ±i/±j/±k axis.
  - `fuzz/fuzz_eval.cpp` (target `quaternion_fuzz_eval`, built with the tests) computes the values, and the script compares them with mpmath at 40 digits against per-function bounds in `BOUNDS`: 64 ε for most functions, 16 ε for Lambert W, 128 ε for Γ(a, z), 512 ε for Li_s, 64·\|s\| ε for Hurwitz ζ and 2048 ε for Bessel orders ≥ 20. Oscillatory J/Y/I/K/Airy near zeros are measured against the envelope.
  - Any excess fails the job and is listed with exact hex inputs. The seed is printed and written to the job summary, and the report is uploaded as the `fuzz-report-*` artifact. Reproduce locally with `python3 fuzz/fuzz.py --exe build/quaternion_fuzz_eval --seed S --n N`.
  - For H⁽¹⁾ with Im z ≳ 40, the script raises mpmath's working precision, because mpmath's `hankel1` loses digits there (910afaa).
