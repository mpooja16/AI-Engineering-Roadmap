# Retrieval and Reranking

## What is it?
Retrieval selects candidate passages; reranking can reorder candidates using a more detailed relevance model.

## Topics to learn
Dense retrieval, keyword retrieval, hybrid search, filters, top-k, reranking, query rewriting, access control.

## Engineering notes
High similarity is not identical to factual relevance. Respect document permissions during retrieval.

## Example / mental model
Query → candidate retrieval → optional reranking → selected context

## Practice task
Create a small query set and inspect relevant and irrelevant retrieved chunks.

## Check your understanding
What is the difference between retrieving more candidates and reranking them?

## Completion checklist
- [ ] I can explain this without reading the page.
- [ ] I implemented a small example.
- [ ] I tested at least one edge or failure case.
- [ ] I wrote down one limitation or trade-off.
