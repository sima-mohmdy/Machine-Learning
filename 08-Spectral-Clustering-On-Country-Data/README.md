# Spectral Clustering on Country Dataset

## Overview
This project implements **Spectral Clustering** on the Country Dataset using two approaches:

- **From Scratch:** Implementing Spectral Clustering manually using a K-Nearest Neighbors (KNN) graph, graph Laplacian, eigenvalue decomposition, and K-Means.
- **Scikit-learn:** Applying the built-in `SpectralClustering` algorithm from Scikit-learn.

The goal is to group countries based on their socioeconomic characteristics and compare the results of both implementations.

## Dataset
The dataset contains information about 167 countries and 9 numerical features, including:

- Child Mortality
- Exports
- Health
- Imports
- Income
- Inflation
- Life Expectancy
- Total Fertility
- GDP per Capita

## Methodology

### 1. Data Preprocessing
- Removed the country name column for clustering.
- Scaled numerical features.
- Prepared the dataset for clustering.

### 2. Spectral Clustering From Scratch
- Constructed a KNN graph with 10 neighbors.
- Computed the unnormalized graph Laplacian.
- Performed eigenvalue and eigenvector decomposition.
- Applied K-Means to the selected eigenvectors.
- Evaluated different numbers of clusters using the Silhouette Score.

### 3. Scikit-learn Implementation
- Used `SpectralClustering` with `nearest_neighbors` affinity.
- Set the number of neighbors to 10.
- Evaluated cluster counts from 2 to 10 using the Silhouette Score.
- Selected the optimal number of clusters.

### 4. Visualization and Analysis
- Visualized clusters using PCA.
- Created pairwise scatter plots using Income, Child Mortality, and Life Expectancy.
- Analyzed cluster distributions and socioeconomic characteristics.

## Results

### Comparison of Implementations

| Evaluation Metric | From Scratch | Scikit-learn |
|:---|---:|---:|
| Optimal Number of Clusters | 3 | 3 |
| Silhouette Score | 0.2925 | 0.2840 |

### Cluster Distribution

| Cluster | From Scratch | Scikit-learn |
|:---|---:|---:|
| 0 | 100 | 100 |
| 1 | 25 | 24 |
| 2 | 42 | 43 |

### Cluster Interpretation

- **Cluster 0:** Countries with moderate income, relatively low child mortality, and relatively high life expectancy.
- **Cluster 1:** Countries with high income, very low child mortality, and high life expectancy.
- **Cluster 2:** Countries with low income, high child mortality, and low life expectancy.

## Conclusion

Both implementations identified **3 clusters** as the optimal number of groups.

The From Scratch implementation achieved a Silhouette Score of **0.2925**, while the Scikit-learn implementation achieved **0.2840**.

The results indicate that both approaches produced similar clustering structures and socioeconomic profiles. The From Scratch implementation achieved a slightly higher Silhouette Score, although the difference was small.

**Note:** The two implementations use different Laplacian normalization approaches. The From Scratch implementation uses an unnormalized graph Laplacian, while Scikit-learn uses a normalized Laplacian internally. Therefore, their results are similar but not expected to be exactly identical.

## Technologies Used
- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- SciPy

## Repository Contents
- `Spectral_Clustering_Country_Dataset.ipynb` – Jupyter Notebook containing the implementation, evaluation, visualization, and comparison of both approaches.
- `Country-data.csv` – Dataset used for clustering (if included in the repository).

## References
- [Scikit-learn – Spectral Clustering](https://scikit-learn.org/stable/modules/generated/sklearn.cluster.SpectralClustering.html)
- [Kaggle – Country Dataset](https://www.kaggle.com/datasets/rohan0301/unsupervised-learning-on-country-data)
