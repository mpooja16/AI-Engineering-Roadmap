# Fine-tuning and LLM Evaluation

## When to consider fine-tuning
Fine-tuning may help with consistent style, task-specific behavior, or domain patterns when a suitable dataset and evaluation process exist. It is not a substitute for fresh factual knowledge or retrieval when the answer depends on changing documents.

## Concepts
Supervised fine-tuning, training examples, train/validation split, overfitting, LoRA, QLoRA, quantization, checkpoints, and model cards.

## Evaluation
Create a representative test set before changing the model. Compare the base and adapted model on task quality, safety, latency, cost, and regression cases. Keep a held-out set separate from training.

## Practice
Design a tiny synthetic classification dataset and write an evaluation plan before attempting any fine-tuning run. Document compute and licensing constraints.
