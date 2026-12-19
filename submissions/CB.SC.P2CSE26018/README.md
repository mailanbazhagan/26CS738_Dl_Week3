# Lab 03 – Beyond the Perceptron: Learning, Decision Boundaries and Framework Comparison

**Course:** 26CS738 – Deep Learning  
**Laboratory:** Week 3  
**Student Name:** Meghavarshini S A
**University Roll Number:** CB.SC.P2CSE26018

## Overview

This submission investigates the classical Perceptron using Scikit-learn, TensorFlow/Keras and PyTorch. It studies decision boundaries, linear separability, convergence, robustness, and the limitations of a single-layer Perceptron. All datasets are synthetic and generated in the notebook (seed 42).

## Implementation

The notebook `Lab\_03.ipynb` includes:

1. Task 1: Perceptron on a linearly separable 2-D dataset in three frameworks. The TensorFlow/Keras and PyTorch versions use a custom training loop with the classical update rule (`w ← w + ηyx`, `b ← b + ηy` when `y·z ≤ 0`), not sigmoid, binary cross-entropy or Adam. Accuracy, precision, recall, F1, weights, bias, epochs and stopping condition are reported.
2. Task 2: Decision-boundary plots and experiments on initial weights, learning rate, epoch limit, sample order and feature scaling, plus a check that different parameter vectors can give the same boundary.
3. Task 3: XOR with all three frameworks, a learning-rate and epoch study, an algebraic proof of non-separability, and the advanced feature map φ(x₁,x₂) = \[x₁, x₂, x₁x₂].
4. Task 4: Robustness and convergence on clearly separable, small-margin, noisy/overlapping, differently scaled and imbalanced datasets.
5. Task 5 (advanced): Three-class Perceptron with One-vs-Rest in Scikit-learn and winner-takes-all in Keras and PyTorch, with decision regions.
6. Task 6 (advanced): Controlled versus uncontrolled framework comparison.
7. Responses to all nine experimental analysis questions, conclusions and limitations.

## Key observations

* With the same initialisation, learning rate, sample order and preprocessing, all implementations learned identical weights and bias, so the update rule was implemented consistently.
* With zero initial weights, changing the learning rate only rescales the weights and bias; the boundary and predictions do not change.
* Different initialisations or sample orders give different but equally valid separating lines, which can differ on unseen points.
* On XOR, training accuracy never exceeded 50% in any run. Any linear classifier reaches at most 75%, and more epochs or a different learning rate did not help. The mapping φ makes XOR linearly separable and the Perceptron then converges.
* On noisy or overlapping data the number of mistakes never reaches zero, so the Perceptron does not converge, regardless of epochs.
* Unscaled features slowed convergence (83 epochs versus 2 after standardisation), and a smaller margin needed more epochs.
* On the 95:5 imbalanced dataset, accuracy was about 0.93 while minority-class F1 was only about 0.57, so accuracy alone is misleading.
* Exact weights differ across frameworks when initialisation, sample order, update order or tie handling differ. These are not implementation errors.

## Dataset note

All datasets are synthetic and constructed for educational experimentation. The separable datasets are generated from a fixed hyperplane with a guaranteed margin. XOR uses the four standard points.

## AI coding assistant disclosure

An AI coding assistant was used to support notebook structuring, code drafting, debugging guidance, and explanations. I am responsible for reviewing and validating the implementation, executing the notebook, verifying that the TensorFlow/Keras and PyTorch loops follow the classical Perceptron update rule, understanding the mathematical reasoning, and ensuring that the submitted work reflects my own understanding.

## Files

* `Lab\_03.ipynb` – completed laboratory notebook with executed code cells, outputs, plots, and written analysis.
* `README.md` – this submission description.

