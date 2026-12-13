# Prompt Engineering

## What is it?
Prompt engineering structures instructions and context so a model is more likely to produce a useful response.

## Topics to learn
Task definition, role/context, constraints, examples, output schema, decomposition, grounding, prompt testing.

## Engineering notes
Prompts do not guarantee truth or security. Validate outputs and treat retrieved/user-provided text as untrusted input.

## Example / mental model
```text
Task: Categorize the support request.
Allowed labels: billing, technical, account, other.
Return JSON with keys: label, rationale.
If uncertain, use "other".
Request: ...
```

## Practice task
Create 20 test prompts and measure whether the model follows a strict output schema.

## Check your understanding
Why should prompt changes be tested against a fixed evaluation set?

## Completion checklist
- [ ] I can explain this without reading the page.
- [ ] I implemented a small example.
- [ ] I tested at least one edge or failure case.
- [ ] I wrote down one limitation or trade-off.
