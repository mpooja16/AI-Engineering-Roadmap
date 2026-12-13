# RAG Pipeline

## What is it?
Retrieval-augmented generation retrieves relevant external information and supplies it to a generative model as context.

## Topics to learn
Ingestion, parsing, chunking, metadata, embedding, indexing, query embedding, retrieval, context assembly, generation, citations.

## Engineering notes
RAG can improve grounding but does not guarantee correctness. Source quality, retrieval quality, and prompt design all matter.

## Example / mental model
Question → retrieve relevant chunks → assemble context → generate answer → show source references

## Practice task
Build a small retrieval demo over five text documents before connecting an LLM.

## Check your understanding
Which RAG stage would you inspect if the correct document is never retrieved?

## Completion checklist
- [ ] I can explain this without reading the page.
- [ ] I implemented a small example.
- [ ] I tested at least one edge or failure case.
- [ ] I wrote down one limitation or trade-off.
