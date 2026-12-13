# AI System Design

## Purpose
This module is part of the AI Engineering Roadmap. Learn the fundamentals before depending on frameworks or copying complete solutions.

## Topics to study
1. Requirements: users, workload, quality targets, latency, availability, and budget.
2. Architecture diagrams, API boundaries, data flow, synchronous/asynchronous processing.
3. Caching, queues, background jobs, retries, idempotency, and rate limiting.
4. Model routing, fallback strategies, batching, streaming, and token/cost optimization.
5. RAG architecture at scale: ingestion pipelines, indexing, permissions, freshness.
6. Agent architecture: tool boundaries, state persistence, approvals, observability.
7. Security: threat modeling, prompt injection, data leakage, access control, auditability.

## Tools to explore
Mermaid, Redis, Kafka concepts, PostgreSQL, Docker, cloud architecture tools

## Practical project
Write a design document for a multi-user document assistant, including architecture, risks, costs, and failure handling.

## Completion checklist
- [ ] Explain the main concepts in your own words.
- [ ] Write and run code without blindly copying a tutorial.
- [ ] Test normal cases, edge cases, and failure cases.
- [ ] Document setup, usage, results, and limitations.
- [ ] Commit your work to GitHub with a meaningful message.

## Expected outcome
Defend design choices and discuss trade-offs instead of naming tools alone.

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

## Detailed notes and checklists

- [Designing A Rag Service](./designing-a-rag-service.md)
