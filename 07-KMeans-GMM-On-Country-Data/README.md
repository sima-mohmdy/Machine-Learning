# Country Clustering for Humanitarian Aid

## Overview
This project applies unsupervised learning techniques to group countries based on their socio-economic, health, and demographic indicators.

The main objective is to identify groups of countries with similar characteristics and explore how clustering results can help identify countries that may need humanitarian assistance.

## Dataset
The project uses the **Country Data** dataset, containing 167 countries and 9 numerical features:

- Child Mortality
- Exports
- Health
- Imports
- Income
- Inflation
- Life Expectancy
- Total Fertility
- GDP per Capita

The country name was excluded from the clustering process because it is an identifier rather than a numerical feature.

## Preprocessing
- Checked missing values and duplicate records.
- Examined feature correlations using a correlation matrix.
- Retained all numerical features.
- Applied StandardScaler to normalize feature scales.

## Clustering Algorithms

### 1. K-Means
- Used the Elbow Method and Silhouette Score to determine the optimal number of clusters.
- Selected 4 clusters.
- Assigned each country to a cluster.
- Visualized clusters using pairwise scatter plots of three selected features.

### 2. Gaussian Mixture Model (GMM)
- Used the Silhouette Score to determine the optimal number of components.
- Selected 2 components.
- Assigned each country to a cluster.
- Visualized clusters using the same three feature pairs.

## Results

| Metric | K-Means | GMM |
|:---|---:|---:|
| Number of Clusters | 4 | 2 |
| Silhouette Score | 0.3004 | 0.2520 |

### Cluster Distribution

**K-Means**

| Cluster | Countries |
|:---:|---:|
| 0 | 3 |
| 1 | 48 |
| 2 | 86 |
| 3 | 30 |

**GMM**

| Cluster | Countries |
|:---:|---:|
| 0 | 63 |
| 1 | 104 |

## Conclusion
Both algorithms identified groups of countries with similar characteristics.

K-Means achieved a higher Silhouette Score than GMM, suggesting better cluster separation according to this metric. However, the two algorithms produced different cluster structures.

Further examination of the characteristics of each cluster is necessary to identify countries that may require humanitarian assistance.

## Technologies
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab
