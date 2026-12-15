# Lab 03 – Beyond the Perceptron

**Name:** Kada Lekhya Manaswi
**Roll No:** CB.SC.P2CSE26009

## Implementation
- Synthetic 2-D linearly separable dataset (NumPy, seed 42), labels {−1, +1}, 70/30 stratified split.
- Perceptron in three frameworks:
  - Scikit-learn `Perceptron`
  - TensorFlow/Keras: `Dense(1)` layer with a custom loop using the classical rule w ← w + ηyx, b ← b + ηy
  - PyTorch: `nn.Linear(2, 1)` with the same custom loop (no sigmoid, loss or optimiser)
- Reported accuracy, precision, recall, F1, weights, bias, epochs and stopping condition.

## Experiments
- **Decision boundaries:** effect of initial weights, learning rate, epoch limit, sample order and feature scaling.
- **XOR:** all three frameworks fail (accuracy ≤ 0.75); mathematical proof; φ(x1, x2) = [x1, x2, x1·x2] makes it separable.
- **Robustness:** clear, large/small margin, noisy, different feature scales (x2 × 100) and imbalanced datasets.
- Tasks 5–6 (advanced) were not attempted.

## Key Observations
- All three frameworks reached 100% test accuracy on separable data; TF and PyTorch learned identical weights, scikit-learn differed (shuffling, different stopping rule).
- With zero initial weights, the learning rate only rescales w and b — same boundary.
- Smaller margin → more epochs; noisy data and XOR never converge.
- Unscaled features (x2 × 100) prevented convergence in 200 epochs; standardising fixed it.
- Imbalanced data: 0.9 accuracy but recall 0.33 — accuracy alone is misleading.

## AI Assistance
I used Claude (AI assistant) to help write the code step by step. I ran every cell myself,
checked that the TF/PyTorch loops follow the classical Perceptron rule (and give identical
weights), and traced the XOR updates by hand.