# Lab 03 -- Beyond the Perceptron

**Course:** 26CS738 -- Deep Learning\
**Student:** Nandana K
**University Roll Number:** CB.SC.P2CSE26020\

## Aim

To implement the classical Perceptron using Scikit-learn,
TensorFlow/Keras and PyTorch, and study decision boundaries,
convergence, XOR, robustness and multiclass classification.

## Notebook

`Lab_03_Simple_Explained.ipynb`

The notebook is written with simple code and explanations to make each
experiment easier to understand and present.

## Requirements

-   Python 3
-   NumPy
-   Pandas
-   Matplotlib
-   Scikit-learn
-   TensorFlow
-   PyTorch
-   Jupyter Notebook or Google Colab

## Install dependencies

Run this command in a notebook cell or terminal:

``` bash
pip install numpy pandas matplotlib scikit-learn tensorflow torch
```

Google Colab normally provides many of these libraries already. If an
import fails, install the missing package using `pip`.

## How to run in Google Colab / Jupyter Notebook

1.  Open [Google Colab](https://colab.research.google.com/) or [Jupyter Notebook](https://jupyter.org/).
2.  Select **File → Upload notebook**.
3.  Upload `Lab_03_Simple_Explained.ipynb`.
4.  Select **Runtime → Run all**.
5.  Check the output of each task and confirm that all cells complete
    without errors.

## Tasks covered

  -----------------------------------------------------------------------
  Task                                Description
  ----------------------------------- -----------------------------------
  Task 1                              Binary Perceptron implementation
                                      using Scikit-learn,
                                      TensorFlow/Keras and PyTorch;
                                      compare metrics and decision
                                      boundaries.

  Task 2                              Investigate the effect of learning
                                      rate, initial weights, sample order
                                      and epoch limit. Also examine
                                      feature scaling.

  Task 3                              Test the Perceptron on XOR, explain
                                      why a single linear boundary cannot
                                      solve it, and apply a feature
                                      transformation.

  Task 4                              Study robustness using clearly
                                      separated, overlapping/noisy,
                                      differently scaled and imbalanced
                                      datasets.

  Task 5                              Extend the Perceptron to
                                      three-class classification using
                                      Scikit-learn, TensorFlow and
                                      PyTorch.

  Task 6                              Review reproducibility and compare
                                      framework results.
  -----------------------------------------------------------------------

## Key concepts

-   **Perceptron:** A linear binary classifier.
-   **Decision boundary:** The line defined by `w1*x1 + w2*x2 + b = 0`.
-   **Weight update:** When a training sample is misclassified, update
    the weights using `w = w + learning_rate * y * x`.
-   **Bias update:** `b = b + learning_rate * y`.
-   **Convergence:** Training has converged when a complete pass over
    the training data produces no mistakes.
-   **XOR limitation:** XOR is not linearly separable, so a single-layer
    Perceptron cannot classify it perfectly in the original
    two-dimensional feature space.
-   **Feature mapping:** Adding the feature `x1*x2` makes the XOR data
    linearly separable in the transformed feature space.

## Evaluation metrics

The notebook reports:

-   Accuracy
-   Precision
-   Recall
-   F1-score
-   Number of epochs and convergence status where applicable

For XOR, 50% accuracy from a single linear Perceptron is an expected
model limitation, not necessarily a programming error. The
feature-mapped experiment is included to demonstrate how the additional
feature changes the result.

## Submission checklist

-   [ ] Open the notebook in Google Colab.
-   [ ] Run all cells from top to bottom.
-   [ ] Confirm there are no execution errors.
-   [ ] Review the output tables and plots.
-   [ ] Save the completed notebook.
-   [ ] Submit the notebook and this README in the required GitHub
    submission folder.

## Conclusion

The experiments demonstrate how a classical Perceptron learns a linear
decision boundary, how its training behaviour changes under different
conditions, and why it cannot solve non-linearly separable problems such
as XOR without feature transformation.

## AI assistance disclosure

AI assistance was used to help and explain parts of coding and task concepts.
