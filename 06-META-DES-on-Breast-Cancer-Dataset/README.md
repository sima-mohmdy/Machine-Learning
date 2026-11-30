# META-DES on Breast Cancer Dataset

## Overview

This project implements **META-DES (Meta Dynamic Ensemble Selection)** using the DESlib library to classify breast cancer tumors as benign or malignant.

The main objective is to explore dynamic ensemble selection and evaluate its performance on the Breast Cancer Wisconsin Diagnostic dataset. Hyperparameter optimization is also performed to investigate how different META-DES configurations affect classification performance.

## Dataset

The project uses the **Breast Cancer Wisconsin Diagnostic Dataset**, which contains 569 samples and 30 numerical features computed from digitized images of breast mass fine needle aspirates.

- **Target variable:** `diagnosis`
- **Classes:**
  - `Benign (B)`
  - `Malignant (M)`
- **Number of samples:** 569
- **Number of features:** 30

## Methodology

The following steps were performed:

1. **Data Preprocessing:** Removed unnecessary columns and prepared the feature matrix and target variable.
2. **Data Splitting:** Used stratified splitting to preserve class proportions.
3. **Feature Scaling:** Applied feature scaling to prepare the data for classification.
4. **Classifier Pool Construction:** Built a pool of 10 classifiers using `BaggingClassifier` with a calibrated `Perceptron` as the base estimator.
5. **Dynamic Ensemble Selection:** Applied META-DES from the DESlib library, using a separate DSEL set for estimating classifier competence.
6. **Model Evaluation:** Evaluated the model using a holdout test set and 5-fold Stratified Cross-Validation.

## Hyperparameter Optimization

A manual grid search was implemented using Scikit-learn's `ParameterGrid` to evaluate **32 combinations** of META-DES hyperparameters.

The following parameters were investigated:

| Parameter | Values |
|:---|:---|
| `k` | 5, 7 |
| `Kp` | 3, 5 |
| `Hc` | 0.5, 1.0 |
| `selection_threshold` | 0.6, 0.8 |
| `mode` | selection, hybrid |

### Best Hyperparameters

| Parameter | Best Value |
|:---|---:|
| `k` | 5 |
| `Kp` | 5 |
| `Hc` | 0.5 |
| `selection_threshold` | 0.8 |
| `mode` | selection |

The best configuration achieved a mean cross-validation accuracy of **96.84%** during the grid search.

## Results

The initial model was evaluated on a holdout test set, while the optimized model was evaluated using 5-fold Stratified Cross-Validation with the best hyperparameters.

| Evaluation Method | Accuracy | Precision (Malignant) | Recall (Malignant) | F1-score (Malignant) |
|:---|---:|---:|---:|---:|
| Initial META-DES (Holdout) | 93.09% | 100% | 81% | 90% |
| Optimized META-DES (5-Fold CV) | 95.78% ± 2.27% | 99% | 90% | 94% |
| Best Grid Search Result (5-Fold CV) | 96.84% | — | — | — |

### Confusion Matrix

The confusion matrix obtained from the optimized model's 5-fold cross-validation:

| | Predicted Benign | Predicted Malignant |
|:---|---:|---:|
| Actual Benign | 355 | 2 |
| Actual Malignant | 22 | 190 |

## Conclusion

The results demonstrate that META-DES can achieve promising performance on the Breast Cancer Wisconsin Diagnostic dataset.

The hyperparameter search identified a configuration with a best mean cross-validation accuracy of 96.84%. The subsequent evaluation of the optimized model achieved 95.78% ± 2.27% accuracy, with 90% recall for malignant cases.

Although the model achieved high overall accuracy, some malignant cases were still misclassified as benign. Therefore, improving the detection of malignant cases remains an important consideration.

## Libraries and Tools

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- DESlib

## Environment

- Python 3.13.5
- Scikit-learn 1.6.1
- DESlib 0.3.7
