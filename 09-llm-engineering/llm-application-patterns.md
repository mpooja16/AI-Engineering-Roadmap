# LLM Application Patterns

## Common patterns
- Classification and extraction with schema validation.
- Summarization with source constraints.
- Retrieval-grounded question answering.
- Tool-assisted workflows with explicit permissions.
- Human review for uncertain or consequential outputs.

## Reliability checklist
Validate inputs and outputs; set timeouts; handle rate limits; retry only when safe; record model/version/configuration; measure quality, latency, and cost; avoid logging sensitive content; keep a fallback path.

## Practice
Build a small application that classifies incoming text into a fixed set of categories. Validate the returned schema and add tests for ambiguous, empty, and adversarial inputs.
