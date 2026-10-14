# Usage

`#include <quaternion.hpp>` for everything, or `<quaternion/quaternion.hpp>` for the core only.

## Construction and access
```cpp
using namespace quat::literals;
quat::quaternion<double> p = 1.0 + 2.0_i + 3.0_j + 4.0_k;
quat::quaternion<double> c{std::complex<double>{1,2}, {3,4}};  // (1,2,3,4)
p.real(); p.unreal(); p.w(); p.x(); p.R_component_1(); p.C_component_1(); p.get<2>();
auto [w, x, y, z] = p;
```
Literals: `_i _j _k` (double), `_if _jf _kf` (float), `_il _jl _kl` (long double); integer or floating.

## Functions
- Value: `real`, `unreal`, `abs`, `arg`, `norm`, `conj`, `proj`, `polar(rho, theta[, axis])`, `inverse`, `dot`, `cross`, `normalize`.
- Transcendental: `exp`, `log`, `log10`, `sqrt`, `pow` (int / real / quaternion / complex), `sin cos tan`, `sinh cosh tanh`.
- Special (`special_functions.hpp`): `asin acos atan asinh acosh atanh`, `expm1`, `log1p`, `cbrt`, `tgamma`, `lgamma`, `digamma`, `beta(q, b)` (real `b`), `erf`, `erfc`, `riemann_zeta`, `cyl_bessel_j(n, q)` (integer `n`).

## I/O and formatting
- `operator<<` prints `(a,b,c,d)`; `operator>>` reads `a`, `(a)` … `(a,b,c,d)` and sets `failbit` on bad input.
- `std::format("{:.2f}", q)` → `(1.00,2.00,3.00,4.00)`; the spec applies per component. Wide strings work.

## Rotations
```cpp
using Q = quat::quaternion<double>;
Q r = quat::polar(1.0, std::numbers::pi / 4, 1.0_k);   // 90° about z
Q v = r * 1.0_i * conj(r);                              // ≈ (0,0,1,0)
```

## Limitations (from README)
- No mixed-precision binary operators (convert explicitly); compound assignments do accept them.
- Fully qualified `std::get<I>(q)` does not compile; use `quat::get`, ADL or structured bindings.
- Transcendentals are not `constexpr` (arithmetic, `norm`, `conj`, `inverse`, `dot`, `cross`, integer `pow` are).
- No C99 Annex G style inf/NaN handling beyond `proj` and `abs`.
- On libc++, `long double` `asin/acos/asinh/acosh` are only ~1e-16 accurate.
- No non-integer-order Bessel, Legendre or elliptic functions.

See the README for branch cuts and measured accuracy, and `examples/basic.cpp`.
