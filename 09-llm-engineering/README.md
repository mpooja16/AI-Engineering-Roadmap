# LLM Engineering

## Purpose
This module is part of the AI Engineering Roadmap. Learn the fundamentals before depending on frameworks or copying complete solutions.

## Topics to study
1. Model selection: capability, context size, latency, cost, availability, and data policy.
2. API integration, streaming, retries, timeouts, rate limits, and error handling.
3. Prompt templates, structured output validation, schemas, and deterministic post-processing.
4. Embeddings, model inference parameters, quantization concepts, and local model serving.
5. Fine-tuning concepts: supervised fine-tuning, datasets, LoRA/QLoRA, evaluation, and when not to fine-tune.
6. LLM evaluation: golden datasets, human review, rubric-based scoring, regression tests.

## Tools to explore
Provider SDKs, Hugging Face Transformers, PEFT, Ollama, LiteLLM (optional)

## Practical project
Build a support-ticket classifier/drafter with schema validation, test cases, and cost tracking.

## Completion checklist
- [ ] Explain the main concepts in your own words.
- [ ] Write and run code without blindly copying a tutorial.
- [ ] Test normal cases, edge cases, and failure cases.
- [ ] Document setup, usage, results, and limitations.
- [ ] Commit your work to GitHub with a meaningful message.

## Expected outcome
Select a model based on evidence and make LLM behavior testable.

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

- [Llm Application Patterns](./llm-application-patterns.md)
- [Fine Tuning And Evaluation](./fine-tuning-and-evaluation.md)
