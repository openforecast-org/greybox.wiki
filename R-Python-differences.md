<!--
---
title: R vs Python differences
slug: R-Python-differences
summary: Numerical-parity status between the R greybox package and the Python port, plus the intentional interface and convention differences.
status: stable
applies_to: [all]
related: [Home, Roadmap, ALM, measures, EDA]
---
-->

# R vs Python differences

This page records where the R greybox package and the Python port agree
numerically and where they intentionally differ. It complements [[Roadmap]]
(which tracks *what* is ported) by documenting *how closely* the ported
functions match.

## How parity is checked

The Python repository ships a suite of cross-language comparison tests that run
the R package (via `rpy2`) and the Python port on the same inputs and assert
agreement to a numerical tolerance:

| Test file | Covers |
|---|---|
| `tests/test_r_python_compare.py` | General ALM fitting, prediction, selection. |
| `tests/test_alm_distributions_compare.py` | ALM across the supported distributions. |
| `tests/test_diagnostics_compare.py` | `outlier_dummy()` vs `outlierdummy()`. |
| `tests/test_pointlik_compare.py` | Point-wise likelihood. |
| `tests/test_aid_compare.py` | Demand identification (`aid()` / `aid_cat()`) vs R. See [[AID]]. |
| `tests/test_rmcb.py` + `TestRMCBvsR` | `rmcb()` vs R (`tukey`, `dnorm`). See [[RMCB]]. |

These require `rpy2` and the R greybox package installed; they are skipped
otherwise.

## Verified to agree (to numerical tolerance)

| Quantity | R | Python | Notes |
|---|---|---|---|
| Coefficients | `coef(m)` | `m.coef` | Across supported distributions. |
| Fitted values | `fitted(m)` | `m.fitted` | |
| Scale / sigma | `m$scale` | `m.scale` | `df_residual = n - k`. |
| Outlier dummies | `outlierdummy()` | `outlier_dummy()` | Same ids and bounds. |
| Point likelihood | `pointLik()` | `point_lik()` | |
| STI strengths | `stick()$strength` | `stick().strength` | Bit-identical to 6 d.p. on `AirPassengers` (seasonal `0.1061`, trend `0.8613`, irregular `0.0326`). See [[EDA]]. |
| Smoothers | `lowess()`, `supsmu()` | `lowess()`, `supsmu()` | Match R to ~`1e-15` (the Python smoothers are pybind11 ports of R's C/FORTRAN). See [[Smoothers]]. |
| `dgamma` log-density | `dgamma(log=TRUE)` | `dgamma(log=True)` | Matches R to ~`2e-15` at any shape. Python uses Loader's saddle-point form in a native extension, as R does, rather than the direct expression SciPy evaluates — that loses `1.1e-11` at a shape of 10000. See [[distributions#numerical-accuracy-of-dgamma]]. |
| `dnorm` / `dlnorm` density | `dnorm()`, `dlnorm()` | `dnorm()`, `dlnorm()` | Bit-identical to R. Python follows R's nmath grouping rather than SciPy's: the correctly-rounded `log(sqrt(2*pi))` literal, R's split of large `|z|`, and `log(q)` used directly in `dlnorm`. See [[distributions#numerical-accuracy-of-dnorm-and-dlnorm]]. |
| `lowess` | `stats::lowess()` | `lowess()` | Bit-identical to R across 900 checked (series, span) cases. The weighted spread is grouped as R writes it, `w * (d*d)`; grouping it `(w*d)*d` compounds through the robustness iterations into tens of ULPs. See [[distributions#numerical-accuracy-of-lowess]]. |
| Demand type | `aid()$name`, `$type` | `aid().name`, `.type` | Categorical decisions (type, stockout `start`/`end`, `new`/`obsolete`) match exactly. See [[AID]]. |
| RMCB ranks/intervals | `rmcb()$mean`, `$interval`, `$p.value` | `rmcb().mean`, `.interval`, `.p_value` | `tukey`/`dnorm`/`dlnorm` match to ~`1e-8`. The general `alm()` branch matches means and p-value, but interval **widths** can differ (R bootstraps the vcov when the Hessian is inaccurate; Python uses the Hessian-based `vcov`). See [[RMCB]]. |

Small last-digit differences can arise from optimiser tolerances (both use
gradient-free optimisers but different implementations) and BLAS rounding;
they are within the test tolerances. The `aid()` **information-criterion
values** agree only to about `1e-3` (Python `nlopt` vs R `nloptr`), but the
resulting categorical classifications are identical.

## Intentional convention differences

These are deliberate and will **not** be "fixed" — they reflect either a
language idiom or a correction made during the port.

| Topic | R | Python | Why |
|---|---|---|---|
| `MPE` / `MAPE` scale | fraction | fraction | The Python port returns these as a **fraction** (not ×100), matching R. Earlier Python versions returned percentages; aligned as of the port's parity work. See [[measures]]. |
| `asymmetry` centring | centred at `C = 0` | centred at `C = 0` | Python's `asymmetry` in `measures()` is centred at zero (not at the mean of the errors), matching R. |
| Distribution count | 26 distributions | 26 distributions | Same families; names match (`dnorm`, `dlnorm`, …). |

## Intentional interface differences

| Topic | R | Python |
|---|---|---|
| Model fitting | formula interface: `alm(y ~ x, data, ...)` | scikit-learn style: `ALM(...).fit(X, y)`. Use `formula()` to build `X`/`y`. |
| Naming case | `camelCase` functions (`alm`, `xregExpander`) | `snake_case` functions / `PascalCase` classes (`ALM`, `xreg_expander`). Full map on [[Home]]. |
| Result access | R lists with `$` (`m$coefficients`) | objects with attributes (`m.coef`) |
| `stick` seasonal lags | `lags` defaults to `frequency(y)` | `lags` is **required** (Python arrays carry no frequency); raises `ValueError` if omitted. See [[EDA]]. |
| `rmcb` plotting | `rmcb()` draws the plot as a side effect unless `outplot="none"` | `rmcb()` never auto-plots; it returns an `RMCBResult` and you call `result.plot(...)`. See [[RMCB]]. |
| Time series input | `ts` objects carry frequency/start | plain `numpy` arrays / `pandas` Series; periodicity is passed explicitly. |

## Not in Python yet

Functions that are R-only (so there is nothing to compare) are listed on
[[Roadmap]].

## References

See [[Resources]] for the full reference list.
