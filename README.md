# Linear Algebra Fall 2026 - Semester Project

**Linear Regression & the Rayleigh Quotient**

## Contents

| File | Description |
|------|-------------|
| `part_A.ipynb` | Part A: linear regression from scratch on Auto MPG (normal equations, Modified Gram-Schmidt QR, gradient descent, comparison with scikit-learn, diagnostics) |
| `part_B.ipynb` | Part B: Rayleigh quotient on Wine (properties, power iteration and RQI, PCA, Fisher LDA, spectral graph partitioning) |
| `report.tex` | LaTeX source for the written report |
| `report.pdf` | Compiled 10-page written report |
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

- Part A first tries `seaborn.load_dataset("mpg")`, which needs an internet connection. The fallback code reads `mpg.csv` from this folder, but **the CSV is not included in this ZIP**. For offline execution, download the CSV from [the seaborn-data repository](https://github.com/mwaskom/seaborn-data/blob/master/mpg.csv) and place it beside `part_A.ipynb`.
- Part B loads the Wine dataset with `sklearn.datasets.load_wine()` (no download needed).
- All randomness uses `random_state=42` / `np.random.seed(42)`, so the results are reproducible.
- Our own implementations use only basic NumPy operations (`@`, transposes, norms, `np.linalg.solve`, `np.linalg.cholesky`). `np.linalg.svd`, `np.linalg.eigh`/`eigvalsh`, `np.linalg.lstsq` and scikit-learn are used only to verify the results.


## Submission notes

- The report cover lists all **4 confirmed group members**.
- The report is provided as both `report.tex` and the compiled `report.pdf`. To rebuild it, run `pdflatex report.tex` twice in a LaTeX installation.
