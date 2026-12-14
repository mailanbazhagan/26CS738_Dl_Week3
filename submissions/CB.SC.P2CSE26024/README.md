## Week 3 Laboratory Submission

**Student Name:** Priyadharsinee N S  
**University Roll Number:** CB.SC.P2CSE26024  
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

I used a synthetic dataset with 200 points and two features to compare Perceptrons in scikit-learn, TensorFlow/Keras, and PyTorch. I used the same 160 training points and 40 test points for all three frameworks. I also tested XOR and explored how the models behave when the classes overlap, the features have different scales, or one class has far fewer points.

### Framework Comparison

I used zero starting weights and bias, a learning rate of 1, the same sample order, and a maximum of 40 passes for the baseline. The TensorFlow/Keras and PyTorch versions use a custom loop that applies the classical Perceptron update when the signed margin is zero or negative. These loops stop early after a full pass with no updates. The scikit-learn model uses all 40 passes in this setup. I compared predictions and test scores as well as the learned weights, because different boundaries can still classify the same test points correctly.

### XOR Investigation

The two positive XOR points, (0, 1) and (1, 0), are on opposite corners. The two negative points, (0, 0) and (1, 1), are on the other corners.

With this notebook’s prediction rule, a positive class needs a score greater than zero. Classifying the positive points correctly requires `w1 + b > 0` and `w2 + b > 0`. Adding these gives `w1 + w2 + 2b > 0`. Classifying the negative points correctly requires `b ≤ 0` and `w1 + w2 + b ≤ 0`. Adding those gives `w1 + w2 + 2b ≤ 0`. Both conditions cannot hold, so changing the learning rate or training for more passes cannot make a single line solve XOR.

I also tested an extra feature, `x1 * x2`. With that feature, a linear model can separate the four XOR points in the new feature space.

### Experimental Observations

- **Decision boundaries.** The original dataset has a clear gap between the two classes. Different lines through that gap can give the same predictions on the test points.
- **Learning rate and epochs.** Changing the learning rate changes the size of each update. With zero starting weights, it can scale the final weights without moving the boundary if the update sequence stays the same. More passes give the model more chances to correct mistakes.
- **Feature scaling.** I compared raw and standardised features. Standardising changes how much each feature contributes to an update. I calculated the scaling values from the training set and applied them to the test set.
- **Noise and class imbalance.** Overlap makes it harder to find a single separating line. For the imbalanced data, I compared accuracy with the majority-class baseline and checked recall and F1 for the smaller class.
- **Convergence.** A full pass with zero updates is how I identify convergence in the custom loops. With overlapping classes, updates can continue until the pass limit.

I also included the advanced three-class One-vs-Rest experiment and a reproducibility check that repeats the baseline and compares predictions across frameworks.

### Responsible Use of AI Coding Assistants

I used ChatGPT to debug codes.
### Declaration

I confirm that this is my individual submission, that I have reviewed and executed the notebook, and that I can explain the mathematical reasoning, implementation, experimental setup, and results during evaluation.