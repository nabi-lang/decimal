# Changelog

All notable changes to this package. Versions follow semver, independent of the Nabi toolchain.

## 0.1.0 (2026-12-30)

First release.

- `Decimal`: a coefficient of any size and a scale that is kept; exact
  `+ - * % **`, comparison and hashing by value, `sum`, `split`.
- `Rounding`, named in every `div`, `round` and `round_to`; `div_exact`
  and `rescale` where nothing may be rounded.
- `dec"19.90"` literals, checked when the program is compiled.
- `parse`, `to_plain` and format specs; conversions with the integers,
  and with `f64` by name.
- Limits on digits and exponents, and `checked_` forms of the operators.
- Feature `json`: a `Decimal` as a JSON string.
- Needs Nabi 0.2.17 or later.
