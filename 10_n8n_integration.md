# n8n Integration

n8n is an open-source workflow automation tool. Combining n8n with OpenClaw lets you delegate deterministic workflows to a visual builder while keeping your agent lean. This document explains the integration pattern.

## Why Use n8n?

- **Deterministic workflows**: n8n excels at step-by-step flows where each step is clearly defined. Use it for data extraction, transformations, and API calls.
- **Credential isolation**: Store API keys in n8n credentials; your agent only calls a webhook, reducing exposure【516825096303747†L338-L369】.
- **Observability**: n8n provides a GUI to monitor workflow runs and debug issues【516825096303747†L371-L383】.
- **Scalability**: n8n can run on separate hardware and handle heavy workloads without impacting the LLM budget.

## Integration Pattern

1. **Design a Workflow**: Write a natural language plan for the task (e.g., "create a Trello board and invite members"). Ask the agent to convert the plan into a workflow of API steps【516825096303747†L338-L369】.
2. **Implement in n8n**: In the n8n editor, create the workflow matching the plan. Add credential nodes and transformations.
3. **Lock and Test**: Once the workflow works, lock it to prevent modifications. Save the webhook URL.
4. **Call from OpenClaw**: Use the `http` tool or a dedicated n8n tool to call the webhook with appropriate parameters. Handle the response and update memory.

## Setup Options

- **Pre-configured stack**: Use the official `openclaw/n8n` container that runs alongside the gateway【516825096303747†L431-L440】.
- **Manual deployment**: Install n8n separately on another server or use the hosted version. Add network rules to allow HTTP calls.

## Comparison with Zapier and IFTTT

OpenClaw is agentic; it decides when and how to run tasks based on context. n8n is deterministic; it runs flows triggered by explicit calls. Use them together: let the agent orchestrate high-level strategy while n8n handles API plumbing【719727268298457†L260-L274】【719727268298457†L344-L373】.

By combining n8n with OpenClaw, you get the best of both worlds: creative reasoning and robust automation.
