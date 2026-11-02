# sc-fsc reference

C++, apt `simply-cpp-fsc` (and `-dev`), header `sc_fsc.h`, CMake `find_package(sc-fsc)` → `sc::sc-fsc` /
`sc::sc-fsc-shared`. PostgreSQL: `sc_fsc_emv()` and `sc_fsc_solve_risk_prem()` in sc-pglib.

Financial calculations for an insurer's capital and reserving, as regulatory reporting needs them. Expected
cash flows are valued at a risk premium, and the risk premium that gives a market value is solved for by
Newton-Raphson with the exact derivative (sc-core's dual numbers).

## The formula

A flow of amount *A*, *d* days after the valuation date, at the risk-free spot rate *s*, is worth
`A × (1 + (s + premium + spread) / 365.25) ^ −d`: nominal annual rates as fractions, compounded daily over
365.25 days a year; the spread in basis points.

## API (namespace `sc::fsc`)

| | |
|---|---|
| `cash_flow{days, amount, spot_rate}` | one expected flow |
| `basis_points{25}` | a spread; `.fraction()` is 0.0025 |
| `cash_flows(days, amounts, spot_rates)` | flows from three lists; `std::invalid_argument` when the lengths differ or a value isn't finite |
| `expected_market_value(flows, premium, spread)` | the value; with `sc::dual<double>{premium, 1}`, the derivative to the premium in `.eps` |
| `solve_risk_premium(flows, market_value, spread, {max_iterations, tolerance, start})` | `{risk_premium, iterations, residual}`; defaults 1000, 1e-8 (on the value), 0 |
| `no_solution` | thrown when it doesn't converge, the value stops changing with the premium, or a rate goes below −365.25; has `last_premium`, `iterations`, `residual` |

## In PostgreSQL

```sql
SELECT sc_fsc_emv(risk_prem, spread_bp, durations, coupon_values, spot_rates);
SELECT sc_fsc_solve_risk_prem(market_value, spread_bp, durations, coupon_values, spot_rates [, max_iterations [, tolerance]]);
```

The arguments are the goalseek extension's (`emv_cpp`, `solve_risk_prem`); the arrays must be
one-dimensional, the same length and without NULLs.
