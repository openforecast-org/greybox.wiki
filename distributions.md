<!--
---
title: Distributions
slug: distributions
summary: The distribution families of ALM and their density, CDF, quantile and random-generation functions in R and Python.
status: stable
applies_to: [r, python]
related: [Home, ALM, measures]
---
-->

# Distributions

Each distribution of [[ALM]] is named by the code of its density (e.g. `"dnorm"`), passed in `distribution`. R `alm()` accepts 25 of them; Python `ALM` accepts the same 25 plus `dchisq`. The link of each one to the regressors is in the distribution table of [[ALM]].

The `d`/`p`/`q`/`r` functions follow R's convention: density, CDF, quantile and random generation. R greybox exports them for the distributions that base R lacks; the others come from `stats` (and `dinvgauss` from `statmod`). Python's `greybox.distributions` module (also importable from `greybox`) provides its own versions of all of them, with R's argument names.

## Families

| Family | Codes | Support |
|---|---|---|
| Location-scale | `dnorm`, `dlaplace`, `ds`, `dgnorm`, `dlogis`, `dt`, `dalaplace` | Real line |
| Log-transformed | `dlnorm`, `dllaplace`, `dls`, `dlgnorm` | Positive |
| Transformed / truncated Normal | `dbcnorm`, `dfnorm`, `drectnorm`, `dlogitnorm` | Positive, non-negative, (0, 1) |
| Positive with a log link | `dinvgauss`, `dgamma`, `dexp` | Positive |
| Chi-squared (Python ALM only) | `dchisq` | Positive |
| Counts | `dpois`, `dnbinom`, `dbinom`, `dgeom` | Non-negative integers |
| Proportions | `dbeta` | (0, 1) |
| Binary response | `plogis`, `pnorm` | {0, 1} |

### Extra parameters in ALM

These are estimated when not provided.

| Distribution | Parameter | R (`...` of `alm()`) | Python (`ALM`) |
|---|---|---|---|
| `dalaplace` | Quantile level | `alpha` | `alpha` |
| `dgnorm`, `dlgnorm` | Shape | `shape` | `shape` |
| `dbcnorm` | Box-Cox lambda | `lambdaBC` | `lambda_bc` |
| `dt` | Degrees of freedom | `nu` | `nu` |
| `dchisq` | Degrees of freedom | — | `nu` |
| `dnbinom` | Size | `size` | `size` |

The size of `dbinom` is always the number of distinct values of the response minus one.

## Distribution functions

| Distribution | R | Python | Parameters (R names) |
|---|---|---|---|
| Normal | `stats` | `dnorm`, `pnorm`, `qnorm` | `mean`, `sd` |
| Laplace | greybox `d/p/q/rlaplace` | `d/p/q/rlaplace` | `mu`, `scale` |
| S | greybox `ds`, `ps`, `qs`, `rs` | `ds`, `ps`, `qs`, `rs` | `mu`, `scale` |
| Generalised Normal | greybox `d/p/q/rgnorm` | `d/p/q/rgnorm` | `mu`, `scale`, `shape=1` |
| Asymmetric Laplace | greybox `d/p/q/ralaplace` | `d/p/q/ralaplace` | `mu`, `scale`, `alpha=0.5` |
| Logistic, Student's t | `stats` | `d/p/q/rlogis`, `d/p/q/rt` | `location`, `scale`; `df` |
| Log-Normal | `stats` | `dlnorm`, `plnorm`, `qlnorm` | `meanlog`, `sdlog` |
| Log-Laplace, Log-S, Log-GN | — (internal to `alm()`) | `dllaplace`, `qllaplace`; `dls`, `qls`; `dlgnorm`, `qlgnorm` | `mu`, `scale` (, `shape`) |
| Box-Cox Normal | greybox `d/p/q/rbcnorm` | `d/p/q/rbcnorm` | `mu`, `sigma`, `lambda` (Python `lambda_bc`) |
| Folded Normal | greybox `d/p/q/rfnorm` | `d/p/q/rfnorm` | `mu`, `sigma` |
| Rectified Normal | greybox `d/p/q/rrectnorm` | `d/p/q/rrectnorm` | `mu`, `sigma` |
| Logit-Normal | greybox `d/p/q/rlogitnorm` | `d/p/q/rlogitnorm` | `mu`, `sigma` |
| Three-parameter Log-Normal | greybox `d/p/q/rtplnorm` | — | `mu`, `sigma`, `shift` |
| Inverse Gaussian | `statmod` | `d/p/q/rinvgauss` | `mean`, `dispersion` |
| Gamma, Exponential | `stats` | `d/p/q/rgamma`, `d/p/q/rexp` | `shape`, `scale`; `rate` |
| Chi-squared | `stats` | `d/p/q/rchisq` | `df`, `ncp` |
| Poisson, Negative Binomial | `stats` | `d/p/q/rpois`, `d/p/q/rnbinom` | `lambda` (Python `lambda_`); `mu`, `size` |
| Binomial, Geometric, Beta | `stats` | `d/p/q/rbinom`, `d/p/q/rgeom`, `d/p/q/rbeta` | `size`, `prob`; `prob`; `shape1`, `shape2` |

