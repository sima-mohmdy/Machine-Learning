# Fraud Detection with MLP

## Overview
This project focuses on detecting payment difficulties using a Multi-Layer Perceptron (MLP) neural network on the **Home Credit Default Risk** dataset.

## Dataset
- **Dataset:** `application_data.csv`
- **Target:** `TARGET`
  - `0`: No payment difficulties
  - `1`: Payment difficulties
- **Total Records:** 307,511

*Note: The dataset is not included in this repository due to its large size.*

## Methodology
1. Data preprocessing:
   - Handling missing values using SimpleImputer
   - Standardizing numerical features
   - One-hot encoding categorical features
2. Splitting data into Training (70%), Validation (10%), and Test (20%) sets using stratified sampling.
3. Building and training an MLP model using TensorFlow/Keras.
4. Handling class imbalance using class weights.
5. Optimizing the classification threshold using the validation set.
6. Selecting the top 10 features using Random Forest feature importance.
7. Comparing the MLP models trained on all features and the selected top 10 features.

## Results

### Model Comparison

| Model | Validation F1-score (Class 1) |
|---|---:|
| MLP with 244 features | 0.2841 |
| MLP with Top 10 features | 0.2792 |

The model using all 244 features achieved a slightly higher F1-score and was selected as the final model.

### Final Test Results

| Metric (Class 1) | Score |
|---|---:|
| Precision | 0.19 |
| Recall | 0.54 |
| F1-score | 0.28 |
| Accuracy | 0.77 |

**Optimal Threshold:** 0.6

## Conclusion
The final MLP model achieved a test F1-score of 0.28 and a recall of 0.54 for the positive class. This indicates that the model identified 54% of actual payment-difficulty cases, although its low precision (0.19) shows that many predicted positive cases were false positives.

The comparison showed that using all 244 features performed slightly better than using only the top 10 features. Overall, class weighting and threshold optimization helped address class imbalance, but the model's ability to distinguish positive cases remains limited.
