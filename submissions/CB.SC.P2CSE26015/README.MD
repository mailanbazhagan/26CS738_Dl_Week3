# Lab 03: Beyond the Perceptron — Learning, Decision Boundaries, and Framework Comparison

## Student Details
* **Name:** M Geshta Berling
* **Roll Number:** CB.SC.P2CSE26015
* **Program:** M.Tech. Computer Science and Engineering
* **Institution:** Amrita School of Computing, Amrita Vishwa Vidyapeetham, Coimbatore (Ettimadai)
* **Course:** 26CS738 — Deep Learning

---

## Overview
This submission implements and analyses the classical Rosenblatt Perceptron across **Scikit-learn**, **TensorFlow/Keras**, and **PyTorch**. Rather than relying on smooth surrogate losses (such as binary cross-entropy with sigmoid activations), the TensorFlow and PyTorch models implement the exact mistake-driven Perceptron update rule ($\mathbf{w} \leftarrow \mathbf{w} + \eta y_i \mathbf{x}_i$, $b \leftarrow b + \eta y_i$ whenever $y_i(\mathbf{w}^\top \mathbf{x}_i + b) \le 0$).

---

## Repository Structure
```text
submissions/CB.SC.P2CSE26015/
├── Lab_03.ipynb    # Complete implementation, executed outputs, visualizations, and analytical discussion
└── README.md       # Documentation of methodology, findings, and AI usage disclosure
```

---

## Summary of Experiments & Key Findings

1. **Task 1 — Cross-Framework Classical Perceptron:**
   * Evaluated on a stratified 75/25 split of a 2D linearly separable Gaussian dataset ($N = 200$, $y \in \{-1, +1\}$).
   * All three frameworks converged in 2 epochs with zero training errors and achieved **100% test accuracy, precision, recall, and F1-score**.

2. **Task 2 — Decision Boundaries & Sensitivity:**
   * Visualized decision hyperplanes across frameworks and examined sensitivity to initialization, learning rate $\eta$, epoch limits, sample order, and feature scaling.
   * Confirmed empirically and algebraically that positive scalar rescaling of $(\mathbf{w}, b)$ preserves the exact decision boundary ($w_1/w_2$ invariant under $\eta$ scaling from zero initialization).

3. **Task 3 — The XOR Challenge & Feature Lifting:**
   * Demonstrated that no single linear hyperplane can solve the 2D XOR truth table (capped at 50% accuracy regardless of learning rate or epoch count), supported by an algebraic proof of linear inseparability.
   * **Advanced Extension:** Lifting the 2D inputs into $\mathbb{R}^3$ via $\phi(x_1, x_2) = [x_1, x_2, x_1 x_2]^\top$ enabled the classical Perceptron to converge to **100% accuracy**, illustrating how non-linear feature transformations motivate Multilayer Perceptrons (MLPs).

4. **Task 4 — Robustness and Convergence:**
   * Tested five regimes: clearly separable, small margin, noisy/overlapping, anisotropic feature scales ($1000\times$ vs. $0.1\times$), and class imbalance (92% vs. 8%).
   * Observed rapid convergence on clearly separable data, slower convergence on small margins, non-convergence/oscillation on noisy data, substantial improvement after `StandardScaler` normalization, and why F1-score/Recall are essential under class imbalance.

5. **Task 5 & Task 6 — Multiclass Perceptron & Reproducibility Audit (Advanced Extensions):**
   * Implemented 3-class classification using Scikit-learn's One-vs-Rest strategy alongside custom Winner-Takes-All (WTA) update rules in TensorFlow and PyTorch.
   * Documented cross-framework equivalence under `float32` arithmetic and explained sources of minor parameter differences (`float64` vs. `float32`, boundary tie-breaking, and OvR vs. WTA updates).

---

## How to Run
1. Ensure Python 3.9+ is installed with `numpy`, `pandas`, `matplotlib`, `seaborn`, `scikit-learn`, `tensorflow`, and `torch`.
2. Open `Lab_03.ipynb` in Jupyter Notebook, JupyterLab, or VS Code and run all cells sequentially (`Kernel -> Restart & Run All`).

---

## Disclosure of AI Assistance
In accordance with the course policy on the responsible use of AI coding assistants:
* **Scope of Assistance:** An AI coding assistant (Google Gemini) was used to structure the notebook boilerplate, format Matplotlib visualization code, and organize Markdown documentation.
* **Verification & Authorship:** All mathematical derivations, classical Perceptron update conditions ($y_i z_i \le 0$), experimental configurations, and analytical answers were independently reviewed, executed, and validated by the author (**M Geshta Berling, CB.SC.P2CSE26015**).
