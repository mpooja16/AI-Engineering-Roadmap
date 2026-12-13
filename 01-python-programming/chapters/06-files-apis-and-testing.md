# Files, APIs, and Testing

## What is it?
Programs commonly exchange information through files and network APIs. Tests verify behavior as code changes.

## Topics to learn
Path handling, CSV/JSON, HTTP methods, status codes, requests, environment variables, unit tests, fixtures.

## Engineering notes
Never hardcode secrets. Handle network failures and validate API responses. Test pure functions first.

## Example / mental model
```python
import json
from pathlib import Path

payload = {"topic": "AI", "complete": False}
Path("progress.json").write_text(json.dumps(payload, indent=2))
```

## Practice task
Read a JSON configuration file and test missing/invalid fields.

## Check your understanding
What is the difference between a unit test and an integration test?

## Completion checklist
- [ ] I can explain this without reading the page.
- [ ] I implemented a small example.
- [ ] I tested at least one edge or failure case.
- [ ] I wrote down one limitation or trade-off.
