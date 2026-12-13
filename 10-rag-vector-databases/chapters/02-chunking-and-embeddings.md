# Chunking and Embeddings

## What is it?
Chunking divides documents into retrieval units. Embeddings represent text as vectors for similarity search.

## Topics to learn
Fixed-size and semantic chunking, overlap, metadata, embedding models, vector dimensions, cosine similarity, dot product.

## Engineering notes
Chunk size is a trade-off: too small can lose context; too large can add noise. Evaluate with your own corpus and queries.

## Example / mental model
Document → chunks + metadata → embedding model → vectors stored with source IDs

## Practice task
Compare two chunk sizes on a small set of questions and record retrieval quality.

## Check your understanding
Why should chunk metadata preserve source document and location?

## Completion checklist
- [ ] I can explain this without reading the page.
- [ ] I implemented a small example.
- [ ] I tested at least one edge or failure case.
- [ ] I wrote down one limitation or trade-off.
