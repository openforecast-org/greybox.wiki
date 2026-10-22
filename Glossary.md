<!--
---
title: Glossary
slug: Glossary
summary: Definitions of overloaded or easily-confused terms used across the greybox wiki, with their distinct meanings preserved.
status: stable
applies_to: [all]
related: [Home, ALM, distributions, measures, EDA]
---
-->

# Glossary

This page defines terms that look similar but carry intentionally distinct
meanings in greybox and its documentation. They are **not** interchangeable —
each name encodes either a different surface (API argument vs. string value vs.
math symbol), a different language (R vs. Python), or a different scope.

When the wiki uses a particular spelling, the spelling carries information. If
you are unsure which one you mean, look it up here.

## Distribution names (`dnorm`, `dlnorm`, …)

| Term | What it is | Where it appears |
|---|---|---|
| `distribution` | The **argument** of [[ALM]] / [[stepwise]] / [[CALM]] selecting the assumed error distribution. | `alm(..., distribution="dnorm")` (R) / `ALM(distribution="dnorm")` (Python). |
| `"dnorm"`, `"dlnorm"`, `"dlaplace"`, … | **String values** of that argument. The `d`-prefixed name is reused as a label — it names the distribution, not a call to a density function here. | The `distribution` argument. |
| `dlaplace()`, `plaplace()`, `qlaplace()`, `rlaplace()` | Actual **density / CDF / quantile / random** functions of a distribution family. greybox provides them for the families base R lacks (R) and for all families (Python). See [[distributions]]. | Called directly, e.g. `qlaplace(0.9, 0, 1)`. |
| `"plogis"`, `"pnorm"` (as `distribution` or `occurrence`) | Cumulative-function names used to denote **occurrence / binary** models, not continuous error distributions. | `occurrence="plogis"`. |

## `d` / `p` / `q` / `r` prefixes

| Prefix | Meaning | Example |
|---|---|---|
| `d` | **Density** (PDF / PMF). | `dgnorm()` |
| `p` | **Cumulative** distribution function (CDF). | `pgnorm()` |
| `q` | **Quantile** function (inverse CDF). | `qgnorm()` |
| `r` | **Random** generation. | `rgnorm()` |

Note the prefix collision: `"dnorm"` as a `distribution` **value** (a label) is
not the same as calling `dnorm()` the **function**.

## `loss` values

The `loss` argument of [[ALM]] picks the estimation objective. These are
**not** the same as `distribution` (which sets the likelihood):

| Value | Meaning |
|---|---|
| `"likelihood"` | Maximise the likelihood of the chosen `distribution` (default). |
| `"MSE"`, `"MAE"`, `"HAM"` | Mean Squared / Absolute / Half-Absolute-Moment error. |
| `"LASSO"`, `"RIDGE"` | Penalised regression objectives. |
| `"ROLE"` | Robust likelihood: a trimmed mean of the likelihood terms (`trim`). |
| `"QUALE"` | Quantile likelihood (R only). |
| a function | A user loss `loss(actual, fitted, B, xreg)` (R and Python). |

## `ic` — information criterion

`"AIC"`, `"AICc"`, `"BIC"`, `"BICc"` are **selection criteria** (used by
[[stepwise]], [[CALM]] and [[AID]]), not loss functions. `AICc` / `BICc` are the
small-sample-corrected variants; `AICc` is the default of all three.

## `lags` vs `lag` vs seasonal lag

| Term | What it is | Where |
|---|---|---|
| `lags` (in [[EDA]] `stick`) | The seasonal **periodicities** of a series, e.g. `12` (monthly) or `c(24, 168)` (hourly). | `stick(y, lags=12)`. |
| `lags` (in `xregExpander`) | The set of **lead/lag shifts** to apply to a regressor: negative for lags, positive for leads, e.g. `c(-1, 1)`. | [[manipulations]]. |
| `k` (in `B()`) | One shift: positive for a lag, negative for a lead (the opposite sign of `xregExpander`'s `lags`). | [[manipulations]]. |
| seasonal lag | General term for one repeating cycle length. | Prose. |

## `holdout` / `forecast` / `actual`

Arguments of `measures()` (see [[measures]]) — distinct roles:

| Term | What it is |
|---|---|
| `holdout` | The **observed** out-of-sample values being scored. |
| `forecast` | The **predicted** values to evaluate. |
| `actual` | The **in-sample** (training) data, used to scale errors (MASE, etc.). |

## R `$field` vs Python `.attr`

greybox results are R **lists** (subscripted with `$`) and Python **objects**
(attribute access with `.`). The wiki writes both, e.g. `result$strength`
(R) and `result.strength` (Python). The names usually match; where they
differ it is noted on the page. See [[R-Python-differences]].

## Naming case: `alm` vs `ALM`

R uses `camelCase` or lower-case functions (`alm`, `xregExpander`, `outlierdummy`,
`temporaldummy`); Python uses `snake_case` functions and `PascalCase` classes
(`ALM`, `xreg_expander`, `outlier_dummy`, `temporal_dummy`). The full mapping is on
[[Home]] under *Naming conventions*.

## `strength` and the STI components

In [[EDA]] (`stick`): `strength` is the share of total sum of squares
explained by each component. **Seasonal**, **trend**, and **irregular**
(the residual share) are the three STI components; their strengths sum to 1.

## See also

- [[Resources]] — the reference list
