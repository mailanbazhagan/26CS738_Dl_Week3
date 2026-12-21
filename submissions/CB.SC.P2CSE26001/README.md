## Week 3 Laboratory Submission

**Student Name:** Aakaash Pavangat  
**University Roll Number:** CB.SC.P2CSE26001  
**Laboratory:** Lab 03 – Beyond the Perceptron: Learning, Decision Boundaries and Framework Comparison

### Submission Checklist

- [x] My notebook is located in `submissions/CB.SC.P2CSE26024/`.
- [x] The notebook is named `Lab_03.ipynb`.
- [x] I have included my student-level `README.md`.
- [x] The scikit-learn implementation is included.
- [x] The TensorFlow/Keras implementation follows the classical Perceptron update rule.
- [x] The PyTorch implementation follows the classical Perceptron update rule.
- [x] The notebook includes plots for the learned decision boundaries.
- [x] The notebook includes the XOR experiment and its mathematical explanation.
- [x] The notebook includes robustness and convergence experiments.
- [x] All relevant notebook cells have been executed successfully.
- [x] My pull request contains only my own submission files.

### Summary of Work

This lab compares Perceptrons built in scikit-learn, TensorFlow/Keras and PyTorch on a synthetic two-feature dataset of 200 points. All three frameworks share the same split of 160 training and 40 test points. Beyond the baseline, I ran the XOR problem and studied how the models respond to overlapping classes, features on different scales, and a class with far fewer samples.

### Framework Comparison

Every model starts from zero weights and bias, uses a learning rate of 1 and the same sample order, and is limited to 40 passes in the baseline. The TensorFlow/Keras and PyTorch versions run a custom loop that applies the classical Perceptron update whenever the signed margin is zero or negative, and they stop early after a full pass with no updates. In this setup, the scikit-learn model always runs all 40 passes. Besides the learned weights, I compared predictions and test scores, since different boundaries can still classify the same test points correctly.

### XOR Investigation

In XOR, the two positive points, (0, 1) and (1, 0), lie on opposite corners, and the two negative points, (0, 0) and (1, 1), occupy the other two.

This notebook predicts the positive class only when the score is greater than zero. Getting the positive points right requires `w1 + b > 0` and `w2 + b > 0`, which sum to `w1 + w2 + 2b > 0`. Getting the negative points right requires `b ≤ 0` and `w1 + w2 + b ≤ 0`, which sum to `w1 + w2 + 2b ≤ 0`. The two results contradict each other, so neither a different learning rate nor extra passes can let a single line solve XOR.

As an extra test, I added the feature `x1 * x2`. In that expanded feature space, a linear model can separate all four XOR points.

### Experimental Observations

- **Decision boundaries.** The original data has a clear gap between the classes, so several different lines through it can produce identical test predictions.
- **Learning rate and epochs.** The learning rate sets the size of each update. Starting from zero weights, it can rescale the final weights without moving the boundary, provided the sequence of updates is unchanged. Additional passes give the model more opportunities to fix mistakes.
- **Feature scaling.** I compared raw and standardised features; standardising changes how much each feature contributes to an update. The scaling values were computed on the training set and then applied to the test set.
- **Noise and class imbalance.** Overlapping classes make a single separating line harder to find. On the imbalanced data, I compared accuracy against the majority-class baseline and also looked at recall and F1 for the smaller class.
- **Convergence.** In the custom loops, a full pass with zero updates marks convergence. When classes overlap, updates may continue until the pass limit is reached.

The notebook also covers the advanced three-class One-vs-Rest experiment, plus a reproducibility check that reruns the baseline and compares predictions across the frameworks.

### Responsible Use of AI Coding Assistants

I used Claude to help debug my code.

### Declaration

I confirm that this is my individual submission, that I have reviewed and executed the notebook, and that I can explain the mathematical reasoning, implementation, experimental setup, and results during evaluation.
