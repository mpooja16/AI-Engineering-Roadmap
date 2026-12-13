# Tools and Function Calling

## What is it?
Tool calling lets a model request a structured operation that application code executes. The model does not automatically gain permission to perform arbitrary actions.

## Topics to learn
Tool schemas, argument validation, allowlists, authorization, execution, result formatting, retries, idempotency.

## Engineering notes
Validate every argument server-side. Never trust model-generated tool arguments as authorization.

## Example / mental model
Model tool request → schema validation → permission check → execute → sanitize result → return to model

## Practice task
Create a calculator tool and a read-only search tool with input validation.

## Check your understanding
Why must the application validate tool arguments even if the model returns valid JSON?

## Completion checklist
- [ ] I can explain this without reading the page.
- [ ] I implemented a small example.
- [ ] I tested at least one edge or failure case.
- [ ] I wrote down one limitation or trade-off.
