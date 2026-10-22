<!--
---
title: Measures — Forecast Accuracy Metrics
slug: measures
summary: Point, relative, interval, quantile and half-moment error measures, and the measures() bundle of sixteen of them.
status: stable
applies_to: [r, python]
related: [Home, ALM, rolling_origin, EDA]
---
-->

# Measures — Forecast Accuracy Metrics

greybox computes error measures of point forecasts (scale-dependent, percentage, scaled and relative), of prediction intervals, of quantiles, and the half-moment measures of a distribution. `measures()` returns sixteen of them at once.

## Function signatures

### R

```r
measures(holdout, forecast, actual, digits=NULL, benchmark=c("naive","mean"))

ME(holdout, forecast, na.rm=TRUE)            # also MAE, MSE, MPE, MAPE, MRE
MASE(holdout, forecast, scale, na.rm=TRUE)   # also RMSSE, SAME, sMSE, sPIS, sCE
rMAE(holdout, forecast, benchmark, na.rm=TRUE)   # also rRMSE, rAME, GMRAE
MIS(holdout, lower, upper, level=0.95, na.rm=TRUE)
sMIS(holdout, lower, upper, scale, level=0.95, na.rm=TRUE)
rMIS(holdout, lower, upper, benchmarkLower, benchmarkUpper, level=0.95, na.rm=TRUE)
pinball(holdout, forecast, level, loss=1, na.rm=TRUE)
hm(x, C=mean(x, na.rm=TRUE), ...)            # also ham, asymmetry, extremity, cextremity
```

### Python

```python
def measures(
    holdout: np.ndarray,
    forecast: np.ndarray,
    actual: np.ndarray,
    digits: int | None = None,
    benchmark: Literal["naive", "mean"] = "naive",
) -> dict: ...

def me(holdout=None, forecast=None, na_rm=True, *, actual=None) -> float: ...
#   also mae, mse, rmse, mpe, mape; mre returns a complex
def mase(holdout=None, forecast=None, scale=None, na_rm=True, *, actual=None) -> float: ...
#   also rmsse, same, smse, spis, sce
def rmae(holdout=None, forecast=None, benchmark=None, na_rm=True, *, actual=None) -> float: ...
#   also rrmse, rame, gmrae
def mis(holdout=None, lower=None, upper=None, level=0.95, na_rm=True, *, actual=None) -> float: ...
def smis(holdout=None, lower=None, upper=None, scale=None, level=0.95, na_rm=True, *, actual=None) -> float: ...
def rmis(holdout=None, lower=None, upper=None, benchmark_lower=None, benchmark_upper=None,
         level=0.95, na_rm=True, *, actual=None) -> float: ...
def pinball(holdout, forecast, level, loss=1, na_rm=True) -> float: ...
def hm(x, C=None, *, center=None) -> complex: ...
#   also ham, asymmetry, extremity (float), cextremity (complex)
```

All are importable from `greybox`. Python's `actual=` is a keyword alias of `holdout`, and `center=` of `C`.

## Point measures

`y` is the holdout, `f` the forecast, `e = y - f`.

| Measure | Formula | R | Python |
|---|---|---|---|
| ME | `mean(e)` | `ME()` | `me()` |
| MAE | `mean(\|e\|)` | `MAE()` | `mae()` |
| MSE | `mean(e^2)` | `MSE()` | `mse()` |
| RMSE | `sqrt(MSE)` | — | `rmse()` |
| MRE | `mean(sqrt(e))` (complex) | `MRE()` | `mre()` |
| MPE | `mean(e / y)` | `MPE()` | `mpe()` |
| MAPE | `mean(\|e\| / \|y\|)` | `MAPE()` | `mape()` |

MPE and MAPE are fractions, not percentages, in both languages.

### Scaled measures

| Measure | Formula | R | Python |
|---|---|---|---|
| MASE | `MAE / scale` | `MASE(holdout, forecast, scale)` | `mase()` |
| RMSSE | `sqrt(MSE / scale)` | `RMSSE()` | `rmsse()` |
| SAME | `\|ME\| / scale` | `SAME()` | `same()` |
| sMSE | `MSE / scale` | `sMSE()` | `smse()` |
| sCE | `sum(e) / scale` | `sCE()` | `sce()` |
| sPIS | `sum(cumsum(-e)) / scale` | `sPIS()` | `spis()` |

