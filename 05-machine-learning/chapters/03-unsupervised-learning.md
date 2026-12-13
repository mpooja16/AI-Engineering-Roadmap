# Unsupervised Learning

## What is it?
Unsupervised methods look for structure in data without a provided target label.

## Topics to learn
Clustering, k-means, distance measures, scaling, PCA intuition, anomaly detection, and cluster validation.

## Engineering notes
Clusters are not automatically meaningful categories. Validate stability and interpretability with domain context.

## Example / mental model
```python
from sklearn.cluster import KMeans

model = KMeans(n_clusters=3, random_state=42, n_init="auto")
labels = model.fit_predict(X_scaled)
```

## Practice task
Cluster a public dataset and describe what the clusters do and do not mean.

## Check your understanding
Why does feature scaling often matter for distance-based algorithms?

## Completion checklist
- [ ] I can explain this without reading the page.
- [ ] I implemented a small example.
- [ ] I tested at least one edge or failure case.
- [ ] I wrote down one limitation or trade-off.
