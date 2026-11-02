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
- More special functions (Bessel/Hankel/Airy, orthogonal polynomials, elliptic integrals, exponential/sine/cosine/Fresnel integrals, polygamma, Hurwitz zeta, polylog, Lambert W, incomplete gamma/beta): see the table below.

## Operators (from README)

* `p / q` is `p·conj(q)/‖q‖²` with `q` first scaled by a power of two (as C's `_Cdivd`), so it does not overflow or underflow for large or tiny `q`. In a constant expression it is `p * inverse(q)`. `s / q` is `s * inverse(q)`.
* `*` and `/` recover infinities as C11 Annex G (G.5.1) does; see [Infinities, NaNs and signed zeros](#infinities-nans-and-signed-zeros-c-annex-g).
* **Mixed precision (0d3ae9b).** For a floating-point type `U` other than `T`, `quaternion<T> op U`, `U op quaternion<T>`, `quaternion<T> op std::complex<U>` and `std::complex<U> op quaternion<T>` (`op` is `+ - * /`) return `quaternion<std::common_type_t<T, U>>`, computed in that type. `==` against `U` or `std::complex<U>` also compares in the common type, so `quaternion<float>(0.1f) == 0.1` is false. `quaternion<T> op quaternion<U>` gives the wider type through the implicit widening constructor.
  * Integers still convert to `T`, so `quaternion<float> * 2` stays `quaternion<float>`.
  * Compound assignment keeps the left-hand type (`qf *= 0.5` converts `0.5` to `float`), as `std::complex<T>::operator*=` does.
  * `std::complex` itself has no mixed operators. [cmplx.over] only promotes arguments of non-member functions such as `pow`; the library applies the floating-point part of that rule to its operators. See the README for the full rationale.

> **Behaviour change (0d3ae9b):** `quaternion<float> * 1.0` used to narrow `1.0` to `float` silently. It is now a `quaternion<double>`.

## I/O and formatting
- `operator<<` prints `(a,b,c,d)`; `operator>>` reads `a`, `(a)` … `(a,b,c,d)` and sets `failbit` on bad input.
- `std::formatter<quaternion<T>, CharT>` (`char` and `wchar_t`) takes `[[fill]align][sign][#][width][.precision][L][type]`, split as in the P2197 proposal for `std::complex` (0d3ae9b):
  - **Whole text:** fill, align and width apply to the whole `(a,b,c,d)`. Default alignment is right; the text is never truncated; the fill may be any single code point.
  - **Each component:** sign, `#`, precision, `L` and type (`a A e E f F g G`).
  - Width and precision may be nested fields (`{}` or `{n}`). The `0` flag and other types throw `std::format_error` (a compile error with a literal format string).
  - Examples: `std::format("{:.2f}", q)` → `(1.00,2.00,3.00,4.00)`; `std::format("{:*^30.2f}", q)` → `****(1.00,2.00,3.00,4.00)*****`.

> **Behaviour change (0d3ae9b):** `std::format("{:>4}", q)` used to pad each component, giving `(   1,   2,   3,   4)`. It now pads the whole quaternion, so it gives `(1,2,3,4)` because 4 is narrower than the text. Use `{:>20}` to pad the whole quaternion.

## Rotations
```cpp
using Q = quat::quaternion<double>;
Q r = quat::polar(1.0, std::numbers::pi / 4, 1.0_k);   // 90° about z
Q v = r * 1.0_i * conj(r);                              // ≈ (0,0,1,0)
```

## Special values: infinities, NaNs and signed zeros (C Annex G)

The elementary functions (`exp log log10 sqrt pow sin cos tan sinh cosh tanh asin acos atan asinh acosh atanh`), the arithmetic operators, `abs`, `arg`, `proj` and `polar` follow C11 Annex G (G.5–G.6) and C23. On the `i` axis they reproduce the Annex G special-value tables of `std::complex` (`cexp`, `clog`, `csqrt`, `csinh`, `ccosh`, `ctanh`, `casinh`, `cacosh`, `catanh`, `cacos`, and through the Annex G identities `csin`, `ccos`, `ctan`, `casin`, `catan`). The library uses its own kernels for these, not the C library's, so the results are the same on libstdc++ and libc++.

A quaternion `q = a + v` is mapped to the complex number `z = a + i·|v|` and back. The vector part plays the imaginary part:

* **Vector part zero** (all of `b, c, d` are ±0). Then `z = a + i·b`, where `b` is the signed `i` component. So `(a, ±0, ±0, ±0)` is the `std::complex` argument `(a, ±0)`, and the result `R + iI` is returned as `(R, I, c′, d′)`. The `j` and `k` zeros keep their signs, and both flip when the sign of `I` differs from the sign of `b`: they behave like an infinitesimal vector parallel to `i`. For example, `sqrt(-4, -0, +0, -0) = (+0, −2, +0, −0)` (no flip), and `acos(2, +0, +0, −0) = (+0, −1.3169…, −0, +0)` (flipped, since Im is negative while b = +0).
* **Nonzero vector part.** Then `z = a + i·|v|` (with `|v| ≥ 0`) and the result is `R + u·I`, where `u = v/|v|`. If `|v|` is infinite, `u` has components `±1/√m` on its `m` infinite components and signed zeros elsewhere. If `v` has a NaN and no infinity, the NaN components receive `I` and the others become signed zeros.
* A zero component of `u` always yields a signed zero, whose sign is the product of the signs of `I` and the component (just the component's sign if `I` is NaN), and never `0·∞ = NaN`. So `exp(−∞, 0, 3, 0) = (−0, +0, +0, +0)` (cexp(−∞ + 3i) = +0·cis 3), and at the pole `atan(0, 0, 1, 0) = (0, +0, +∞, +0)`.
* Annex G entries whose sign is "unspecified" carry that freedom over to the components of `u`.

**Multiplication and division** use the recovery of C11 G.5.1 (`_Cmultd`, `_Cdivd`), generalized to four components. It applies only when the naive result is NaN in all four components:

* `∞·x` with `x` nonzero, or a NaN in the other operand, gives an infinity. The infinite operand is "boxed" (infinite components to ±1, the others to ±0), the product is recomputed and then scaled by ∞.
* `x/0` (with `x` not all NaN) is `∞·x`.
* `∞/finite` is infinite, and `finite/∞` is a (signed) zero.

**Other functions.** `abs` is a nested `hypot`, so it is `+∞` if any component is infinite, even with NaNs. `arg` is `atan2(|v|, a)` ∈ [0, π]; it is never negative, because `|v| ≥ 0`. `proj` is as `std::proj`. `polar(∞, 0)` is `(∞, +0, 0, 0)`, not `∞·0 = NaN`. `pow(q, p) = exp(p·log q)`, and `pow(0, p)` is `1` for `p == 0` and `0` otherwise.

`tests/test_annexg.cpp` checks every Annex G table entry (G.6.1.1–G.6.3.2, with the values ±0, ±½, ±1, ±1.5, ±2, ±∞ and NaN) for `float`, `double` and `long double`. It does this on the `i` axis with both signs of the `j`/`k` zeros, and lifted to the axes `i`, `j`, `−k`, `(1,−1,0)/√2` and `(1,1,−1)/√3` and their negatives. Every sign is checked, except where Annex G leaves it unspecified. `ctanh(±0 ± i∞)` may be `NaN + iNaN` (C11) or `±0 + iNaN` (C23); the library returns the C23 value.

**`-ffast-math` caveat.** `-ffast-math` (and `-ffinite-math-only`, `-fno-signed-zeros`, `/fp:fast`) let the compiler assume that no infinities, NaNs or signed zeros occur. It may then delete the `isnan`/`isinf` tests and the sign handling above. Annex G behavior is only guaranteed without these flags. Finite results are unaffected apart from the usual fast-math reassociation.

### Behaviour changes in cb36f0d (from CHANGELOG.md)

* A −0 `i` component of a real argument now selects the lower side of a branch cut, as `std::complex` does: `log(−1 − 0i) = −πi`, `sqrt(−4 − 0i) = −2i`, `asin(2 − 0i) = π/2 − 1.3169…i`. Before, it was ignored.
* A zero component times an infinite factor gives a signed zero, not NaN. This affects every lifted function, including the special functions at their poles (e.g. `atan(±j)`).
* `/` is now `p·conj(q)/‖q‖²` with power-of-two scaling of `q`, so it no longer overflows for huge `q`; `*` and `/` recover infinities (G.5.1).
* `ctanh(±0 ± i∞)`: the library returns the C23 value `±0 + iNaN`.
* glibc's `cacosh(±0 + iNaN) = NaN + iπ/2` deviates from the table; the library returns `NaN + iNaN`.
* Finite-input fixes: `sqrt` no longer cancels for `a < 0` with tiny `|v|`; `tan`/`tanh` use Kahan's complex tanh and no longer overflow to NaN. See [[Changelog]] for before/after figures.

## Special functions: infinities, NaNs and signed zeros (7e0676b–a86925f, from README and CHANGELOG.md)

The special functions below (gamma family, error functions, ζ, Hurwitz ζ, Bessel, Hankel, Airy, elliptic integrals, exponential, sine/cosine and Fresnel integrals, polylogarithm, Lambert W, incomplete gamma and beta, beta, and the polynomials) follow one policy in the spirit of Annex G. It is stated for the `i`-axis image z = x + iy of q (y = ‖v‖, or the signed `i` component when the vector part is zero) and lifted to quaternions exactly as the elementary functions are (`lift_sv` above: the same signed zeros, the same unit axis for an infinite or NaN vector part).

* **Infinite arguments.** On every ray each component of the result is the limit of that component of f(z): along the real axis (x = ±∞, y = ±0), horizontally (x = ±∞, y finite), vertically (x finite, y = ∞) and diagonally (x = ±∞, y = ∞, the direction (±1, 1)). A component without a limit (it oscillates, or grows with a phase that keeps turning) is NaN. So `erf(+∞ + iy) = 1`, `tgamma(x + i∞) = 0`, `cyl_bessel_i(ν, +∞ + iy) = ∞·(cos y, sin y)` (like `cexp`), `digamma(x + i∞) = +∞ + iπ/2`, `lambert_w(k, z) = +∞ + i(arg z + 2πk)`, `riemann_zeta(x + i∞) = NaN + iNaN`. A zero limit is returned as +0 unless the sign follows from the argument (as for `erf(±0 + i∞) = ±0 + i∞`); tests accept either sign there. On the real axis the value is that of the real function where one exists (`tgamma(+∞) = +∞`, `tgamma(−∞) = NaN`, `lgamma(−∞) = +∞`, `erfc(+∞) = +0`, `expint(−∞) = −0`).
* **NaN.** A NaN in any component gives NaN, except that a NaN real part with a zero vector part keeps the zeros where f is real on the real axis (as `cexp(NaN + i0) = NaN + i0`).
* **Signed zeros.** Where f is real on the real axis the zeros of the vector part are kept. Where it is not (a branch cut, e.g. `lgamma` or `cyl_bessel_j(ν, ·)` for x < 0, `polylog` for x > 1), the sign of the zero `i` component chooses the side of the cut and the `j`/`k` zeros flip when the sign of the result's imaginary part differs, as for `asin` and the other inverse functions. Odd functions give ±0 at ±0 (`erf`, `sinint`, `fresnel_s`, `fresnel_c`, `cyl_bessel_j`/`cyl_bessel_i` of odd integer order, `sph_bessel` of odd order, `lambert_w(0, ·)`, `polylog`, odd polynomials, `sph_legendre` with odd m); the sign is that of x times the sign of the first nonzero Taylor coefficient.
* **Poles.** `tgamma(±0) = ±∞`, `tgamma(−n) = NaN`; `digamma(±0) = ∓∞`, `digamma(−n) = NaN`; `polygamma(m, ·)` at ±0 and −n: +∞ for odd m, ∓∞ at ±0 and NaN at −n for even m; `sph_neumann(n, +0) = −∞`, `sph_neumann(n, −0) = (−1)ⁿ∞`; `cosint(±0) = −∞` (+ iπ for −0 above the cut); `riemann_zeta(1)` and `hurwitz_zeta(1, a)` are +∞. Other finite points are the kernels' values.

| Function | x → +∞ (y finite / ±0) | x → −∞ | x finite, y → ∞ | diagonals (+, −) |
|---|---|---|---|---|
| `tgamma` | NaN / +∞ | 0 / NaN | 0 | NaN, 0 |
| `lgamma` | +∞ + i∞ / +∞ | −∞ − i∞ / +∞ − i∞ | −∞ + i∞ | +∞ + i∞, −∞ + i∞ |
| `digamma` | +∞ + i0 / +∞ | +∞ + iNaN / NaN | +∞ + iπ/2 | +∞ + iπ/4, +∞ + i3π/4 |
| `polygamma(m ≥ 1)` | 0 | NaN / NaN | 0 | 0, 0 |
| `erf` / `erfc` | 1 / 0 | −1 / 2 | ±0 + i∞ / 1 − i∞ at x = ±0, else NaN | 1, −1 / 0, 2 |
| `riemann_zeta` | 1 | NaN | NaN | 1, NaN |
| `hurwitz_zeta(s, a)` | a < 1: ∞·(cos(y log a), −sin(y log a)); a = 1: 1; a > 1: 0 | NaN | NaN | like x → +∞ (a < 1: NaN), NaN |
| `cyl_bessel_j(ν)` | 0 | 0 | ∞·cis(νπ/2 − x) | NaN |
| `cyl_neumann(ν)` | 0 | 0 | ∞·cis((ν+1)π/2 − x) | NaN |
| `cyl_bessel_i(ν)` | ∞·cis(y) | ∞·cis(νπ − y) | 0 | NaN |
| `cyl_bessel_k(ν)` | 0 | ∞·cis(−y − π/2) (y = +0: 0 − i∞) | 0 | 0, NaN |
| `cyl_hankel_1` / `_2` | 0 | 0 | 0 / ∞·cis(νπ/2 − x) | 0 / NaN |
| `sph_bessel(n)` / `sph_neumann(n)` | 0 | 0 | ∞·cis(nπ/2 − x) / ∞·cis((n+1)π/2 − x) | NaN |
| `sph_hankel_1` / `_2` | 0 | 0 | 0 / ∞·cis(nπ/2 − x) | 0 / NaN |
| `airy_ai` / `airy_bi` | 0 / NaN (y = 0: +∞) | NaN, y = 0: 0 | NaN | 0, NaN / NaN |
| `comp_ellint_1`, `comp_ellint_3`, `ellint_3` | 0 | 0 | 0 | 0 |
| `comp_ellint_2` | y − i∞ | y + i∞ | +∞ − ix | +∞ − i∞, +∞ + i∞ |
| `ellint_1(k)`, 0 < \|k\| ≤ 1 | +∞ + iNaN / +∞ | −∞ + iNaN / −∞ | 2K·round(x/π) + iK′ | ±∞ + iK′ |
| `ellint_2(k)`, 0 < \|k\| ≤ 1 | +∞ + iNaN / +∞ | −∞ + iNaN / −∞ | (−1)ⁿ∞·(sin x, cos x), n = round(x/π) | NaN |
| `expint` (Ei) | ∞·cis(y) | 0 + iπ / −0 | 0 + iπ | NaN, 0 + iπ |
| `expint(n, ·)` | 0 | ∞·(−cos y, sin y); y = +0: −∞ (n = 0), −∞ − iπ (n = 1), −∞ − i∞ | 0 | 0, NaN |
| `sinint` / `cosint` | π/2 / 0 | −π/2 / 0 + iπ | ∞·(sin x, cos x) / ∞·(cos x, −sin x), +∞ + iπ/2 at x = 0 | NaN |
| `fresnel_s` / `fresnel_c` | NaN, y = 0: ½ | NaN, y = 0: −½ | ∓½ i at x = ±0 (S: −½ i, C: ½ i), else NaN | S: −∞ + i∞, +∞ + i∞; C: +∞ + i∞, −∞ + i∞ |
| `polylog(s)`, s > 0 | −∞ + iθ-term | −∞ | −∞ + iθ-term | −∞ + iθ-term |
| `lambert_w(k)` | +∞ + i2πk | +∞ + i(±π + 2πk) | +∞ + i(π/2 + 2πk) | +∞ + i(π/4, 3π/4 + 2πk) |
| `tgamma_upper(a)` | 0 | ∞·cis((a−1)π − y); y = +0: see below | a < 1: 0, else NaN | 0, NaN |
| `tgamma_lower(a)`, `gamma_p`, `gamma_q` | Γ(a), 1, 0 | from Γ(a, z) | a < 1: Γ(a), 1, 0; else NaN | Γ(a) (1, 0), NaN |
| `beta(q, b)`, b > 0 | 0 | 0; y = 0: NaN (0 for integer b) | 0 | 0 |
| polynomials | limit of the polynomial | | | |

Notes on the table: cis(φ) = (cos φ, sin φ), and ∞·(c, s) means a component is +∞, −∞ or a zero limit by the sign of c or s (so it carries the exact zeros of `cospi`/`sinpi` at half-integers). For `polylog(s, z)` ~ −log(−z)ˢ/Γ(s+1) with θ = arg(−z) on the ray (−π for x → +∞ above the cut, −π/2 vertically, −3π/4 and −π/4 on the diagonals): the imaginary part is +∞ for s > 1, −θ for s = 1 and 0 for 0 < s < 1; s = 0 gives −1 and s < 0 gives 0. `tgamma_upper(a, −∞ + i0)`: integer a > 0, (−1)^(a−1)∞; a = −n ≤ 0, ((−1)^(n+1)∞, (−1)^(n+1)π/n!); otherwise (Γ(a) if cos πa = 0, else −sign(cos πa)∞; −sign(sin πa)∞); `tgamma_lower` = Γ(a) − Γ(a, z), and P, Q divide by Γ(a). `ellint_1` and `ellint_2` with k = 0 are the identity. `assoc_legendre` with odd m uses s = √(1 − z²) principal off the axis and s = +i√(x² − 1) on the real axis outside [−1, 1], as for finite x; `sph_legendre(l, m, θ)` with l > 0 tends to (−1)ᵐ∞·cis(mπ/2 − lx) as Im θ → ∞ and is NaN on the other rays. **Not derived (NaN for non-finite input):** `hurwitz_zeta` with a ≤ 0, `ellint_1`/`ellint_2` with \|k\| > 1, `ibeta`/`ibetac` unless a and b are positive integers (then a polynomial), `beta(q, b)` with b ≤ 0, `tgamma_lower` at non-positive integer a.

`tests/test_sf_annexg.cpp` checks every entry (x, y ∈ {±0, ±½, ±1, ±1.5, ±2, ±∞, NaN}, the same axes as `test_annexg`) for 144 functions/parameter sets in `float`, `double` and `long double`. The polynomials and `assoc_legendre` are checked against their recurrence in `std::complex<long double>` at 2⁶⁰ along the ray. The rules were also compared with the library's own values far out on each ray and with mpmath.

**Before → after and fixes (from CHANGELOG.md):**

* **New test `test_sf_annexg`** (12 suites now): 144 functions/parameter sets, x, y ∈ {±0, ±½, ±1, ±1.5, ±2, ±∞, NaN}, six axes, float/double/long double; 157,710 checks. Before (header at 0ab188b, `riemann_zeta` left out because it crashed): 30,087 failed checks in float and 28,353 in double (the long double run did not finish in 25 minutes; the old kernels iterate long on infinite input). After: 0.
* **Fix: `riemann_zeta` crashed** on (1.5, ∞, 0, 0), (0, 0, −∞, 0) and (∞, ∞, 0, 0): `zeta_em` built a `std::vector` of ~9·10¹⁸ entries from an infinite term count (segfault at `-O1`, `std::length_error` in a `noexcept` function at `-O0`). 3 crashing inputs → 0; |s| ≥ 10¹⁵ now returns NaN in the kernel.
* **Fixes at finite points:** `erf(−0)`, `sinint(−0)`, `fresnel_s/c(−0)`, `cyl_bessel_j(1, −0)` gave +0 (now −0); `digamma(±0)` and `polygamma(m, ±0)`/(m, −n) gave NaN (now the pole values); `sph_neumann(2, −0)` gave −∞ (now +∞); `legendre(3, −0)` gave −0 (now +0); `cosint(−0)` gave −∞ + i0 (now −∞ + iπ).
* **Signed zero on cuts.** Before, a zero vector part on a branch cut always gave the value above the cut and +0 for the `j`/`k` parts. Now the sign of the `i` component chooses the side (e.g. `cyl_bessel_j(2.25, −801.75 − i0)` is the conjugate of the value at +i0; one `test_special2` reference changed accordingly), and `j`/`k` zeros follow the `lift_sv` rule.
* **Found by CI on the branch** (run 38984935591): MSVC (/arch:AVX2, ARM64) folded `y == 0 ? y : 0` to +0, so `sph_legendre(0, 0, ±∞ − i0)` and `lambert_w(0, ∞ − i0)` lost the −0 (18 failed checks; fixed with a `copysign` helper). The polynomial oracle of the test lost a small component beside a huge one at t = 2⁶⁰, with signs depending on the standard library (libc++, macOS: 220–392 failed checks in `assoc_legendre`); it now evaluates the recurrence exactly as a Laurent series in t. The number of checks depends on the platform (axes whose rounded |v| is not the table point are skipped): 155,118 where `long double` is `double`, 157,710 on x86-64 Linux, 161,166 on x86-64 macOS.

**Documented, not fixed:** `riemann_zeta`'s run time grows linearly with |Im s| (about 0.3·|s| terms for |Im s| > 1; |s| ≥ 10¹⁵ returns NaN). The cases listed above under *Not derived* return NaN for non-finite input.

## Core special functions (`special_functions.hpp`, from README)

| Function | Notes |
|---|---|
| `asin acos atan asinh acosh atanh` | Branch cuts are those of `std::complex` (C99 Annex G). `asin` and `acos` use the algorithm of Hull, Fairgrieve and Tang (1997), with `asinh z = −i·asin(iz)` and `acosh` from `acos`. `atanh` and `atan` have their own kernels: `(log1p z − log1p(−z))/2`, with `atanh(1/z) ± iπ/2` for `|z| > 1`, and `atan z = −i·atanh(iz)`; for \|Re z\|, \|Im z\| < 2, `atanh` uses Kahan's forms ¼·log1p(4x/((1−x)² + y²)) and ½·atan2(2y, (1−x)(1+x) − y²), which do not cancel next to ±1 or for small Re z (f52ff86). They are accurate to a few ulp on every standard library, also for real arguments (which go through the Annex G path). |
| `expm1(q)`, `log1p(q)` | Keep full relative accuracy for small `q`. |
| `cbrt(q)` | Principal cube root (`cbrt(-8) = 1 + √3 i`), like `std::pow(z, 1/3)`. For real `x ≥ 0` it matches `std::cbrt`. |
| `tgamma(q)` | Γ = exp(log Γ), with log Γ carried in double-length (hi + lo) arithmetic, so the size of log Γ costs no accuracy. Uses reflection `Γ(z)Γ(1−z) = π/sin πz` for `Re < ½`, with sin πz kept in split exponential form so it cannot overflow. Gives ±∞ at 0 and NaN at negative integers, like `<cmath>`. |
| `lgamma(q)` | log Γ on the analytic-continuation branch (mpmath's `loggamma`). The real part is `log|Γ|`, which equals `std::lgamma` on the real axis. For `Re z < −4000` it uses reflection, then restores the continuous branch by choosing the multiple of 2πi from Stirling's formula. |
| `digamma(q)` | ψ = Γ′/Γ. Uses the asymptotic series after recurrence, and reflection for `Re < ½`. |
| `beta(q, b)`, `beta(b, q)` | B(q, b) = Γ(q)Γ(b)/Γ(q+b) for real `b`. Two quaternions on different axes have no well-defined beta. |
| `erf(q)`, `erfc(q)` | Maclaurin series for `|Re| < ½`, summed in double-length arithmetic. `exp(−z²)` is formed with `z²` split exactly by FMA. Otherwise the Laplace continued fraction for `erfc` (modified Lentz), with `erfc(−z) = 2 − erfc(z)`. |
| `riemann_zeta(q)` | ζ. On `Re ≥ ½`, uses Borwein's η algorithm for `|Im s| ≤ 1` and Euler–Maclaurin summation otherwise. The Euler–Maclaurin sum takes N ≈ 0.3·|s| + 30 terms plus up to 80 Bernoulli corrections (B₂ⱼ/(2j)! = 2(−1)^{j+1}ζ(2j)/(2π)^{2j} for j > 20), so there is no cap on `|Im s|`. The log k come from a smallest-prime-factor sieve: log k = log p + log(k/p) in double-length arithmetic, so only primes need a logarithm. The cost is O(|s|), about 0.06–0.09 µs per unit of |Im s| in double (6.2 ms at |Im s| = 10⁵, 91 ms at 10⁶; measured locally with clang 22 at `-O2` without FMA on a shared 2.4 GHz Intel Xeon, not in CI; see the CHANGELOG), and a Riemann–Siegel branch, which would be O(√|Im s|), is queued separately. On `Re < ½` it uses the functional equation. The phases `Im(s)·log k`, the partial sum and the functional-equation exponent are carried in double-length arithmetic. ζ(1) = ∞, ζ(0) = −½, and the trivial zeros are exact. |
| `cyl_bessel_j(n, q)` | J_n for integer `n` (an entire function). For `|z| ≤ 16` it sums the ascending series in double-length arithmetic, so the error is relative even next to the zeros. For larger `|z|` it uses Hankel's expansion when n² < |z|, and otherwise Miller's backward recurrence, normalized by `1 = J₀ + 2ΣJ₂ₖ` or `cos z = J₀ + 2Σ(−1)ᵏJ₂ₖ`, whichever cancels less. |

**Accuracy.** The kernels run in at least double precision, so `float` results are close to correctly rounded. Measured against mpmath at 2,800 random points (|Re| ≤ 40, |Im| ≤ 60), the worst relative error was:

| | double | long double (x87) |
|---|---|---|
| tgamma, lgamma, digamma | 2e-14 | 1.5e-16 (close to poles) |
| erf, erfc | 6e-15 | 5e-18 |
| riemann_zeta | 6e-14 | 3e-17 |
| cyl_bessel_j | 1.2e-13 (near real zeros with \|z\| > 16) | 2.5e-17 |

Typical errors are a few ulp. In the large-argument regions, again for exact inputs, these are the worst errors measured against mpmath (300 random points each):

| | double | long double (x87) | region |
|---|---|---|---|
| tgamma | 3.4 ulp | 3.9 ulp | \|Re z\| ≤ 160, 0 ≤ Im z ≤ 300 |
| lgamma | 2.1 ulp | 2.5 ulp | −10⁶ ≤ Re z ≤ −4500, Im z ≤ 10⁵ |
| erf, erfc | 13 ulp | 18 ulp | \|Re z\|, \|Im z\| ≤ 26 |
| asin, acos, asinh, acosh | 2.5 ulp | 3.2 ulp (both libstdc++ and libc++) | 10⁻²⁰⁰ to 10²⁰⁰, next to ±1 |
| riemann_zeta | 19 ulp (≤ 4 ulp for Im s ≥ 1500) | 14 ulp (≤ 4 ulp for Im s ≥ 1500) | −2 ≤ Re s ≤ 3, 1 ≤ Im s ≤ 120,000 |
| J_ν, I_ν, j_n (real ν, \|ν\| ≤ 12) | 4.7 ulp | 4.3 ulp | \|z\| ≤ 16, all arg z |
| J_ν next to a zero (2⁻⁴⁰ off the double nearest j_ν,k) | 19 ulp | 1.3 ulp | j_ν,k ≤ 16 |
| J_ν at the double nearest a zero (absolute error) | 1.8e-27 (was 3.6e-16) | 1.4e-34 (was 1.7e-19) | j_ν,k ≤ 16; worst of the rounded zeros of ν = 0, ¼, 1, 2.5, 3, 7 in `bessel_near_zeros_and_small_k`. The CHANGELOG's 2.9e-28 comes from a different point set: 24 zeros of ν = 0, 0.3, 1, 2.5, 3, 7.25. |
| K_ν, Y_ν | 17 ulp | 18 ulp | \|z\| ≤ 8 (K), \|z\| ≤ 16 (Y) |

Some limits are inherent:

* **Γ and log Γ conditioning.** Rounding the input z by ε changes Γ(z) by about `|z·ψ(z)|·ε ≈ |z log z|·ε`. The library adds only a few ulp to that, but no algorithm can remove it for inexact inputs.
* **erf conditioning.** The input sensitivity is about `2|z|²·ε`.
* **ζ conditioning.** The input sensitivity is `|s·ζ′(s)/ζ(s)|·ε`, which is about 7000·ε at |Im s| ≈ 1300 on the critical strip and grows with |Im s|. For exact inputs the library stays within a few ulp. The cost grows linearly in |Im s|: about 1 s at |Im s| = 10⁶ in double, and about 2 s at 10⁵ in x87 `long double`, because `fmal` is done in software.
* J_n for `|z|` beyond about 10⁵: the cost grows like `O(|z|)`.

**Branch cuts.** For a nonzero vector part, the complex kernel is only evaluated on the closed upper half-plane, since `|v| ≥ 0`. On a branch cut along the real axis, the result is the limit from above (imaginary part +0), which is what `std::complex` gives for `(x, +0)`. For `asin acos atan asinh acosh atanh`, a real argument with a −0 `i` component gives the lower side, as `std::complex` does for `(x, −0)`; the other special functions always use the upper side. For example, `asin(2) = π/2 + 1.3169…i`, `lgamma(−2.5) = −0.0562… − 3πi`, and `log1p(−3) = log 2 + πi`. Any imaginary part of a real argument goes on the `i` axis, as with `sqrt` and `log`.

## More special functions

These also use axis reduction. Real parameters such as orders, degrees, moduli and `a`, `b` stay real; the argument shown as `q` is the quaternion. Integer orders and degrees are `unsigned`. Floating orders accept any floating type.

| Function | Quaternion argument | Notes |
|---|---|---|
| `cyl_bessel_j(ν, q)`, `cyl_neumann(ν, q)` | `q` | J_ν, Y_ν for real ν (negative allowed), principal branches with the cut on (−∞, 0]. `cyl_bessel_j(int n, q)` still uses the integer-order kernel. |
| `cyl_bessel_i(ν, q)`, `cyl_bessel_k(ν, q)` | `q` | I_ν, K_ν. |
| `cyl_hankel_1(ν, q)`, `cyl_hankel_2(ν, q)` | `q` | H⁽¹⁾ = J + iY and H⁽²⁾ = J − iY, where *i* is the axis of `q`; they are never real. |
| `sph_bessel(n, q)`, `sph_neumann(n, q)`, `sph_hankel_1/2(n, q)` | `q` | j_n, y_n, h_n = √(π/2q) × the order n+½ function. |
| `airy_ai(q)`, `airy_bi(q)` | `q` | Entire. |
| `legendre(l, q)`, `assoc_legendre(l, m, q)` | `q` | P_l and P_l^m = (1−q²)^{m/2} d^m P_l/dq^m with no Condon–Shortley phase, which is the `std::assoc_legendre` convention. Odd m uses the principal square root. |
| `sph_legendre(l, m, θ)` | `θ` | Y_l^m(θ, 0) including the (−1)^m phase, as `std::sph_legendre`. |
| `hermite(n, q)`, `laguerre(n, q)`, `assoc_laguerre(n, m, q)` | `q` | Physicists' H_n and generalized L_n^m. |
| `chebyshev_t(n, q)`, `chebyshev_u(n, q)` | `q` | T_n, U_n. |
| `comp_ellint_1(k)`, `comp_ellint_2(k)` | modulus `k` | K(k), E(k), with the modulus convention of `<cmath>` (m = k²). |
| `comp_ellint_3(k, ν)` | characteristic `ν` | Π(ν, k) = ∫₀^{π/2} dθ / ((1 − ν sin²θ)√(1 − k² sin²θ)), the `<cmath>` convention. Real `k`. |
| `ellint_1(k, φ)`, `ellint_2(k, φ)` | amplitude `φ` | F(φ, k), E(φ, k). Real `k`. The amplitude is reduced modulo π. |
| `ellint_3(k, ν, φ)` | characteristic `ν` | Π(ν, φ, k). Real `k` and `φ`. |
| `expint(q)` | `q` | Ei. On the real axis it is the real principal value, as `std::expint`; elsewhere Ei(z) = −E₁(−z) ± iπ. |
| `expint(n, q)` | `q` | E_n (E₁ is the exponential integral E1). |
| `sinint(q)`, `cosint(q)` | `q` | Si (entire), Ci (cut on (−∞, 0]). |
| `fresnel_s(q)`, `fresnel_c(q)` | `q` | S, C with the kernel sin(πt²/2), cos(πt²/2). |
| `polygamma(m, q)`, `trigamma(q)` | `q` | ψ^(m). |
| `hurwitz_zeta(s, a)` | `s` | ζ(s, a) for real `a`. |
| `polylog(s, q)` | `q` | Li_s for real `s` (integer or not), with the cut on [1, ∞). |
| `lambert_w(q)`, `lambert_w(k, q)` | `q` | W_k for any integer branch k, using the branch conventions of mpmath and Corless et al. W₀ is real on [−1/e, ∞) and W₋₁ is real on [−1/e, 0). |
| `tgamma_upper(a, q)`, `tgamma_lower(a, q)` | `q` | Γ(a, q) for any real a (including a ≤ 0), and γ(a, q) for a not a non-positive integer. |
| `gamma_p(a, q)`, `gamma_q(a, q)` | `q` | Regularized P and Q for a > 0. |
| `ibeta(a, b, q)`, `ibetac(a, b, q)` | `q` | Regularized I_q(a, b) and 1 − I_q(a, b) for a, b > 0. |

## Accuracy of the additional special functions

**Accuracy** was measured against mpmath at about 300 random points per function. The table gives the worst relative error.

| | double | long double (x87) | sampled region |
|---|---|---|---|
| J, Y, I, K, H⁽¹⁾, H⁽²⁾ (−12 ≤ ν ≤ 12) | 9e-14 (J near a real zero), otherwise ≤ 2e-14 | 1.2e-17 | \|Re z\|, Im z ≤ 30 |
| Ai | 3e-14 | 3e-17 | ≤ 15 |
| Bi | 5e-12 (near zeros on the negative axis) | 7e-17 | ≤ 15 |
| K, E, F, E(φ), Π | 3e-15 | 1e-18 | ≤ 3 to 6 |
| E₁, Ei, Si, Ci | 6e-15 | 5e-18 | ≤ 30 to 40 |
| Fresnel S, C | 3e-14 | 1e-17 | ≤ 5 |
| ψ^(m), m ≤ 6 | 1.4e-12 (next to poles) | 8e-18 | ≤ 20 |
| Hurwitz ζ, −25 ≤ Re s ≤ 12 | about 50·\|s\|·ε, typically ≤ 10·\|s\|·ε (2e-13 next to a zero in `a`, within that point's conditioning) | same in units of ε | \|Im s\| ≤ 400, 0.05 ≤ a ≤ 5 |
| Li_s, −3 ≤ s ≤ 6 | 1e-12 | 2e-16 | \|z\| ≤ 6 |
| Lambert W, branches −3 … 2 | 2e-16 | 1e-19 | \|z\| ≤ 50 |
| Lambert W next to −1/e (\|z + 1/e\| from 1e-19 to 0.3; branches 0, ±1) | 3 ulp | 3 ulp | |
| Li_s, non-integer 3 < s ≤ 25, e^5.5 < \|z\| < e^40 | 3e-14 | 1.2e-17 | |
| γ(a, z), −4 ≤ a ≤ 8 | 8e-13 | 7e-17 | ≤ 20 |
| Γ(a, z), −8 ≤ a ≤ 20, all arg z (including the negative real axis and a at or near 0, −1, …) | 18 ulp (up to 43 where the input conditioning \|z^a e^{−z}/Γ(a, z)\| is 16–200) | 21 ulp | \|z\| ≤ 100 |
| I_x(a, b), 0.2 ≤ a, b ≤ 6 | 6e-15 | 2e-18 | \|x\| ≤ 1.5 |

Accuracy degrades in these cases:

* **Hurwitz ζ conditioning.** The condition number of ζ(s, a) with respect to s grows like |s|·log, so rounding s alone limits the relative accuracy to about |s|·ε. The library stays within a small multiple of that, up to |Im s| = 400 (the largest tested). Near a zero of ζ(s, ·), the condition number with respect to `a` is |a·s·ζ(s+1, a)/ζ(s, a)|, which can reach 10³–10⁴. That is why the error there can reach about 2e-13; these cases are input conditioning, not algorithm error.
* **Complex `a` (internal).** Li_s calls ζ(1−s, a) with complex `a`, which is accurate there because Im s = 0. With complex `a`, Re s < −6 and |Im s| > 8, Hermite's integral cancels by up to about 10³·|s|·ε. With complex `a`, Re s > 3 and small |Im s|, neither method is reliable. No public function reaches either case.
* **Bessel functions.** At |z| ≤ 16, J_ν, I_ν and j_n come from the ascending series summed in double-length arithmetic (about 1–2 µs in double, 3.5–9 µs in long double). K_ν (and through it Y_ν, H_ν) uses Temme's series for |w| ≤ 2, Steed's continued fraction CF2 for 2 < |w| < 8 or wherever Hankel's expansion does not converge, closed forms for half-integer order, and upward recurrence in the order (0.3–3 µs in double). The double-exponential Laplace integral (about 25 µs) remains only as a fallback if CF2 does not converge. Integer-order J at 1 < |z| ≤ 16 is about 1.5× slower than the old Miller recurrence (1.5 µs instead of 0.9 µs), in exchange for relative accuracy near zeros. Large |z| takes about 0.4 µs. Large order costs O(ν) recurrence steps, and its accuracy degrades slowly with ν: random tests show a median of about 40 ulp and a worst case of about 650 ulp for 20 ≤ ν ≤ 250 (before this change, the worst case was up to 10¹⁵ ulp). The uniform (Debye/Olver) expansions are not implemented. Near zeros of J_ν with |z| ≤ 16 the error is relative: a few ulp, until |J| falls to about 10⁻²⁷·|J|ₘₐₓ (double), which happens only within a few ulp of the zero. Near zeros with |z| > 16, J = (H⁽¹⁾ + H⁽²⁾)/2 is still accurate to ε·|H| absolutely, not relatively. This is as in other libraries. Y_ν near its zeros, and K, Y and H at any |z|, are still accurate only in the absolute sense near zeros.
* **Lambert W at −1/e.** W is computed to a few ulp of the exact value for the given floating-point input. Because W ≈ −1 + √(2e(z + 1/e)), an input rounding error δ moves the true W by about √(2e)·δ/(2√|z + 1/e|). That error comes from the input, not from this library. Also, a quaternion argument q = a + |v|u can only reach one side of the cut along (−∞, −1/e], namely the |v| ≥ 0 side. So branches k and −k are related by conjugation when the axis is reversed.
* **Γ(a, z).** The Legendre continued fraction is evaluated backwards, from a term count that the modified Lentz algorithm finds first. The forward Lentz product accumulated tens of ulp. The factor z^a e^{−z} is formed with a double-length exponent. The fraction is used unless z is within about 3° of the negative real axis (1 + cos arg z ≤ 0.004), or |z| ≤ 2 (|z| ≤ 0.8 for arg z ≤ 0.6π). Elsewhere a power series is used:
  * For a ≤ ½, the series is taken around the nearest pole a = −n + δ. The pole of Γ(a) and the k = n term are combined analytically as `(−1)ⁿ/n!·[expm1(log Γ(1+δ) − Σ log1p(−δ/m)) − expm1(δ log z)]/δ`, so nothing cancels at or near the non-positive integers.
  * For a > ½, both the Kummer series and the alternating series are evaluated, and the one with the smaller estimated rounding error is kept. If both exceed 16 ε and the fraction is reliable (|z| ≥ a/2), the fraction is used instead.
  * The remaining errors stay within the input conditioning |z^a e^{−z}/Γ(a, z)|.

## Note: polylog fix (a3e8bbc)

Per commit `a3e8bbc`: Euler–Maclaurin cancelled catastrophically in Hurwitz ζ for Re s < 0, and the fix "also fixes Li_s for non-integer s > 3 and |z| > e^5.5, which goes through zeta(1-s, a)". Before the fix, the error there was about 7e8 relative error in double, as measured against mpmath by the maintainer while fixing the old code (this measurement is not recorded in the repo). Current accuracy per the README table (non-integer 3 < s ≤ 25, e^5.5 < |z| < e^40): **3e-14** in double, **1.2e-17** in long double (x87).

**Not provided.** Elliptic integrals with two quaternion parameters and Hurwitz ζ with a quaternion `a` are not provided, since axis reduction needs a single quaternion argument.

## Performance and benchmarks

**Benchmarks.** `-DQUATERNION_BUILD_BENCHMARKS=ON` builds `quaternion_bench`, a self-contained suite with no dependencies. It covers core operations, elementary functions, and special functions, including Bessel and ζ at small and large arguments and orders. Each case is repeated until `--min-time` seconds (default 0.2) have passed, and the report gives the mean ns per call. `--filter SUBSTR` selects cases by `group/case/type`, and `--json FILE` writes the results. CI runs the suite in a non-gating job and uploads `bench.json`/`bench.txt` as the `benchmark-results` artifact. The timings come from shared runners, so treat them as indicative only.

```bash
cmake -B build-bench -DCMAKE_BUILD_TYPE=Release -DQUATERNION_BUILD_BENCHMARKS=ON
cmake --build build-bench --target quaternion_bench
./build-bench/quaternion_bench --filter bessel --json bessel.json
```

**Benchmarks workflow (f64173d–0ab188b).** *Benchmarks (macOS, Windows, Linux)* (`.github/workflows/bench.yml`) runs `quaternion_bench` by hand (optional `filter` and `min_time`), weekly on Sundays at 05:17 UTC, and on pull requests that change it or `bench/`, on Linux GCC 14, macOS arm64 and x86_64 Apple Clang, macOS arm64 Homebrew GCC, Windows x64 MSVC and clang-cl, Windows ARM64 MSVC and MinGW-w64 GCC. Each table goes in the job summary; it never fails on a timing. Compare only within one run. Example ([run 38979985627](https://github.com/MyGrokOrg/Quaternion_GrokBot/actions/runs/38979985627), double, ns per call):

| | Linux GCC | macOS arm64 Apple Clang | macOS x86_64 Apple Clang | MSVC x64 | clang-cl x64 | MSVC ARM64 | MinGW |
|---|---|---|---|---|---|---|---|
| quaternion `mul` | 5.9 | 2.8 | 10.9 | 11.5 | 4.8 | 5.9 | 6.8 |
| `exp` | 60.1 | 33.9 | 117.8 | 60.1 | 62.1 | 63.1 | 101.0 |

**Fix: timing on Windows (237cf6e).** `bench/bench.cpp` counted calls in a `long`, 32 bits on Windows, and its limit `1L << 40` overflowed, so every Windows case ran once (first run 38978843263: `calls` 1 everywhere, double `mul` 4200 ns with MSVC, 300 with clang-cl and 3400 with MinGW). Counts are now `long long`; no library change.

Before/after timings and accuracy for the Hankel/Temme Bessel and sieve-accelerated ζ work (71e14b6) and the small-|z| Bessel kernels (33dc60a; new benchmark cases for J, I, j_n, Y and K at |z| ≈ 0.5–10) are on the [[Changelog]] page.

**Trade-offs in 33dc60a (from CHANGELOG/README):** small-|z| J, I, j_n, Y and K are 9–114× faster than before, except integer-order J at 1 < |z| ≤ 16, which runs at about 0.6× the old speed in double and 0.8× in long double. That is, it is about 1.5× slower than the old Miller recurrence (J_3, |z| ≈ 6: 893 → 1,485 ns double, 4,926 → 6,476 ns long double) in exchange for relative accuracy near zeros; long double Y_ν at small |z| went from 12.1 to 18.3 ulp (double 10.8 → 11.2 ulp); J near zeros with |z| > 16, and Y, K, H near zeros at any |z|, are still accurate only in the absolute sense.

## Bugs found by the nightly fuzz job (4078ad7, from CHANGELOG.md)

Worst error in ε over 400 fuzz samples (seed 11), double / long double, before → after:

| Function | Cause | Before | After |
|---|---|---|---|
| `riemann_zeta` next to s = 0 (\|s\| ≲ 10⁻³) | functional equation used ζ(1 − s) with 1 − s rounded; now a Taylor series about 0 for \|s\| < 0.25 | 1.8e11 / 1.4e11 | 11.8 / 9.3 |
| `polylog(s, z)`, non-integer s next to a positive integer | two 1/δ poles, now combined analytically; series stopped early next to a trivial zero of ζ(s−k) | 3.5e13 / 7.1e16 | 100 / 109 |
| `lambert_w` branch 0, 1 < \|z\| ≤ 3 | Halley's start could converge to W₋₁ or W₁; now starts from log(1+z) or the branch-point series and checks the range | 3.6e16 / 7.5e19 | 1.0 / 1.1 |

Other examples: ζ at s = −10⁻⁷ went from 2.6e6 ulp to 0.3. Li_s at s = 3.00000001, z = −0.8 went from 6.9e13 / 1.2e15 to under 64. On a grid over 1 < \|z\| ≤ 6, 407 W₀ points were wrong before and none of 32,800 are now. The README now gives Li_s for −3 ≤ s ≤ 6 as ≤ 110 ε in the fuzz job, including s within 10⁻¹⁰ of an integer. Regression test: `fuzz_regressions_zeta_polylog_lambert` (17 mpmath references).

## Fixes and limits found by the fuzz job in 0d3ae9b–e3f6f45 (from CHANGELOG.md)

* **Fixed (3bcefb2, seed 2871196519):** `cyl_neumann`/`cyl_hankel_1` at large order and tiny |z| returned NaN when H⁽¹⁾_{ν+1} overflowed but the result did not (e.g. ν ≈ 75, |z| ≈ 4.4e-3, Y ≈ −1.24e306). J, then below the smallest normal number, is returned as 0, and Y/H⁽¹⁾ are now exact to < 1e-12. Test `neumann_near_overflow`.
* **Documented limit:** another Bessel intermediate can still overflow just below the largest double. Y_ν at ν = 84.5, |z| ≈ 0.014 gives −inf for Im Y ≈ −1.87e307 (seed 1304285165, clang-18/libc++).
* **Airy in long double:** the largest fuzz error seen was 69.6 ε at z ≈ −18.6 + 5.8i. This is conditioning (91cad1a): mpmath gives a condition number |z·Ai′(z)/Ai(z)| of 86.2 there (|z|^{3/2} = 86.3). Over 200 inputs perturbed by up to 10⁻³ around that point, errors stayed below 1.03 × condition × ε (median 0.3), in double and long double, on libstdc++ and libc++. The same point gives 8.4 ε with gcc-14/libstdc++. The fuzz bound is now 128 ε.

## Fix: Hurwitz ζ with FMA contraction (1adef77, from CHANGELOG.md)

With GCC 14 and `-march=haswell`, `hurwitz_zeta` returned `-inf` in float and double at s = −1.75 + 120i and −1.25 + 120i (a = 1.25), and double errors reached 25–103 |s|ε at |Im s| = 20 and 120. The Hermite-integral path subtracted (a − it)^{−s} − (a + it)^{−s} as two exponentials; GCC's FMA contraction rounded the two conjugate products differently, leaving a 1-ulp gap that, divided by ≈ 2πt near t = 1e-320, overflowed. The difference is now computed as 2·e^{−s·c}·sinh(s·d) (c = log|a + it|, d = i·atan(t/a); for complex `a`, d via `log1p`), so it no longer comes from a subtraction. No compiler flags or pragmas were added.

Errors against mpmath (161 references in `test_special2`, worst in |s|ε):

| Build | Before | After |
|---|---|---|
| GCC 14 `-march=haswell`, float | inf | 0 |
| GCC 14 `-march=haswell`, double | inf (2 × `-inf`; others up to 103) | 2.58 |
| GCC 14 `-march=haswell`, long double | 3.69 | 3.69 |
| Without FMA, double / long double | 2.58 / 3.69 | 2.58 / 3.69 |

A random sweep of 150 points gives double max 1.89 → 1.87 without FMA and 2.27 → 1.87 with FMA, and long double 2.1 → 1.78.

**Speed** (new/old time, median of 5, `-O3`): `hurwitz(−7/4+120i, 1.25)` 0.20–0.23 in double and 0.14 in long double; `hurwitz(−1/2+20i, 2.75)` 0.54–0.91 in double and 0.91–0.93 in long double; `polylog(1/2, −3+i)` is unchanged (0.88–1.03).

## Fixes for the nightly fuzz failures (e566173–338be8e, from CHANGELOG.md)

The nightly fuzz failed on Oct 17–23, 25 and 26 (a new random seed each night). Each fix has its own commit and regression test: `asinl` next to ±1 (e566173), `hurwitz_zeta` in the critical strip (f2f43dc), the fuzz error measure for `hurwitz_zeta` next to its zeros (715587b), `cyl_neumann` next to overflow (f403521), logging of fuzz points (6cf9fc0), `log` and `sqrt` with a subnormal vector part (d84e26b) and the fuzz error measure for `airy_bi` next to its complex zeros (338be8e).

* **`asinl` next to ±1 on x86_64 macOS and MinGW-w64 (`QUATERNION_X87_LIBM`).** Apple's `asinl` is off by up to 4.14e3 ulp next to ±1 (`fuzz/libm_check_full.cpp`, seed 12, new range `asin@pm1`: x = ±(1 − d), d ∈ [2⁻⁴¹, 2⁻¹), 300 inputs; median 12.8 ulp, 221 of 300 off by more than 1 ulp; [run 40534324484](https://github.com/MyGrokOrg/Quaternion_GrokBot/actions/runs/40534324484)). New kernel `detail::lm::asin` for |x| > 1/2: atan2(|x|, √((1 − |x|)(1 + |x|))) with the product in double length; 4.14e3 → 0.468 ulp there (glibc 2.41 on a local Intel Xeon: 0.435), 0.712 → 0.685 on (−1, 1). `acosl` is accurate there (0.931) and stays Apple's. Fuzz in long double on `macos-15-intel`, 250 samples, the nightly seeds 892322074 and 3346008858: 1 and 3 failures before (all quaternion `asin` on the real axis next to ±1, worst 324 and 1.13e3 ε, bound 16; [run 40534297612](https://github.com/MyGrokOrg/Quaternion_GrokBot/actions/runs/40534297612), [run 40534310904](https://github.com/MyGrokOrg/Quaternion_GrokBot/actions/runs/40534310904)), 0 after (worst `asin` 1.76 and 1.65 ε, as on Linux; [run 40534324484](https://github.com/MyGrokOrg/Quaternion_GrokBot/actions/runs/40534324484), [run 40534337990](https://github.com/MyGrokOrg/Quaternion_GrokBot/actions/runs/40534337990)). Regression test: `test_x87_libm` checks 492 mpmath references (the 10 inputs of the failing nightly runs, 480 random ones next to ±1 and in (1/2, 1), and ±1) at 1 ulp; with the kernel on (GCC 14 and Clang 19) 467 are correctly rounded and none is off by more than 1 ulp. The README's *Fine* entry `asinl` 0.71 only held away from ±1. `fuzz/libm_check_full.cpp` draws the new range after the old ones (their inputs are unchanged), and its kernel results are still the same bits on macOS and Linux (7,349 of them).
* **`hurwitz_zeta` in the critical strip with a just above an integer.** Hermite's integral was evaluated with Re a shifted into (lo − 1, lo], so a = 1.0076 became 0.0076, where the integrand peaks at about e^6.3 times its value at t = 0 and the integral cancels: 486 ε at s = 0.1640 + 4.6003i, a = 1.00763 (GCC 14, x86-64; clang-cl ARM64 gave 626 ε in the nightly [run 39261302232](https://github.com/MyGrokOrg/Quaternion_GrokBot/actions/runs/39261302232), seed 1866713422; bound 295). Now a is shifted up by one more when that lowers the peak by more than it scales the terms a^−s (which for Re s < 0 grow with a; shifting always would cost up to 332 ε in `test_special2`'s hard-region table): 486 → 1.23 ε at that point. Fuzz with `--only hurwitz_zeta --n 1500`, seeds 1, 2 and 3, double and long double (local, GCC 14): the worst errors per seed are unchanged (double 212, 154, 697 ε; long double 333, 747, 2.76e3 ε; all at Re s < 0; the long double 2.76e3 ε of seed 3 exceeds its bound 1593 before and after); a local per-point comparison on the same regions changed 1 to 11 of 1,500 results per seed and left the worst error of each region (Re s < 0, 0 ≤ Re s < 1, Re s ≥ 1) unchanged. Regression test: the point in `test_special2`'s fuzz-regression table (bound 64 ε; before 486 ε in double and 276 ε in long double; the table's worst is now 4.39 and 10.4 ε).
* **Fuzz error measure for `hurwitz_zeta` next to its zeros (`fuzz/fuzz.py`).** MSVC x64 failed s = 0.2255, a = 0.4152 (real axis) with 156 ε > 64 in [run 39261302232](https://github.com/MyGrokOrg/Quaternion_GrokBot/actions/runs/39261302232) (seed 1123492188). ζ(s, a) = 0.00238 there is the difference of the leading terms of Hermite's formula, a^−s/2 and a^(1−s)/(s − 1), of size L = max(|a^−s|, |a^(1−s)/(s − 1)|) = 1.22, so an error of a few ε·L is the accuracy limit, not a kernel fault. For Re s ≥ 0 the scale is now max(|ζ|, L/16): it changes only where |ζ| < L/16 (near a zero) and stays |ζ| everywhere else, so no other bound is loosened (Re s < 0 keeps its largest-term rule). That point: 156 → 4.89 ε. Of the samples with Re s ≥ 0 in `--only hurwitz_zeta --n 1500` with seeds 1, 2 and 3, 0 of 825, 0 of 811 and 1 of 816 get the new scale. New `fuzz/fuzz_selftest.py`, run by the nightly Linux jobs before the fuzz: it checks that point (≤ 64 ε) and that the old kernel's 486 ε at s = 0.164 + 4.600i (|ζ| = 0.64 > L/16 = 0.062) still fails.
* **`cyl_neumann` gave an infinite vector part next to overflow.** Y_ν(−0.00118 + 9.8·10⁻⁶ i) with ν = 66.08 is −1.07·10³⁰⁴ − 3.21·10³⁰³ i, but the vector part came out −∞ (nightly [run 39596294670](https://github.com/MyGrokOrg/Quaternion_GrokBot/actions/runs/39596294670), GCC 14 `-march=haswell`, seed 1825170956: ∞ ε). The kernel (`bessel_jyh`) is finite there; the overflow was in the lift from the complex result to the quaternion axis (`detail::sf::lift`), which formed Im f / |v| = −3.3·10³⁰⁸ before multiplying by the unit-vector components. When that quotient is not finite and Im f is, the lift now forms (x / |v|) · Im f instead; nothing else takes the new path, so all other results keep their bits (`test_bitident` and every golden hash unchanged). That point: ∞ → 8.37 ε (relative to |Y|, local GCC 14 x86-64). Regression test `neumann_tiny_vector_part_near_overflow` in `test_special2` (i axis and an oblique axis, 10⁻¹² against mpmath; it fails 3 checks without the fix).
* **Fuzz error measure for `airy_bi` next to its complex zeros (`fuzz/fuzz.py`).** Apple Clang arm64 failed `airy_bi(5.4274 + 9.6021i)` with 210 ε > 128 ([run 39122864880](https://github.com/MyGrokOrg/Quaternion_GrokBot/actions/runs/39122864880), seed 2852262293, n = 250; the library is unchanged, see below). The point is 0.0209 from the Bi zero 5.41394 + 9.58610i, where Bi (|Bi| = 0.0304) is the difference of terms of the size of Ai (|Ai| = 0.216) and the condition number |z Bi′/Bi| is 526, so an error of a few ε·|Ai| is the accuracy limit. For Re z ≥ 0 the scale is now |Ai| where |Bi| < |Ai|/4 and stays |Bi| everywhere else (Re z < 0 keeps max(|Ai|, |Bi|)): that point 210 → 29.5 ε (bound 128), a result 300 ε·|Ai| off there still fails (2135 ε → 300 ε), and a 1e−13 relative error at z = 3 + 2i still fails (450 ε). Samples that get the new scale in `--only airy_bi --n 1500`, seeds 1, 2 and 3: 0 of 781, 0 of 724 and 0 of 767 with Re z ≥ 0 (the zone is thin; the nightly hit it once in 250). The library, its contraction and the bit-identity hashes are not touched: on this Linux GCC 14 build `--only airy_bi --n 250 --seed 2852262293` gives 49.1 ε (double) and 27.3 ε (long double) before and after. `fuzz/fuzz_selftest.py` checks the three points above (the first fails with the old measure).
* **`log` and `sqrt` with a subnormal vector part returned ∞.** `log(−1 + 1e−310 i)` gave π·i as +∞·i, and `sqrt(−1 + 3e−311 i + 4e−311 j)` gave (∞, ∞, 0) instead of (0.6, 0.8, 0) (the lift `detail::along` formed f = v / |v| with |v| subnormal, which overflows, before multiplying by the unit-vector components). Found while fixing the `cyl_neumann` overflow above (the same quotient in the special-function lift). When v / |v| is not finite but v is, `along` now forms (x / |v|)·v, with |x / |v|| ≤ 1; nothing else takes the new path, so all other results keep their bits (`test_bitident`, 90 checks, passes with and without `QUATERNION_X87_LIBM`; golden hashes unchanged). Before → after (GCC 14, x86-64, float / double / long double alike, |v| = 5·min/256 for the second input, 3 and 4 in units of min/256): `log(−1 + t i)` (0, ∞, 0, 0) → (0, 3.14159, 0, 0); `log(−1 + 3t i + 4t j)` (0, ∞, ∞, 0) → (0, 1.88496, 2.51327, 0) = π(0.6, 0.8); `sqrt` of the same (∞, ∞, 0) → (0.6, 0.8, 0). `acos(−2 + …)` was already correct (π, −0.790175, −1.05357 = −acosh 2·(0.6, 0.8)) and is only a guard in the test. Regression test `subnormal_vector_part` in `test_math` (i axis and the axis (0.6, 0.8, 0), 8 ε against mpmath values): 12 failed checks before, 0 after.
* **Fuzz points logged with the seed (`fuzz/fuzz.py --points`, `--replay`).** A failure line gave p1 and z but not p2 or the axis, so a failing point could only be rerun with the whole seed (the `cyl_neumann` failure above: axis not in the log). Failure lines now end with the exact evaluator input, and `--points FILE` writes every sample (type, function, hex inputs, axis, region, evaluator output, status, error, bound) under a header with the seed; the nightly jobs and the long double fuzz of *libm-check* upload it next to the report. `--replay FILE` reruns the samples of a points file. Locally (GCC 14): seed 1825170956, `--n 250`, double and long double: the report is unchanged, 19.6 s (20.0 s without `--points`), 19,501 lines, 2.9 MB (0.93 MB gzipped); replaying the file of seed 7, `--n 40` gives the same report and the same file. Replaying the nightly `cyl_neumann` point on the i axis: ∞ ε (FAIL) with the library at a86925f, 8.37 ε after the fix above.

## `riemann_zeta` speed-up: `log_dd` with one `exp_dd` (f9b010e–199da52, from CHANGELOG.md)

* **Change.** `detail::sf::log_dd` (the double-length logarithm behind `riemann_zeta`'s Euler–Maclaurin sum, `lgamma_dd` and `clog_dd`) started from `y = log(x.hi)` and took two Newton steps `y += x·exp(−y) − 1`, one `exp_dd` each. The second step only supplies the −u²/2 term, so it is now `log x = y0 + u − u²/2` with `u = x·exp_dd(−y0) − 1` (|u| ≈ ε, the u³ term is below the double-length rounding). One `exp_dd` instead of two. In `riemann_zeta` only primes call `log_dd`, but at |Im s| = 10³ that is still about 85 % of the time (about 5 800 cycles per prime) and about 50 % at 10⁶ (rdtsc, double).
* **Before / after, local figures, not CI** (one run of each build on the same machine, mean of 200, 20, 4 and 2 calls for t ≤ 10³, 10⁴, 10⁵, 10⁶ (half as many in long double), `riemann_zeta(2 + t i)`; clang 22.1.8 from Zig 0.17.0, `-O2 -DNDEBUG`, generic x86-64 without FMA; Intel Xeon 2.4 GHz, a shared box, so ±10 % noise is possible). Double, µs: t = 10: 28 → 16; 10²: 48 → 26; 10³: 192 → 103; 10⁴: 1 345 → 767; 10⁵: 10 569 → 6 194; 10⁶: 123 888 → 91 029. x87 long double, µs: 66 → 44; 129 → 95; 508 → 378; 3 741 → 2 920; 32 660 → 26 385; 300 913 → 250 380. `riemann_zeta(−1.5 + t i)` in double, µs: 122 → 79; 142 → 92; 290 → 175; 1 492 → 843; 10 996 → 6 385; 125 309 → 88 859. That is 1.36–1.85× in double and 1.2–1.5× in long double; the gain falls as t grows because the sum itself (one `exp_split` per term, 135 cycles at small t and 411 at 10⁶ from cache misses on the 4.8 MB log table; about 1 400 cycles per term in long double) takes over. About 0.06–0.09 µs per unit of |Im s| in double now (README: it was 0.1).
* **Accuracy and bits.** Worst error against mpmath over the 18 points (Re s = 2, ½, −3/2 × t = 10…10⁶) is 2.2 ε in double and 4.2 ε in x87 long double, before and after. `log_dd` itself differs in the low bits of `lo` for about 42 % of 700 000 random inputs; on the inputs checked against mpmath the old and new errors are the same size (about 10⁻³² relative), and the larger differences sit where both versions share `exp_dd`'s limits (x near 1, where the absolute error of `exp_dd` is large relative to ln x, and x above 10³⁰⁰, where e^−y underflows in `lo`); on the new test's 14 inputs the new one is within 0.4 ε² in double and 0.7 ε² in long double, but all 36 `riemann_zeta` results (18 points × double and long double, through the quaternion overload) are bit-identical to those of 637a6e5; the new test `riemann_zeta_em_bits` stores them (bit-for-bit with `-DQUATERNION_TEST_EXACT_ZETA_BITS` on the machine that made them, checked locally; CI compares within 16 ε, because the last bits of sin, cos, exp and the C++ library's complex exp differ between libms and libraries, and the libc++ jobs on Ubuntu 24.04 differ from the stored bits) and `log_dd_one_exp_accuracy` keeps `log_dd` within 16 ε² of ln x. `test_bitident` is unchanged with and without `QUATERNION_X87_LIBM` (the x87 build uses its own `log_dd` in `detail/x87_libm.hpp`).
* **Not done here.** A Riemann–Siegel branch for large |Im s|, which would be O(√|Im s|) instead of O(|Im s|), is queued separately.

## constexpr (0319fc7)

Constexpr on every supported toolchain (GCC 14, Clang 18/19, libstdc++ and libc++, C++23), checked with `static_assert` in `tests/test_constexpr.cpp`:
* all arithmetic, including the Annex G division with its power-of-two scaling (constant evaluation used to compute `p * inverse(q)`; it now runs the same algorithm as at run time);
* comparisons, `conj`, `norm`, `dot`, `cross` and `inverse`;
* `abs`, `normalize` and `proj` (new);
* integer `pow`;
* construction, access, the tuple protocol and the literals.

Runtime results and code are unchanged: the constexpr helpers run only under `if consteval`, and at run time the same `std::` calls run as before.

**Where compile time and run time can differ:**
* **FMA builds** (e.g. `-march=haswell`, `-march=native`): the compiler may fuse the runtime product and the division's sums into FMAs, which constant evaluation never does, so the last bits can differ. Without FMA they are identical.
* **`abs`:** the constexpr `hypot` is correctly rounded, and glibc's isn't always, so they differ by 1 ulp in about 0.2–0.4% of inputs. In all 300 double cases checked with mpmath, the constexpr one was closer.
* **Special values:** an operation that would produce a NaN (and, on GCC, an overflow to infinity) is not a constant expression, so Annex G special-value results are runtime-only.

## FMA audit (30e5748–c7c27d6, from README and CHANGELOG.md)

After the Hurwitz ζ fix (1adef77), every place that subtracts nearly equal values was checked in FMA and non-FMA builds. `fuzz/fma_audit.py` runs the same exact inputs through four builds (GCC 14 and Clang 19 at `-O2`, each without and with `-march=haswell`) and compares each with mpmath. Figures are double, worst error in ε, 300 points per site or function, seed 1.

**Fixed** (before → after):

| Site | Before | After |
|---|---|---|
| `erfc`, 0.4 ≤ \|Re z\| ≤ 1.3 | 19.4 (no FMA), 47.9 (GCC haswell); FMA-sensitive | 8.46, 12.3 (10.6 Clang haswell); results differing between builds 256/300 → 23/300 |
| `erf`, tiny vector part | 76.5 | 17.7 |
| `comp_ellint_1`, k next to ±1 | 7.28e5 | 2.45 |
| `comp_ellint_3`, real k next to ±1 | 7.6e5 (no FMA), 6.54 / 6.27 (haswell); FMA-sensitive | 6.66 / 6.54 / 6.27 |
| `ellint_1`, k next to 1, φ next to π/2 | 5.39e11 | 4.68 |
| `ellint_2`, φ next to π/2 | 8.35 | 7.64 |
| `ellint_3`, k next to 1, ν sin²φ next to 1 (÷ conditioning in φ) | 1.19e6 | 0.406 |
| `atanh`, z next to ±1 with \|z\| > 1 | 8.5e4 | 0.471 |

* `erf`/`erfc` (30e5748): the double-length Maclaurin series now covers \|Re z\| < 5/4 with \|z\| < 4 instead of the long continued fraction, and `erfc` there is 1 − erf rounded once.
* Elliptic integrals (373339b): k′² = (1 − k)(1 + k), 1 − k² sin²φ = k′² + (k cos φ)², the reduced amplitude uses (−1)^m sin φ and (−1)^m cos φ, and 1 − ν sin²φ in Π is formed without cancellation.
* `atanh` and `atan` (f52ff86): Kahan's forms for \|Re z\|, \|Im z\| < 2.
* Over the 64 audited functions, `erf` and `erfc` were the only FMA-sensitive ones (erf 14.6 → 7.66 without FMA, 29.4 → 8.58 GCC haswell; erfc 22.8 → 7.77, 49.3 → 4.7); none is now. About 30 other sites were checked and are fine; the full list is in the README's *FMA audit* section.

**Found by the new elementary-function fuzz regions** (`fuzz/fuzz.py`, 250 points per function and type, seed 20261014), both fixed in f52ff86:

* **libc++, real arguments.** Real arguments of `asin`, `acos`, `asinh`, `acosh`, `atanh` and `atan` go through the Annex G path, which called the `std::complex` functions instead of this library's kernels; on libc++ that gave 50 failures, now 0. Clang 18 with libc++, double: `asin` 3.23e3 → 1.87, `asinh` 812 → 1.65, `acosh` 2.29e6 → 1.27, `atanh` 912 → 1.38; long double: `asin` 73.7 → 1.68, `asinh` 2.78e3 → 1.56, `acosh` 4.04e7 → 1.4, `atanh` 2.67e3 → 1.42.
* **`atan` with a tiny vector part** (every library): double 4.5e15 → 1.07 (1.08 haswell), long double 9.22e18 → 1.51.

The harness fix (20959ac) means `expint` and Hurwitz ζ with Re s < 0 are now actually checked; at seed 20261014 `expint` reaches 6.4 ε (7.87 GCC haswell, 9.36 Clang haswell) in double and 12 ε in long double, and Hurwitz ζ 114 ε (double) and 72.7 ε (long double), within its 64·\|s\| ε bound.

**Documented limits** (not caused by FMA; identical or nearly identical in all builds):

* **`log`, `log10` next to |z| = 1** (fixed in b6261b6–df82f57; see [log near |z| = 1](#log-and-log10-near-z--1-b6261b6df82f57-from-readme-and-changelogmd) below). log|z| was computed as log(hypot(x, y)), which was accurate only absolutely there.
* **Special functions with a tiny vector part.** For `expint`, `cyl_bessel_j` with |z| > 16, `airy_ai` and `polylog`, the vector part of f(a + |v|u) for tiny |v| is accurate to about ε·|f| absolutely, not relative to its own size (worst 4.5e15, 1.51e149, 6.3e150 and 6.45e41 ε relative to the vector part, for |v| from 10⁻¹⁵⁰ to 10⁻⁶).
* **`comp_ellint_2` next to k = 1.** E = R_F − (k²/3)·R_D, and both terms grow like log(1/k′) while E → 1, so the subtraction loses a few bits: 46.5 ε before and after.
* **Relative error near zeros.** Measured relative to |f| without an envelope, Ci next to its zero 0.6165 (1.79e9 ε), `assoc_legendre` (3.98e7), `hermite` (6.77e3), `cyl_hankel_2` (252), `legendre` (220), `laguerre` (211) and `chebyshev_t` (173) reach large values only at points next to zeros; these are the same in all four builds and are absolute-accuracy limits, not FMA effects.

**Speed**, new/old (medians of 5 alternating runs, `-O3`, shared machine, so treat as rough):

| Case | GCC 14 | GCC 14 haswell | Clang 19 |
|---|---|---|---|
| `erf` (bench inputs), double / long double | 0.59 / 0.56 | 0.61 / 0.55 | 0.56 / 0.57 |
| `erf(0.8+1.5i)` | 0.42 / 0.29 | 0.35 / 0.31 | 0.28 / 0.35 |
| `erfc(0.6+0.5i)` | 0.12 / 0.08 | 0.10 / 0.08 | 0.08 / 0.09 |
| `erfc(2.5+i)`, `erfc(0.6+5i)` (unchanged path) | 0.97–1.06 | 0.97–1.01 | 1.01–1.03 |
| `atanh` | 0.43 / 0.45 | 0.35 / 0.44 | 0.43 / 0.42 |
| `atan` | 0.51 / 0.47 | 0.43 / 0.49 | 0.51 / 0.47 |
| elliptic integrals (6 cases) | 0.96–1.08 | 0.92–1.11 | 0.97–1.07 |

## Windows: MSVC and clang-cl (e066b5c–734ed05, from README and CHANGELOG.md)

Supported toolchains are listed on [[Setup and Installation|Setup-and-Installation]]. Things that behave differently on Windows:

* **`long double` is `double`.** MSVC, and clang-cl, which follows its ABI, have no extended type, so `quaternion<long double>` is a binary64 quaternion with double accuracy, and its results equal `quaternion<double>`'s. The x87 code paths are compiled out, and tests against long-double references run at double tolerance.
* **The Universal CRT's `hypot` is not correctly rounded.** It is 1 ulp off in 370 of 200,000 float and 32,576 of 200,000 double inputs (seed 42). `abs` and `normalize` still call `std::hypot` at run time, so they can be 1 ulp off there, and they have their own Windows reference hashes in `test_bitident`. A `constexpr` `abs`, which is correctly rounded, differs from the runtime one in 25 of the 256 test values (glibc: at most 16).
* **Vector norm on Windows (`detail::vnorm3`, fff838a).** With the CRT's nested `hypot`, functions at large ‖v‖ inherited ‖v‖ times its error, and the first MSVC fuzz run failed 4 points. The vector norm now uses a correctly rounded three-term norm (exact squares, a double-length sum and one Newton step), on Windows only. Before → after, MSVC fuzz at seed 20261014 (double):

  | Function | Before | After | Bound |
  |---|---|---|---|
  | `sinh` at ‖v‖ = 109 | 63.8 ε | 1.75 ε | 16 |
  | `tgamma` at ‖v‖ = 25.6 | 69.1 ε | 2.51 ε | 64 |
  | `riemann_zeta` at ‖v‖ = 237 and 250 | 482 and 486 ε | 4.02 ε overall | 64 |
  | `tgamma_upper` | 6.01 ε | 2.24 ε | |

  `vnorm3` was correctly rounded in all 3,000 double and 2,979 float test norms, at about the speed of the nested glibc `hypot` (1.0–1.35×, noisy). Linux builds keep `std::hypot`. The CRT's other functions weren't the cause: over 4,000 inputs each its worst errors are `sin` 0.66, `cos` 0.74, `sinh` 0.85, `cosh` 0.94, `exp` 0.52, `log` 0.5, `expm1` 2.27 and `log1p` 0.99 ulp.
* **Fuzz on Windows** (double, seed 20261014, 250 samples per function; updated in 3a350d5–734ed05): 0 failures in all five Windows builds (MSVC, MSVC `/arch:AVX2 /fp:contract` and clang-cl `/arch:AVX2` on x64, MSVC and clang-cl on ARM64). Every worst error is within 1.37× of plain MSVC's (`expint` 9.18 vs 6.68 ε, MSVC `/arch:AVX2 /fp:contract`) and within 1.79× of GCC 14's (`log` 1.62 vs 0.907 ε at z ≈ 1.571 + 0.00057i, the same in all five builds); the README rounds these to 1.4× and 1.8×. This corrects the earlier "within 1.5× of GCC 14", which stopped holding for `log` once the |z| = 1 fix brought GCC 14 to 0.907 ε while MSVC stayed at 1.62.
* **ARM64 `hypot` (3a350d5–734ed05).** The ARM64 Universal CRT's `hypot` rounds differently from the x64 one: it differs from a correctly rounded `hypot` in 29,052 of 200,000 double inputs (x64: 32,576) and 370 of 200,000 float inputs (same as x64), 1 ulp each (seed 42). Double `abs` and `normalize` therefore have their own ARM64 reference hashes, and a constexpr `abs` differs from the runtime one in 23 of 256 values (x64: 25). Every other hash matches the glibc goldens on ARM64.
* **MSVC `/fp:contract` fix (91c8d58, 088b15f).** MSVC with `/fp:contract` fuses multiply-adds across statements and inlined calls (for example the product in `two_prod` with the following `fast_two_sum`), which broke the double-length arithmetic of the special functions. Both headers now compile their own code with `#pragma fp_contract(off)` when `_M_FP_CONTRACT` is defined. Since 7fcb001–fc09a83 (f0b7fcd) each header saves the includer's floating-point pragma state with `#pragma float_control(push)` before that and restores it with `#pragma float_control(pop)` at its end, so code after the include keeps whatever contraction state it had: contracted under `/fp:contract`, and not contracted after a user's `#pragma fp_contract(off)`. Until then the headers ended with `#pragma fp_contract(on)`, which overrode a user's `fp_contract(off)` for the rest of the translation unit (`test_fpcontract` failed on x64 `/arch:AVX2 /fp:contract` and ARM64 `/fp:contract`; after the fix it passes, and the Windows bit-identity jobs still find the library's own code uncontracted). Nothing changes on GCC, Clang, clang-cl, or MSVC without `/fp:contract`. Before → after, fuzz at seed 20261014, 250 samples per function, double, x64 `/arch:AVX2 /fp:contract` / ARM64 `/fp:contract`:

  | | Before | After |
  |---|---|---|
  | Fuzz failures | 88 / 89 | 0 / 0 |
  | `cyl_bessel_j` | 1.33e5 / 1.02e5 ε | 24.7 / 24.7 ε |
  | `sph_bessel` | 4.71e4 / 4.71e4 | 8.13 / 8.88 |
  | `riemann_zeta` | 1.19e3 / 1.19e3 | 4.02 / 4.02 |
  | `cyl_bessel_j_int` | 1.17e3 / 1.17e3 | 64.1 / 64.1 |
  | `cyl_bessel_i` | 871 / 968 | 22.8 / 22.8 |
  | `tgamma` | 60.7 / 60.6 | 2.51 / 2.51 |
  | `erfc` | 28.8 / 28.8 | 4.39 / 4.39 |
  | `airy_bi` | 90.4 / 209 | 32.7 / 32.7 |

  Test suites (x64 `/arch:AVX2 /fp:contract`, Release) went from 281 failed checks in 3 suites to all 9 passing.
* **Contraction elsewhere on Windows.** MSVC doesn't contract with `/arch:AVX2` alone, so those builds are bit-identical to plain MSVC. clang-cl contracts within an expression with `/arch:AVX2` and on ARM64, as Clang does with `-march=haswell`: 30 of 45 bit-identity hashes differ from non-contracting builds, but all suites pass and fuzz is clean, so no change was needed.
* **`/fp:fast` is not supported** (like `-ffast-math`): `test_constexpr`'s `static_assert`s don't compile with it (C2607).
* **Sanitizers on Windows (a9ca996–0ab188b).** Job *asan*: AddressSanitizer with MSVC x64 (Debug and Release) and ARM64 (Release), using the toolset's runtime, and with clang-cl x64 (Release, LLVM's runtime and the release CRT, which clang-cl's ASan requires). All 11 suites pass (12 since 5b29043). UBSan is not run on Windows.
* **MinGW-w64 GCC (a9ca996–0ab188b).** Job *mingw-w64 gcc*: MSYS2 UCRT64, GCC 16.2, Ninja, Debug and Release; libstdc++ with the Universal CRT for most C functions and mingw-w64's own x87 code for the long double ones. All 11 suites pass (12 since 5b29043), including the comparisons against libstdc++'s `std::` special math functions. Differences from the other platforms:
  * mingw-w64's x87 long double functions are inaccurate like Apple's: with them, `test_special2` failed 16 long double checks (`riemann_zeta` 11, `tgamma` 3, `cyl_neumann` 1, `cyl_bessel_j` 1; worst `riemann_zeta` 5.76e3 ε) in the first run ([38976794529](https://github.com/MyGrokOrg/Quaternion_GrokBot/actions/runs/38976794529)). Since 9ebb075 `QUATERNION_X87_LIBM` is on by default here too, and all checks pass: long double accuracy limits worst 257 ε (`cyl_bessel_j`), real axis vs mpmath worst 23.4 ε (`expint`), the same as GCC on macOS x86_64; the kernels give the same mpmath results as on Linux. mingw-w64's `tgammal` and `lgammal` also overflow early (`tgammal(1755.5)` and `lgammal(denorm_min)` are inf); the kernels give 8.29e4931 and 11398.8 (`test_x87_libm` checks these against mpmath on every platform since 09837d1).
  * The double `hypot` is the Universal CRT's (the `double@ucrt` golden hashes apply). mingw-w64's `hypotl` differs from a correctly rounded one in 33,548 of 200,000 long double inputs, 373 of them by more than 1 ulp, so `abs` and `normalize` have their own long double golden hashes (`long_double@mingw`).
  * libstdc++'s complex `asinh` and `acosh` come from mingw-w64's `casinh` etc., off by up to 323 ε near 0 (double, 0.001 + 0.002i), so `test_special` compares against them at 1e-12, as on macOS.
  * `std::print` (used only by the example) needs `-lstdc++exp` with this GCC; CMake adds it for the example.
* **Not tested on Windows:** 32-bit x86, `/arch:AVX512` and ARM64EC.
* **Known gaps on Windows (14f5b3f, recorded, not fixed):**
  * MinGW-w64 GCC is slow at quaternion division: 269.7 ns per call in double, against 49.2 (MSVC x64), 51.4 (clang-cl x64) and 35.4 ns (MSVC ARM64) in the same benchmark run ([run 38979985627](https://github.com/MyGrokOrg/Quaternion_GrokBot/actions/runs/38979985627), `core/div/double`). Not investigated.
  * **Fixed in 637a6e5:** the cause was the eight `scalbn` calls per division; mingw-w64's x86_64 `scalbn` is x87 `fscale` code (9.5 ns per call on an AMD EPYC 7763 runner). With the new macro `QUATERNION_FAST_SCALBN` (on by default with MinGW-w64 only, same bits) `core/div/double` 71.7 → 33.3 ns, `core/div/float` 76.8 → 31.1 ns ([run 40759197059](https://github.com/MyGrokOrg/Quaternion_GrokBot/actions/runs/40759197059)); the 269.7 ns was not reproduced (that runner's CPU was not recorded). Details on [[Changelog]].
  * No UBSan on Windows (MSVC has none; clang-cl's is not run).
  * No ASan with clang-cl on ARM64 (only MSVC ASan runs there).
  * No LLVM MinGW (clang with mingw-w64) builds.
  * No MinGW on ARM64.
  * No nightly fuzz with MinGW (its long double kernels and libstdc++ builds are covered by the test suites only).

## macOS: Apple Clang and Homebrew LLVM (a885a62–357222e, from README and CHANGELOG.md)

Supported toolchains are listed on [[Setup and Installation|Setup-and-Installation]]. All 10 test suites pass in all seven macOS jobs (arm64: Apple Clang 21.0 and Homebrew LLVM clang 23.1, Debug and Release; x86_64: Apple Clang 17.0 Debug and Release, LLVM clang 22.1 Release). Apple Clang has every C++23 feature the library uses. libc++ has no `std::` special math functions, so those comparisons are skipped. Things that behave differently on macOS:

* **Vector norm (`detail::vnorm3`, 10b7bcc).** Apple's `hypot` is not correctly rounded: it differs from a correctly rounded one in 31,923 of 200,000 double inputs on arm64 and 27,884 on x86_64, in 33,178 of 200,000 long double inputs on x86_64, and in 370 of 200,000 float inputs (`test_constexpr`, seed 42). As on Windows, ‖v‖ is now `detail::vnorm3` on macOS (macro `QUATERNION_OWN_VNORM`). `abs` and `normalize` still call `std::hypot` and have their own golden hashes; a `constexpr` `abs` differs from the runtime one in 24 (arm64) and 23 (x86_64) of 256 double values, and in 34 long double values on x86_64, one of them by more than 1 ulp.
* **`scalbn` on x86_64 (10b7bcc).** Apple's `scalbn`/`scalbnl` round subnormal results wrongly (236 of 400,000 double and 76 of 400,000 long double samples). `detail::c_scalbn`, used by division, `vnorm3` and the double-length `ldexp`, now uses the library's exact `cx::scalbn` at run time there, so division (`div`, `scalar_div_q`, the complex and compound operators) matches the glibc goldens bit for bit; before, the double and long double hashes differed.
* **Before → after for the two fixes** (fuzz, seed 20261015, 250 samples per function, double, Apple Clang, headers at fc09a83 vs this version; only `vnorm3` applies on arm64):

  | | arm64 before | arm64 after | x86_64 before | x86_64 after |
  |---|---|---|---|---|
  | Fuzz failures | 2 | 0 | 2 | 0 |
  | `cos` (z ≈ 274.6 + 193.9i) | 128 ε | 1.29 ε | 126 ε | 1.02 ε |
  | `tgamma` (z ≈ −22.3 + 28.3i) | 68.5 | 2.0 | 68.5 | 1.66 |
  | `exp` | 4.08 | 1.39 | 4.08 | 1.47 |

* **Fuzz on macOS** (double, seed 20261015, 250 samples per function): 0 failures on both Apple Clang builds, and every worst error within 1.27× of GCC 14's on arm64 (`airy_ai` 36.3 vs 28.5 ε) and 1.40× on x86_64 (`riemann_zeta` 6.18 vs 4.43 ε).
* **`long double` on macOS x86_64** is the x87 80-bit type, and eight of Apple's long double C library functions (`sinl`, `cosl`, `tanl`, `sinhl`, `expm1l`, `powl`, `tgammal`, `lgammal`) are far less accurate than glibc's. Measured in full in b351c7b–7e7670f; since a93c68a–8496789 the library uses its own kernels for them there by default (`QUATERNION_X87_LIBM`), so long double on macOS x86_64 is as accurate as on Linux. See [macOS x86_64 `long double`: the library's own x87 kernels](#macos-x86_64-long-double-the-librarys-own-x87-kernels-a93c68a8496789-from-readme-and-changelogmd) below. On arm64, `long double` is `double`.
* **libc++ `std::complex` reference.** With Apple's `hypot`, libc++'s complex inverse functions are off by up to 387 ε near 0 (`asinh` at 0.001 + 0.002i), so `test_special` compares against them at 1e-12 on macOS.
* **FMA contraction.** Clang contracts by default on arm64 (and on x86_64 with `-march=haswell`), which changes 30 of 45 bit-identity hashes on arm64 and 20 on x86_64. All suites pass and fuzz is clean; with `-ffp-contract=off` the hashes match the goldens.
* **Intel runners and their dates (197c3d8–a701113).** GitHub has announced `macos-15-intel` until **August 2027**, after which x86_64 macOS images end. `macos-26-intel` has been generally available since 26 February 2026, with no announced retirement; the runner-images maintainers estimate deprecation in **July 2028** and removal in **November 2028**, subject to change ([actions/runner-images#13739](https://github.com/actions/runner-images/issues/13739)). CI runs both: `macos-26-intel` has Apple Clang Debug and Release and the x86_64 bit-identity job, and `macos-15-intel` keeps every x86_64 job (including LLVM clang, the nightly fuzz and the *libm check* workflow) until it retires, when those move to `macos-26-intel`. In [CI run 38973938667](https://github.com/MyGrokOrg/Quaternion_GrokBot/actions/runs/38973938667) (41 of 41 green), macOS 26.6.1 x86_64 with Apple Clang 21.0 passed all 11 suites in Debug and Release, including `test_x87_libm` with the kernels on; the bit-identity job's four builds (Apple Clang and LLVM clang 22.1, each plain and `-march=haswell -ffp-contract=off`) matched all 45 Linux golden hashes; Apple's `hypot` counts were the same as on macOS 15 (27,884 double, 33,178 long double, 370 float of 200,000).
* **Sanitizers on macOS (a9ca996–0ab188b).** Job *sanitizers* (Debug, `-fsanitize=address,undefined -fno-sanitize-recover=all`): Apple Clang and Homebrew LLVM clang, each on arm64 (macOS 26) and x86_64 (macOS 15). All 11 suites pass (12 since 5b29043). The first run found undefined behaviour in a test, not in the library: `test_special2` converted negative orders such as −1.5 to `unsigned`; negative orders now map to 0 (7a56cef). Clang's UBSan checks float-to-integer overflow; GCC's on Linux does not.
* **GCC with libstdc++ on macOS (a9ca996–0ab188b).** Job *gcc*: Homebrew GCC 16.2, arm64 and x86_64, Debug and Release. All 11 suites pass (12 since 5b29043), including the comparisons against libstdc++'s `std::` special math functions, which libc++ lacks, so those now run on macOS. On arm64, `long double` is `double` and GCC contracts `a * b + c` by default, as Clang does there, so the golden hashes are skipped in Release (`QTEST_FP_CONTRACT` covers GCC on ARM64 since ebd196d; 30 of the 45 hashes differed, per the CHANGELOG, which notes that ebd196d's commit message says 20 of 30). On x86_64 the kernels are on (the default), as with Apple Clang.
* **Fix: `sin`/`cos` with a −0 real part under GCC on macOS (aa9b80f).** Darwin's libm has no `sincos`, so GCC 16 turned `std::sin(x)` and `std::cos(x)` of the same `x` into one call of Apple's `cexp(i x)`, which returns +0 for `sin(-0)`. That broke the Annex G sign of zero of `sin` and `cos` with a −0 real part in GCC Release builds: `test_annexg` failed 156 checks on x86_64 (92 float, 64 double) and 92 on arm64 (float); after the fix, 0. The library now keeps the two calls apart for GCC on Apple platforms (`detail::lm`); no other build changes.
* **Not tested on macOS:** older Xcode versions, universal binaries, iOS, and fuzzing of the LLVM clang builds. `long double` with `QUATERNION_X87_LIBM=0` on x86_64 (Apple's functions) is measured only by the manual *libm check* workflow; `test_x87_libm` refuses to build that way unless `QUATERNION_TEST_X87_OFF_OK` is defined.

## macOS x86_64 `long double`: the library's own x87 kernels (a93c68a–8496789, from README and CHANGELOG.md)

On macOS x86_64, eight of Apple's x87 `long double` C library functions are far less accurate than glibc's (measured in b351c7b–7e7670f). The library now replaces them with its own kernels there. Every other platform is unchanged and bit-identical.

* **Macro `QUATERNION_X87_LIBM`** (README *Configuration macros*; see [[Setup and Installation|Setup-and-Installation]]). With 1, the new header `quaternion/detail/x87_libm.hpp` supplies the library's own x87 long double `sin`, `cos`, `tan`, `sinh`, `expm1`, `pow`, `tgamma` and `lgamma`, plus `std::complex<long double>` `exp`, `sin`, `cos`, `sinh`, `cosh`, `sqrt` and `polar` built on them (libc++'s versions call `sinl`/`cosl`/`sinhl`). The default is 1 where `__APPLE__` (since 9ebb075 also `__MINGW32__`), `__x86_64__` and `__LDBL_MANT_DIG__ == 64`, and 0 everywhere else, where the header isn't included at all. `-DQUATERNION_X87_LIBM=0` restores Apple's functions on macOS x86_64; `=1` elsewhere needs the x87 80-bit `long double` (x86_64, GCC or Clang) and is an `#error` otherwise. The kernels give the same bits on every platform: all 6,900 checker results match between macOS (Apple Clang 17) and Linux (GCC 14). `float` and `double` are never affected.
* **Apple's functions → the kernels** (`fuzz/libm_check_full`, seed 12, 300 inputs per function and range, worst error in x87 ulps on `macos-15-intel`, glibc 2.39 in parentheses). Every kernel is at most 0.500 ulp:

  | Function | Range | Apple | Kernels | glibc |
  |---|---|---|---|---|
  | `sinl` | \|x\| ≤ 4 (next to π) / \|x\| ≤ 700 / 2¹⁰ ≤ \|x\| < 2⁶³ | 137 / 2.06e3 / 3.05e17 | 0.472 / 0.427 / 0.451 | 0.67 / 0.72 / 0.69 |
  | `cosl` | same three ranges | 1.94 / 902 / 8.35e19 | 0.454 / 0.445 / 0.446 | 0.61 / 0.52 / 0.67 |
  | `tanl` | same three ranges | 137 / 2.06e3 / 8.31e18 | 0.500 / 0.484 / 0.469 | 0.63 / 0.65 / 0.65 |
  | `sinhl` | \|x\| ≤ 1 / \|x\| ≤ 40 / \|x\| ≤ 11000 | 1.28 / 17.4 / 4.49e3 | 0.500 / 0.455 / 0.483 | — / 0.91 / 0.61 |
  | `expm1l` | \|x\| ≤ 0.05 / \|x\| ≤ 40 | 0.87 / 16.2 | 0.471 / 0.442 | — / 0.95 |
  | `powl` | bases [0.5, 3), exponents [−40, 40] / integer bases 2…1000, exponents [−60, 0] / bases 2^±20, exponents [−500, 500] | 16.4 / 36.6 / 217 | 0.443 / 0.490 / 0.461 | 0.53 / 0.54 / 0.50 |
  | `tgammal` | [2.5, 15] / (0.01, 170) / (−50, 0) | 27.1 / 641 / 141 | 0.450 / 0.442 / 0.488 | 1.81 / 1.72 / 2.29 |
  | `lgammal` | (0.01, 60) / (60, 10⁴) / (−50, 0) | 4.17 / 1.33 / 15.5 | 0.450 / 0.473 / 0.494 | 1.32 / 0.97 / 1.38 |

  Apple reduces large trigonometric arguments with the 66-bit π of the x87 `fsin`/`fcos`. The other long double functions stay Apple's and are fine (at most 1.74 ulp; `expl` 0.59). glibc's own x87 results differ in the last bit between runner CPUs (296 of 13,800 results in a second run, at most 0.32 ulp). The new `-DLIBM_CHECK_LM` mode of the checker calls the eight through `quat::detail::lm`.
* **Effect on the library** (long double fuzz, seed 20261015, 250 samples per function, Apple Clang 17 on `macos-15-intel`): **149 failures with Apple's functions → 0 with the kernels**, as with GCC 14 on `ubuntu-24.04`. The nightly macOS x86_64 fuzz build now checks long double too (0 failures at the same seed). Worst errors in ε, Apple's → kernels (GCC 14 on Linux):

  | Function | Apple | Kernels | GCC 14 |
  |---|---|---|---|
  | `sin` | 1.01e9 | 1.26 | 1.43 |
  | `cos` | 1.66e8 | 1.17 | 1.17 |
  | `tan` | 1.84e9 | 1.66 | 1.66 |
  | `sinh` | 133 | 1.97 | 1.41 |
  | `cosh` | 116 | 1.15 | 1.15 |
  | `digamma` (bound 64) | 69.4 | 3.06 | 3.06 |
  | `exp` | 7.37 | 0.93 | 0.93 |
  | `tanh` | 12.9 | 1.50 | 1.76 |
  | `riemann_zeta` | 24.4 | 4.09 | 3.95 |
  | `tgamma_upper` | 31.7 | 4.14 | 4.14 |
  | `cyl_bessel_i` | 174 | 10.2 | 10.2 |
  | `cyl_neumann` | 48.3 | 45.8 | 46.4 |

  The correctly rounded MPFR replacements (`fuzz/mpfr_libm_shim.cpp`, a measurement) give the same except `riemann_zeta` 3.63 and `cyl_neumann` 46.4.
* **`test_special2` accuracy limits.** The 512× long double widening for macOS x86_64 is gone. With Apple's functions 16 checks fail at the Linux tolerances (`riemann_zeta` 5.76e3, `cyl_neumann` 79.5, `cyl_bessel_j` 38.4, `tgamma` 14.3 ε); with the kernels all pass, worst 257 ε (`cyl_bessel_j`, as on Linux with Clang 19 and libc++).
* **Kernel accuracy on Linux** (x86_64, GCC 14; the same on Clang 19 libc++). Against correctly rounded mpmath references (`tests/x87_refs.inc`, `tests/gen/gen_x87_refs.py`, seed 20261016): `sin` 679 of 680, `cos` 675 of 680, `tan` 678 of 680, `sinh` 478 of 480, `expm1` 479 of 480, `pow` 639 of 640, `tgamma` 556 of 560 and `lgamma` 640 of 640 are correctly rounded; the rest are 1 ulp off. On random inputs (development script, seed 2), worst errors are `sin` 0.495, `cos` 0.486, `tan` 0.547, `sinh` 0.498, `expm1` 0.494, `pow` 0.494, `tgamma` 0.490 and `lgamma` 0.492 ulp, against glibc's 0.80, 0.82, 0.73, 1.37, 1.21, 0.565, 2.70 and 1.91. The complex overloads (`tests/x87_crefs.inc`, seed 20261017, 200 references each, 240 for `sqrt`) have worst normwise errors `exp` 0.989, `sin` 0.992, `cos` 0.978, `sinh` 0.994, `cosh` 1.35 and `sqrt` 1.04 ulp.
* **Forced on, on Linux** (`-DQUATERNION_X87_LIBM=1`, long double fuzz at seed 20261015): 0 failures in all builds. Clang 19 libc++ changes `sin` 1.43 → 1.31, `tanh` 1.76 → 1.50, `cyl_neumann` 46.4 → 45.8, `cyl_hankel_1` 37.0 → 36.3 and `riemann_zeta` 4.62 → 6.31 ε. GCC 14 (whose complex functions were glibc's `cexpl` and so on, now the libc++ formulas) has the same changes plus `sph_neumann` 10.7 → 9.36 and `airy_ai` 24.9 → 37.7 ε (bounds 16 and 2048).
* **Cost** (indicative, shared runners; long double on `macos-15-intel`, Apple's → kernels): quaternion `sin` 292 → 431 ns, `cos` 292 → 440, `tan` 230 → 426, `sinh` 300 → 428, `cosh` 296 → 483, `tanh` 230 → 461, `exp` 242 → 337, `pow` 585 → 688. Special functions are mostly within ±10% (from `comp_ellint_3` 0.83× to `zeta(1/2+i 1e2)` 1.39×). Compiling `tests/test_special.cpp` at `-O2` (three runs) went from 7.11–7.79 s to 7.61–7.92 s.

## log and log10 near |z| = 1 (b6261b6–df82f57, from README and CHANGELOG.md)

`log` used to compute ln‖q‖ as log(abs(q)). Next to ‖q‖ = 1 that cancels: abs(q) carries a rounding error of up to ulp(1)/2, so ln‖q‖ was accurate only absolutely (about 1e-16), not relative to its own size. For q = 0.99999999999999556 + 2⁻²³i, for example, the result was 0 instead of 2.52e-29.

**Method.** For a finite q with a nonzero vector part and 0.49 ≤ ‖q‖² ≤ 2.02 (tested on the plain sum of squares), ln‖q‖ = ½·log1p(s) with s = a² + b² + c² + d² − 1:

* each square is split exactly into p + e: with `std::fma` where the build has hardware FMA (`FP_FAST_FMA`, `__FMA__`, `__AVX2__`, AArch64 or ARM64; there the compiler may also contract Dekker's split, which would break it), and with Dekker's split otherwise and for x87 `long double` (which has no FMA instruction to contract into), so the same code serves GCC, Clang, MSVC and clang-cl;
* the eight parts and −1 are summed by repeated error-free cascades (Ogita, Rump and Oishi's VecSum) until the remaining tail is below ε·|s|, usually after two passes, so s is rounded essentially once from its exact value however deep the cancellation;
* `log10` is this result divided by ln 10, as before.

Outside that range, and for real, zero, infinite or NaN arguments, nothing changed. The path is not `constexpr` (the transcendental functions are not; see [constexpr](#constexpr)), and on Windows the vector norm still comes from `vnorm3`.

**Which results change.** Only for a finite q with a nonzero vector part and 0.49 ≤ ‖q‖² ≤ 2.02 (on the `i` axis, the same as the corresponding `std::complex` arguments):

* `log(q)` and `log10(q)`: the real part only, by at most about ε absolutely (the old absolute error; relative to the result, the before figures below). The vector part is bit-identical (checked on 200,000 random quaternions with 0.5 ≤ ‖q‖ ≤ 2, double and long double). In the 20,000-point check below 19,980 of 20,000 points differ in their bits in at least one of float, double and long double.
* `pow(q, x)`, `pow(q, p)`, `pow(q, complex)` and `pow(complex, p)`, for such a base: every component, because exp(p·log q) inherits the new real part, by about |p|·ε relative. 11,373 of 20,000 results differ for p in [−4, 4], and 17,986 of 20,000 for |p| from 10 to 1000. A real base (`pow(T x, p)`, or a quaternion with zero vector part), `pow(q, int)` and every other function are unchanged; no other function in the library calls `log` or `pow`. The other rows of the seed-20261014 fuzz report are identical.
* The bit-identity goldens (`tests/bitident`) cover only the transcendental-free operations, so they and the haswell bit-identity job are unchanged; no hash needed updating.

**Accuracy** (worst relative error in ε, before → after):

| Check | Type | `log` | `log10` |
|---|---|---|---|
| Fuzz, seed 20261014, 250 points per function and type, `fuzz.py` before the new region | double | 1.47e6 → 0.907 | 6.8e5 → 1.26 |
| | long double | 1.14e8 → 1.14 | 1.78e8 → 1.28 |
| Fuzz, same seed and size, with the new \|z\|~1 region (real part checked on its own) | double | 4.5e15 → 0.907 | 4.5e15 → 1.26 |
| | long double | 9.22e18 → 1.14 | 9.22e18 → 1.36 |
| `fuzz/log_unit_check.py log`, 20,000 points, seed 1, real part | double | 3.56e16 → 0.98 | 3.56e16 → 1.68 |
| | long double | 9.22e18 → 1.84 | 9.22e18 → 2.09 |
| | float | 8.35e8 → 0.998 | 8.35e8 → 1.26 |

The fuzz figures are the same in all four fuzz builds (GCC 14, Clang 18 with libc++, GCC 14 and Clang 19 with `-march=haswell`), and the `log_unit_check.py` figures are the same with GCC 14 (with and without `-march=haswell`), Clang 19 `-march=haswell` and Clang 18 with libc++. With the new region, the fuzz job at seed 20261014 went from 137 failures with the old header to 0. `fuzz/log_unit_check.py` draws quaternions with ‖q‖ = 1 ± 10⁻¹⁷…10⁻¹ in random 4D directions (a quarter complex, a quarter with a dominant real part), and ‖q‖ = 10^±0.15, half of those complex points whose x² + y² − 1 cancels beyond double length; its evaluator is `fuzz/log_unit_eval.cpp` (build command in the file). `test_math` checks five such points against mpmath to 4 ε in double and long double; 22 of those checks fail with the old header.

**pow** (`fuzz/log_unit_check.py pow`, 20,000 points, the same ‖q‖ distribution; worst normwise relative error, and in brackets the relative error of ‖q^p‖, before → after):

| p | double | long double |
|---|---|---|
| uniform in [−4, 4], seed 5 | 20.3 → 20.3 (4.23 → 1.71) | 22.1 → 22.2 (3.42 → 2.98) |
| ±10^U(1, 3), seed 6 | 5.38e3 → 5.33e3 (702 → 266) | 4.78e3 → 4.78e3 (713 → 311) |

The normwise error of `pow` is dominated by the angle p·arg q, which the change does not touch, so the worst cases stay; the modulus ‖q^p‖ = e^{p·ln‖q‖} is now as accurate as the product p·ln‖q‖ allows. In the fuzz job (bound 64 ε) `pow` stays at 16 ε in double and 21.4 ε in long double.

**Speed** (`bench --filter elementary/log`, `elementary/pow`, `elementary/exp/`; medians of 5 alternating runs of the old and new header, `-O3`, new/old). `log_far` is the bench inputs scaled by 4 (unchanged path), `log_unit` and `pow_unit` the bench inputs moved next to ‖q‖ = 1; the plain bench inputs have 4 of 6 points in the new range.

| Case, double / long double | GCC 14 | GCC 14 haswell | Clang 19 |
|---|---|---|---|
| `log` | 0.90 / 0.95 | 0.85 / 0.88 | 0.98 / 0.90 |
| `log10` | 0.93 / 0.87 | 0.89 / 0.85 | 0.95 / 0.90 |
| `log_unit` | 0.97 / 0.90 | 0.85 / 0.87 | 0.88 / 0.97 |
| `log_far` (unchanged path) | 0.97 / 1.04 | 1.01 / 1.00 | 1.05 / 1.01 |
| `pow` | 0.91 / 0.99 | 0.89 / 0.95 | 0.99 / 0.94 |
| `pow_unit` | 1.00 / 0.97 | 0.89 / 0.93 | 0.98 / 0.95 |
| `exp` (unchanged code, for comparison) | 1.41 / 0.96 | 1.01 / 0.97 | 0.98 / 1.01 |

The new path is slightly faster than before because it skips abs(q), whose three `hypot` calls cost more than the exact squares, two cascades and `log1p`: GCC 14 double `log` 61.0 → 54.9 ns, `log_unit` 59.2 → 57.2 ns. A first version that iterated the cascades to ε²·|s| was 1.8–2.9× slower on these cases. The unchanged `exp` code shows the noise of the shared machine (1.41 with GCC 14 in double).

## Known limitations (from README "Notes and limitations")

* Mixed-precision operators cover floating-point scalars, `std::complex<U>` and `quaternion<U>`. Integers convert to `T`. The transcendental and special functions have no mixed-precision overloads.
* The standard forbids adding overloads to namespace `std`, so `std::get<I>(q)` written fully qualified does not compile. Use `quat::get`, ADL, or structured bindings.
* The special functions lift a complex kernel in one argument. Every other parameter (an order, a degree, the modulus `k`, the Hurwitz `a`, the incomplete gamma/beta `a` and `b`) must be real.
* **libc++ and `long double`.** libc++ 18/19 gives only double-precision `std::numbers` constants for `long double`, and it divides `complex<long double>` values in double precision. Its `long double` complex `asin`, `acos`, `asinh` and `acosh` are good to only about 1e-16, and they overflow for huge arguments. This library therefore carries its own constants, its own complex division (Smith's algorithm), and its own inverse trigonometric and hyperbolic kernels. All of them are a few ulp on every library.
* The transcendental functions are not `constexpr` (see [constexpr](#constexpr-0319fc7) and the feasibility note on [[Architecture]]).
* Special values of the special functions follow [their own policy](#special-functions-infinities-nans-and-signed-zeros-7e0676ba86925f-from-readme-and-changelogmd) (limits along rays, NaN where a component has none). A few parameter ranges are not derived and give NaN for non-finite input (listed there).
* `riemann_zeta` sums about 0.3·|s| terms for |Im s| > 1, so its time grows linearly with |Im s|; |s| ≥ 10¹⁵ returns NaN (before, an infinite or huge s overflowed the term count).
* For large ‖v‖, `exp`, `sin`, `cos`, `sinh`, `cosh` and `tanh` inherit the conditioning of the rounded θ = ‖v‖: a relative error of ε·θ in `cos θ`/`sin θ`. These errors are unchanged by the Annex G work.
* In a `std::format` spec, the width counts code points, not East Asian display widths. That only matters for a wide fill character or a locale with non-ASCII digits.

See the README for branch cuts and measured accuracy, and `examples/basic.cpp`.
