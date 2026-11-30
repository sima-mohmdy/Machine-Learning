# META-DES on Breast Cancer Dataset

## Overview

This project implements **META-DES (Meta-Learning for Dynamic Ensemble Selection)** using the Breast Cancer Wisconsin Diagnostic dataset to classify breast tumors as benign or malignant.

The main objective is to explore the DESlib library, implement a dynamic ensemble selection model, evaluate its performance, and optimize its hyperparameters.

## Dataset

- **Dataset:** Breast Cancer Wisconsin Diagnostic
- **Number of samples:** 569
- **Target variable:** `diagnosis`
- **Classes:**
  - `0`: Benign
  - `1`: Malignant
- **Features:** 30 numerical features

## Methodology

The project follows these steps:

1. Data loading and preprocessing
2. Splitting the dataset into training, DSEL, and test sets
3. Feature scaling
4. Building a pool of base classifiers using `BaggingClassifier`
5. Using a calibrated `Perceptron` as the base estimator
6. Implementing META-DES with DESlib
7. Evaluating the model using a holdout test set
8. Applying 5-Fold Stratified Cross-Validation
9. Optimizing META-DES hyperparameters using `ParameterGrid`

## Model Configuration

The pool of classifiers consists of 10 estimators:

- **Base estimator:** `CalibratedClassifierCV(Perceptron(max_iter=1000))`
- **Ensemble method:** `BaggingClassifier`
- **Number of estimators:** 10
- **Dynamic selection method:** META-DES

## Results

### Model Evaluation

| Evaluation Method | Accuracy |
|:---|---:|
| Initial META-DES (Holdout) | 93.09% |
| META-DES (5-Fold Cross-Validation) | 95.78% ± 1.91% |
| Optimized META-DES (Grid Search, 5-Fold CV) | 96.84% |

### Initial Model — Holdout Results

| Metric (Malignant) | Score |
|:---|---:|
| Precision | 100% |
| Recall | 81% |
| F1-score | 90% |

### Hyperparameter Optimization

A manual grid search using `ParameterGrid` was performed over 32 parameter combinations.

**Best hyperparameters:**

| Parameter | Best Value |
|:---|---:|
| `k` | 5 |
| `Kp` | 5 |
| `Hc` | 0.5 |
| `selection_threshold` | 0.8 |
| `mode` | `selection` |

The best configuration achieved a mean cross-validation accuracy of **96.84%**.

## Conclusion

META-DES achieved promising classification performance on the Breast Cancer Wisconsin Diagnostic dataset.

The initial model achieved 93.09% accuracy on the holdout test set, while 5-Fold Stratified Cross-Validation provided an accuracy of 95.78% ± 1.91%.

Hyperparameter optimization further improved the best mean cross-validation accuracy to 96.84%.

Although the model achieved high precision for malignant cases, its recall indicates that some malignant samples were still misclassified as benign. Therefore, improving the detection of malignant cases remains particularly important.

## Libraries

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- DESlib
