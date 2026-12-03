
# PCA and Clustering on Country Data

## Overview
This project explores **Principal Component Analysis (PCA)** for dimensionality reduction and evaluates its impact on three clustering algorithms: **K-Means, Gaussian Mixture Model (GMM), and Spectral Clustering**.

The main objective is to reduce the dimensionality of the Country Dataset while preserving as much information as possible, then compare clustering performance before and after applying PCA.

## Dataset
- **Dataset:** Country-data.csv
- **Number of samples:** 167
- **Number of features:** 9
- **Features:** child_mort, exports, health, imports, income, inflation, life_expec, total_fer, gdpp

The `country` column was excluded from clustering because it is a categorical identifier.

## Methodology

### 1. Data Preprocessing
- Loaded and explored the dataset.
- Removed the country identifier column.
- Applied feature scaling to normalize the numerical features.

### 2. Principal Component Analysis (PCA)
- Applied PCA to the normalized dataset.
- Examined the cumulative explained variance to determine the number of principal components.
- Selected **3 principal components**, reducing the feature space from 9 dimensions to 3 while retaining approximately **76.14% of the total variance**.
- Visualized the data in the principal component space.

### 3. Clustering on Reduced Data
The following algorithms were applied to the PCA-transformed data:

- **K-Means:** Determined the optimal number of clusters using the Elbow Method and Silhouette Score.
- **Gaussian Mixture Model (GMM):** Evaluated different numbers of components using the Silhouette Score.
- **Spectral Clustering:** Tested different numbers of clusters using a K-Nearest Neighbors affinity graph.

Cluster visualizations and profiles were also examined to interpret the resulting groups.

## Results

### Clustering Comparison Before and After PCA

| Clustering Algorithm | Evaluation Metric | Before PCA | After PCA |
|---|---|---:|---:|
| K-Means | Optimal Number of Clusters | 4 | 3 |
| K-Means | Silhouette Score | 0.3004 | 0.3690 |
| GMM | Optimal Number of Clusters | 2 | 3 |
| GMM | Silhouette Score | 0.2520 | 0.3065 |
| Spectral Clustering | Optimal Number of Clusters | 3 | 2 |
| Spectral Clustering | Silhouette Score | 0.2840 | 0.3513 |

### Interpretation
After applying PCA, all three clustering algorithms achieved higher Silhouette Scores:

- **K-Means:** Improved from 0.3004 to 0.3690.
- **GMM:** Improved from 0.2520 to 0.3065.
- **Spectral Clustering:** Improved from 0.2840 to 0.3513.

These results suggest that dimensionality reduction improved cluster separation and compactness in the reduced feature space.

However, the optimal number of clusters changed after PCA, indicating that dimensionality reduction can also affect the clustering structure.

## Conclusion
PCA successfully reduced the dataset from 9 features to 3 principal components while preserving approximately 76.14% of the total variance.

The clustering results showed improved Silhouette Scores for all three algorithms after dimensionality reduction. This suggests that PCA helped reveal more clearly separated clusters in the reduced feature space.

Nevertheless, clustering quality should not be evaluated using the Silhouette Score alone, and the results should also be interpreted in the context of the retained variance and cluster distributions.

## Technologies Used
- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Kneed

## Repository Contents
- `PCA_And_Clustering_On_Country_Data.ipynb`: Jupyter Notebook containing the implementation, visualizations, and analysis.

## References
- [Scikit-learn – PCA](https://scikit-learn.org/stable/modules/generated/sklearn.decomposition.PCA.html)
- [Scikit-learn – K-Means](https://scikit-learn.org/stable/modules/generated/sklearn.cluster.KMeans.html)
- [Scikit-learn – Gaussian Mixture](https://scikit-learn.org/stable/modules/generated/sklearn.mixture.GaussianMixture.html)
- [Scikit-learn – Spectral Clustering](https://scikit-learn.org/stable/modules/generated/sklearn.cluster.SpectralClustering.html)
