# Supervised Learning

## What is it?
Supervised learning uses labeled examples to learn a mapping from inputs to targets.

## Topics to learn
Regression predicts numeric values. Classification predicts categories. Study linear/logistic regression, k-NN, trees, random forests, and boosting concepts.

## Engineering notes
Choose algorithms based on data, interpretability, scale, and baseline performance—not popularity alone.

## Example / mental model
```python
from sklearn.linear_model import LogisticRegression

model = LogisticRegression(max_iter=1000)
model.fit(X_train, y_train)
predictions = model.predict(X_test)
```

## Practice task
Compare logistic regression and a decision tree on the same classification split.

## Check your understanding
Why is logistic regression used for classification despite its name?

## Completion checklist
- [ ] I can explain this without reading the page.
- [ ] I implemented a small example.
- [ ] I tested at least one edge or failure case.
- [ ] I wrote down one limitation or trade-off.
