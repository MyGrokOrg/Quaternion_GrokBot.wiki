# Quaternion_GrokBot

Header-only **C++23 quaternion library** (`a + bi + cj + dk`) whose API follows `std::complex`. Everything lives in namespace `quat`. CMake project `Quaternion`, version **1.0.0**. MIT license, © 2026 Craig D. Mansfield, PhD, EI.

## Purpose
Provide `quat::quaternion<T>` (`T` = `float`, `double`, `long double`) with `std::complex`-style arithmetic, value functions, transcendental functions, special functions via axis reduction (gamma, zeta, Bessel/Airy, elliptic integrals, polylog, Lambert W, incomplete gamma/beta and more), formatting, I/O, literals and structured bindings.

## Quick start
```bash
cmake -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build
ctest --test-dir build --output-on-failure
```
```cpp
#include <quaternion.hpp>
using namespace quat::literals;
quat::quaternion<double> p = 1.0 + 2.0_i + 3.0_j + 4.0_k;
auto q = quat::quaternion(0.5, -1.0, 0.25, 2.0);  // CTAD
auto r = p * q;                                   // Hamilton product
std::println("{:.3f}", exp(p));                   // (1.694,-0.790,-1.184,-1.579)
auto [w, x, y, z] = p;
```

## Pages
- [[Architecture]]
- [[Setup and Installation|Setup-and-Installation]]
- [[Usage]] (includes accuracy tables and Known limitations)
- [[Contributing]]
- [[Changelog]]
