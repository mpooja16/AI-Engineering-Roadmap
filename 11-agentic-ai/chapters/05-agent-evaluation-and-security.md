# Agent Evaluation and Security

## What is it?
Agent quality includes task success, action correctness, policy compliance, and safe stopping—not only final text quality.

## Topics to learn
Task success rate, trajectory review, tool selection accuracy, step limits, prompt injection, sandboxing, audit logs, approvals.

## Engineering notes
Treat tool outputs and retrieved content as untrusted. Separate instructions from data. Restrict file/network access and log decisions safely.

## Example / mental model
Test normal task, ambiguous task, malicious input, tool failure, timeout, and permission denial.

## Practice task
Create a test suite for an agent with malicious document content and unavailable tools.

## Check your understanding
How would you prevent an agent from following instructions embedded in a webpage?

## Completion checklist
- [ ] I can explain this without reading the page.
- [ ] I implemented a small example.
- [ ] I tested at least one edge or failure case.
- [ ] I wrote down one limitation or trade-off.
