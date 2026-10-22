<!--
---
title: Rolling Origin — Cross-Validation for Time Series
slug: rolling_origin
summary: Rolling-origin evaluation of any forecasting function, with expanding or sliding windows and constant or decreasing holdout: ro (R) / rolling_origin (Python).
status: stable
applies_to: [r, python]
related: [Home, ALM, measures]
---
-->

# Rolling Origin — Cross-Validation for Time Series

Rolling origin evaluation (time series cross-validation) produces forecasts from several consecutive origins, each time moving the end of the training sample forward and forecasting `h` steps ahead. R's `ro()` takes the forecasting call as a string; Python's `rolling_origin()` takes a function.

## Function signatures

### R

```r
ro(data, h=10, origins=10, call, value=NULL, step=1,
   ci=FALSE, co=TRUE, silent=TRUE, parallel=FALSE, ...)
```

### Python

```python
def rolling_origin(
    data: np.ndarray,
    h: int = 10,
    origins: int = 10,
    step: int = 1,
    ci: bool = False,
    co: bool = True,
    call: Callable | None = None,
    silent: bool = True,
    # deprecated
    model_fn: Callable | None = None,
    predict_fn: Callable | None = None,
) -> RollingOriginResult: ...
```

## Algorithm

For a series of length `n`, the first in-sample window has

```
obs_in_sample = n - (origins * step + (h - step) * co)
```

observations, with `co` = 1 for a constant holdout and 0 for a decreasing one. For origin `i` (0-based):

- **Expanding window** (`ci=FALSE`, default): training observations `[0, obs_in_sample + step*i)`.
- **Sliding window** (`ci=TRUE`): training observations `[step*i, obs_in_sample + step*i)`, of constant size.
- **Holdout**: the next `h` observations with `co=TRUE`; with `co=FALSE`, the later origins have fewer, and the missing values are `NA` / `NaN`.

## Parameters

| Parameter | R | Python | Default | Description |
|---|---|---|---|---|
| Data | `data` | `data` | — | The series (vector or `ts` in R, 1-D array in Python). |
| Horizon | `h` | `h` | `10` | Forecast horizon. |
| Origins | `origins` | `origins` | `10` | Number of origins. |
| Call | `call` | `call` | — | R: a string with the call, using `data` and `h`. Python: a function `call(data, h)`. |
| Value | `value` | — | `NULL` | R only: the names of the elements of the call's result to collect, e.g. `"mean"` or `c("mean","lower","upper")`. Without it, R collects everything it can and warns. Python collects what the function returns (below). |
| Step | `step` | `step` | `1` | Observations between consecutive origins. |
| Constant in-sample | `ci` | `ci` | `FALSE` | `TRUE` gives a sliding window. |
| Constant holdout | `co` | `co` | `TRUE` | `FALSE` lets the holdout shrink at the last origins. |
| Silent | `silent` | `silent` | `TRUE` | `FALSE` prints the progress. |
| Parallel | `parallel` | — | `FALSE` | R only: run the origins in parallel (`foreach` and `doMC` or `doParallel`). |
| Old interface | — | `model_fn`, `predict_fn` | `None` | Python, deprecated: a fitting function and a forecasting function instead of `call`. |

### The call

In both languages the call sees the training data as `data` and the horizon as `h`, plus three index vectors into the full series, for aligning exogenous variables:

| Variable | Meaning |
|---|---|
| `counti` | Positions of the training observations. |
| `counto` | Positions of the holdout observations. |
| `countf` | `c(counti, counto)`. |

In R, they are variables the string can use. In Python, they are passed as keyword arguments if the function's signature names them (0-based positions).

A Python call may return:

| Return | Stored as |
|---|---|
| Array or list of length `h` | `mean`; an `(h, k)` matrix becomes an `(h, origins, k)` array |
| `dict` | one attribute per key |
| Object with `.mean` / `.lower` / `.upper` | the same as a dict |
| 3-tuple `(mean, lower, upper)` | `mean`, `lower`, `upper` |

## Return value

R returns a list of class `"rollingOrigin"`, Python a `RollingOriginResult`, with matrices of shape `(h, origins)`: rows are the forecast steps, columns the origins.

| Element | R | Python | Description |
|---|---|---|---|
| Actuals | `actuals` | `actuals` | The series. |
| Holdout | `holdout` | `holdout` | Actual values for each origin (`NA` / `NaN` padded). R names the rows `h1`, … and the columns `origin86`, …. |
| Forecasts | one element per `value` | `mean`, and any other returned field | |
| Origins, horizon | — | `origins`, `h` | |
| Field names | `value` | `_fields` | |

## Examples

The series is created in R and read by Python from the same file.

### Basic usage

#### R

```r
library(greybox)
set.seed(42)
y <- cumsum(rnorm(100))
write.csv(data.frame(y=y), "ro.csv", row.names=FALSE)

result <- ro(y, h=5, origins=10, call="list(mean=rep(mean(data), h))", value="mean")
result
# Rolling Origin with constant holdout was done.
# Forecast horizon is 5
# Number of origins is 10

dim(result$mean)            # 5 10
round(result$mean[1, 1:3], 4)
# origin86 origin87 origin88
#   1.9209   1.9282   1.9332
```

