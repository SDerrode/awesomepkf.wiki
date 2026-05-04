# Tutorials

Five interactive Jupyter notebooks are available in the [`ipynb/`](https://github.com/SDerrode/awesomepkf/tree/main/ipynb) directory of the repository.

They can be run locally after cloning:

```bash
git clone https://github.com/SDerrode/awesomepkf.git
cd awesomepkf
pip install -e ".[dev]"
jupyter notebook ipynb/
```

---

## Tutorial 01 — Getting started

**File:** `tutorial_01_getting_started.ipynb`

Introduction to the PKF framework:
- Linear models: structure and parameters
- Running the PKF step by step
- Visualising state estimates and error bands
- Error metrics: MSE, NEES, NIS
- Comparing PKF, EPKF, and UPKF on a linear model

---

## Tutorial 02 — Nonlinear models

**File:** `tutorial_02_nonlinear_models.ipynb`

Nonlinear filtering in the pairwise framework:
- Classic vs. pairwise model structure
- Running EPKF, UPKF, PPF, and PF
- Sigma-point set selection
- Impact of particle count
- Filter comparison (MSE, NEES, NIS)

---

## Tutorial 03 — Sigma-point sets

**File:** `tutorial_03_sigma_points.ipynb`

Comparative study of the four sigma-point sets for the UPKF:

| Key | Reference |
|-----|-----------|
| `wan2000` | Wan & van der Merwe (2000) |
| `cpkf` | Central-difference PKF |
| `lerner2002` | Lerner (2002) |
| `ito2000` | Ito & Xiong (2000) |

Impact of the sigma-point choice on estimation accuracy and consistency.

---

## Tutorial 04 — Particle filters

**File:** `tutorial_04_particle_filters.ipynb`

Deep dive into particle filtering:
- PPF vs. standard PF
- Effect of the number of particles on MSE and computation time
- Resampling strategies: `multinomial`, `systematic`, `stratified`, `residual`
- Comparison with EPKF and UPKF

---

## Tutorial 05 — Adding a new nonlinear pairwise model

**File:** `tutorial_05_new_model_lotkavolterra.ipynb`

Step-by-step guide to implementing a custom pairwise model, using the **Lotka-Volterra prey-predator system** as an example:

1. Subclass `BaseModelNonLinear`
2. Define `_g(x, y, nx, ny, dt)` — the joint pairwise transition
3. Define `_jacobiens_g(x, y, nx, ny, dt)` — its Jacobian
4. Register the model in the factory
5. Simulate data and filter with EPKF, UPKF, PPF
6. Build the augmented version

This tutorial is the recommended starting point for adding your own dynamics.
