# Installation

## Requirements

- Python **≥ 3.10**
- Core dependencies: `numpy`, `scipy`, `matplotlib`, `pandas`, `sympy`, `rich`, `chardet`

---

## From PyPI (recommended)

### Standard installation

```bash
pip install awesomepkf
```

Installs all core filters (PKF, EPKF, UPKF, PPF, UKF, PF) and simulation tools.

### With neural-network dynamics estimation

```bash
pip install awesomepkf[nn]
```

Adds **PyTorch** (`torch ≥ 2.0`), required to use the [`NNModel`](NNModel) class.

### Full installation (all optional dependencies)

```bash
pip install awesomepkf[all]
```

Adds PyTorch + pytest (for running the test suite).

---

## From source

```bash
git clone https://github.com/SDerrode/awesomepkf.git
cd awesomepkf
pip install -e .
```

### Development install

```bash
pip install -e ".[dev]"
```

Adds `pytest` and `pytest-cov` for running tests.

---

## Verify the installation

```python
import prg
from prg.classes.Linear_PKF import Linear_PKF
from prg.models.linear.model_x1_y1_AQ_pairwise import Model_x1_y1_AQ_pairwise

model = Model_x1_y1_AQ_pairwise()
print("Installation OK —", model)
```

Or via the CLI:

```bash
awesomepkf-simulate --list-models
```

---

## CLI entry points

After installation, the following commands are available system-wide:

| Command | Description |
|---------|-------------|
| `awesomepkf-simulate` | Data simulator |
| `awesomepkf-pkf` | Pairwise Kalman Filter |
| `awesomepkf-epkf` | Extended Pairwise Kalman Filter |
| `awesomepkf-upkf` | Unscented Pairwise Kalman Filter |
| `awesomepkf-ppf` | Pairwise Particle Filter |
| `awesomepkf-ukf` | Unscented Kalman Filter (standard) |
| `awesomepkf-pf` | Particle Filter (standard) |
