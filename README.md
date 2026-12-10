# Netflix Movies and TV Shows Clustering

Unsupervised ML + NLP project: EDA, hypothesis tests, TF-IDF, and three clustering models
(K-Means, Hierarchical, DBSCAN) on 7,787 Netflix titles.

## Key findings
- Movies are 69% of the catalogue and TV shows 31%
- TV's share of new titles rose from 25.5% (2018) to 34.7% (2020), but movies still lead
- India is movie-driven (7.6% TV); South Korea (74%) and Japan (64%) are TV-driven
- K-Means (k=10) gave the best clusters (silhouette 0.127). Hierarchical scored 0.093.
  DBSCAN failed: 86% of titles fell into one cluster.

## What is inside
- `Netflix_Clustering_Submission.ipynb`: full notebook with charts and outputs
- `NETFLIX MOVIES AND TV SHOWS CLUSTERING.csv`: dataset

## Links
- Colab: https://colab.research.google.com/drive/1LzLBsNKUbGPfBjF8Qv7b9CU6otJRsJi4
- Video walkthrough: https://youtu.be/9TlGydFQrkM

## Tech
Python, pandas, scikit-learn, seaborn, SciPy

## Dataset
Netflix titles from Flixable (public dataset).
