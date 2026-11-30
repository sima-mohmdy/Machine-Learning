## Results

### Initial Model Evaluation

The initial META-DES model was evaluated using a 5-fold Stratified Cross-Validation approach.

| Metric | Score |
|:---|---:|
| Mean Accuracy | 95.78% |
| Standard Deviation | 2.27% |

### Hyperparameter Optimization

A manual grid search using `ParameterGrid` was performed to find the best META-DES hyperparameters across 32 parameter combinations.

**Best Parameters:**

| Parameter | Value |
|:---|---:|
| k | 5 |
| Kp | 5 |
| Hc | 0.5 |
| selection_threshold | 0.8 |
| mode | selection |

**Best Mean Cross-Validation Accuracy: 96.84%**

### Optimized Model Evaluation

The model was evaluated again using the best hyperparameters and 5-fold Stratified Cross-Validation.

| Metric | Score |
|:---|---:|
| Mean Accuracy | 95.78% |
| Standard Deviation | 2.27% |
| Precision (Malignant) | 99% |
| Recall (Malignant) | 90% |
| F1-score (Malignant) | 94% |

**Confusion Matrix:**

| | Predicted Benign | Predicted Malignant |
|:---|---:|---:|
| Actual Benign | 355 | 2 |
| Actual Malignant | 22 | 190 |
