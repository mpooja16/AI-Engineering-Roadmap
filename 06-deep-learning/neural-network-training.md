# Neural Network Training

## Main components
A neural network contains layers of parameterized transformations and nonlinear activation functions. A loss function measures prediction error for a training objective.

## Training loop
1. Load a batch.
2. Run a forward pass.
3. Compute the loss.
4. Calculate gradients with backpropagation.
5. Update parameters with an optimizer.
6. Repeat across batches and epochs.
7. Evaluate on data not used for fitting.

## Terms
- Epoch: one pass through the training dataset.
- Batch: a subset used for one parameter update.
- Learning rate: controls update size.
- Optimizer: applies parameter updates using gradients.
- Regularization: techniques that discourage undesirable complexity or overfitting.

## Practice
Train a small classifier and plot training versus validation loss. Identify whether the model is underfitting or overfitting and test one intervention.
