# RAG & Vector Databases

## Purpose
This module is part of the AI Engineering Roadmap. Learn the fundamentals before depending on frameworks or copying complete solutions.

## Topics to study
1. RAG architecture and when retrieval is preferable to fine-tuning.
2. Document ingestion, parsing, metadata, chunking, overlap, and source tracking.
3. Embedding models, vector similarity, distance metrics, and vector indexes.
4. Retrieval: semantic, keyword, hybrid, metadata filtering, reranking, query rewriting.
5. Context construction, citations, abstention, access control, and freshness.
6. Evaluation: retrieval recall/precision, answer faithfulness, relevance, latency, and cost.

## Tools to explore
FAISS, Chroma, pgvector, Pinecone/Weaviate, LangChain or LlamaIndex

## Practical project
Build a PDF/document Q&A assistant with source citations and a small evaluation set.

## Completion checklist
- [ ] Explain the main concepts in your own words.
- [ ] Write and run code without blindly copying a tutorial.
- [ ] Test normal cases, edge cases, and failure cases.
- [ ] Document setup, usage, results, and limitations.
- [ ] Commit your work to GitHub with a meaningful message.

## Expected outcome
Trace and measure ingestion, retrieval, generation, and citation quality.

## Suggested note format
For every topic, write:
- **Definition:** What is it?
- **Why:** What problem does it solve?
- **How:** How does it work?
- **Example:** A small code or real-world example.
- **Trade-offs:** When is it useful, and when is it not?
- **Practice:** One exercise you completed.
- **Questions:** What do you still need to understand?

## Learning resources
Start with the official documentation for the tool you choose. Use the resource directory in [`16-tools-resources`](../16-tools-resources/README.md) as a starting point. Check current versions, pricing, and API terms before using a service.

## Detailed chapter notes

- [RAG Pipeline](./chapters/01-rag-pipeline.md)
- [Chunking and Embeddings](./chapters/02-chunking-and-embeddings.md)
- [Retrieval and Reranking](./chapters/03-retrieval-and-reranking.md)
- [RAG Evaluation](./chapters/04-rag-evaluation.md)

## How to study this module

Read the chapter notes in order. For each chapter, complete the practice task, write a short explanation in your own words, and commit your implementation. Do not move on just because you watched a lesson—move on when you can explain and apply the concept.
