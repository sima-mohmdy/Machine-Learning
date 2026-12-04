
# Outlier Detection on Shuttle Dataset

## Overview
This project focuses on detecting outliers in the Shuttle dataset using clustering algorithms. K-Means and Gaussian Mixture Model (GMM) are implemented with two clusters, and their performance is evaluated by comparing the predicted outlier labels with the actual labels.

## Dataset
- **Name:** Shuttle Dataset
- **Samples:** 49,097
- **Features:** 9
- **Inliers (Class 0):** 45,586 (92.85%)
- **Outliers (Class 1):** 3,511 (7.15%)

The dataset is provided in MATLAB `.mat` format and loaded using SciPy.

## Methodology

### 1. Data Preprocessing
- Loaded the dataset from the `.mat` file.
- Checked for duplicate records (no duplicates were found).
- Separated the input features and actual labels.
- Applied StandardScaler to normalize the features.

### 2. Outlier Detection

Two clustering algorithms were applied with two clusters:

- **K-Means:** Used the smaller cluster as the predicted outlier group and the larger cluster as the inlier group.
- **Gaussian Mixture Model (GMM):** Applied the same cluster-label assignment strategy.

### 3. Evaluation
The predicted labels were compared with the actual labels using:
- Accuracy
- F1-score
- Confusion Matrix
- Classification Report

## Results

| Algorithm | Accuracy | F1-score |
|---|---:|---:|
| K-Means | 99.61% | 97.19% |
| GMM | 98.96% | 93.20% |

### K-Means
- Correctly detected 3,322 out of 3,511 outliers.
- Missed 189 outliers.
- Incorrectly classified 3 inliers as outliers.

### Gaussian Mixture Model (GMM)
- Correctly detected all 3,511 outliers.
- Missed no outliers.
- Incorrectly classified 512 inliers as outliers.

## Conclusion
Both algorithms achieved high accuracy in detecting outliers in the Shuttle dataset.

K-Means achieved a higher Accuracy and F1-score, providing a better overall balance between detecting outliers and avoiding false alarms.

GMM achieved a recall of 100% for the outlier class, successfully identifying all outliers, but it also classified more inliers as outliers.

Overall, K-Means performed better according to the F1-score, while GMM was more effective at identifying every outlier.

## Technologies
- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- SciPy
- Scikit-learn

## Repository Contents
- `Outlier_Detection_On_Shuttle_Dataset.ipynb`: Jupyter Notebook containing data preprocessing, clustering implementation, and evaluation.

## References
- [Scikit-learn Documentation](https://scikit-learn.org/stable/)
- [SciPy Documentation](https://docs.scipy.org/doc/scipy/)
