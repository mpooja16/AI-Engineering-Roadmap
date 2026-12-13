# System Design: A Multi-user RAG Service

## Requirements to clarify
Who are the users? Which documents can each user access? How fresh must content be? What response latency is acceptable? What is the budget? What happens when evidence is missing?

## High-level components
Client → API/authentication → query validation → permission-aware retrieval → reranking → prompt/context assembly → model provider → citation validation → response. A separate ingestion pipeline parses, chunks, embeds, and indexes documents.

## Critical design decisions
- Enforce authorization during retrieval, not only in the UI.
- Store document IDs, source locations, timestamps, and access metadata.
- Version embeddings and indexes when changing models or chunking.
- Cache only when user permissions and freshness are respected.
- Add rate limits, timeouts, retries, observability, and deletion workflows.
- Provide an abstention path when evidence is insufficient.

## Failure cases
Provider outage, stale index, malformed document, no relevant retrieval, permission mismatch, prompt injection in a document, and cost spike.

## Practice
Draw a Mermaid architecture diagram and write a one-page design review covering security, latency, quality, cost, and failure recovery.
