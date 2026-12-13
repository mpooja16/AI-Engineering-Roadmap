# Metrics and Error Analysis

## What is it?
Metrics quantify different aspects of model behavior. No single metric is best for every problem.

## Topics to learn
Confusion matrix, precision, recall, F1, ROC-AUC, PR-AUC, MAE, MSE, RMSE, calibration, threshold selection.

## Engineering notes
For imbalanced classes, accuracy can hide poor minority-class performance. Select thresholds based on error costs.

## Example / mental model
```python
from sklearn.metrics import classification_report, confusion_matrix
print(confusion_matrix(y_test, predictions))
print(classification_report(y_test, predictions))
```

## Practice task
Explain which error is more costly in a fraud or medical-screening example and select metrics accordingly.

## Check your understanding
When might precision matter more than recall, and vice versa?

## Completion checklist
- [ ] I can explain this without reading the page.
- [ ] I implemented a small example.
- [ ] I tested at least one edge or failure case.
- [ ] I wrote down one limitation or trade-off.
