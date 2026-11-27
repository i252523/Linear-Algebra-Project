# Linear Algebra Fall 2026 - Semester Project

**Linear Regression & the Rayleigh Quotient**

## Contents

| File | Description |
|------|-------------|
| `part_A.ipynb` | Part A: linear regression from scratch on Auto MPG (normal equations, Modified Gram-Schmidt QR, gradient descent, comparison with scikit-learn, diagnostics) |
| `part_B.ipynb` | Part B: Rayleigh quotient on Wine (properties, power iteration and RQI, PCA, Fisher LDA, spectral graph partitioning) |
| `report.tex` / `report.pdf` | Written report (LaTeX source and compiled PDF) |
| `figures/` | Figures used in the report (taken from the notebook outputs) |
| `requirements.txt` | Python dependencies |

## Requirements

- Python 3.10 or newer
- Packages listed in `requirements.txt`

## How to run

1. Install the dependencies:

   ```bash
   pip install -r requirements.txt
   ```

2. Start Jupyter in this folder:

   ```bash
   jupyter notebook
   ```

3. Open `part_A.ipynb` and `part_B.ipynb` and run each one from top to bottom (**Kernel → Restart & Run All**).

   Or run them from the command line:

   ```bash
   jupyter nbconvert --to notebook --execute --inplace part_A.ipynb
   jupyter nbconvert --to notebook --execute --inplace part_B.ipynb
   ```

## Notes

- Part A loads the dataset with `seaborn.load_dataset("mpg")`, which needs an internet connection the first time. If you are offline, put `mpg.csv` (from https://github.com/mwaskom/seaborn-data/blob/master/mpg.csv) in this folder and the notebook will read it instead.
- Part B loads the Wine dataset with `sklearn.datasets.load_wine()` (no download needed).
- All randomness uses `random_state=42` / `np.random.seed(42)`, so the results are reproducible.
- Our own implementations use only basic NumPy operations (`@`, transposes, norms, `np.linalg.solve`, `np.linalg.cholesky`). `np.linalg.svd`, `np.linalg.eigh`/`eigvalsh`, `np.linalg.lstsq` and scikit-learn are used only to verify the results.
