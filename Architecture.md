# Architecture

Header-only; CMake `INTERFACE` target `quaternion` (alias `Quaternion::quaternion`), requires `cxx_std_23`.

## Layout
```
include/quaternion.hpp                    umbrella: core + special functions
include/quaternion/quaternion.hpp         quaternion<T> class, operators, value & transcendental functions,
                                          tuple protocol, std::formatter, literals, stream I/O
include/quaternion/special_functions.hpp  asin..atanh, expm1, log1p, cbrt, tgamma, lgamma, digamma, beta,
                                          erf/erfc, riemann_zeta, cyl_bessel_j, plus Bessel/Airy,
                                          polynomials, elliptic, integrals, polygamma, hurwitz_zeta,
                                          polylog, lambert_w, incomplete gamma/beta
cmake/QuaternionConfig.cmake.in           package config for find_package(Quaternion)
examples/basic.cpp                        built as example_basic, run as a test
tests/                                    test_core, test_math, test_io, test_special, test_special2, test_annexg + test_framework.hpp
.github/workflows/ci.yml                  CI
```

## Core design
- `quaternion<T>` stores four `T`s (trivially copyable). All members `constexpr noexcept`; accessors `[[nodiscard]]`.
- Operators are hidden friends, for every combination of quaternion, `T` and `std::complex<T>`. `p / q` = `p·conj(q)/‖q‖²` with power-of-two scaling of `q` (as C's `_Cdivd`; `p * inverse(q)` in constant expressions), and `*`/`/` apply the C11 G.5.1 `_Cmultd`/`_Cdivd` infinity recovery generalized to four components when the naive result is all-NaN; `q *= r` / `q /= r` multiply on the right.
- Cayley–Dickson construction: `quaternion(z1, z2)` = `z1 + z2·j`; complex converts implicitly.

## Function evaluation (data flow)
Write `q = a + u·θ`, with `u` the unit vector part and θ = ‖v‖.
- **Transcendentals** (`exp`, `log`, `sqrt`, `pow`, trig, hyperbolic) are closed-form on that axis and agree exactly with `std::complex` on the `i` axis; real args use the `i` axis.
- **Special functions** use *axis reduction*: evaluate a complex kernel at `a + i|v|`, then map back: `f(q) = Re f(a+i|v|) + u·Im f(a+i|v|)`. Kernels run only on the closed upper half-plane; on real-axis cuts the result is the limit from above.
- Core kernels (as of f5bcc27): `asin`/`acos` use Hull–Fairgrieve–Tang (1997), with `asinh z = −i·asin(iz)` and `acosh` from `acos`; `atan`/`atanh` have their own log1p kernels. `tgamma` = exp(log Γ) with log Γ carried in double-length (hi + lo, FMA-based) arithmetic, reflection with sin πz in split exponential form; `lgamma` for Re z < −4000 uses reflection and picks the 2πi multiple from Stirling's formula; `erf`/`erfc` form exp(−z²) with z² split exactly by FMA and sum the Maclaurin series in double-length, otherwise the Laplace CF (modified Lentz); `riemann_zeta` (as of 9a7ff1f) on Re s ≥ ½ uses Borwein's η for |Im s| ≤ 1 and Euler–Maclaurin otherwise: N ≈ 0.6·|s| + 20 terms, k^{−s} with double-length log k, the partial sum in double-length, plus up to 20 Bernoulli corrections; no cap on |Im s|, cost O(|s|); Re s < ½ via the functional equation with a double-length exponent; Bessel J_n via series/Miller recurrence.
- Incomplete Γ(a, z) (as of 6368066): the Legendre continued fraction is evaluated backwards from the term count found by modified Lentz (+25%), and z^a e^{−z} uses a double-length exponent. The fraction is used unless z is within about 3° of the negative real axis (1 + cos arg z ≤ 0.004) or |z| ≤ 2 (|z| ≤ 0.8 for arg z ≤ 0.6π); otherwise a power series: for a ≤ ½ around the nearest pole a = −n + δ with the Γ(a) pole and k = n term combined analytically; for a > ½ both the Kummer and the alternating series are evaluated and the one with smaller estimated rounding error kept, falling back to the fraction if both exceed 16 ε and |z| ≥ a/2.
- Vector norm |v| (`detail::vabs`) uses nested two-argument `std::hypot` (be98a25), because libc++ 18's three-argument `hypot` does not scale and overflowed/underflowed (e.g. float beyond about 2^±64).
- The library carries its own `long double` constants and Smith's complex division, to avoid libc++ 18/19 precision issues.

## Annex G special values (cb36f0d)
- Elementary functions, `*`, `/`, `abs`, `arg`, `proj` and `polar` map `q` to `z = a + i·b` (vector part zero; `b` = signed `i` component, `j`/`k` zeros flip when sign(Im f) ≠ sign(b)) or `z = a + i·|v|` (result `Re f + u·Im f`; `u` = ±1/√m on infinite components, NaN components get `Im f`, zero components give signed zeros, never 0·∞).
- The library's own kernels are used, so libstdc++ and libc++ agree. `tan(q) = −u·tanh(u q)` and `tanh` use Kahan's overflow-free complex tanh; `sqrt` avoids cancellation; `abs` is a nested `hypot`.
- Other special functions (gamma, zeta, Bessel, …) are not covered by Annex G handling.

## Algorithms for the additional special functions (README "Methods")

* **K_ν** comes from its Laplace-type integral (DLMF 10.32.8), rotated so the integrand does not oscillate. The integral is evaluated by double-exponential quadrature.
* **H⁽¹⁾_ν** is K_ν(−iz) up to a factor.
* **J_ν** comes from the Wronskian together with the continued fraction for J_{ν+1}/J_ν. I_ν is computed the same way with I_{ν+1}/I_ν.
* **Other quadrants and negative orders** use the analytic-continuation formulas.
* **Airy functions** are computed from K_{1/3}/I_{1/3}, or from J_{1/3}/Y_{1/3} when |ph z| > 2π/3.
* **Elliptic integrals** use Carlson's R_F, R_D and R_J with complex arguments.
* **E₁** uses the power series or the continued fraction. Si, Ci and Fresnel use the power series for small |z|, and otherwise E₁ or erf.
* **ψ^(m)** uses recurrence and then the asymptotic series.
* **Hurwitz ζ** picks one of three methods:
  * Hurwitz's Fourier formula (DLMF 25.11.9) for real `a`, Re s ≤ −2 and |Im s| > 8.
  * Euler–Maclaurin for Re s ≥ ½ and |Im s| ≤ 15.
  * Hermite's integral (DLMF 25.11.29) everywhere else. Before integrating, `a` is shifted by the recurrence so that Re a ≈ max(1, 1.3·|Im s|/2π). That makes the factor e^{|Im s|·atan(t/a)} small next to e^{−2πt}, so the integral does not cancel. The integrand is formed in logarithmic form so it cannot overflow for large |Im s|.
* **Li_s** uses the power series, or the expansion in log z, or inversion. The inversion uses Bernoulli polynomials for integer s and Jonquière's formula otherwise.
* **Lambert W** uses Halley iteration. The start is the branch-point series or the asymptotic expansion.
  * Near −1/e (|W + 1| < ½), the result is refined by Newton iteration on d = W + 1 against the residual e⁻¹g(d) − (z + 1/e), where g(d) = (d − 1)eᵈ + 1 is summed as a series. This form has no cancellation.
  * z + 1/e is formed with 1/e split into two floating-point parts, so it is exact up to one rounding.
* **Incomplete gamma** uses the series or the Legendre continued fraction, and recurrence for a ≤ 0. Incomplete beta uses its continued fraction.
* **Polynomials** are evaluated by their three-term recurrences in quaternion arithmetic, so they are exact polynomials in `q`.

The added functions live in `include/quaternion/special_functions.hpp` and are tested by `tests/test_special2.cpp`.

TODO: internal helper structure beyond what the README and headers describe.
