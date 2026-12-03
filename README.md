# Linear Algebra Fall 2026 Project: Cricket Analytics

**Roll numbers:** 25I-0711, 25I-0832
**VARIANT = 7** (Women's T20Is, 2023 to Jan 2025)
**SEED = 543**

(S = 250711 + 250832 = 501543; VARIANT = S mod 8 = 7; SEED = S mod 1000 = 543.)

## Contents
- `part_A.ipynb`: Part A (tasks A1 to A6), all outputs visible.
- `part_B.ipynb`: Part B (tasks B1 to B6), all outputs visible.
- `report.pdf`: written report (LaTeX).
- `requirements.txt`: Python packages.

## How to run
1. Python 3.10 or newer. Install the packages: `pip install -r requirements.txt`.
2. Put the course data pack next to the notebooks so that the files are at
   `data/variant_7/innings.csv` and `data/variant_7/batters.csv`. The data pack is not included in this zip.
3. Start Jupyter (`jupyter notebook`) and run each notebook from top to bottom (Kernel > Restart & Run All).
   Both take under a minute. Figures are saved to a `figs/` folder that the notebooks create.

Notes
- Part A runs on its own. Part B runs on its own too; the eigenvalue solvers of task B2 are defined near the top of `part_B.ipynb` and reused by B1, B3, B4 and B5.
- `VARIANT` and `SEED` are computed from the two roll numbers at the top of each notebook, and `np.random.seed(SEED)` / `random_state=SEED` are used wherever randomness appears.
- Own implementations (QR, back and forward substitution, gradient descent, power iteration, RQI, deflation, Cholesky-based LDA, Fiedler vector, cosine search) avoid the banned NumPy/SciPy routines. `eigh`/`eigvalsh`, `svd` and scikit-learn are only used for verification or comparison, as allowed.
