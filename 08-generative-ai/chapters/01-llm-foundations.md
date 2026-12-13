# LLM Foundations

## What is it?
A large language model is trained to model token sequences. Many modern LLMs use transformer architectures, but model families and training methods vary.

## Topics to learn
Tokens, tokenization, embeddings, context window, pretraining, instruction tuning, inference, sampling, temperature, and model limitations.

## Engineering notes
A token is not necessarily a word. Context length is not the same as reliable memory. Model output can be plausible and wrong.

## Example / mental model
Input text → tokens → model computation → next-token probabilities → generated tokens → decoded text

## Practice task
Explain why a long prompt may consume more tokens and cost than a short prompt.

## Check your understanding
What is the difference between training and inference?

## Completion checklist
- [ ] I can explain this without reading the page.
- [ ] I implemented a small example.
- [ ] I tested at least one edge or failure case.
- [ ] I wrote down one limitation or trade-off.
