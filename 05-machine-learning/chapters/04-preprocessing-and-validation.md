# Preprocessing and Validation

## What is it?
Preprocessing converts raw features into model-ready representations. Validation estimates how well choices generalize.

## Topics to learn
Missing values, categorical encoding, scaling, pipelines, cross-validation, hyperparameter tuning, class imbalance.

## Engineering notes
Fit transforms only on training data. Use pipelines to reduce leakage. Use stratification when appropriate.

## Example / mental model
```python
from sklearn.compose import ColumnTransformer
from sklearn.pipeline import Pipeline
from sklearn.impute import SimpleImputer
from sklearn.preprocessing import StandardScaler, OneHotEncoder
```

## Practice task
Build a preprocessing pipeline for numeric and categorical columns.

## Check your understanding
Why should preprocessing be fitted inside each cross-validation fold?

## Completion checklist
- [ ] I can explain this without reading the page.
- [ ] I implemented a small example.
- [ ] I tested at least one edge or failure case.
- [ ] I wrote down one limitation or trade-off.
