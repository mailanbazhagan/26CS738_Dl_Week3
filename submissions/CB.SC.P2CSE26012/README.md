# Lab 03 - Beyond the Perceptron: Learning, Decision Boundaries and Framework Comparison

**Name:** Keerthana E  
**University Roll Number:** CB.SC.P2CSE26012  
**Course Code:** 26CS738 - Deep Learning  
**Institution:** Amrita Vishwa Vidyapeetham, Amrita School of Computing, Coimbatore

## 1. Aim

To implement and investigate the classical Perceptron using Scikit-learn, TensorFlow/Keras, and PyTorch. The experiments analyse decision boundaries, linear separability, convergence, robustness, and the limitations of a single-layer Perceptron.

## 2. Tasks Completed

### Task 1 - Perceptron Implementation Using Three Frameworks
- Generated a synthetic linearly separable binary classification dataset.
- Implemented the Perceptron using Scikit-learn.
- Implemented Perceptron models using TensorFlow/Keras and PyTorch.
- Evaluated accuracy, precision, recall, and F1-score.
- Compared learned weights, biases, and classification performance.

### Task 2 - Decision-Boundary Investigation
- Visualised decision boundaries for all three frameworks.
- Compared learned weights and bias values.
- Analysed the effect of different parameters on decision boundaries.
- Investigated how different weight and bias values can represent equivalent classifications.

### Task 3 - XOR Problem
- Generated the XOR dataset with four input combinations.
- Trained all three Perceptron implementations on XOR.
- Compared predictions and training accuracy.
- Investigated the effect of learning rates and increasing epochs.
- Analysed why a single-layer Perceptron cannot solve the XOR problem.

### Task 4 - Robustness and Convergence
Investigated Perceptron performance under five experimental conditions:
- Clearly linearly separable dataset.
- Linearly separable dataset with a small margin.
- Noisy and overlapping dataset.
- Features with different numerical scales.
- Imbalanced class distribution.

Also compared the effects of feature standardisation and evaluated convergence using classification metrics.

### Task 5 - Multiclass Perceptron
- Generated a synthetic three-class dataset.
- Implemented a One-vs-Rest Perceptron using Scikit-learn.
- Implemented multiclass Perceptrons using TensorFlow/Keras and PyTorch.
- Visualised multiclass decision regions.
- Compared accuracy, macro precision, macro recall, and macro F1-score.

### Task 6 - Reproducibility and Framework Comparison
- Set random seeds for reproducibility.
- Repeated experiments to verify consistent results.
- Compared learned weights, biases, convergence, and predictions.
- Analysed differences between the three frameworks.

## 3. Technologies and Libraries Used

- Python
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- TensorFlow/Keras
- PyTorch

## 4. Key Experimental Results

### Binary Classification

All three frameworks achieved 100% accuracy on the clearly linearly separable binary dataset.

| Framework | Accuracy | Precision | Recall | F1-score |
|---|---:|---:|---:|---:|
| Scikit-learn | 1.00 | 1.00 | 1.00 | 1.00 |
| TensorFlow/Keras | 1.00 | 1.00 | 1.00 | 1.00 |
| PyTorch | 1.00 | 1.00 | 1.00 | 1.00 |

### XOR Experiment

| Framework | Training Accuracy |
|---|---:|
| Scikit-learn | 50% |
| TensorFlow/Keras | 25% |
| PyTorch | 50% |

The experiment demonstrated that a single linear decision boundary cannot correctly classify all XOR observations.

### Robustness Experiment

- Clearly separable dataset: 100% accuracy.
- Small-margin dataset: 100% accuracy.
- Noisy and overlapping dataset: 52.5% accuracy.
- Feature scaling: Accuracy improved from 60% to 82.5% after standardisation.
- Imbalanced dataset: 87.5% accuracy, but zero precision, recall, and F1-score.

### Multiclass Classification

| Framework | Accuracy | Macro F1-score |
|---|---:|---:|
| Scikit-learn | 97.92% | 97.91% |
| TensorFlow/Keras | 89.58% | 89.49% |
| PyTorch | 89.58% | 89.49% |

### Reproducibility

The Scikit-learn multiclass experiment was repeated five times. All five runs achieved 89.58% accuracy with a standard deviation of zero.

## 5. Observations

- A Perceptron performs effectively on linearly separable datasets.
- Different frameworks can learn different weights and biases while producing equivalent classifications.
- A single-layer Perceptron cannot solve non-linearly separable problems such as XOR.
- Increasing epochs or changing the learning rate does not overcome the fundamental XOR limitation.
- Feature standardisation can improve classification performance.
- Accuracy alone can be misleading when dealing with imbalanced datasets.
- Multiclass classification can be implemented using One-vs-Rest and multiple output units.
- Framework-specific implementations may produce different predictions and convergence behaviour.

## 6. Conclusion

The experiments provided an understanding of Perceptron learning, decision boundaries, linear separability, convergence, and classification performance. Implementations using Scikit-learn, TensorFlow/Keras, and PyTorch demonstrated the similarities and differences between frameworks. The XOR experiment highlighted the limitations of a single-layer Perceptron and the importance of multilayer neural networks for solving non-linear classification problems.

## 7. AI Assistance

AI coding assistance was used for understanding concepts, implementation guidance, debugging, and interpreting experimental results. All notebook cells and outputs were executed and reviewed to understand the implementation and experimental observations.

## 8. Declaration

I declare that this laboratory exercise is my individual work. I have executed and reviewed the notebook, analysed the experimental results, and understood the implementations and observations presented in this submission.
