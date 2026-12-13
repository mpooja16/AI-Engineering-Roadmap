# State, Memory, and Workflows

## What is it?
State records workflow progress. Memory is information retained or retrieved across steps or sessions; its scope and privacy must be explicit.

## Topics to learn
Finite-state workflows, checkpoints, short-term state, external memory stores, summarization, persistence, human-in-the-loop.

## Engineering notes
Do not store sensitive data by default. Define retention, deletion, access, and user consent requirements.

## Example / mental model
Start → plan → tool step → checkpoint → review → next step / finish

## Practice task
Build a workflow that pauses for human approval before sending a message.

## Check your understanding
What information should be state for one run versus persistent memory?

## Completion checklist
- [ ] I can explain this without reading the page.
- [ ] I implemented a small example.
- [ ] I tested at least one edge or failure case.
- [ ] I wrote down one limitation or trade-off.
