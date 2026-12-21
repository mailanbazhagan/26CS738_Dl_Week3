# Lab 03 – Beyond the Perceptron: Learning, Decision Boundaries and Framework Comparison

## Student Details

- **Student Name:** Kusuma Venkata Pavan Kumar Reddy Mollala
- **Roll Number:** CB.SC.P2CSE26019

## Course Details

- **Course Code:** 26CS738
- **Course Title:** Deep Learning
- **Programme:** M.Tech. Computer Science and Engineering
- **Semester:** II
- **Academic Year:** 2026–2027
- **Laboratory Exercise:** Week 3 – Laboratory Exercise 3
- **Institution:** Amrita Vishwa Vidyapeetham
- **School:** Amrita School of Computing, Coimbatore

## 1. Aim

To implement and investigate the classical Perceptron using Scikit-learn, TensorFlow/Keras, and PyTorch, and to analyse decision boundaries, linear separability, convergence, robustness, and the limitations of a single-layer Perceptron.

## 2. Development Environment

The notebook is organised for:

- Python 3
- Jupyter Notebook / Google Colab
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- TensorFlow/Keras
- PyTorch

## 3. Implementation Completed

The Week 3 laboratory exercise investigates the classical Perceptron. The binary implementations use labels -1 and +1 and apply the mistake-driven update rule:

- Weight update: `w = w + learning_rate * y * x`
- Bias update: `b = b + learning_rate * y`

A synthetic two-dimensional dataset is generated using a fixed random seed and a known linear separating boundary. The same train/test split is used for the framework comparison.

### Tasks Implemented

**Task 1 – Perceptron Across Three Frameworks**

- Generated a reproducible, two-dimensional, linearly separable dataset.
- Implemented the Perceptron using `sklearn.linear_model.Perceptron`.
- Implemented a single linear Keras layer with a custom classical Perceptron training loop.
- Implemented `torch.nn.Linear` with a custom classical Perceptron training loop.
- Compared weights, bias, training passes, stopping behaviour, accuracy, precision, recall, and F1-score.

**Task 2 – Decision-Boundary Investigation**

- Plotted the training observations and learned decision boundaries.
- Investigated learning-rate values and epoch limits.
- Compared different initial weights and sample orders.
- Investigated the effect of feature scaling and standardisation.
- Explained the geometric meaning of the weight vector and equivalent decision boundaries.

**Task 3 – The XOR Challenge**

- Implemented the four XOR observations using -1/+1 labels.
- Trained the available framework implementations and compared predictions and training accuracy.
- Investigated changes in learning rate and epoch limit.
- Explained mathematically why one linear decision boundary cannot separate XOR.
- Tested the feature transformation `[x1, x2, x1*x2]` suggested in the laboratory sheet.

**Task 4 – Robustness and Convergence**

- Investigated clearly separable data.
- Investigated data with a small separation margin.
- Investigated noisy and overlapping data.
- Compared raw features with substantially different scales against standardised features.
- Investigated an imbalanced class distribution.
- Compared accuracy, precision, recall, F1-score, and convergence behaviour.

**Task 5 – Multiclass Perceptron (Advanced Extension)**

- Generated a three-class dataset in two-dimensional feature space.
- Implemented a Scikit-learn One-vs-Rest Perceptron.
- Plotted multiclass decision regions.
- Implemented a custom winner-takes-all multiclass update using multiple output units.
- Included TensorFlow/Keras and PyTorch multiple-output implementations.

**Task 6 – Reproducibility and Framework Comparison (Advanced Extension)**

- Documented dataset generation, random seed, train/test split, label convention, initialisation, learning rate, sample order, epoch limit, and stopping criterion.
- Compared framework predictions, metrics, and learned parameters where the framework was available.
- Discussed why exact weights and biases need not match across frameworks.

Tasks 1–4 form the core exercise. Tasks 5–6 are advanced extensions, as specified in the laboratory instructions.

## 4. Hands-on Experiments

The notebook contains the following experiments:

1. Compared the Perceptron implementations on the same linearly separable dataset.
2. Varied the learning rate and maximum number of epochs.
3. Changed initial weights and training sample order.
4. Compared raw and standardised feature values.
5. Trained a single Perceptron on XOR with different learning rates and epoch limits.
6. Applied the suggested interaction-feature transformation to XOR.
7. Compared convergence on clear, small-margin, and noisy/overlapping datasets.
8. Evaluated an imbalanced dataset using class-sensitive metrics.
9. Compared multiclass decision regions and winner-takes-all predictions.

## 5. Experimental Results

The executed notebook includes the generated dataset summary, classification reports, parameter tables, decision-boundary plots, convergence plots, XOR predictions, robustness metrics, and multiclass results.

In the current execution environment, Scikit-learn and PyTorch sections were executed. TensorFlow is not installed in that environment, so its implementation cells report that the TensorFlow sections were skipped. The TensorFlow/Keras code is included in the notebook and can be executed in Google Colab or another environment after TensorFlow is installed.

The notebook was executed from beginning to end in the available environment. All executed code cells completed without Python errors.

## 6. Key Observations and Conclusions

- The Perceptron predicts using the sign of a weighted sum plus bias.
- The weight vector is perpendicular to the decision boundary.
- A linearly separable dataset can reach an epoch with zero training mistakes.
- A single Perceptron cannot correctly classify XOR in its original two-dimensional input space.
- The interaction feature `x1*x2` allows XOR to be separated in the transformed feature space.
- Noisy or overlapping observations may prevent convergence.
- Feature scaling and sample order can affect the training process and parameter values.
- Accuracy alone can be misleading for imbalanced datasets; precision, recall, and F1-score should also be considered.
- Different frameworks can learn different numerical parameters while producing equivalent or similar classifications.
- Multilayer networks are motivated by the inability of a single linear unit to represent nonlinear decision boundaries.

## 7. Reflection Questions

The notebook contains detailed answers to all nine experimental analysis questions in the Week 3 laboratory instructions:

1. What condition defines a correctly classified observation?
2. What is the geometric meaning of the weight vector?
3. Why can different parameter vectors represent the same decision boundary?
4. Why does a single Perceptron fail on XOR?
5. Does increasing epochs guarantee convergence on non-linearly separable data?
6. How do feature scaling and sample order influence training?
7. Why is accuracy alone insufficient for imbalanced data?
8. What explains differences across frameworks?
9. How does the XOR limitation motivate multilayer networks?

## 8. AI Coding Assistant Disclosure

An AI coding assistant was used to support notebook organisation, implementation guidance, mathematical explanations, and debugging. The student is responsible for executing and validating the notebook, interpreting the outputs, and being able to explain the code, mathematical reasoning, experimental design, and findings.

## 9. Submission Files

```text
submissions/
└── CB.SC.P2CSE26019/
    ├── Lab_03.ipynb
    └── README.md
```

The notebook should be saved as `Lab_03.ipynb`, and this documentation should be saved as `README.md` inside the student's roll-number folder.
