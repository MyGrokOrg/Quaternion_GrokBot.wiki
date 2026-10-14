# Architecture

Header-only; CMake `INTERFACE` target `quaternion` (alias `Quaternion::quaternion`), requires `cxx_std_23`.

## Layout
```
include/quaternion.hpp                    umbrella: core + special functions
include/quaternion/quaternion.hpp         quaternion<T> class, operators, value & transcendental functions,
                                          tuple protocol, std::formatter, literals, stream I/O
include/quaternion/special_functions.hpp  asin..atanh, expm1, log1p, cbrt, tgamma, lgamma, digamma, beta,
                                          erf/erfc, riemann_zeta, cyl_bessel_j
cmake/QuaternionConfig.cmake.in           package config for find_package(Quaternion)
examples/basic.cpp                        built as example_basic, run as a test
tests/                                    test_core, test_math, test_io, test_special + test_framework.hpp
.github/workflows/ci.yml                  CI
```

## Core design
- `quaternion<T>` stores four `T`s (trivially copyable). All members `constexpr noexcept`; accessors `[[nodiscard]]`.
- Operators are hidden friends, for every combination of quaternion, `T` and `std::complex<T>`. `p / q` = `p * inverse(q)`; `q *= r` / `q /= r` multiply on the right.
- Cayley–Dickson construction: `quaternion(z1, z2)` = `z1 + z2·j`; complex converts implicitly.

## Function evaluation (data flow)
Write `q = a + u·θ`, with `u` the unit vector part and θ = ‖v‖.
- **Transcendentals** (`exp`, `log`, `sqrt`, `pow`, trig, hyperbolic) are closed-form on that axis and agree exactly with `std::complex` on the `i` axis; real args use the `i` axis.
- **Special functions** use *axis reduction*: evaluate a complex kernel at `a + i|v|`, then map back: `f(q) = Re f(a+i|v|) + u·Im f(a+i|v|)`. Kernels run only on the closed upper half-plane; on real-axis cuts the result is the limit from above.
- Some kernels call `std::complex` (asin, acos, asinh, acosh); others are custom (atan/atanh, gamma family with reflection, erf/erfc via Maclaurin/Lentz CF, zeta via Borwein η + functional equation, Bessel J_n via series/Miller recurrence).
- The library carries its own `long double` constants and Smith's complex division, to avoid libc++ 18/19 precision issues.

TODO: internal helper structure beyond what the README and headers describe.
