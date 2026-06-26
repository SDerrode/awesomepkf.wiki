# API Reference

## Package structure

```
prg/
├── classes/          # Filter implementations
├── models/
│   ├── linear/       # Linear pairwise models
│   └── nonlinear/    # Nonlinear pairwise models
├── base_classes/     # Runner infrastructure (CLI ↔ filters)
└── utils/            # Utilities, exceptions, NNModel
```

---

## Filter classes

### `Linear_PKF`
```python
from prg.classes.linear_pkf import Linear_PKF
```
Pairwise Kalman Filter for linear Gaussian models.

### `NonLinear_EPKF`
```python
from prg.classes.nonlinear_epkf import NonLinear_EPKF
```
Extended Pairwise Kalman Filter.

### `NonLinear_UPKF`
```python
from prg.classes.nonlinear_upkf import NonLinear_UPKF
```
Unscented Pairwise Kalman Filter.

### `NonLinear_PPF`
```python
from prg.classes.nonlinear_ppf import NonLinear_PPF
```
Pairwise Particle Filter.

### `NonLinear_UKF`
```python
from prg.classes.nonlinear_ukf import NonLinear_UKF
```
Standard Unscented Kalman Filter (for comparison).

### `NonLinear_PF`
```python
from prg.classes.nonlinear_pf import NonLinear_PF
```
Standard Particle Filter (for comparison).

---

## Smoother classes

### `Linear_PKS`
```python
from prg.classes.linear_pks import Linear_PKS

pks = Linear_PKS(param, sKey=42, method="RTS")   # RTS | BF | MBF | MF | DWY | VAR
```
Linear pairwise Kalman smoother for linear-Gaussian models — six equivalent backward passes behind one façade (see [Smoothers](Smoothers)). The explicit variant classes `Linear_PKS_RTS`, `Linear_PKS_BF`, `Linear_PKS_MBF`, `Linear_PKS_MF`, `Linear_PKS_DWY`, `Linear_PKS_VAR` are also exported.

---

## Parameter classes

### `ParamNonLinear`
```python
from prg.classes.param_nonlinear import ParamNonLinear

param = ParamNonLinear(
    n,          # current time step
    dim_x,      # state dimension
    dim_y,      # observation dimension
    **model.get_params()
)
```

### `ParamLinear`
```python
from prg.classes.param_linear import ParamLinear
```

---

## Model base classes

### `BaseModelNonLinear`
```python
from prg.models.nonlinear.base_model_nonlinear import BaseModelNonLinear
```

All nonlinear models inherit from this class. Key methods to implement:

| Method | Signature | Description |
|--------|-----------|-------------|
| `_g` | `(x, y, nx, ny, dt)` | Pairwise transition function |
| `_jacobiens_g` | `(x, y, nx, ny, dt)` | Jacobian of $g$ w.r.t. $(x, y)$ |

### `LinearAmQ` / `LinearSigma`
```python
from prg.models.linear.base_model_linear import LinearAmQ, LinearSigma
```
Base classes for linear pairwise models with $(A, \mathcal{Q})$ or $\Sigma$ parametrisation.

---

## Model factories

```python
from prg.models.nonlinear import ModelFactoryNonLinear
from prg.models.linear    import ModelFactoryLinear

# List all available models
print(ModelFactoryNonLinear.list_models())
print(ModelFactoryLinear.list_models())

# Instantiate by name
model = ModelFactoryNonLinear.create("model_x1_y1_pairwise")
```

---

## Utilities

### `compute_errors`
```python
from prg.utils.metrics import compute_errors

metrics = compute_errors(model, x_true, x_hat, P_list)
# Returns: {"mse": ..., "mae": ..., "nees": ..., "nis": ...}
```

### `NNModel`
```python
from prg.utils.nn_model import NNModel   # requires torch
```
See [NNModel](NNModel) for full documentation.

### `SigmaPointsSet`
```python
from prg.classes.sigma_points_set import SigmaPointsSet

sigma_set = SigmaPointsSet.create("wan2000", dim=dim_xy, alpha=1e-3, beta=2.0, kappa=0.0)
```

---

## Exceptions

```python
from prg.utils.exceptions import (
    PKFError,           # base exception
    ParamError,         # invalid parameters
    NumericalError,     # numerical computation failure
    CovarianceError,    # covariance matrix issue
    InvertibilityError, # non-invertible matrix
    FilterError,        # filter runtime error
)
```
