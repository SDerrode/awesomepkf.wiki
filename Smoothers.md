# Smoothers

Smoothers are **two-pass, offline** estimators that condition on the *entire* observation sequence `y_{1:N}`. They produce posterior means and covariances `p(X_n | y_{1:N})` that are at least as good (in the PSD sense) as the corresponding forward-filter outputs `p(X_n | y_{1:n})`.

AwesomePKF provides the **Linear Pairwise Kalman Smoother (PKS)** for linear-Gaussian pairwise models, in **six equivalent backward-pass variants** behind a single façade.

---

## Linear Pairwise Kalman Smoother (PKS)

The linear PKS runs the [PKF](Filters) forward, then a backward recursion at the **joint** `(X, Y)` level. The pairwise model is Markov in `Z = (X, Y)` (not in `X` alone), so the smoothing gain `G_n` has shape `(dim_x, dim_x + dim_y)`. Equivalently, the linear PKS is the classical RTS smoother applied to the augmented state `Z' = (X, Y)` with degenerate observation `Y_n = (0, I) Z'_n` (`R^aug = 0`).

`Linear_PKS(param, method=...)` selects the backward pass. All six variants return the **same** smoothed mean and covariance to machine precision on the linear-Gaussian model (Geng et al., 2023).

### Variants (`method=`)

| `method=` | Smoother | Backward pass |
|-----------|----------|---------------|
| `"RTS"` *(default)* | Rauch–Tung–Striebel | classical forward–backward smoothing gain `G_n` (shape `dim_x × dim_xy`) coupling `X_n` to the whole couple `Z_{n+1}` |
| `"BF"` | Bryson–Frazier | adjoint smoother at the **couple** level: propagates the predicted-couple adjoint `(μ_n, N_n)` |
| `"MBF"` | Modified Bryson–Frazier (Bierman) | adjoint smoother at the **filtered `X`** level (`dim_x`), via the adjoint pair `(λ_n, Λ_n)` |
| `"MF"` | Mayne–Fraser (two-filter) | fuses, in **information** form, the forward posterior with a backward information filter |
| `"DWY"` | Desai–Weinert–Yusypchuk | dual of RTS: a **backward** pairwise filter on the time-reversed (complementary) couple model |
| `"VAR"` | Variational / lifted | one **block-tridiagonal** solve (a quadratic program in the latent trajectory); the only variant that also writes the lag-one cross-covariance `Mk_smooth[n] = Cov(X_{n+1}, X_n | y_{0:N})` |

The matching explicit classes `Linear_PKS_RTS`, `Linear_PKS_BF`, `Linear_PKS_MBF`, `Linear_PKS_MF`, `Linear_PKS_DWY`, `Linear_PKS_VAR` are also exported.

### Usage

```python
from prg.classes.linear_pks import Linear_PKS
from prg.classes.param_linear import ParamLinear
from prg.models.linear import ModelFactoryLinear

model  = ModelFactoryLinear.create("model_x1_y1_AQ_pairwise")
params = model.get_params().copy()
dim_x  = params.pop("dim_x");  dim_y = params.pop("dim_y")
param  = ParamLinear(0, dim_x, dim_y, **params)

# method = "RTS" (default) | "BF" | "MBF" | "MF" | "DWY" | "VAR"
pks = Linear_PKS(param, sKey=42, method="RTS")
results = pks.process_N_data_smoother(N=500)
# each tuple: (k, x_true, y_obs, X_predict, X_update, X_smooth)
```

`joseph=True` selects the explicitly PSD-preserving Joseph form (mathematically equivalent at the optimal gain; useful for ill-conditioned cases).

**Python class:** `prg.classes.linear_pks.Linear_PKS`

> These smoothers are a **Python API** — there is no smoother CLI command.

---

## Deterministic control (consigne)

All six variants accept an optional known control input `u_n`. With a control matrix `G` (shape `(dim_xy, dim_u)`) the couple obeys

```
Z_{n+1} = A·Z_n + G·u_n + B·W_n
```

Pass `G` to `ParamLinear(..., G=G)` and the control sequence `u` to `simulate_N_data(N, u=...)` and `process_N_data_smoother(N, ..., u=...)`. A deterministic control shifts only the **means** (never the covariances), so it is applied by **exact mean-trajectory superposition** and behaves identically across all six backward passes (which stay equivalent to ~1e-15 with control). `u=None` / `G=None` keeps the autonomous model — fully backward compatible.

```python
import numpy as np

G = np.array([[0.6], [0.3]])                    # control on the (X, Y) couple
param = ParamLinear(0, dim_x, dim_y, **params, G=G)
sim = Linear_PKF(param, sKey=42).simulate_N_data(N, u=u)
res = Linear_PKS(param, method="VAR").process_N_data_smoother(
    N=None, data_generator=iter(sim), u=u)
```

---

## Equivalence check

The six variants are algebraically the same estimator on the linear-Gaussian model; a non-regression script verifies they all agree with RTS to round-off (~1e-15):

```bash
python -m prg.run_dwy_equivalence
```

See also the [Tutorials](Tutorials) page (tutorial 09 walks through the six linear smoothers behind one façade).
