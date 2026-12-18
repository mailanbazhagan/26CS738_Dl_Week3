# Week 3 Lab – Beyond the Perceptron: Learning, Decision Boundaries and Framework Comparison

## Course Information

- **Institution:** Amrita School of Computing, Amrita Vishwa Vidyapeetham, Coimbatore
- **Programme:** M.Tech. Computer Science and Engineering
- **Course Code:** 26CS738
- **Course:** Deep Learning
- **Lab Exercise:** Week 3
- **Student Name:** Niranjana N
- **Roll Number:** CB.SC.P2CSE26021

---

## 1. Aim

To implement and investigate the classical Perceptron using Scikit-learn, TensorFlow/Keras, and PyTorch. The experiments analyse decision boundaries, linear separability, convergence, robustness, multiclass classification, and the limitations of a single-layer Perceptron.

## 2. Learning Outcomes

Through this laboratory exercise, the following concepts and skills were explored:

- Implementing the classical Perceptron using three different frameworks.
- Understanding the Perceptron decision function and learning rule.
- Visualising and interpreting linear decision boundaries.
- Investigating linear separability and convergence.
- Demonstrating why a single Perceptron cannot correctly classify the XOR problem.
- Analysing the effects of learning rate, epochs, feature scaling, noise, and class imbalance.
- Implementing multiclass classification using different strategies.
- Comparing framework implementations while accounting for framework-specific differences.

## 3. Technologies and Libraries Used

| Technology / Library | Purpose |
|---|---|
| Python | Primary programming language |
| Google Colab | Development and execution environment |
| NumPy | Numerical computations and dataset manipulation |
| Matplotlib | Data visualisation and decision-boundary plots |
| Pandas | Organising and comparing experimental results |
| Scikit-learn | Perceptron implementation, dataset generation, preprocessing, and evaluation |
| TensorFlow / Keras | Perceptron implementation using a custom training loop |
| PyTorch | Perceptron implementation using a custom training loop |

## 4. Mathematical Background

The classical Perceptron computes a linear score:

$$
z = \mathbf{w}^{T}\mathbf{x}+b
$$

where:

- \(\mathbf{x}\) represents the input feature vector.
- \(\mathbf{w}\) represents the weight vector.
- \(b\) represents the bias.
- \(z\) represents the model's output score.

For binary classification with labels \(\{-1,+1\}\):

- Predict \(+1\) when \(z>0\).
- Predict \(-1\) when \(z<0\).

The decision boundary is defined by:

$$
\mathbf{w}^{T}\mathbf{x}+b=0
$$

For a misclassified observation, the classical Perceptron update rule is:

$$
\mathbf{w}\leftarrow\mathbf{w}+\eta y\mathbf{x}
$$

$$
b\leftarrow b+\eta y
$$

where \(\eta\) is the learning rate and \(y\) is the actual class label.

An observation is correctly classified when:

$$
y(\mathbf{w}^{T}\mathbf{x}+b)>0
$$

The Perceptron convergence guarantee applies to linearly separable training data when the standard update procedure is used.

---

## 5. Experimental Tasks and Implementation

### Task 1 – Perceptron Across Three Frameworks

A two-dimensional, linearly separable binary dataset was generated using NumPy.

The dataset contains:

- 100 observations.
- Two input features.
- 50 observations belonging to class \(-1\).
- 50 observations belonging to class \(+1\).

The negative class was generated in the left region of the feature space, while the positive class was generated in the right region. This creates a linearly separable dataset.

The dataset was divided into training and testing sets using an 80:20 split, with stratification to preserve class proportions.

Three implementations were developed:

**1. Scikit-learn**

- Used `sklearn.linear_model.Perceptron`.
- Configured the learning rate, maximum iterations, random state, and sample-order behaviour.
- Evaluated predictions using classification metrics.

**2. TensorFlow / Keras**

- Implemented a single linear output layer using `Dense`.
- Used zero initialisation for weights and bias.
- Implemented the classical Perceptron update rule using a custom training loop.
- Updated weights and bias whenever an observation was misclassified.

**3. PyTorch**

- Implemented a linear layer using `torch.nn.Linear`.
- Used zero initialisation for weights and bias.
- Implemented the same classical Perceptron update rule through a custom training loop.

The implementations were compared using accuracy, precision, recall, F1-score, learned weights, bias, and convergence behaviour.

### Task 2 – Decision-Boundary Investigation

The learned decision boundaries were visualised for all three frameworks.

For a two-dimensional Perceptron, the decision boundary is:

\[
x_2=-\frac{w_1x_1+b}{w_2}
\]

The following experiments were performed:

- Investigated different learning rates.
- Compared different initial weight and bias values.
- Examined the effect of different epoch limits.
- Compared original, shuffled, and reversed sample orders.
- Investigated the effect of feature scaling using standardisation.

