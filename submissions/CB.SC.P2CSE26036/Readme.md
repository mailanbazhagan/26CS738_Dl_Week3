# Week 3 Laboratory Submission

**Student Name:** Monish Kumar T K  
**University Roll Number:** CB.SC.P2CSE26036  
**Laboratory:** Lab 03 – Beyond the Perceptron: Learning, Decision Boundaries and Framework Comparison

## Submission Checklist

- [x] Notebook placed in `submissions/CB.SC.P2CSE26036/`.
- [x] Notebook named `Lab_03.ipynb`.
- [x] Student-level `README.md` included.
- [x] Scikit-learn Perceptron implementation completed.
- [x] TensorFlow/Keras implementation uses the classical Perceptron update rule.
- [x] PyTorch implementation uses the classical Perceptron update rule.
- [x] Decision-boundary plots generated.
- [x] XOR experiment completed and analysed.
- [x] Robustness and convergence experiments performed.
- [x] Notebook cells executed and results reviewed.
- [x] Pull request prepared with only personal submission files.

## Summary of Work

This laboratory explored the classical Perceptron algorithm through three different frameworks: Scikit-learn, TensorFlow/Keras, and PyTorch. A common synthetic dataset with two input features and a fixed random seed was used to compare their behaviour.

The following experiments were performed:

1. Implemented and evaluated binary Perceptron classifiers using all three frameworks.
2. Studied decision boundaries by modifying initial weights, learning rates, epoch limits, sample ordering, and feature scaling.
3. Investigated XOR classification and tested an additional interaction feature, \(x_1x_2\).
4. Evaluated robustness using separated, small-margin, noisy, differently scaled, and imbalanced datasets.
5. Implemented multiclass classification using One-vs-Rest.
6. Examined reproducibility and compared the resulting model parameters across frameworks.

**Main findings:**

- All three frameworks achieved 100% test accuracy on the baseline linearly separable dataset with matched settings.
- Different initial weights and sample orders could produce different decision boundaries without affecting correct classification of the test observations.
- XOR classification remained at 50% accuracy because a single linear boundary cannot separate its classes.
- Adding the interaction feature \(x_1x_2\) made the XOR dataset linearly separable.
- Standardisation reduced training passes from 5 to 2 on unequal-scale data.
- On noisy data, standardisation reduced test accuracy from 0.80 to 0.725.
- The noisy and imbalanced experiment showed weaker minority-class performance despite reasonable overall accuracy.
- The multiclass implementation achieved 0.90 accuracy.

## Framework Comparison

The same classical Perceptron learning principle was implemented in all three frameworks.

| Framework | Main component |
|---|---|
| Scikit-learn | `Perceptron` |
| TensorFlow/Keras | `Dense` |
| PyTorch | `torch.nn.Linear` |

## XOR Investigation

A single-layer Perceptron was unable to classify all four observations correctly. Its accuracy remained at 50% across the tested learning rates and epoch limits.

**Mathematical explanation:**

A Perceptron uses a linear decision function:

\[
z=w_1x_1+w_2x_2+b
\]

For XOR, correct classification would require:

\[
b<0
\]

\[
w_2+b>0
\]

\[
w_1+b>0
\]

\[
w_1+w_2+b<0
\]

The first three inequalities imply that \(w_1+w_2+b>0\), contradicting the final condition. Therefore, no single linear decision boundary can solve XOR.

**Feature transformation:**

An additional feature was introduced:

\[
\phi(x_1,x_2)=[x_1,x_2,x_1x_2]^T
\]

This transformation allowed the XOR observations to become linearly separable in the expanded feature space.

## Experimental Observations

### Decision Boundaries

- Matched framework settings produced the same classification boundary.
- Different initial weights and sample orders could result in alternative valid boundaries.
- A single linear boundary was insufficient for XOR classification.

### Learning Rate and Number of Epochs

- Learning-rate changes influenced the scale of the learned parameters.
- Increasing the number of epochs allowed additional training passes.
- More training epochs did not solve the fundamental XOR separation problem.
- Overlapping datasets continued to produce classification errors.

### Feature Scaling

- Standardisation reduced the training passes from 5 to 2 on unequal-scale data.
- Small-margin test accuracy increased from 0.975 to 1.00.
- On noisy data, standardisation reduced accuracy from 0.80 to 0.725.

### Noise and Class Imbalance

- Noise and overlapping observations made classification more difficult.
- In the noisy and imbalanced experiment, accuracy was approximately 0.825, below the 0.90 majority-class baseline.
- Minority-class metrics were:
  - Precision: 0.286
  - Recall: 0.50
  - F1-score: 0.364
- The test set contained only four minority-class observations.

### Convergence Behaviour

- Clearly separated, small-margin, and unequal-scale datasets converged under the tested configurations.
- XOR, noisy, and imbalanced datasets reached their training limits without eliminating all classification errors.

### Advanced Tasks

- Extended XOR using an interaction feature.
- Implemented multiclass classification through One-vs-Rest.
- Compared framework outputs and checked reproducibility across reruns.

## Responsible Use of AI Coding Assistants

AI coding assistants were used to support understanding of the Perceptron algorithm, explain framework-specific operations, identify implementation errors, and clarify mathematical concepts such as linear separability and convergence.

The suggested code and explanations were reviewed during implementation. The notebook experiments were executed, and the reported results were checked. AI assistance was used as a learning resource rather than as a replacement for understanding the implementation.

## Declaration

I confirm that this is my individual submission, that I have reviewed and executed the notebook, and that I can explain the mathematical reasoning, implementation, experimental setup, and results during evaluation.