#### Python

```python
import numpy as np
import pandas as pd
from greybox import rolling_origin

y = pd.read_csv("ro.csv")["y"].to_numpy()
result = rolling_origin(y, h=5, origins=10, call=lambda data, h: np.full(h, data.mean()))
print(result)
# Rolling origin with constant holdout was done.
#  Forecast horizon: 5
#  Number of origins: 10

result.mean.shape           # (5, 10)
result.mean[0, :3]          # array([1.9209, 1.9282, 1.9332])  (rounded)
```

### ALM with prediction intervals

#### R

```r
ourCall <- "forecast(alm(y~1, data.frame(y=data), orders=c(1,0,0)), h=h, interval='prediction')"
result <- ro(y, h=5, origins=10, call=ourCall, value=c("mean","lower","upper"))
round(result$mean[, 1], 4)
#     h1     h2     h3     h4     h5
# 2.7233 2.6816 2.6428 2.6068 2.5734
round(result$lower[, 1], 4)
#      h1      h2      h3      h4      h5
#  0.6356 -0.1599 -0.7160 -1.1417 -1.4816
```

`forecast()` warns at each origin that no `newdata` was provided.

#### Python

```python
from greybox import ALM, formula

def call_ar(data, h):
    yy, X = formula("y ~ 1", {"y": data})
    model = ALM(distribution="dnorm", orders=(1, 0, 0)).fit(X, yy)
    p = model.predict(np.ones((h, 1)), interval="prediction")
    return {"mean": p.mean, "lower": p.lower, "upper": p.upper}

result = rolling_origin(y, h=5, origins=10, call=call_ar)
result.mean[:, 0]    # array([2.7233, 2.6816, 2.6428, 2.6068, 2.5734])  (rounded)
result.lower[:, 0]   # array([ 0.6356, -0.1599, -0.716 , -1.1417, -1.4816])
```

### Exogenous variables

`counti` and `counto` select the rows of a regressor for the training and holdout parts.

#### R

```r
x <- rnorm(100)
ourCall <- "forecast(alm(y~x, data.frame(y=data, x=x[counti])), newdata=data.frame(x=x[counto]), h=h)"
result <- ro(y, h=5, origins=10, call=ourCall, value="mean")
```

#### Python

```python
x = np.random.default_rng(1).normal(size=100)

def call_x(data, h, counti, counto):
    yy, X = formula("y ~ x", {"y": data, "x": x[counti]})
    model = ALM().fit(X, yy)
    _, X_new = formula("y ~ x", {"y": np.zeros(h), "x": x[counto]})
    return model.predict(X_new).mean

result = rolling_origin(y, h=5, origins=10, call=call_x)
```

### Sliding window and decreasing holdout

#### R

```r
meanCall <- "list(mean=rep(mean(data), h))"
result <- ro(y, h=5, origins=10, ci=TRUE, call=meanCall, value="mean")
round(result$mean[1, 1:3], 4)    # 1.9209 1.9346 1.9528

result <- ro(y, h=5, origins=10, co=FALSE, call=meanCall, value="mean")
result$holdout[, 8:10]
#    origin97 origin98 origin99
# h1 2.518295 2.598277 3.251482
# h2 2.598277 3.251482       NA
# h3 3.251482       NA       NA
# h4       NA       NA       NA
# h5       NA       NA       NA
```

#### Python

```python
mean_call = lambda data, h: np.full(h, data.mean())
result = rolling_origin(y, h=5, origins=10, ci=True, call=mean_call)
result.mean[0, :3]               # array([1.9209, 1.9346, 1.9528])  (rounded)

result = rolling_origin(y, h=5, origins=10, co=False, call=mean_call)
result.holdout[:, 7:]
# [[2.51829467 2.59827722 3.25148156]
#  [2.59827722 3.25148156        nan]
#  [3.25148156        nan        nan]
#  [       nan        nan        nan]
#  [       nan        nan        nan]]
```

### Evaluating the forecasts

RMSE of the mean forecast by horizon, over the origins of the basic example:

#### R

```r
result <- ro(y, h=5, origins=10, call="list(mean=rep(mean(data), h))", value="mean")
round(sqrt(rowMeans((result$holdout - result$mean)^2)), 4)
#     h1     h2     h3     h4     h5
# 3.0077 3.0836 3.1096 3.1053 3.0646
```

#### Python

```python
from greybox import rmse

result = rolling_origin(y, h=5, origins=10, call=mean_call)
[round(rmse(result.holdout[s], result.mean[s]), 4) for s in range(5)]
# [3.0077, 3.0836, 3.1096, 3.1053, 3.0646]
```

Any forecasting library can be used inside the call; a model from another package (e.g. `statsmodels`) needs that package installed, as greybox does not depend on it.

## References

- Tashman, L.J. (2000). Out-of-sample tests of forecasting accuracy: an analysis and review. *International Journal of Forecasting*, 16(4), 437–450.
- Svetunkov, I. (2023). *Forecasting and Analytics with the Augmented Dynamic Adaptive Model (ADAM)*. Chapman and Hall/CRC. https://openforecast.org/adam/
  - Chapter 2: rolling origin evaluation.
