<!--
---
title: Roadmap
slug: Roadmap
summary: Items that exist in R greybox but not in the Python port, the options R accepts and Python does not, and the few that only Python has.
status: stable
applies_to: [python]
related: [Home, R-Python-differences, ALM, measures]
---
-->

# Roadmap

This page tracks functionality that exists in the R `greybox` package but is **not implemented in the Python port**, options that Python accepts only in part, and the few items Python has and R does not. It exists so the reference pages can describe what works rather than carry `TBA` markers.

Status legend:

| Marker | Meaning |
|---|---|
| Planned | On the implementation roadmap. |
| Partial | Exists in Python but missing features compared to R. |
| Not planned | No plan to port. |
| Not needed | Python covers the use case another way. |
| Undecided | R-only; no decision on a port is recorded. |

For the numerical comparison of what is implemented in both, see [[R-Python-differences]].

## Functions not in Python

| Function | R name | Status | Notes |
|---|---|---|---|
| Point information criteria | `pAIC()`, `pAICc()`, `pBIC()` | Undecided | `point_lik()` exists; the per-observation criteria built on it do not. |
| Dynamic combination of regressions | `lmDynamic()` | Undecided | |
| Accuracy of a fitted model | `accuracy()` | Undecided | The measures themselves are in `measures()`. See [[measures]]. |
| Three-parameter Log-Normal | `dtplnorm()`, `ptplnorm()`, `qtplnorm()`, `rtplnorm()` | Undecided | See [[distributions]]. |
| Cook's distance | `cooks.distance()` | Undecided | `hatvalues()`, `rstandard()` and `rstudent()` exist. |
| DST and leap-year detection | `detectdst()`, `detectleap()` | Undecided | |
| Polynomial product | `polyprod()` | Undecided | |
| Bootstrap of time series | `dsrboot()` | Undecided | |
| Model-class helpers | `errorType()`, `nvariate()`, `is.alm()` and the other `is.*()` | Not needed | Python checks the class with `isinstance()`. |
| Forecast generic | `forecast()` | Not needed | `predict()` covers it; for AR models without regressors pass a matrix of ones (see [[ALM]]). |
| LaTeX tables | `xtable()` | Not planned | |
| Old name of `calm()` | `lmCombine()` | Not needed | Use `CALM()`. |

## Parameter coverage

| Surface | R | Python | Status |
|---|---|---|---|
| `QUALE` loss of `alm()` | Yes | Rejected | Undecided |
| `alm(fast=TRUE)`, `alm(parameters=)` | Yes | — | Undecided |
| `subset`, `na.action` of `alm()` | Yes | — | Not needed: subset the data before `fit()` |
| `formula`, `subset`, `parallel` of `calm()` | Yes | — | Partial |
| `formula` and `occurrence` given as a formula in `alm()` | Yes | `occurrence` is a string or a fitted `ALM` | Partial |
| `trace` of `supsmu()` | Yes | — | Not needed |
| Default lags of `xregExpander()` | `-frequency:frequency` | `[-1, 0, 1]` | Not needed: NumPy arrays carry no frequency |

## Python only

| Item | Python | Notes |
|---|---|---|
| `dchisq` in `ALM` | Accepted | R `alm()` rejects it. |
| `dbinom`, `dgeom`, `dchisq` in `stepwise()` and `CALM()` | Accepted | R accepts neither in these two functions. |
| `rmse()` | Yes | R has `MSE()` only. |
| `formula()`, `expand_formula()` | Yes | The model-frame step that R's formula interface does implicitly. |
| `bc_transform()`, `bc_transform_inv()`, `mean_fast()` | Yes | Helpers R keeps internal. |
| scikit-learn interface | `get_params()`, `set_params()`, `score()` | |

## How to read this list

A reference page describes what is implemented. A `TBA` row on a page is a documentation bug: the item belongs here.

## See also

- [[Home]] — the function index and parity matrix
- [[R-Python-differences]] — numerical parity of the implemented functions
- [[Glossary]] — terminology used across the wiki
