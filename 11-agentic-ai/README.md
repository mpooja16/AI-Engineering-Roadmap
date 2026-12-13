# Agentic AI

## Purpose
This module is part of the AI Engineering Roadmap. Learn the fundamentals before depending on frameworks or copying complete solutions.

## Topics to study
1. Agent versus chatbot versus workflow; identify when an agent is actually necessary.
2. Agent loop: observe, reason, select tool, act, inspect result, stop or continue.
3. Tool/function calling, schemas, validation, permissions, and tool error handling.
4. State, short/long-term memory concepts, planning, checkpoints, and bounded execution.
5. Single-agent workflows, multi-agent patterns, delegation, and coordination trade-offs.
6. Human-in-the-loop approvals, maximum steps, budgets, timeouts, sandboxing, audit logs.
7. MCP concepts: hosts, clients, servers, tools, resources, prompts, and security boundaries.
8. Agent evaluation: task success, tool correctness, trajectory quality, safety, latency, cost.

## Tools to explore
LangGraph, LangChain, CrewAI, AutoGen (compare before choosing), MCP SDKs

## Practical project
Build a research assistant that searches approved sources, summarizes evidence, and asks for approval before external actions.

## Completion checklist
- [ ] Explain the main concepts in your own words.
- [ ] Write and run code without blindly copying a tutorial.
- [ ] Test normal cases, edge cases, and failure cases.
- [ ] Document setup, usage, results, and limitations.
- [ ] Commit your work to GitHub with a meaningful message.

## Expected outcome
Build a bounded, observable agent and explain why each tool and safeguard exists.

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

## Detailed chapter notes

- [Agent Fundamentals](./chapters/01-agent-fundamentals.md)
- [Tools and Function Calling](./chapters/02-tools-and-function-calling.md)
- [State, Memory, and Workflows](./chapters/03-state-memory-and-workflows.md)
- [Multi-Agent Systems and MCP](./chapters/04-multi-agent-and-mcp.md)
- [Agent Evaluation and Security](./chapters/05-agent-evaluation-and-security.md)

## How to study this module

Read the chapter notes in order. For each chapter, complete the practice task, write a short explanation in your own words, and commit your implementation. Do not move on just because you watched a lesson—move on when you can explain and apply the concept.
