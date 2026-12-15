# Lab 03 – Beyond the Perceptron

**Student** S Sasi Raj Madesh  
**Roll number** CB.SC.P2CSE26026  
**Course** 26CS738 Deep Learning

## Objective

Investigate how the classical perceptron learns a linear decision boundary. Compare Scikit-learn, TensorFlow/Keras and PyTorch on a shared dataset and study convergence, feature scaling, label noise and class imbalance.

## Experiments

- Train three perceptrons with the same split and label convention. TensorFlow/Keras and PyTorch use a single linear layer and perform the classical update directly.
- Compare decision boundaries while varying the initial weights, learning rate, training order, feature scaling and the maximum number of passes.
- Train on XOR and use the shared midpoint of the two classes to explain why a single linear boundary cannot classify all four points correctly.
- Compare test accuracy, positive-class precision, recall and F1 on five controlled datasets. Track strict training-margin violations separately.

## Results

- All three frameworks achieved 100% on the 40-point clean test split and reached strict training separation in one pass. They learned the same coefficients to the displayed precision.
- All three achieved 50% accuracy on the four XOR training points across the tested learning rates and pass limits.
- Permuting the training order in the small-margin experiment reduced held-out accuracy from 100% to 97.5%. Changing only the positive learning rate from a zero start preserved the tested predictions.
- For the noisy case, the default run reached 82.5% test accuracy with 23 strict-margin violations after 25 passes. In the imbalanced case, the majority baseline reached 82.2% accuracy with zero positive-class recall. The default perceptron reached 97.8% accuracy and 87.5% positive recall.

All notebook cells were executed on CPU. The notebook includes the resulting tables and plots.

## Run the notebook

Use a Python environment with NumPy, pandas, Matplotlib, Scikit-learn, TensorFlow, PyTorch and Jupyter. Open [Lab_03.ipynb](Lab_03.ipynb) and run all cells in order. The notebook generates its datasets locally and records package versions.

## AI assistance

ChatGPT assisted with drafting and debugging the implementations, setting up the experiments, interpreting the outputs and preparing the submission files.
