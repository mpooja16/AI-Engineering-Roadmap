# Agent Fundamentals

## What is it?
An agentic system uses a model to choose actions within a workflow. Not every task needs an agent; a deterministic workflow is often simpler and more reliable.

## Topics to learn
Agent vs chatbot vs workflow, observe/decide/act loop, tools, state, stopping conditions, autonomy levels.

## Engineering notes
Give agents only the tools and permissions they need. Bound steps, time, and cost. Use human approval for consequential actions.

## Example / mental model
User goal → model proposes action → policy validates → tool executes → result observed → stop or continue

## Practice task
Design a read-only research agent before allowing any write or external action.

## Check your understanding
When is a fixed workflow better than an autonomous agent?

## Completion checklist
- [ ] I can explain this without reading the page.
- [ ] I implemented a small example.
- [ ] I tested at least one edge or failure case.
- [ ] I wrote down one limitation or trade-off.
