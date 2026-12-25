# E-commerce Customer Segmentation System

Grouping customers by their behaviour using unsupervised learning.

## Problem

Businesses often send the same offer to every customer, even though customers earn, spend and respond very differently. This project looks for groups of similar customers so that offers can be better targeted.

## Dataset

`smartcart_customers.csv`: 2,240 customers and 22 columns, including income, education, marital status, children, product spending, purchase channels, web visits and campaign response.

## Workflow

1. Data cleaning and missing value check
2. Feature engineering (age, customer tenure, total spending, total children)
3. Outlier removal (2,236 customers remain)
4. Correlation analysis
5. Encoding and feature scaling
6. PCA to 3 components for clustering and visualisation
7. Studying K with the elbow method and silhouette score
8. K-Means and Agglomerative Clustering (Ward linkage) with 4 clusters
9. Cluster profiling

## Results

Segment averages from Agglomerative Clustering:

| Cluster | Income | Total spending | Campaign response | Profile |
|---|---|---|---|---|
| 0 | ~39.7k | ~222 | ~8% | Lower income, low spending |
| 1 | ~72.8k | ~1,237 | ~17% | High income, high spending |
| 2 | ~37.0k | ~166 | ~14% | Lower income, lowest spending |
| 3 | ~70.7k | ~1,190 | ~32% | High income, high spending, most responsive |

Clusters 1 and 3 spend about the same, but cluster 3 responds to campaigns about twice as often.

## Possible uses

- Target campaigns at the more responsive segment
- Design budget offers for lower-spending segments
- Offer loyalty rewards to high-spending customers

## Limitations

- The 3 PCA components keep only about 45% of the variance.
- The elbow method suggested K=4, while the silhouette score was higher for K=5 and above.
- The business ideas above have not been tested with real campaigns.

## Tech stack

Python, Pandas, Matplotlib, Seaborn, Scikit-learn, Kneed, Jupyter Notebook

## How to run

```bash
pip install pandas matplotlib seaborn scikit-learn kneed notebook
jupyter notebook
```

Keep `smartcart_customers.csv` in the same folder as the notebook, then run all cells.

## Author

M. Hamza Hussain ([git-mhamza-hub](https://github.com/git-mhamza-hub))