The scale is the caller's: typically `mean(abs(diff(insample)))` for MASE and SAME, `mean(diff(insample)^2)` for RMSSE, and the in-sample mean for sCE and sPIS. sMSE expects an already squared scale, e.g. `mean(insample)^2`. R requires `scale`. Python makes it optional in `mase()`, `rmsse()` and `same()`, where it defaults to the mean absolute (squared) difference of the **holdout**, not of the in-sample data; `smse()`, `sce()` and `spis()` require it.

### Relative measures

| Measure | Formula | R | Python |
|---|---|---|---|
| rMAE | `MAE / MAE(benchmark)` | `rMAE(holdout, forecast, benchmark)` | `rmae()` |
| rRMSE | `RMSE / RMSE(benchmark)` | `rRMSE()` | `rrmse()` |
| rAME | `\|ME\| / \|ME(benchmark)\|` | `rAME()` | `rame()` |
| GMRAE | `exp(mean(log(\|e\| / \|e_benchmark\|)))` | `GMRAE()` | `gmrae()` |

Values below 1 mean the forecast beats the benchmark.

## Interval and quantile measures

| Measure | R | Python | Description |
|---|---|---|---|
| MIS | `MIS(holdout, lower, upper, level)` | `mis()` | Mean Interval Score |
| sMIS | `sMIS(holdout, lower, upper, scale, level)` | `smis()` | MIS divided by `scale` |
| rMIS | `rMIS(holdout, lower, upper, benchmarkLower, benchmarkUpper, level)` | `rmis(..., benchmark_lower, benchmark_upper, level)` | MIS relative to a benchmark interval |
| Pinball | `pinball(holdout, forecast, level, loss=1)` | `pinball()` | `loss=1` for quantiles, `2` for expectiles |

```
MIS = mean(upper - lower + (2/α)(lower - y) I(y < lower) + (2/α)(y - upper) I(y > upper)),  α = 1 - level
pinball = (1 - level) Σ |e|^loss I(e <= 0) + level Σ |e|^loss I(e > 0)
```

## Half-moment measures

Based on the half central moment `hm(x, C) = mean(sqrt(x - C))`, a complex number (Svetunkov, Kourentzes and Svetunkov, 2023). `C` defaults to the mean of `x`.

| Function | Returns | Description |
|---|---|---|
| `hm(x, C)` | complex | Half moment. |
| `ham(x, C)` | real | Half absolute moment, `mean(sqrt(\|x - C\|))`. |
| `asymmetry(x, C)` | real in [-1, 1] | `1 - Arg(hm) / (π/4)`: 1 when all values are above `C`, -1 when all are below, 0 when symmetric. |
| `extremity(x, C)` | real | Heaviness of the tails. |
| `cextremity(x, C)` | complex | Complex extremity. |

`asymmetry(c(5,6,7), C=0)` is 1 and `asymmetry(c(-5,-6), C=0)` is -1 in both languages.

## measures()

`measures(holdout, forecast, actual)` uses the in-sample data `actual` for the scales and for the benchmark (`"naive"`: the last in-sample value; `"mean"`: the in-sample mean). It returns ME, MAE, MSE, MPE, MAPE, sCE, sMAE, sMSE, MASE, RMSSE, SAME, rMAE, rRMSE, rAME, asymmetry (of the errors around zero) and sPIS: a named vector in R, a dict in Python. `digits` rounds them.

R also has `accuracy()`, which applies `measures()` to a fitted model and its holdout (see [[Roadmap]]).

## Examples

### R

```r
library(greybox)
insample <- c(5, 7, 6, 8, 9, 8, 10, 11, 10, 12)
holdout <- c(11, 13, 12, 14, 13)
forecast <- c(11.5, 12.0, 12.5, 13.0, 13.5)
benchmark <- rep(mean(insample), 5)

MAE(holdout, forecast)                                      # 0.7
MSE(holdout, forecast)                                      # 0.55
MAPE(holdout, forecast)                                     # 0.05478688
MASE(holdout, forecast, mean(abs(diff(insample))))          # 0.4846154
RMSSE(holdout, forecast, mean(diff(insample)^2))            # 0.4855042
sMSE(holdout, forecast, mean(insample)^2)                   # 0.007436452
sPIS(holdout, forecast, mean(insample))                     # -0.1744186
rMAE(holdout, forecast, benchmark)                          # 0.175
GMRAE(holdout, forecast, benchmark)                         # 0.1710741
MRE(holdout, forecast)                                      # 0.4+0.4242641i

lower <- forecast - 1.5; upper <- forecast + 1.5
MIS(holdout, lower, upper, level=0.95)                      # 3
rMIS(holdout, lower, upper, benchmark-2, benchmark+2)       # 0.03571429
pinball(holdout, forecast, level=0.5)                       # 1.75

e <- holdout - forecast
hm(e)                                                       # 0.3794733+0.464758i
asymmetry(e)                                                # -0.1281884

round(measures(holdout, forecast, insample), 4)
#     ME    MAE    MSE    MPE   MAPE    sCE   sMAE   sMSE   MASE  RMSSE   SAME
# 0.1000 0.7000 0.5500 0.0046 0.0548 0.0581 0.0814 0.0074 0.4846 0.4855 0.0692
#   rMAE  rRMSE   rAME asymmetry   sPIS
# 0.7000 0.6268 0.1667   -0.0375 -0.1744
```

### Python

```python
import numpy as np
import greybox as g

insample = np.array([5, 7, 6, 8, 9, 8, 10, 11, 10, 12.])
holdout = np.array([11, 13, 12, 14, 13.])
forecast = np.array([11.5, 12.0, 12.5, 13.0, 13.5])
benchmark = np.full(5, insample.mean())

g.mae(holdout, forecast)                                    # 0.7
g.mse(holdout, forecast)                                    # 0.55
g.rmse(holdout, forecast)                                   # 0.7416198
g.mape(holdout, forecast)                                   # 0.0547869
g.mase(holdout, forecast, np.mean(np.abs(np.diff(insample))))  # 0.4846154
g.rmsse(holdout, forecast, np.mean(np.diff(insample) ** 2)) # 0.4855042
g.smse(holdout, forecast, insample.mean() ** 2)             # 0.0074365
g.spis(holdout, forecast, insample.mean())                  # -0.1744186
g.rmae(holdout, forecast, benchmark)                        # 0.175
g.gmrae(holdout, forecast, benchmark)                       # 0.1710741
g.mre(holdout, forecast)                                    # (0.4+0.4242640687j)
g.mase(holdout, forecast)                                   # 0.4666667: the scale of the holdout

lower, upper = forecast - 1.5, forecast + 1.5
g.mis(holdout, lower, upper, level=0.95)                    # 3.0
g.rmis(holdout, lower, upper, benchmark - 2, benchmark + 2) # 0.0357143
g.pinball(holdout, forecast, level=0.5)                     # 1.75

e = holdout - forecast
g.hm(e)                                                     # (0.3794733+0.464758j)
g.asymmetry(e)                                              # -0.1281884

g.measures(holdout, forecast, insample)
# {'ME': 0.1, 'MAE': 0.7, 'MSE': 0.55, 'MPE': 0.0046, 'MAPE': 0.0548, 'sCE': 0.0581,
#  'sMAE': 0.0814, 'sMSE': 0.0074, 'MASE': 0.4846, 'RMSSE': 0.4855, 'SAME': 0.0692,
#  'rMAE': 0.7, 'rRMSE': 0.6268, 'rAME': 0.1667, 'asymmetry': -0.0375, 'sPIS': -0.1744}   (rounded)
```

## References

- Hyndman, R.J. and Koehler, A.B. (2006). Another look at measures of forecast accuracy. *International Journal of Forecasting*, 22, 679–688.
- Davydenko, A. and Fildes, R. (2013). Measuring forecasting accuracy: the case of judgmental adjustments to SKU-level demand forecasts. *International Journal of Forecasting*, 29(3), 510–522.
- Petropoulos, F. and Kourentzes, N. (2015). Forecast combinations for intermittent demand. *Journal of the Operational Research Society*, 66, 914–924.
- Wallström, P. and Segerstedt, A. (2010). Evaluation of forecasting error measurements and techniques for intermittent demand. *International Journal of Production Economics*, 128, 625–636.
- Gneiting, T. and Raftery, A.E. (2007). Strictly proper scoring rules, prediction, and estimation. *Journal of the American Statistical Association*, 102(477), 359–378.
- Kourentzes, N. (2014). The Bias Coefficient: a new metric for forecast bias.
- Svetunkov, I., Kourentzes, N. and Svetunkov, S. (2023). Half Central Moment for Data Analysis. *Working Paper of the Department of Management Science, Lancaster University*, 2023:3, 1–21.
- Svetunkov, I. (2017). Naughty APEs and the quest for the holy grail. https://openforecast.org/2017/07/29/naughty-apes-and-the-quest-for-the-holy-grail/
