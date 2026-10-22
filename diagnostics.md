<!--
---
title: Diagnostics — Outlier Detection
slug: diagnostics
summary: Outlier detection and dummy-variable construction via outlier_dummy().
status: stable
applies_to: [r, python]
related: [Home, ALM, measures]
---
-->

# Diagnostics — Outlier Detection

## Function signatures

### R

```r
outlierdummy(object, ...)
## Default S3 method:
outlierdummy(object, level=0.999, type=c("rstandard","rstudent"), ...)
## S3 method for class 'alm'
outlierdummy(object, level=0.999, type=c("rstandard","rstudent"), ...)
```

`outlierdummy()` is an S3 generic: the default method works on any model with `rstandard()` / `rstudent()` and `nobs()` methods (e.g. `lm`), and the `alm` method uses the distribution of the model.

### Python

```python
def outlier_dummy(
    model,
    level: float = 0.999,
    type: Literal["rstandard", "rstudent"] = "rstandard",
) -> OutlierResult: ...
```

## Overview

The `diagnostics` module provides functions for detecting outliers in fitted regression models. The `outlier_dummy()` function identifies observations that lie outside the expected distribution bounds and creates dummy variables that can be used to re-estimate the model with outlier effects removed.

## Import

```r
# R — function is in the greybox namespace
library(greybox)
```

```python
# Python
from greybox import outlier_dummy, OutlierResult
```

## Algorithm

1. Extract residuals from the fitted model
2. Compute standardised (`rstandard`) or studentised (`rstudent`) residuals using leverage (hat values)
3. Determine the critical bounds from the specified confidence level: the Normal quantiles in the default method, and those of the model's distribution for `alm`
4. Flag observations whose standardised residuals fall outside the bounds
5. Return a matrix of dummy variables (one column per outlier)

## `outlier_dummy` — Detect Outliers and Create Dummy Variables

### Parameters

| Parameter | R | Python | Type | Default | Description |
|-----------|---|--------|------|---------|-------------|
| model/object | `object` | `model` | model / `ALM` | — | Fitted model: `alm`, `lm`, … in R; `ALM` in Python |
| level | `level` | `level` | `numeric` / `float` | `0.999` | Confidence level for outlier detection |
| type | `type` | `type` | `character` / `str` | `"rstandard"` | Residual type: `"rstandard"` or `"rstudent"` |

### Return Value

| Field | R | Python | Type | Description |
|-------|---|--------|------|-------------|
| outliers | `$outliers` | `.outliers` | `matrix` / `np.ndarray` or `None` | Matrix of dummy variables, one column per outlier (`NULL` / `None` if there are none) |
| statistic | `$statistic` | `.statistic` | `numeric` / `np.ndarray` | Critical values used for detection |
| id | `$id` | `.id` | `vector` / `np.ndarray` | Positions of the outliers: 1-based in R, 0-based in Python |
| level | `$level` | `.level` | `numeric` / `float` | Confidence level used |
| type | `$type` | `.type` | `character` / `str` | Residual type used |
| errors | `$errors` | `.errors` | `vector` / `np.ndarray` | Standardised/studentised residuals (the `alm` method in R) |

## Examples

The data are created in R, with an outlier at the 50th observation, and read by Python.

### R

```r
library(greybox)
set.seed(42)
x <- rnorm(100)
y <- 2 * x + rnorm(100)
y[50] <- 15
data <- data.frame(y=y, x=x)
write.csv(data, "od.csv", row.names=FALSE)

model <- alm(y ~ x, data, distribution="dnorm")
result <- outlierdummy(model, level=0.999)
result$id            # 50
result$statistic     # -3.290527  3.290527

# Re-estimate with the dummy
model2 <- alm(y ~ x + result$outliers, data, distribution="dnorm")
c(model$scale, model2$scale)     # 2.6624 0.7987

outlierdummy(model, type="rstudent")$id     # 50
outlierdummy(lm(y ~ x, data))$id            # 50
```

### Python

```python
import numpy as np
import pandas as pd
from greybox import ALM, formula, outlier_dummy

data = pd.read_csv("od.csv")
y, X = formula("y ~ x", data)
model = ALM(distribution="dnorm").fit(X, y)

result = outlier_dummy(model, level=0.999)
result.id            # array([49]): the 50th observation, 0-based
result.statistic     # array([-3.2905,  3.2905])

model2 = ALM(distribution="dnorm").fit(np.column_stack([X, result.outliers]), y)
model.scale, model2.scale        # (2.6624, 0.7987)  (rounded)

outlier_dummy(model, type="rstudent").id    # array([49])
```

## R vs Python Function Names

| R Function | Python Function |
|------------|----------------|
| `outlierdummy()` | `outlier_dummy()` |

## References

- Cook, R.D. and Weisberg, S. (1982). Residuals and Influence in Regression. Chapman and Hall.
- Svetunkov, I. (2023). Statistics for Business Analytics. [https://openforecast.org/sba/](https://openforecast.org/sba/)
