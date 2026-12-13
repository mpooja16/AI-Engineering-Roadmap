# The ML Workflow

## What is it?
Machine learning learns patterns from data to make predictions or discover structure. A useful workflow starts with a clearly defined problem and baseline.

## Topics to learn
Problem framing, target, features, data collection, exploratory analysis, split strategy, baseline, training, validation, final test, deployment, monitoring.

## Engineering notes
Split data before fitting preprocessing. Keep the test set untouched until final evaluation. Watch for target leakage and duplicates across splits.

## Example / mental model
```python
from sklearn.model_selection import train_test_split

X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, random_state=42, stratify=y
)
```

## Practice task
Write a problem statement for predicting customer churn: target, user, cost of errors, and baseline.

## Check your understanding
What is data leakage, and how can it make test results misleading?

## Completion checklist
- [ ] I can explain this without reading the page.
- [ ] I implemented a small example.
- [ ] I tested at least one edge or failure case.
- [ ] I wrote down one limitation or trade-off.
