# Available Models

All models can be listed at any time with:

```bash
awesomepkf-simulate --list-models
```

---

## Model types

Models come in three flavours, each corresponding to a different dependency structure:

| Type | Description |
|------|-------------|
| **pairwise** | Full pairwise Markov model — couples $(X_n, Y_n)$ depend on $(X_{n-1}, Y_{n-1})$ |
| **augmented** | Classical hidden Markov model with augmented state — equivalent to pairwise via state extension |
| **classic** | Standard state-space model $X_n = f(X_{n-1}) + u_n$, $Y_n = h(X_n) + v_n$ |

---

## Linear models (12 total)

Linear Gaussian pairwise Markov models for use with the **PKF**.

### Pairwise (6)

Two parametrisations are available for each dimension pair:

| Model name | $(p, q)$ | Parametrisation |
|------------|----------|-----------------|
| `model_x1_y1_AQ_pairwise` | (1, 1) | $(A, \mathcal{Q})$ |
| `model_x1_y1_Sigma_pairwise` | (1, 1) | $\Sigma$ |
| `model_x2_y2_AQ_pairwise` | (2, 2) | $(A, \mathcal{Q})$ |
| `model_x2_y2_Sigma_pairwise` | (2, 2) | $\Sigma$ |
| `model_x3_y1_AQ_pairwise` | (3, 1) | $(A, \mathcal{Q})$ |
| `model_x3_y1_Sigma_pairwise` | (3, 1) | $\Sigma$ |

### Augmented (3)

| Model name | $(p, q)$ |
|------------|----------|
| `model_x1_y1_AQ_augmented` | (1, 1) |
| `model_x2_y2_AQ_augmented` | (2, 2) |
| `model_x3_y1_AQ_augmented` | (3, 1) |

### Classic (3)

| Model name | $(p, q)$ |
|------------|----------|
| `model_x1_y1_AQ_classic` | (1, 1) |
| `model_x2_y2_AQ_classic` | (2, 2) |
| `model_x3_y1_AQ_classic` | (3, 1) |

---

## Nonlinear models (18 total)

Nonlinear models for use with **EPKF**, **UPKF**, and **PPF**.

### Pairwise (5)

| Model name | $(p, q)$ | Description |
|------------|----------|-------------|
| `model_x1_y1_pairwise` | (1, 1) | Nonlinear pairwise model with back-action |
| `model_x1_y1_pairwise_param` | (1, 1) | Parametric variant |
| `model_x1_y1_LotkaVolterra_pairwise` | (1, 1) | Lotka-Volterra prey-predator dynamics |
| `model_x2_y1_pairwise` | (2, 1) | 2D state, 1D observation |
| `model_x2_y2_pairwise` | (2, 2) | 2D state, 2D observation |

### Augmented (5)

| Model name | $(p, q)$ | Description |
|------------|----------|-------------|
| `model_x1_y1_augmented` | (1, 1) | Augmented nonlinear model |
| `model_x1_y1_LotkaVolterra_augmented` | (1, 1) | Lotka-Volterra (augmented) |
| `model_x1_y1_multiplicative_augmented` | (1, 1) | Multiplicative observation noise (augmented) |
| `model_x2_y1_augmented` | (2, 1) | |
| `model_x2_y2_augmented` | (2, 2) | |

### Classic (6)

| Model name | $(p, q)$ | Dynamics |
|------------|----------|----------|
| `model_x1_y1_Cubique_classic` | (1, 1) | Cubic transition |
| `model_x1_y1_ExpSaturant_classic` | (1, 1) | Saturating exponential |
| `model_x1_y1_Gordon_classic` | (1, 1) | Gordon-Salmond benchmark |
| `model_x1_y1_Sinus_classic` | (1, 1) | Sinusoidal transition |
| `model_x2_y1_classic` | (2, 1) | |
| `model_x2_y1_Rapport_classic` | (2, 1) | Ratio-based transition |

### Paper-specific (2)

Used in the experiments of the companion paper:

| Model name | Description |
|------------|-------------|
| `model_x1_y1_markov_naive` | Misspecified Markov model (back-action experiment) |
| `model_x1_y1_multiplicative` | Multiplicative observation noise |

---

## Compatibility matrix

| Model type | PKF | EPKF | UPKF | PPF | UKF | PF |
|------------|:---:|:----:|:----:|:---:|:---:|:--:|
| pairwise   | ✅  |  ✅  |  ✅  | ✅  | ❌  | ❌ |
| augmented  | ✅  |  ✅  |  ✅  | ❌  | ✅  | ✅ |
| classic    | ✅  |  ✅  |  ✅  | ❌  | ✅  | ✅ |

---

## Adding a new model

See [Tutorial 05](Tutorials#tutorial-05--adding-a-new-nonlinear-pairwise-model) for a step-by-step guide using the Lotka-Volterra model as an example.
