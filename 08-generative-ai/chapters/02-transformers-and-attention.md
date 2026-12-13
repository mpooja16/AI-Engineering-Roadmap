# Transformers and Attention

## What is it?
Transformers process token representations using attention mechanisms and feed-forward layers.

## Topics to learn
Token embeddings, positional information, queries/keys/values, self-attention, multi-head attention, residual connections, normalization, decoder-only models.

## Engineering notes
Understand the conceptual data flow before memorizing equations. Different transformer variants use different attention masks and objectives.

## Example / mental model
Conceptual flow:
Token IDs → embeddings + position information → transformer blocks → output logits


## Practice task
Draw a simplified decoder-only transformer block and label its major components.

## Check your understanding
What problem does attention help solve compared with processing tokens strictly one at a time?

## Completion checklist
- [ ] I can explain this without reading the page.
- [ ] I implemented a small example.
- [ ] I tested at least one edge or failure case.
- [ ] I wrote down one limitation or trade-off.
