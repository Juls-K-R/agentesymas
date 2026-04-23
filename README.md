# Agentes y Más — Tópicos Selectos (Spring 2026)

Exploratory repository for the *Tópicos Selectos* doctoral course at ITESO.
This checkpoint validates the ML environment before building more complex agent-based experiments.

## Contents

| File | Description |
|------|-------------|
| `test_pycaret.ipynb` | Environment validation notebook — loads data, trains models, and runs predictions with PyCaret |
| `requirements.txt` | Python dependencies |

## Setup

```bash
# 1. Create and activate a virtual environment
python -m venv .venv
.venv\Scripts\activate        # Windows
# source .venv/bin/activate   # macOS / Linux

# 2. Install dependencies
pip install -r requirements.txt
```

> Requires **Python 3.11+**

## Running the Notebook

```bash
jupyter notebook test_pycaret.ipynb
```

Run all cells top-to-bottom. A final `✅ PyCaret is fully operational!` message confirms the environment is healthy.

## Dependencies

- [PyCaret](https://pycaret.org/) ≥ 3.3 (full install — includes XGBoost, LightGBM, CatBoost)
- NumPy ≥ 1.24, Pandas ≥ 2.0, scikit-learn ≥ 1.2
- [ExplainerDashboard](https://explainerdashboard.readthedocs.io/) ≥ 0.4
