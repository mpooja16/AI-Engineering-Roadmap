# NLP Task Map

Common NLP tasks include text classification, sentiment analysis, named entity recognition, information extraction, semantic similarity, summarization, translation, and question answering.

## Workflow
Define labels or expected output → collect permitted data → split carefully → preprocess/tokenize → establish a baseline → train or use a pretrained model → evaluate errors → document limitations.

## Evaluation examples
Classification: precision, recall, F1. Sequence labeling: entity-level precision/recall/F1. Generation: automatic metrics can help but should be combined with human review and task-specific checks.

## Practice
Build a simple text classifier and inspect false positives and false negatives. Check whether the dataset contains duplicates or leakage.
