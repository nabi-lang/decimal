<img src="https://raw.githubusercontent.com/nabi-lang/nabi/main/assets/icons/icon-512-transparent.png" alt="Nabi" width="96">

# decimal

[![CI](https://github.com/nabi-lang/decimal/actions/workflows/ci.yml/badge.svg)](https://github.com/nabi-lang/decimal/actions/workflows/ci.yml) [![packages.nabi-lang.org](https://img.shields.io/github/v/tag/nabi-lang/decimal?label=packages.nabi-lang.org&sort=semver)](https://packages.nabi-lang.org/packages/decimal) [![License: MIT OR Apache-2.0](https://img.shields.io/badge/license-MIT%20OR%20Apache--2.0-blue)](#license)

Exact decimal numbers for Nabi: money, prices, rates, and what a
database's `numeric` column holds. A `Decimal` is a whole number of any
size and the count of its digits after the point, so `0.1 + 0.2` is
`0.3` and `19.90` stays `19.90`.

## Add it

```sh
nabi add decimal
nabi add decimal --features json     # Decimal in JSON, with the json package
```

Needs Nabi 0.2.17 or later. Pure Nabi: every target works, wasm included.

## Usage

```nabi
use decimal::{Decimal, Rounding};

let price = dec"19.90";                                   // read when compiled
let net = price * 3;                                      // 59.70, exact
let vat = (net * dec"0.19").round(2, Rounding::HalfUp);   // 11.34
println(f"{net} + {vat} = {net + vat}");                  // 59.70 + 11.34 = 71.04

let typed = try Decimal::parse("1250.5");                 // from a user
println(f"{typed:,.2}");                                  // 1,250.50
```

The digits after the point are kept: `1.50` prints as `1.50`. They do not
matter to a comparison: `1.50 == 1.5`, and both are one key of a dict.
`normalize()` drops the zeros at the end.

### Operators

`+`, `-`, `*`, `%`, `**` and unary `-` are exact. A sum has the larger
scale of the two, a product the sum of both. A whole number of any
integer type goes on either side of `+`, `-` and `*`. `sum()`, `min`,
`max`, `clamp` and `sort` work as for any number.

There is no `/`: most quotients have no last digit, so a division says
where to stop and how to round.

```nabi
use decimal::Rounding;

let share = dec"100".div(3, 2, Rounding::HalfEven);       // 33.33
let whole = dec"10.00".div_exact(8);                      // 1.25; `none` for 1 / 3
assert(f"{share} {whole ?? dec"0"}" == "33.33 1.25");
```

### Rounding

`div`, `round` and `round_to` take a `Rounding`. Nothing rounds without
one, but for a precision in a format (`{x:.2}`), which rounds half to
even as it does for an `f64`.

| `Rounding` | 2.5 | -2.5 | 2.4 | -2.4 |                                                          |
| ---------- | --- | ---- | --- | ---- | -------------------------------------------------------- |
| `HalfEven` | 2   | -2   | 2   | -2   | the nearest, a tie to the even digit (banker's rounding) |
| `HalfUp`   | 3   | -3   | 2   | -2   | the nearest, a tie away from zero                        |
| `HalfDown` | 2   | -2   | 2   | -2   | the nearest, a tie toward zero                           |
| `Up`       | 3   | -3   | 3   | -3   | away from zero                                           |
| `Down`     | 2   | -2   | 2   | -2   | toward zero                                              |
| `Ceil`     | 3   | -2   | 3   | -2   | toward positive infinity                                 |
| `Floor`    | 2   | -3   | 2   | -3   | toward negative infinity                                 |

```nabi
use decimal::Rounding;

assert(dec"7.33".round_to(dec"0.05", Rounding::HalfUp) == dec"7.35");   // to 5 cents
assert((try! dec"1.5".rescale(2)).to_str() == "1.50");                   // or an error, never a rounding
```

### Sharing money

`split(n)` gives `n` parts that add up to the whole, the larger ones
first:

```nabi
assert(f"{dec"100.00".split(3):?}" == "[33.34, 33.33, 33.33]");
```

### Conversions

- From every integer type: `Decimal::from(n)`. To one: `i64::try_from(x)`,
  an error when `x` is not whole or does not fit.
- From an `f64`, by a name that says which number is meant:
  `from_f64_shortest(0.1)` is `0.1`, `from_f64_exact(0.1)` is all 55
  digits of the float. There is no `from` for floats.
- `to_f64()` is the nearest `f64`.
- `Decimal::new(1990, 2)`, `coefficient()` and `scale()` are the parts.

### JSON

With the `json` feature a `Decimal` is a JSON string, `"19.90"`: most
readers hold a JSON number as a float, which would lose digits. Reading
takes a string or a number without a point, and refuses `19.90` as a
number, since it has been rounded by then.

```nabi ignore
#[derive(json::Json)]
struct Line { item: str; price: Decimal; }

json::to_str(Line { item: "tea", price: dec"19.90" })     // {"item":"tea","price":"19.90"}
```

## Limits

- A `Decimal` has at most 200,000 digits, and at most that many after the
  point; the longest PostgreSQL `numeric` has 147,455. Past it `parse`
  throws, the operators panic, and `checked_add`, `checked_sub`,
  `checked_mul`, `checked_pow` and `checked_div` give `none`.
- An exponent in a text is at most 9999 (`MAX_EXPONENT`), so that a few
  bytes cannot ask for megabytes of zeros.
- A `dec".."` literal has at most 38 digits; `parse` reads longer ones.
- No NaN, infinities or negative zero: use `Decimal | none` where there
  may be no number.
- No roots, logarithms or other functions whose results never end.
- A width in a format aligns left; write `{x:>10}` for a column of
  numbers.

## Speed

A coefficient that fits an `i64` is held as one, with no allocation.
Nanoseconds an operation, `nabi bench`, one Apple M-series core. About 15
of them in the first four rows are the bench's own call and loop; prices
summed in a plain loop take 2 each.

| Operation              | prices (8 digits) | 40 digits |
| ---------------------- | ----------------- | --------- |
| `+`                    | 21                | 71        |
| `*`                    | 26                | 74        |
| `div`, 6 and 20 places | 53                | 245       |
| `round`                | 30                | 125       |
| `parse`                | 28                | 181       |
| `to_str`               | 31                | 188       |

## Docs

https://docs.nabi-lang.org/packages/decimal/latest

## License

Licensed under either of [MIT](LICENSE-MIT) or [Apache-2.0](LICENSE-APACHE), at
your option.