Python has no `rnorm`, `rlnorm`, `rllaplace`, `rls` or `rlgnorm`, and no `pllaplace`, `pls` or `plgnorm`; use NumPy's generators for Normal draws. The densities take `log=`, and the CDFs and quantiles of the `stats` families take `lower_tail` and `log_p` (R's `lower.tail`, `log.p`). The old Python keywords `loc` and `scale` (for `mean`/`mu` and `sd`) still work with a `DeprecationWarning`.

#### R

```r
library(greybox)
dnorm(0)                                      # 0.3989422804
pnorm(1.96)                                   # 0.9750021049
qnorm(0.975)                                  # 1.9599639845
dlaplace(0, mu=0, scale=1)                    # 0.5
plaplace(0, mu=0, scale=1)                    # 0.5
dgnorm(0, mu=0, scale=1, shape=2)             # 0.5641895835
qalaplace(0.9, mu=0, scale=1, alpha=0.5)      # 3.2188758249
rlaplace(3, mu=0, scale=1)
```

#### Python

```python
from greybox import distributions as dist

dist.dnorm(0)                                 # 0.3989422804014327
dist.pnorm(1.96)                              # 0.9750021048517795
dist.qnorm(0.975)                             # 1.959963984540054
dist.dlaplace(0, mu=0, scale=1)               # 0.5
dist.plaplace(0, mu=0, scale=1)               # 0.5
dist.dgnorm(0, mu=0, scale=1, shape=2)        # 0.5641895835477563
dist.qalaplace(0.9, mu=0, scale=1, alpha=0.5) # 3.218875824868201
dist.rlaplace(3, mu=0, scale=1)
```

## Numerical accuracy

The Python densities that the likelihoods depend on return R's bits, not merely values close to them, because a few ULPs per observation add up in a log-likelihood summed over a series and can move an optimiser.

- **`dgamma`** computes its log-density with Loader's saddle-point form, as R's `stats::dgamma` does, in a native extension (`greybox._native_dgamma`). The direct formula `(a-1)*log(x) - x/s - lgamma(a) - a*log(s)` subtracts terms that nearly cancel as the shape `a` grows. `shape` and `scale` may vary per observation. R's boundary conventions are reproduced: `+Inf` at `q = 0` when `shape < 1`, `-log(scale)` at `shape == 1`, `-Inf` above; `-Inf` outside the support and for non-finite `q`; `NaN` for an invalid parameter. Installing greybox from source compiles the extension and needs a C++ compiler; if the extension is missing (a source tree on the path without a build), `dgamma` falls back to SciPy.
- **`dnorm` and `dlnorm`** follow R's nmath term by term rather than `scipy.stats`: the correctly rounded constant `0.9189385332046727418` (SciPy's `log(sqrt(2*pi))` is 1 ULP low), division by `sigma` before squaring with `z` split as `z1 + z2` (`|z2| <= 2^-16`) so that `z1*z1` is exact, and `dlnorm` computed from `log(q)` directly. A zero `sd` is a point mass at the mean, a negative one gives `NaN`, and `dlnorm` is zero on `q <= 0`.

`dbcnorm` and `drectnorm` use these functions. `point_lik()` uses `dnorm` for the Normal, and SciPy's `norm.logcdf` / `logistic.logcdf` for the binary `pnorm` / `plogis` models.

Measured with R 4.6.1 (greybox 2.0.12) and Python 3.14.4 (greybox 1.0.11): on 2000 random arguments each, with shapes 0.3, 143 and 10000 for `dgamma`, the three log-densities are bit-identical to R.

```r
# R
set.seed(1); N <- 2000
q <- rgamma(N, 2, 3); sh <- rep(c(0.3, 143, 10000), length.out=N); sc <- runif(N, 0.001, 2)
x <- rnorm(N, 0, 50); m <- rnorm(N); s <- runif(N, 0.01, 5)
writeBin(c(q, sh, sc, x, m, s, dgamma(q, shape=sh, scale=sc, log=TRUE),
           dnorm(x, m, s, log=TRUE), dlnorm(q, m, s, log=TRUE)), "dens.bin")
```

```python
# Python
import numpy as np
from greybox import distributions as dist

q, sh, sc, x, m, s, G, N, L = np.fromfile("dens.bin").reshape(9, 2000)
print((dist.dgamma(q, shape=sh, scale=sc, log=True) == G).sum(),   # 2000
      (dist.dnorm(x, mean=m, sd=s, log=True) == N).sum(),          # 2000
      (dist.dlnorm(q, meanlog=m, sdlog=s, log=True) == L).sum())   # 2000
```

The accuracy of `lowess()` is on [[Smoothers]].

## References

- Svetunkov, I. (2023). *Statistics for Business Analytics*. https://openforecast.org/sba/
- Loader, C. (2000). Fast and accurate computation of binomial probabilities. Technical report.