The experiments demonstrated that parameter values and training behaviour can vary depending on initialisation, learning rate, epoch limit, sample order, and feature scale.

Different parameter vectors can also represent the same decision boundary when all weights and the bias are multiplied by the same non-zero constant.

### Task 3 – The XOR Challenge

The XOR dataset was used to investigate the limitations of a single-layer Perceptron.

The dataset contains four observations:

| Input | XOR Output |
|---|---|
| (0, 0) | 0 |
| (0, 1) | 1 |
| (1, 0) | 1 |
| (1, 1) | 0 |

The labels were represented using \(-1\) and \(+1\) for the classical Perceptron implementations.

All three framework implementations were trained on the XOR dataset.

Different learning rates and epoch limits were investigated to determine whether additional training could overcome the classification limitation.

The experiment demonstrated that XOR is not linearly separable. A single linear decision boundary cannot correctly separate all four observations.

Therefore, increasing the learning rate or the number of epochs cannot overcome the fundamental limitation of a single-layer Perceptron.

### Task 4 – Robustness and Convergence

The Perceptron was evaluated under different dataset conditions to investigate its robustness and convergence behaviour.

The following scenarios were considered:

**1. Clearly linearly separable classes**

A dataset with a clear margin between the two classes was generated to observe normal Perceptron convergence.

**2. Linearly separable classes with a small margin**

A dataset with closely positioned class distributions was generated to investigate the effect of a smaller separation margin.

**3. Noisy or overlapping classes**

A dataset with overlapping class distributions was generated to examine the effect of noise and non-linear separability on convergence.

**4. Features with substantially different numerical scales**

A dataset containing features with significantly different ranges was used to compare the original features with standardised features.

**5. Imbalanced class distributions**

A dataset with 90 observations in the negative class and 10 observations in the positive class was generated to investigate the limitations of accuracy as an evaluation metric.

The experiments compared accuracy, precision, recall, F1-score, and convergence behaviour where applicable.

### Task 5 – Multiclass Perceptron (Advanced)

A three-class dataset in a two-dimensional feature space was generated using Scikit-learn's `make_blobs` function.

Dataset characteristics:

- 150 observations.
- Two input features.
- Three classes: 0, 1, and 2.
- 50 observations per class.
- 80:20 stratified train-test split.

Three multiclass implementations were developed.

**1. Scikit-learn – One-vs-Rest**

- Used `OneVsRestClassifier`.
- Trained three independent binary Perceptron classifiers.
- Selected the class with the highest decision score.

**2. TensorFlow / Keras**

- Implemented three output units using a single linear layer.
- Used a winner-takes-all classification rule.
- Predicted the class corresponding to the highest output score using `argmax`.
- Updated the actual and incorrectly predicted class weights and biases.

**3. PyTorch**

- Implemented three output units using `torch.nn.Linear`.
- Applied the same winner-takes-all classification rule.
- Used a custom multiclass Perceptron update procedure.

Decision regions were visualised for all three implementations.

The models were evaluated using accuracy, macro precision, macro recall, macro F1-score, confusion matrices, and misclassification analysis.

The experiments also examined the effects of overlapping classes on classification performance.

### Task 6 – Reproducibility and Framework Comparison (Advanced)

The experimental configuration was documented to support reproducibility.

The following settings were recorded:

| Parameter | Configuration |
|---|---|
| Dataset | Three-class dataset generated using `make_blobs` |
| Number of observations | 150 |
| Number of features | 2 |
| Number of classes | 3 |
| Train-test split | 80:20 |
| Random state | 42 |
| Preprocessing | No feature scaling |
| Label convention | 0, 1, 2 |
| TensorFlow initialisation | Zero weights and biases |
| PyTorch initialisation | Zero weights and biases |
| Scikit-learn initialisation | Framework default |
| Learning rate | 0.1 |
| Sample order | Existing training order, without shuffling |
| Maximum epoch / iteration limit | 1000 |
| TensorFlow and PyTorch stopping criterion | Stop when there are zero training mistakes or the epoch limit is reached |
| Scikit-learn stopping configuration | `tol=None`, with the configured iteration limit |

The learned parameters, convergence behaviour, predictions, and evaluation metrics were compared across frameworks.

The exact weights and biases were not expected to match because Scikit-learn uses One-vs-Rest, whereas TensorFlow and PyTorch use a direct multiclass implementation. Different initialisation and update procedures also influence the learned parameters.

The comparison therefore focused on model behaviour, predictions, decision regions, and evaluation metrics rather than numerical weight equality alone.

---

## 6. Experimental Analysis and Discussion

The following questions were investigated to understand the mathematical and practical behaviour of the Perceptron.

1. **What condition defines a correctly classified observation?**

   An observation is correctly classified when:

   $$
   y(\mathbf{w}^{T}\mathbf{x}+b)>0
   $$

