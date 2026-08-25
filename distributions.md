<!--
---
title: Distributions
slug: distributions
summary: Distribution families with d/p/q/r functions used by ALM.
status: stable
applies_to: [r, python]
related: [Home, ALM, measures]
---
-->

# Distributions

## Overview

Greybox supports 26 distributions for use with ALM. Each distribution is identified by a short code (e.g. `"dnorm"`) used in the `distribution` parameter. The `d/p/q/r` convention follows R: density, CDF, quantile, and random generation.

## Distribution Families

### Continuous (location-scale)

These distributions model continuous data with identity link (`mu = X @ beta`).

| Code | Full Name | Extra Parameter | Use Case |
|------|-----------|-----------------|----------|
| `dnorm` | Normal | — | General continuous data, default |
| `dlaplace` | Laplace | — | Heavy tails, robust to outliers |
| `ds` | S (half-Laplace) | — | Light-tailed data |
| `dgnorm` | Generalized Normal | `shape` (default 2.0) | Flexible tail weight; shape=2 is Normal, shape=1 is Laplace |
| `dlogis` | Logistic | — | Heavy tails, symmetric, longer tails than Normal |
| `dt` | Student's t | `nu` (default 2) | Heavy tails, small samples; nu→∞ approaches Normal |
| `dalaplace` | Asymmetric Laplace | `alpha` (default 0.5, range 0–1) | Quantile regression; alpha=0.5 is symmetric Laplace |

### Log-transformed continuous

These model positive continuous data. The location parameter operates on the log scale.

| Code | Full Name | Extra Parameter | Use Case |
|------|-----------|-----------------|----------|
| `dlnorm` | Log-Normal | — | Positive, right-skewed (e.g. prices, durations) |
| `dllaplace` | Log-Laplace | — | Positive, heavy-tailed |
| `dls` | Log-S | — | Positive, light-tailed |
| `dlgnorm` | Log-Generalized Normal | `shape` (default 2.0) | Positive data, flexible tails |

### Bounded / special continuous

| Code | Full Name | Extra Parameter | Use Case |
|------|-----------|-----------------|----------|
| `dfnorm` | Folded Normal | — | Absolute values, non-negative data |
| `drectnorm` | Rectified Normal | — | Zero-inflated non-negative (zeros are structural) |
| `dbcnorm` | Box-Cox Normal | `lambda_bc` (default 0.1, range 0–1) | Non-normal data, power transformation |
| `dlogitnorm` | Logit-Normal | — | Proportions in (0, 1) |
| `dbeta` | Beta | — | Proportions in (0, 1), two-part model (shape1 + shape2) |

### Non-negative continuous (log-link)

These use log-link: `mu = exp(X @ beta)`, so coefficients are initialized from `lstsq(X, log(y))`.

