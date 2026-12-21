# Lab 03 – Beyond the Perceptron

**Name:** Jaideep Gundarapu
**University Roll Number:** CB.SC.P2CSE26007
**Course:** 26CS738 – Deep Learning  
**Institution:** Amrita Vishwa Vidyapeetham  
**Program:** M.Tech Computer Science and Engineering


## 1. Aim

To implement and investigate the classical Perceptron using Scikit-learn, TensorFlow/Keras, and PyTorch, and analyse decision boundaries, linear separability, convergence, robustness, and framework differences.

## 2. Tasks Completed

- **Task 1:** Implemented the Perceptron using Scikit-learn, TensorFlow, and PyTorch.
- **Task 2:** Investigated decision boundaries, learning rates, epoch limits, sample order, and feature scaling.
- **Task 3:** Studied the XOR problem and analysed why a single Perceptron cannot solve it.
- **Task 4:** Performed robustness and convergence experiments using different datasets, noise levels, feature scales, and class distributions.
- **Task 5:** Implemented a multiclass Perceptron using three frameworks and visualised decision regions.
- **Task 6:** Compared framework parameters, predictions, evaluation metrics, and reproducibility settings.

## 3. Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- TensorFlow/Keras
- PyTorch
- Google Colab

## 4. Experimental Analysis

The experiments examined the effects of learning rate, number of epochs, feature scaling, sample order, noise, and class imbalance on Perceptron performance.

Accuracy, precision, recall, and F1-score were used to evaluate the models.

The XOR experiment demonstrated that a single-layer Perceptron cannot classify non-linearly separable data. The multiclass experiment extended the Perceptron to three classes.

## 5. Key Observations

- The Perceptron can classify linearly separable data.
- Different learning rates and sample orders can affect training results.
- Feature scaling influences weight updates and model behaviour.
- A single Perceptron cannot solve the XOR problem.
- Increasing epochs does not guarantee convergence on non-linearly separable data.
- Multiclass classification can be implemented using multiple output units.
- Different frameworks may produce different weights but similar classification results.

## 6. Files Included

- `Lab_03.ipynb` – Complete Jupyter Notebook containing implementations, experiments, plots, results, and discussion.

## 7. Conclusion

This laboratory exercise provided practical experience with the classical Perceptron using three different frameworks. It helped demonstrate linear decision boundaries, convergence behaviour, the limitations of single-layer models, and the importance of comparing machine learning models using multiple evaluation metrics.

## 8. Responsible Use of AI

AI coding assistance was used for implementation guidance, debugging, explanations, and structuring the experiments. The code and outputs were reviewed and tested by me as part of the laboratory work.
