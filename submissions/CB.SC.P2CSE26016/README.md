# Lab 03 – Beyond the Perceptron: Learning, Decision Boundaries and Framework Comparison

**Course:** 26CS738 – Deep Learning  
**Laboratory:** Week 3  
**Student Name:** Mahalingam S  
**University Roll Number:** Cb.SC.P2CSE26016

## Overview

In this laboratory exercise, I explored the classical Perceptron using Scikit-learn, TensorFlow/Keras, and PyTorch. The experiments focus on how the Perceptron learns decision boundaries, how it behaves with linearly separable data, and where a single-layer model has limitations. I also examined convergence and robustness under different data conditions. All datasets used in the notebook are synthetic and generated with a fixed random seed (42).

## Implementation

The notebook `Lab_03.ipynb` contains the following work:

1. **Task 1 – Perceptron across three frameworks:** Trained the Perceptron on a linearly separable two-dimensional dataset using Scikit-learn, TensorFlow/Keras, and PyTorch. The TensorFlow/Keras and PyTorch implementations use custom training loops with the classical update rule (`w ← w + ηyx`, `b ← b + ηy` when `y·z ≤ 0`). They do not use sigmoid, binary cross-entropy, or Adam. The notebook reports accuracy, precision, recall, F1-score, learned weights and bias, epochs, and the stopping condition.
2. **Task 2 – Decision-boundary investigation:** Plotted and compared the decision boundaries. I also tested the effects of initial weights, learning rate, epoch limit, sample order, and feature scaling, and checked how different parameter values can represent the same boundary.
3. **Task 3 – XOR challenge:** Tested all three implementations on XOR, studied the effect of learning rate and epochs, explained why XOR is not linearly separable, and tried the feature transformation φ(x₁,x₂) = [x₁, x₂, x₁x₂].
4. **Task 4 – Robustness and convergence:** Examined the Perceptron's behaviour with clearly separable data, small-margin data, noisy or overlapping classes, features with different scales, and imbalanced classes.
5. **Task 5 – Multiclass Perceptron (advanced):** Used a three-class dataset, applying One-vs-Rest in Scikit-learn and a winner-takes-all approach in Keras and PyTorch. Decision regions are also included.
6. **Task 6 – Reproducibility and framework comparison (advanced):** Compared the frameworks while documenting the experimental settings.
7. **Experimental analysis:** Included responses to all nine discussion questions, along with conclusions and limitations.

## Key Observations

- When the initial weights, learning rate, sample order, and preprocessing were kept the same, all three implementations learned identical weights and bias. This helped confirm that the classical update rule was applied consistently.
- Starting with zero weights, changing only the learning rate scaled the weights and bias but did not change the decision boundary or predictions.
- Different initial weights or sample orders produced different separating lines. These boundaries could still classify the training data correctly, although their predictions may differ for unseen points.
- In the XOR experiment, the training accuracy did not go above 50% in the recorded runs. A linear classifier cannot correctly separate all four XOR points; changing the learning rate or adding more epochs does not overcome this limitation. The feature transformation φ makes the observations linearly separable, allowing the Perceptron to converge.
- For noisy or overlapping data, the model continued to make mistakes, so it did not reach convergence even when the epoch limit was increased.
- Feature scaling made a noticeable difference to training speed: the unscaled experiment took 83 epochs, compared with 2 epochs after standardisation. Data with a smaller margin also required more epochs.
- In the 95:5 imbalanced dataset experiment, accuracy was about 0.93, while the minority-class F1-score was only about 0.57. This shows why accuracy should not be considered on its own when the classes are imbalanced.
- The learned weights can differ between frameworks when initialisation, sample order, update order, or tie handling is different. Such differences do not necessarily mean that an implementation is incorrect.

## Dataset Note

The datasets in this notebook are synthetic and were created for these experiments. The linearly separable datasets were generated using a fixed hyperplane with a guaranteed margin. The XOR experiment uses the four standard XOR input combinations.

## AI Coding Assistant Disclosure

I used an AI coding assistant for help with organising the notebook, drafting parts of the code, debugging guidance, and understanding some of the explanations. I reviewed the implementation and am responsible for running the notebook, checking the outputs, verifying that the TensorFlow/Keras and PyTorch training loops follow the classical Perceptron update rule, and understanding the mathematical concepts and experimental results included in this submission.

## Files

- `Lab_03.ipynb` – the laboratory notebook containing the code, outputs, plots, and written analysis.
- `README.md` – this file, which provides an overview of the submission.