2. **What is the geometric meaning of the weight vector?**

   The weight vector is perpendicular to the decision boundary. It determines the orientation of the boundary and points towards the positive class region.

3. **Why can different parameter vectors represent the same decision boundary?**

   Multiplying all weights and the bias by the same non-zero constant does not change the set of points satisfying the decision-boundary equation.

4. **Why does a single Perceptron fail on XOR?**

   XOR is not linearly separable. A single Perceptron can learn only a linear decision boundary and therefore cannot correctly classify all XOR observations.

5. **Does increasing epochs guarantee convergence on non-linearly separable data?**

   No. Increasing epochs does not guarantee convergence when the data is not linearly separable. The model may continue updating its parameters without reaching zero training errors.

6. **How do feature scaling and sample order influence training?**

   Feature scaling brings input features to comparable numerical ranges, while sample order affects the sequence of weight updates and can influence convergence behaviour and final parameters.

7. **Why is accuracy alone insufficient for imbalanced data?**

   A model may achieve high accuracy by predicting only the majority class while failing to identify the minority class. Precision, recall, and F1-score provide additional information about classification performance.

8. **What explains differences across frameworks?**

   Differences in learning strategies, parameter initialisation, update procedures, and stopping criteria can produce different learned parameters and predictions.

9. **How does the XOR limitation motivate multilayer networks?**

   XOR demonstrates the limitation of a single linear decision boundary. Multilayer Perceptrons use hidden layers and non-linear activation functions to learn complex, non-linear relationships.

---

## 7. Overall Observations and Conclusion

The experiments demonstrated the working principles and limitations of the classical Perceptron across Scikit-learn, TensorFlow, and PyTorch.

The Perceptron successfully learns linear decision boundaries for linearly separable datasets. Its convergence and classification performance are influenced by learning rate, initialisation, sample order, feature scaling, noise, and class distribution.

The XOR experiment demonstrated that a single-layer Perceptron cannot solve non-linearly separable problems, regardless of simply increasing the number of training epochs.

The robustness experiments highlighted the importance of evaluating models using multiple metrics, particularly when datasets contain overlapping classes or imbalanced distributions.

The multiclass experiment extended the Perceptron to three classes using One-vs-Rest and direct multiclass learning strategies. The framework comparison demonstrated that different implementations can produce different learned parameters due to their training strategies and update procedures.

Overall, this laboratory exercise provided practical understanding of linear classification, decision boundaries, convergence, multiclass learning, framework differences, and the motivation for multilayer neural networks.

---

## 8. Execution Instructions

The experiments were implemented and executed in Google Colab.

To reproduce the experiments:

1. Open Google Colab.
2. Upload or open `Lab_03.ipynb`.
3. Ensure the required Python libraries are available.
4. Execute the notebook cells in sequential order.
5. Inspect the generated datasets, plots, model parameters, evaluation metrics, and experimental observations.

The notebook contains the implementation, visualisations, experimental comparisons, and discussion for the six tasks.

---

## 9. Responsible Use of AI Coding Assistants

AI coding assistants were used as supporting tools during the development and analysis of this laboratory exercise.

**Nature of AI assistance:**

- Understanding the Perceptron algorithm, its mathematical formulation, and learning rule.
- Guidance in implementing the Perceptron using Scikit-learn, TensorFlow/Keras, and PyTorch.
- Assistance with debugging and resolving implementation issues.
- Guidance in designing experiments involving decision boundaries, XOR, robustness, convergence, and multiclass classification.
- Assistance in interpreting evaluation metrics, visualisations, and framework-specific differences.
- Support in preparing experimental observations, explanations, and documentation.

**Student responsibility:**

The implementations and experimental outputs must be reviewed and validated by the student. The student is responsible for understanding the mathematical reasoning, code, experimental design, and findings presented in the notebook.

AI assistance does not replace independent understanding of the concepts. The student should be prepared to explain the implementation, Perceptron update rule, experimental results, and conclusions during evaluation or viva.

---

## 10. Expected Submission Structure

The Week 3 submission should follow the instructor's repository structure:

```text
submissions/
└── CB.SC.P2CSE26021/
    ├── Lab_03.ipynb
    └── README.md
```

The notebook should contain the complete implementation, experimental outputs, plots, comparisons, observations, and conclusions. This README provides the corresponding documentation.

## 11. GitHub Submission Process

1. Fork the instructor's Week 3 repository.
2. Create a folder under `submissions/` using the assigned roll number.
3. Add `Lab_03.ipynb` and `README.md` to that folder.
4. Commit and push the changes to the forked repository.
5. Create a pull request to the instructor's original repository.
6. Use the required pull request title format:

   `ROLL_NUMBER – Lab 03 – Beyond the Perceptron`

7. Ensure that the pull request contains only the student's own submission files.
8. Wait for the pull request to be reviewed and accepted.

**Submission completion:** The submission is considered complete only after the pull request has been reviewed and accepted.