| Code | Full Name | Extra Parameter | Use Case |
|------|-----------|-----------------|----------|
| `dinvgauss` | Inverse Gaussian | — | Positive, right-skewed (e.g. waiting times) |
| `dgamma` | Gamma | — | Positive, right-skewed (e.g. insurance claims). See [[#numerical-accuracy-of-dgamma]] |
| `dexp` | Exponential | — | Time between events, memoryless |

## Numerical accuracy of `dgamma`

`dgamma()` computes its log-density with Loader's saddle-point form, exactly as
R's `stats::dgamma` does, in a native extension (`greybox._native_dgamma`).

The obvious formula,

```
log f(x) = (a-1)*log(x) - x/s - lgamma(a) - a*log(s)
```

subtracts terms that nearly cancel once the shape `a` grows, and loses accuracy
in proportion. Measured against R:

| shape | saddle-point (greybox) | direct expression |
|-------|------------------------|-------------------|
| 0.3 | 3.2e-15 | 3.1e-15 |
| 143 | 2.1e-15 | 8.4e-14 |
| 10000 | 1.9e-15 | 1.1e-11 |

Small shapes were never affected. The difference matters where a fitting
routine compares likelihoods that are close together: in `smooth` it was enough
to stop an ADAM optimiser just short of a boundary that R reached, costing
0.024 of log-likelihood.

The extension is also faster than the SciPy path on the short arrays a
forecasting cost function evaluates — about 2.7us against 51.7us at 36
observations, since it avoids the per-call overhead — and both `shape` and
`scale` may vary per observation.

R's boundary conventions are reproduced: `+Inf` at `q = 0` when `shape < 1`,
`-log(scale)` at `shape == 1`, `-Inf` above; `-Inf` outside the support and for
non-finite `q`; `NaN` for an invalid parameter. Without the compiled extension
the SciPy path is used instead, so a source checkout without a compiler still
works.

## Numerical accuracy of `dnorm` and `dlnorm`

Both follow R's nmath term for term rather than deferring to `scipy.stats`.
Three things differed, none of them large on its own:

| | SciPy | R (and now greybox) |
|---|---|---|
| the constant | `log(sqrt(2*pi))` computed at import, 1 ULP low | the correctly-rounded literal `0.9189385332046727418` |
| large `\|z\|` | one expression throughout | divides by `sigma` first, then splits `z = z1 + z2` with `\|z2\| <= 2^-16` so `z1*z1` is exact |
| `dlnorm` | `lognorm(s=sdlog, scale=exp(meanlog))` | works from `log(q)` directly, and takes one `log(q*sdlog)` |

A few ULPs per observation is invisible in a single density, but a
log-likelihood sums it over the whole series. In `smooth` this showed up as an
ADAM fit on M3 series M230 differing from R in the 13th digit, with 48 of its
309 terms one ULP out.

Both are now bit-identical to R across 576 checked cases, degenerate arguments
included: a zero `scale` is a point mass at `loc`, a negative one gives `NaN`,
and `dlnorm` is zero on `q <= 0`.

`pointlik`, `dbcnorm` and `drectnorm` still use SciPy's normal internally, so
they carry the 1-ULP constant.

## Numerical accuracy of `lowess`

`lowess()` reproduces R's `stats::lowess` bit for bit. R's `lowest()` computes
the weighted spread of the x values as

```c
c += w[j]*fsquare(x[j]-a);      /* w * (d*d) */
```

Grouping that as `(w*d)*d` — the obvious transcription — rounds differently,
because IEEE multiplication is not associative. On the first pass the two
differ by one ULP on a handful of points; but each robustness iteration
recomputes the weights from the previous pass's residuals, so the error
compounds. On a 48-point series the third pass was out by 21 ULPs on 42 of the
48 fitted values.

This matters beyond `lowess` itself: `smooth`'s `msdecompose` takes the initial
level and trend of every ADAM model from a smoothed series, so a ULP here
becomes a different starting seed and a different backcast.

Checked against R over 900 (series, span) combinations from the M1, M3 and
Tourism competition data — all 900 agree exactly.

### Discrete (log-link)

Count data distributions using log-link: `mu = exp(X @ beta)`.

| Code | Full Name | Extra Parameter | Use Case |
|------|-----------|-----------------|----------|
| `dpois` | Poisson | — | Count data where mean ≈ variance |
| `dnbinom` | Negative Binomial | `size` (default var(y)) | Overdispersed count data (variance > mean) |
| `dbinom` | Binomial | — | Binary/count with known number of trials |
| `dgeom` | Geometric | — | Number of trials until first success |
| `dchisq` | Chi-squared | `nu` (default 1) | Sum of squared normal variables |

### Binary / occurrence

These model binary (0/1) outcomes.

| Code | Full Name | Link | Use Case |
|------|-----------|------|----------|
| `plogis` | Logistic CDF | logistic | Binary classification (logistic regression) |
| `pnorm` | Normal CDF (probit) | probit | Binary classification (probit regression) |

## Extra Parameters

Some distributions require an additional parameter beyond the standard location and scale. If not provided by the user, ALM estimates it automatically.

| Distribution | Parameter | R argument | Python argument | Default (if estimated) |
|-------------|-----------|------------|-----------------|----------------------|
| `dalaplace` | Quantile level | `alpha` | `alpha` | 0.5 |
| `dgnorm` | Shape | `shape` | `shape` | 2.0 |
| `dlgnorm` | Shape | `shape` | `shape` | 2.0 |
| `dbcnorm` | Box-Cox lambda | `lambdaBC` | `lambda_bc` | 0.1 |
| `dt` | Degrees of freedom | `nu` | `nu` | 2 |
| `dchisq` | Degrees of freedom | `nu` | `nu` | 1 |
| `dnbinom` | Size | `size` | `size` | var(y) |
| `dfnorm` | — | — | — | Estimated as sd(y) |
| `drectnorm` | — | — | — | Estimated as sd(y) |

## Distribution Functions (Python)

The `greybox.distributions` module provides `d/p/q/r` functions for each distribution:

- **d** — density (PDF/PMF): `dnorm(x, loc=0, scale=1)`
- **p** — cumulative distribution (CDF): `pnorm(q, loc=0, scale=1)`
- **q** — quantile (inverse CDF): `qnorm(p, loc=0, scale=1)`
- **r** — random generation: `rnorm(n, loc=0, scale=1)`

```python
from greybox import distributions as dist

# Normal distribution
dist.dnorm(0, loc=0, scale=1)       # density at x=0
dist.pnorm(1.96, loc=0, scale=1)    # CDF at q=1.96
dist.qnorm(0.975, loc=0, scale=1)   # quantile at p=0.975
dist.rnorm(100, loc=0, scale=1)     # 100 random draws

# Laplace distribution
dist.dlaplace(0, loc=0, scale=1)
dist.plaplace(0, loc=0, scale=1)

# Generalized Normal
dist.dgnorm(0, loc=0, scale=1, shape=2)
```

## Using Distributions with ALM

```r
# R — Laplace regression
model <- alm(y ~ x1 + x2, data, distribution="dlaplace")

# R — Quantile regression (median)
model <- alm(y ~ x1 + x2, data, distribution="dalaplace", alpha=0.5)

# R — Poisson count model
model <- alm(count ~ x1 + x2, data, distribution="dpois")
```

```python
# Python — Laplace regression
from greybox import ALM, formula
y, X = formula("y ~ x1 + x2", data)
model = ALM(distribution="dlaplace")
model.fit(X, y)

# Python — Quantile regression (90th percentile)
model = ALM(distribution="dalaplace", alpha=0.9)
model.fit(X, y)

# Python — Poisson count model
model = ALM(distribution="dpois")
model.fit(X, y)
```

## References

- Svetunkov, I. (2023). Statistics for Business Analytics. [https://openforecast.org/sba/](https://openforecast.org/sba/)
