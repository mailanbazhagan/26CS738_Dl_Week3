
## Week 3 Laboratory Submission

**Student Name:**  Karthika S
**University Roll Number:**  CB.SC.P2CSE26011
**Laboratory:** Lab 03 – Beyond the Perceptron: Learning, Decision Boundaries and Framework Comparison

### Submission Checklist

- [x] My notebook is located in `submissions/<YOUR_ROLL_NUMBER>/`.
- [x] The notebook is named `Lab_03.ipynb`.
- [x] I have included my student-level `README.md`.
- [x] The Scikit-learn implementation is included.
- [x] The TensorFlow/Keras implementation follows the classical Perceptron update rule.
- [x] The PyTorch implementation follows the classical Perceptron update rule.
- [x] I have included decision-boundary visualisations.
- [x] I have completed and interpreted the XOR experiment.
- [x] I have included the required robustness and convergence experiments.
- [x] All relevant notebook cells have been executed successfully.
- [x] My pull request contains only my own submission files.

### Summary of Work

This lab implemented the classical Perceptron in scikit-learn, TensorFlow/Keras and PyTorch, using the same mistake-driven update rule on synthetic data with a seed of 42.

Experiments completed

Trained and compared all three implementations on a linearly separable, two-feature dataset.
Plotted decision boundaries while varying initial weights, learning rate, epoch limit, sample order and feature scaling.
Tested XOR, then added the feature x1·x2.
Tested robustness with a clear gap, a small margin, overlapping classes, unequal feature scales and class imbalance.
Extended the model to three classes using One-vs-Rest with winner-takes-all.
Checked reproducibility across reruns and frameworks.

Main findings

With matched settings, all three frameworks gave the same weights and predictions, with 100% test accuracy on the separable baseline.
Changing initial weights or sample order produced different boundaries that still classified the test set correctly.
XOR stayed at 50% accuracy for every learning rate and epoch limit tried, because no single line can separate it. Adding x1·x2 made it separable.
Overlapping data did not converge, even with 200 epochs.
Standardisation cut the passes from 5 to 2 on the unequal-scale data, but lowered accuracy on the noisy data from 0.80 to 0.725.
On imbalanced data, accuracy of about 0.8 was below the 0.9 majority-class baseline, with poor minority-class precision and F1.
The multiclass models reached 0.90 accuracy.

Limitations: the data is synthetic, the test sets are small and only one data seed was used, so these results may not generalise.

### Framework Comparison

**Results**
- With matched settings, all three frameworks gave the same weights and bias on the binary experiments shown.
- On the multiclass task, all three gave the same confusion matrix and 0.90 accuracy.

**Model used**
- Scikit-learn: `Perceptron`
- TensorFlow/Keras: `Dense` layer
- PyTorch: `torch.nn.Linear`

**Initialisation**
- Binary experiments started from zero weights and bias, except the non-zero start test.
- Keras and PyTorch use random initial weights by default, so these were replaced.

**Sample order**
- All three used the same order.
- Shuffling was turned off in scikit-learn using `shuffle=False`.

**Parameter updates**
- Scikit-learn: built-in update, with `eta0` as the learning rate.
- TensorFlow/Keras: manual update using `assign_add`.
- PyTorch: manual in-place update under `torch.no_grad()`.

**Stopping criteria**
- Keras and PyTorch stopped after a pass with zero updates.
- Scikit-learn was run one pass at a time, then checked for no weight change and no errors.
- All binary experiments also had an epoch limit (50 by default).

**Key observation**
- On XOR, scikit-learn's weights returned to zero after each pass, so checking only for weight changes wrongly showed convergence.

**Why results may differ elsewhere**
- Different defaults for initialisation, shuffling, precision and stopping can lead to different weights, even if predictions agree.

### Experimental Observations
**Decision boundaries**
- All three frameworks produced the same boundary under matched settings.
- A non-zero start or a shuffled order gave a different line that still classified the test set correctly.
- XOR could not be separated by a single line, with accuracy stuck at 50%.

**Learning rate and number of epochs**
- With zero initialisation, changing the learning rate scaled the weights but did not change the metrics.
- On separable data, one pass already classified the test set correctly, but a second pass was needed to confirm convergence.
- More epochs did not solve XOR. On noisy and imbalanced data, going from 50 to 200 epochs did not remove the training errors.

**Feature scaling**
- On unequal-scale data, standardisation reduced the passes from 5 to 2, with 100% test accuracy either way.
- On small-margin data, it raised test accuracy from 0.975 to 1.00.
- On noisy data, it lowered accuracy from 0.80 to 0.725, so it did not fix class overlap.

**Noise and class imbalance**
- Increasing noise generally reduced performance and left more mistakes in the final pass.
- In the noisy, imbalanced case, accuracy was 0.825, below the 0.90 majority-class baseline.
- Precision (0.286), recall (0.50) and F1 (0.364) showed the weak detection of the minority class. The test set had only 4 minority samples.

**Convergence behaviour**
- The clear-gap, small-margin and unequal-scale cases converged.
- The noisy, imbalanced and XOR cases reached the epoch limit.

**Advanced tasks completed**
- XOR extension: adding the feature x1·x2 made XOR linearly separable.
- Task 5: multiclass One-vs-Rest in all three frameworks, with 0.90 accuracy.
- Task 6: reproducibility check and framework comparison, with identical results on rerun.

### XOR Investigation

**Result**
- The single-layer Perceptron fails on XOR.

**Observations**
- All three frameworks reached only 50% accuracy.
- With the default settings, all four points were predicted as class 0.
- Learning rates of 0.01, 0.1 and 1.0, with 10 or 100 epochs, gave the same accuracy.
- With zero initialisation, the weights and bias returned to zero after each pass, so training kept repeating.

**Mathematical reasoning**
- The model predicts 1 when w1·x1 + w2·x2 + b > 0, and 0 otherwise.
- (0,0) → 0 requires b ≤ 0.
- (0,1) → 1 requires w2 + b > 0.
- (1,0) → 1 requires w1 + b > 0.
- (1,1) → 0 requires w1 + w2 + b ≤ 0.
- Adding the two class 1 conditions gives w1 + w2 + 2b > 0.
- Adding the two class 0 conditions gives w1 + w2 + 2b ≤ 0.
- Both cannot be true, so no single straight line can classify all four points.
- More training cannot fix this.

**Extension**
- Adding the feature x1·x2 made the data linearly separable.
- All three frameworks then reached 100% accuracy and converged in 12 passes.
- A multilayer network can learn such features using hidden units with non-linear activations.

### Responsible Use of AI Coding Assistants
 It simplified the concepts and helps to understand the why some operations cannot be implemented in single perceptron and the difference of building perceptron in different frameworks.


### Declaration

I confirm that this is my individual submission, that I have reviewed and executed the notebook, and that I can explain the mathematical reasoning, implementation, experimental setup, and results during evaluation.
