# Lab 03 – Beyond the Perceptron

**Course:** 26CS738 – Deep Learning  

## Overview

This submission studies the classical Perceptron and compares implementations in Scikit-learn, TensorFlow/Keras and PyTorch. It uses a generated two-dimensional dataset and follows the mistake-driven update rule for the custom framework implementations.

## Files

- `Lab_03.ipynb` – implementation, experiments, visualisations, metrics and discussion.
- `README.md` – setup instructions and a summary of the work.

## Tasks covered

| Task | Work completed |
|---|---|
| Task 1 – Three frameworks | Binary Perceptron using Scikit-learn, TensorFlow/Keras and PyTorch; shared train/test split; metrics, weights, bias and stopping information. |
| Task 2 – Decision boundaries | Boundary plots and experiments with initialisation, learning rate, epoch limit, sample order and feature scaling. |
| Task 3 – XOR | Training attempts, predictions, accuracy, mathematical explanation and the suggested product-feature transformation. |
| Task 4 – Robustness | Clear separation, small margin, noisy/overlapping data, different feature scales, standardisation and class imbalance. |
| Task 5 – Multiclass (advanced) | One-vs-Rest in Scikit-learn and winner-takes-all linear output layers in TensorFlow and PyTorch, with metrics and decision-region plots. |
| Task 6 – Reproducibility (advanced) | Dataset, split, preprocessing, labels, initialisation, learning rate, sample order, epoch limit and stopping criterion documented. |

Tasks 1–4 are the core exercise. Tasks 5–6 are included as advanced extensions, as described in the laboratory instructions.

## Requirements

Python 3.9 or later is recommended.

Install the required packages:

```bash
python -m pip install numpy pandas matplotlib scikit-learn tensorflow torch nbformat
```

TensorFlow and PyTorch are used in separate sections. If one is not installed, its section will be skipped only where the notebook checks availability; install the package to run that framework's experiments.

## Run the notebook

1. Open a terminal in this folder.
2. Install the packages listed above.
3. Start Jupyter:

   ```bash
   jupyter notebook
   ```

4. Open `Lab_03.ipynb`.
5. Run all cells from top to bottom.

The notebook uses a fixed seed (`42`) for reproducibility. Exact metrics and parameters may differ slightly across library versions and framework implementations.

## Learning rule used

For binary labels `y ∈ {-1, +1}`, the Perceptron score is:

```text
z = w · x + b
```

For a misclassified observation, the custom implementations apply:

```text
w = w + learning_rate * y * x
b = b + learning_rate * y
```

The TensorFlow/Keras and PyTorch implementations use this explicit update. They do not replace the classical algorithm with sigmoid, binary cross-entropy or Adam.

## Key findings

- A single Perceptron learns a linear decision boundary.
- The weight vector is perpendicular to that boundary.
- The standard convergence guarantee applies to linearly separable training data.
- A single linear boundary cannot classify XOR correctly.
- The suggested feature transformation `[x1, x2, x1*x2]` makes the XOR observations linearly separable in the transformed space.
- Feature scaling, sample order, noise and class imbalance affect observed training behaviour.
- Accuracy should be read alongside precision, recall and F1, especially for imbalanced classes.

## AI assistance

AI assistance was used to explain the Perceptron update rule. 

