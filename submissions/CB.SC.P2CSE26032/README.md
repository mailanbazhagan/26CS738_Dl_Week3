# Lab 03 – Beyond the Perceptron: Learning, Decision Boundaries and Framework Comparison

## Student Details

- **Name:** Yuvraj Singh
- **Roll Number:** CB.SC.P2CSE26032
- **Course:** 26CS738 – Deep Learning
- **Institution:** Amrita Vishwa Vidyapeetham, Amrita School of Computing – Coimbatore
- **Submission:** Week 3 Laboratory Exercise

## Aim

To implement and investigate the classical Perceptron using Scikit-learn, TensorFlow/Keras, and PyTorch, and to analyse decision boundaries, linear separability, convergence, XOR, and robustness.

## Notebook Contents

The submission notebook, `Lab_03.ipynb`, includes:

1. **Perceptron across three frameworks**
   - Scikit-learn `Perceptron`
   - TensorFlow/Keras with a single linear layer and a custom classical Perceptron update loop
   - PyTorch `torch.nn.Linear` with a custom classical Perceptron update loop
2. **Decision-boundary investigation**
   - Decision-boundary plots for all three implementations
   - Experiments with learning rate, initial weights, sample order, epoch limit, and feature scaling
3. **XOR challenge**
   - Training and evaluation on the four XOR observations
   - Mathematical explanation of why a single linear decision boundary cannot classify XOR correctly
   - Feature-transformation experiment using `[x1, x2, x1*x2]`
4. **Robustness and convergence**
   - Clearly separable data, small-margin data, noisy/overlapping data, differently scaled features, and imbalanced classes
   - Accuracy, precision, recall, and F1-score comparisons
5. **Advanced multiclass extension**
   - Three-class, two-dimensional dataset
   - Scikit-learn multiclass Perceptron
   - TensorFlow and PyTorch winner-takes-all implementations
   - Decision-region visualisations
6. **Reproducibility and discussion**
   - Experimental configuration and framework comparison
   - Answers to the laboratory discussion questions

## Implementation Notes

- Binary labels are represented as `-1` and `+1`.
- The binary Perceptron score is `z = w·x + b`.
- An observation is correctly classified when `y * z > 0`.
- For a misclassified observation, the classical update is:
  - `w = w + learning_rate * y * x`
  - `b = b + learning_rate * y`
- The custom TensorFlow and PyTorch binary implementations use this mistake-driven update rule. They do not use sigmoid activation with binary cross-entropy and Adam.
- A fixed random seed (`42`) is used in the experiments.
- The main binary dataset uses a stratified 75% training and 25% testing split.

## Requirements

The notebook uses:

- Python 3
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- TensorFlow
- PyTorch
- Jupyter Notebook

Install the required packages if they are not already available:

```bash
pip install numpy pandas matplotlib scikit-learn tensorflow torch jupyter
```

## How to Run

1. Open `Lab_03.ipynb` in Jupyter Notebook, JupyterLab, or a compatible notebook environment.
2. Ensure the required dependencies are installed.
3. Select a Python 3 kernel.
4. Run the notebook cells from top to bottom.
5. Review the generated tables, metrics, plots, and printed observations.

## Files

```text
submission/
├── Lab_03.ipynb
└── README.md
```

## Conclusion

The experiments demonstrate how a classical Perceptron learns linear decision boundaries and how its behaviour changes with training conditions and data characteristics. The XOR experiment illustrates the limitation of a single-layer Perceptron on non-linearly separable data. The framework comparison also highlights that learned parameters and convergence behaviour can differ because of implementation and training details.

## AI Assistance Disclosure

AI assistance was used to support notebook structuring and implementation. The code and results should be executed, checked, and understood by the student. The student is responsible for validating the implementation and explaining the mathematical reasoning, experimental setup, code, and findings.
