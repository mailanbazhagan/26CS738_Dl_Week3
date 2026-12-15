# Lab 03 – Beyond the Perceptron

**Student:** Pragadeeswaran Dhanabalan
**Roll number:** CB.SC.P2CSE26023
**Course:** 26CS738 – Deep Learning (M.Tech. CSE)

## Summary of implementation
`Lab_03.ipynb` implements the classical Perceptron (decision rule sign(w·x + b), mistake-driven update w ← w + η·y·x, b ← b + η·y) with:
- **Scikit-learn** `Perceptron` configured to mirror the classical rule (no regularisation, eta0 = 1, no shuffling);
- **TensorFlow/Keras**: a `Dense(1)` layer updated by a custom training loop using `assign_add` (no sigmoid, loss, optimizer or GradientTape);
- **PyTorch**: an `nn.Linear(2, 1)` updated in place under `torch.no_grad()` (no autograd, loss or optimizer);
- a **NumPy** reference used for cross-checking and for the experiments.

All frameworks use the same dataset, train/test split, standardisation (fit on the training set), labels in {-1, +1} and metrics.

## Experiments
- **Decision boundary (Task 2):** initial weights, learning rate, epochs, sample order and feature scaling.
- **XOR (Task 3):** the Perceptron makes 4 mistakes every epoch; the best of 200,000 random lines gets 3/4; adding x1·x2 makes it solvable.
- **Robustness and convergence (Task 4):** margin vs the Novikoff bound, label noise, class imbalance.
- **Advanced:** one-vs-rest multiclass Perceptron (Task 5) and a cross-framework reproducibility comparison (Task 6).

## Key observations
1. On separable data the Perceptron converged in 2 epochs with 100% accuracy; with zero initial weights the learning rate does not change the boundary.
2. Different initialisations and sample orders give different valid separating lines (it does not maximise the margin).
3. Unscaled features (large values and offsets) did not converge in 2000 epochs; standardised features converged in 2.
4. XOR cannot be solved by one linear boundary.
5. The mistake bound (R/γ)² held but was loose; label noise prevents convergence; with heavy imbalance accuracy hides near-zero minority recall.
6. Framework results agree under controlled settings; random initialisation and shuffling make them differ.

## AI assistance disclosure
I used an AI assistant (Claude) to help draft the notebook structure, code and this README. I ran the notebook, checked that the Keras and PyTorch loops use the classical Perceptron update rule, and reviewed the interpretations so I can explain the mathematics, code and results during evaluation.
