# Model APIs and Safety

## What is it?
Model APIs let applications send inputs to hosted models and receive generated outputs.

## Topics to learn
Authentication, SDKs, messages, streaming, structured outputs, tool calls, timeouts, retries, rate limits, logging, privacy.

## Engineering notes
Store keys in environment variables or secret managers. Do not log secrets or sensitive prompts. Check provider retention and usage terms.

## Example / mental model
```python
import os
# Read credentials from environment; never paste a real key into source control.
api_key = os.environ.get("MODEL_API_KEY")
if not api_key:
    raise RuntimeError("Set MODEL_API_KEY in your environment")
```

## Practice task
Build an API wrapper that handles timeout, rate-limit, and malformed-response cases.

## Check your understanding
What should your application do when a model provider is unavailable?

## Completion checklist
- [ ] I can explain this without reading the page.
- [ ] I implemented a small example.
- [ ] I tested at least one edge or failure case.
- [ ] I wrote down one limitation or trade-off.
