# Filters & CLI

Each filter is available both as a **Python class** and as a **CLI command** installed with the package.

---

## Common arguments

All filter programs share these arguments:

| Argument | Description |
|----------|-------------|
| `--nonLinearModelName NAME` | Name of the nonlinear model to use |
| `--linearModelName NAME` | Name of the linear model to use |
| `--dataFileName FILE` | CSV file with pre-recorded data (skips simulation) |
| `--N INT` | Number of time steps to simulate |
| `--sKey INT` | Random seed for reproducibility |
| `--verbose INT` | Verbosity level (0 = silent, 1 = normal, 2 = debug) |
| `--plot` | Display result plots |
| `--saveHistory` | Save the filter history to a `.pkl` file |

---

## Simulator

Generate synthetic data from any model.

```bash
awesomepkf-simulate --N 1000 \
    --nonLinearModelName "model_x1_y1_pairwise" \
    --dataFileName "data.csv" \
    --sKey 42
```

```bash
# List all available models
awesomepkf-simulate --list-models
```

---

## PKF — Pairwise Kalman Filter

Exact optimal filter for **linear Gaussian** pairwise models.

```bash
awesomepkf-pkf \
    --linearModelName "model_x1_y1_AQ_pairwise" \
    --dataFileName "data.csv" \
    --verbose 1 --plot
```

**Python class:** `prg.classes.Linear_PKF.Linear_PKF`

---

## EPKF — Extended Pairwise Kalman Filter

First-order Taylor linearisation of the joint pairwise transition $g$.  
Also serves as a standard **EKF** when used with `augmented` or `classic` models.

```bash
awesomepkf-epkf \
    --nonLinearModelName "model_x1_y1_pairwise" \
    --dataFileName "data.csv" \
    --verbose 1 --plot
```

**Python class:** `prg.classes.NonLinear_EPKF.NonLinear_EPKF`

---

## UPKF — Unscented Pairwise Kalman Filter

Sigma-point propagation adapted to the pairwise structure.

```bash
awesomepkf-upkf \
    --nonLinearModelName "model_x1_y1_pairwise" \
    --dataFileName "data.csv" \
    --sigmaSet "wan2000" \
    --verbose 1 --plot
```

### Sigma-point sets

Selected via `--sigmaSet`:

| Key | Reference |
|-----|-----------|
| `wan2000` *(default)* | Wan & van der Merwe (2000) |
| `cpkf` | Central-difference PKF |
| `lerner2002` | Lerner (2002) |
| `ito2000` | Ito & Xiong (2000), quadrature order 3 |

**Python class:** `prg.classes.NonLinear_UPKF.NonLinear_UPKF`

---

## PPF — Pairwise Particle Filter

Sequential Monte Carlo for pairwise models.  
⚠️ Only supports `pairwise` models (not `augmented` or `classic`).

```bash
awesomepkf-ppf \
    --nonLinearModelName "model_x1_y1_pairwise" \
    --dataFileName "data.csv" \
    --n_particles 500 \
    --verbose 1 --plot
```

### Parameters

| Argument | Default | Description |
|----------|---------|-------------|
| `--n_particles` | 300 | Number of particles |
| `resample_threshold` | 0.5 | Relative ESS threshold triggering resampling |
| `resample_method` | `stratified` | One of `multinomial`, `systematic`, `stratified`, `residual` |

> `resample_threshold` and `resample_method` are set directly in the source code.

**Python class:** `prg.classes.NonLinear_PPF.NonLinear_PPF`

---

## UKF — Unscented Kalman Filter (standard)

Standard UKF for comparison. Only supports `augmented` and `classic` models.

```bash
awesomepkf-ukf \
    --nonLinearModelName "model_x1_y1_augmented" \
    --dataFileName "data.csv"
```

---

## PF — Particle Filter (standard)

Standard PF for comparison. Only supports `augmented` and `classic` models.

```bash
awesomepkf-pf \
    --nonLinearModelName "model_x1_y1_augmented" \
    --dataFileName "data.csv" \
    --n_particles 500
```

---

## Full example (simulate + filter)

```bash
# 1. Simulate 1000 steps
awesomepkf-simulate \
    --N 1000 \
    --nonLinearModelName "model_x2_y1_pairwise" \
    --dataFileName "testNL.csv" \
    --sKey 303

# 2. Filter with EPKF
awesomepkf-epkf \
    --nonLinearModelName "model_x2_y1_pairwise" \
    --dataFileName "testNL.csv" \
    --verbose 1 --saveHistory --plot

# 3. Filter with UPKF
awesomepkf-upkf \
    --nonLinearModelName "model_x2_y1_pairwise" \
    --dataFileName "testNL.csv" \
    --sigmaSet "wan2000" \
    --verbose 1 --saveHistory --plot

# 4. Filter with PPF
awesomepkf-ppf \
    --nonLinearModelName "model_x2_y1_pairwise" \
    --dataFileName "testNL.csv" \
    --n_particles 300 \
    --verbose 1 --saveHistory --plot
```
