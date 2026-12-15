# Lab 03 – Beyond the Perceptron

**Student:** LOGANATHAN T 
**Roll Number:** `CB.SC.P2CSE26014`  
**Course:** 26CS738 – Deep Learning  
**Institution:** Amrita School of Computing, Coimbatore

## Files

- `Lab_03.ipynb` – Notebook containing the Week 3 Perceptron experiments and analysis.

## Aim

Implement and investigate the classical Perceptron using Scikit-learn, TensorFlow/Keras, and PyTorch. Study linear decision boundaries, convergence, XOR, and robustness.

## Notebook coverage

1. Generate a two-dimensional linearly separable binary dataset and use a common train/test split.
2. Train a Scikit-learn Perceptron.
3. Implement the classical Perceptron update rule using a TensorFlow/Keras linear layer and custom loop.
4. Implement the same update rule using `torch.nn.Linear` and a custom PyTorch loop.
5. Compare accuracy, precision, recall, F1-score, weights, bias, and training passes.
6. Plot the learned decision boundaries.
7. Investigate learning rate and sample order.
8. Demonstrate the single-layer Perceptron's limitation on XOR and test an interaction-feature transformation.
9. Examine clear separation, overlapping/noisy data, feature scaling, and class imbalance.

Tasks 5–6 in the laboratory handout are identified as advanced extensions and are not included in this core notebook.

## Requirements

- Python 3
- NumPy
- pandas
- Matplotlib
- Scikit-learn
- TensorFlow
- PyTorch
- Jupyter Notebook

Install the dependencies with:

```bash
pip install numpy pandas matplotlib scikit-learn tensorflow torch notebook
```

## How to run

1. Open `Lab_03.ipynb` in Jupyter Notebook, JupyterLab, or Google Colab.
2. Install any missing dependencies.
3. Run the notebook cells from top to bottom.
4. Review the generated metrics, plots, and experiment tables.
5. Update the discussion/conclusion if your actual outputs differ from the illustrative expectations.

## Submission reminder

The laboratory instructions specify that the roll-number folder must be placed under `submissions/` in the forked instructor repository, and the notebook must be named `Lab_03.ipynb`. The pull request title should be:

`CB.SC.P2CSE26014 – Lab 03 – Beyond the Perceptron`

Submit only your own work and ensure you can explain and validate every implementation. Disclose significant AI assistance in the README and pull-request description, as required by the lab instructions.

## AI assistance disclosure

AI assistance was used to help prepare the initial notebook structure, code, and README. 
