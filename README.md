# Optimizing Threshold for Uncertainty Estimation in Deep Machine Learning

Master's thesis (Grenoble INP – Ensimag), done at LIG under Philippe Lalanda and Vladimir Balditsyn.

Most uncertainty quantification methods give a confidence score, and people usually just threshold it at a fixed quantile (like 0.99) to decide if a prediction is "trustworthy" or not. This project looks at whether that threshold can be optimized instead — using value iteration (plus policy iteration and a bandit for comparison) — to better balance keeping correct predictions, catching wrong ones, and not rejecting too much. Tested on HAR data (RealWorld/HHAR) with 8 UQ methods, both as a one-time calibration and as an online setting where the threshold adapts as new data comes in.

📊 [Slides](https://canva.link/ef5yl2w7gbgvbm2)

## Files

- `Elizaveta_Korotkova_report.pdf` — the full report
- `experiments.ipynb` — all the code, runs top to bottom, sections match the report (5.1–5.5 static, 6.1–6.4 dynamic)
- `latex.zip` — LaTeX source
