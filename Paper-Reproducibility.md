# Paper Reproducibility

All figures and tables of the paper
*"Non-linear extensions to the Gaussian Pairwise Kalman Filter"*
can be reproduced by running the scripts below from the repository root.

All figures are saved in `papier_NonLinearPKF/figures/`.

---

## Section 4 — Simulation experiments

### Main experiment

```bash
python3 -m prg.run_paper_section4
```

Compares EPKF, UPKF, PPF against EKF-aug and UKF-aug on a synthetic nonlinear system with bidirectional state-observation feedback.

**Generates:**
- `epkf_observations_x1_y1_Retroactions.png` — simulated observations
- `epkf_x1_y1_Retroactions.png` — EPKF estimates
- `upkf_x1_y1_Retroactions.png` — UPKF estimates
- `ppf_x1_y1_Retroactions.png` — PPF estimates
- **Table 1** — MSE / MAE / NEES / NIS for EPKF, UPKF, PPF
- **Table 2** — MSE / MAE for EKF-aug, UKF-aug

### Back-action coupling

```bash
python3 -m prg.run_paper_section4_backaction
```

Studies the effect of the back-action coupling coefficient $b$ on filter performance.

**Generates:** `backaction_mse_nees_vs_b.png`

### Multiplicative observation noise

```bash
python3 -m prg.run_paper_section4_multip
```

Evaluates filter robustness under multiplicative observation noise as a function of the noise level $\sigma$.

**Generates:** `multip_mse_nees_vs_sigma.png`

### Sensitivity analysis

```bash
python3 -m prg.run_paper_section4_sensitivity
```

Runs all Section 4 filters over 30 independent random seeds to assess statistical robustness.

**Output:** console — mean ± std of MSE for EPKF, UPKF, PPF

---

## Section 5 — S&P 500 stochastic volatility

```bash
pip install yfinance        # required for data download
python3 -m prg.run_paper_section5
```

Estimates the **latent log-volatility** of the S&P 500 from daily log-squared returns (2016–2023). The pairwise transition dynamics are learned from training data (2000–2015) using a neural network ([NNModel](NNModel)).

**Generates:**
- `nn_gx_gy_sv.png` — learned transition functions $g_x$ and $g_y$
- `epkf_sv.png` — EPKF volatility estimate
- `upkf_sv.png` — UPKF volatility estimate
- `ppf_sv.png` — PPF volatility estimate

### Archived ENSO experiment

```bash
python3 -m prg.run_paper_section5_enso
```

Archived experiment on the Niño 3.4 / SOI ENSO index, kept for reference.

---

## Parameters used in the paper

| Parameter | Value |
|-----------|-------|
| $N$ (time steps) | 1000 |
| Random seed | 42 |
| PPF particles | 500 |
| UPKF sigma-point set | `wan2000` |
| NN hidden layers | [64, 64] |
| NN training epochs | 500 |
