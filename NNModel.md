# Data-Driven Dynamics (NNModel)

The `NNModel` class learns the pairwise transition function $g_{\text{NN}}$ from data, using a **multi-layer perceptron** trained with PyTorch. Once trained, it plugs directly into EPKF, UPKF, and PPF.

---

## Requirements

```bash
pip install awesomepkf[nn]   # adds torch >= 2.0
```

If PyTorch is not installed, importing `NNModel` succeeds but instantiating it raises a clear error:
```
ImportError: NNModel requires PyTorch. Run: pip install awesomepkf[nn]
```

---

## What it learns

From a CSV file of noisy 2-D observations $(z_k, z_{k+1})$ where $z_k = (x_k, y_k)^\top$, the MLP learns:

$$z_{k+1} = g_{\text{NN}}(z_k) + \text{noise}$$

- Inputs and outputs are **z-score normalised** before training.
- The noise covariance $\hat{\mathcal{Q}}$ is **estimated automatically** from the training residuals.
- Gradients are computed via **`torch.autograd`** for exact Jacobians (no finite differences).

---

## Interface

`NNModel` inherits from `BaseModelNonLinear` and exposes the standard interface:

```python
from prg.utils.nn_model import NNModel

nn = NNModel(
    csv_path="observations.csv",   # CSV with columns x_k, y_k (or z_k, z_{k+1})
    hidden_sizes=[64, 64],         # MLP hidden layer widths
    epochs=500,                    # training epochs
    lr=1e-3,                       # learning rate
    dim_x=1,                       # state dimension
    dim_y=1,                       # observation dimension
)

# Standard pairwise model interface:
z_next = nn.g(z, noise, dt=1.0)          # evaluate g_NN
An, Bn = nn.jacobiens_g(z, noise, dt=1.0) # Jacobian w.r.t. z
Q_hat  = nn.mQ                            # estimated noise covariance
```

---

## Using NNModel with filters

`NNModel` can be passed directly to any pairwise filter:

```python
from prg.classes.param_nonlinear import ParamNonLinear
from prg.classes.nonlinear_epkf  import NonLinear_EPKF

p = nn.get_params()
dim_x, dim_y = p.pop("dim_x"), p.pop("dim_y")
param = ParamNonLinear(0, dim_x, dim_y, **p)

epkf = NonLinear_EPKF(param)
# ... run the filter
```

---

## Standalone test / visualisation

Run the built-in `__main__` block to train on a CSV and visualise the learned function and its Jacobian:

```bash
python3 -m prg.utils.nn_model --csv data/datafile/testNL.csv --epochs 300
```

This generates an 8-panel figure saved to `data/plot/nn_model_test.png`:
- 3-D surfaces of $g_x(x, y)$ and $g_y(x, y)$
- 2-D contour plots
- The four entries of the Jacobian $\partial g / \partial z$

---

## Application in the paper

Section 5 of the companion paper uses `NNModel` to estimate the **log-volatility** of the S&P 500:

- Training data: daily log-squared returns 2000–2015 (downloaded via `yfinance`)
- Test period: 2016–2023
- The learned $g_{\text{NN}}$ is fed to EPKF, UPKF, and PPF

See [`run_paper_section5.py`](Paper-Reproducibility#section-5--sp-500-stochastic-volatility) to reproduce the results.
