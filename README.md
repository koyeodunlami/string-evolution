# String Evolution

Exploring the gap between Genetic Algorithms and gradient descent on a string-guessing problem, built from scratch in Python.

## Overview
- **Genetic Algorithm (`notebooks/`):** Starts with selection, crossover, and mutation using exponential fitness scaling. Works for short strings (`"ca"`, `"cat"`), but hits combinatorial scaling limits on longer targets. A 13-character string (`"koye odunlami"`) has $27^{13} \approx 4.05 \times 10^{18}$ possibilities.
- **Gradient Descent (`notebooks/`):** Models character positions as a probability matrix $P$ and updates directly toward a one-hot target matrix $Y$ via $P_{\text{new}} = P - \eta(P - Y)$, converging in **3–4 iterations** even on a 176-character string.

## Files
- [`Full-Writeup.pdf`](Full-Writeup.pdf) — Full experimental log, plots, Binomial/Poisson bounds, and gradient descent derivation.
- `notebooks/` — Python/Jupyter implementations for both approaches.
- `writeup/` — LaTeX source (`main.tex`) and exported figures.
