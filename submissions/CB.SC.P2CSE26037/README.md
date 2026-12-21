# Lab 03 – Beyond the Perceptron

**Course:** 26CS738 – Deep Learning  
**Student:** Shrundan Reddy Govind  
**University Roll Number:** CB.SC.P2CSE26037  
**Programme:** M.Tech. Computer Science and Engineering  
**Institution:** Amrita Vishwa Vidyapeetham, Amrita School of Computing, Coimbatore

## Files

- `Lab_03.ipynb` – Jupyter Notebook containing the implementations, experiments, visualisations, metrics and discussion.

## Work covered

The notebook follows the Week 3 laboratory instructions and includes:

1. **Three-framework implementation:** Scikit-learn's `sklearn.linear_model.Perceptron`, a TensorFlow/Keras linear layer with a custom classical Perceptron training loop, and a PyTorch `torch.nn.Linear` model with the same mistake-driven update rule.
2. **Decision-boundary investigation:** visual comparison, initialisation, learning rate, sample order, epoch limit and feature scaling.
3. **XOR challenge:** the four observations specified in the lab sheet, predictions and accuracy, a visualisation, an inequality-based explanation of non-separability, and the suggested feature map `φ(x1, x2) = [x1, x2, x1*x2]`.
4. **Robustness and convergence:** clear separation, small margin, noisy/overlapping data, different feature scales, standardisation and class imbalance. Accuracy, precision, recall and F1 are reported.
5. **Advanced multiclass extension:** a three-class dataset, Scikit-learn One-vs-Rest and winner-takes-all custom implementations in TensorFlow and PyTorch, with decision-region visualisation.
6. **Advanced reproducibility comparison:** the dataset, split, label convention, initialisation, learning rate, sample order, epoch limit and stopping-rule differences are documented.

## Mathematical update rule

Binary labels use `y ∈ {-1, +1}`. The score is:

`z = w · x + b`

A sample is correctly classified when `y * z > 0`. For a misclassified sample, the classical Perceptron update is:

- `w ← w + η * y * x`
- `b ← b + η * y`

The TensorFlow/Keras and PyTorch implementations update the linear layer parameters directly using this rule. They do not use sigmoid, binary cross-entropy or Adam.

## Experimental configuration and interpretation

The primary binary dataset is generated with Scikit-learn `make_classification` using 300 observations, two informative features, `class_sep=2.2`, no label flipping and `random_state=42`. A stratified 75/25 train/test split is shared across the framework implementations. Binary labels are mapped from `{0, 1}` to `{-1, +1}`.

The custom TensorFlow and PyTorch loops use zero initial weights and bias, learning rate 0.1, the same fixed sample order and a maximum of 100 passes. They stop early when a complete pass makes no updates. Scikit-learn is configured with `penalty=None`, `shuffle=False` and `max_iter=100`; its stopping behaviour is not identical to the custom zero-update stopping rule.

The executed local notebook run produced 100% test accuracy for the Scikit-learn and PyTorch binary implementations on the primary dataset. TensorFlow code is included, but TensorFlow was not installed in the execution environment used to generate the current notebook outputs. The notebook detects this and skips TensorFlow execution without failing. **Before submitting, open the notebook in Google Colab or another environment with TensorFlow installed, run all cells from top to bottom, and confirm the TensorFlow binary and multiclass sections execute.** A suitable setup command in Colab is `!pip install tensorflow`.

The single linear Perceptron achieves only 50% training accuracy on the original XOR observations in the recorded run and does not converge within the epoch limit. The feature-mapped XOR experiment reaches 100% training accuracy. This demonstrates that increasing epochs or changing the learning rate cannot overcome the representational limitation of a single linear boundary, whereas a suitable feature transformation can.

## How to run

1. Open `Lab_03.ipynb` in Google Colab or Jupyter.
2. Ensure NumPy, pandas, Matplotlib, Scikit-learn, TensorFlow and PyTorch are installed.
3. Run all cells from top to bottom.
4. Review the printed metrics, tables and plots.
5. Save the executed notebook and include it in this folder.

## AI assistance disclosure

An AI coding assistant was used to support the preparation and organisation of code, explanations and experiment descriptions. The classical update rule, framework-specific implementations, dataset setup and reported results should be reviewed and understood by the student. The student is responsible for validating the final execution and explaining the mathematical reasoning and findings.

## Declaration

I confirm that this is my individual laboratory submission. I will review and execute the notebook in an environment with all three required frameworks, verify the outputs, and ensure that I can explain the implementation, experimental setup, mathematical reasoning and results.
