# Sub‑Agents and Parallelisation

Sub-agents allow OpenClaw to perform tasks in parallel. Each sub-agent has its own session, context window, and model configuration. This document explains how to spawn, manage, and use sub-agents.

## What are Sub‑Agents?

A sub-agent is a background run of the agent in its own environment. It is spawned from the main agent via the `/subagents spawn` command or programmatically through the subagents tool. It has its own conversation ID and context, but it inherits the parent’s files and configuration【668632931354739†L34-L44】.

## Managing Sub‑Agents

Use the `/subagents` command to manage them:

- `/subagents list` – Show all active sub-agents【668632931354739†L56-L80】.
- `/subagents stop <id>` – Terminate a sub-agent【668632931354739†L56-L80】.
- `/subagents log <id>` – View the message log for a sub-agent【668632931354739†L56-L80】.
- `/subagents info <id>` – Display status and configuration【668632931354739†L56-L80】.
- `/subagents send <id> "message"` – Send a message to the sub-agent【668632931354739†L56-L80】.

You can also spawn sub-agents in code using the SDK.

## Use Cases

Sub‑agents excel at tasks that would otherwise block the main session. Examples include:

- **Research fan-out**: Spawn multiple sub-agents to research different topics simultaneously【668632931354739†L104-L129】.
- **Content generation**: Parallelise blog post creation or code generation across multiple sub-agents.
- **Data pipelines**: Ingest data from various sources concurrently and aggregate results.
- **Monitoring**: Run a long‑running monitoring agent that checks a website or stock price and reports back【668632931354739†L104-L129】.

## Constraints

- Sub‑agents cannot spawn their own sub-agents (no nested fan-outs)【668632931354739†L140-L144】.
- Each sub-agent has an isolated context; it does not share memory with the parent unless you explicitly write to shared files【668632931354739†L145-L147】.
- Sub‑agents increase cost; use cheaper models for simple tasks【668632931354739†L160-L167】.

## Best Practices

- Name your sub-agents meaningfully (e.g., `Cipher` for coding tasks, `Scout` for research).
- Specify the model and tools at spawn time to control cost and capabilities.
- Monitor sub-agents and terminate them when they finish to release resources.

Sub‑agents unlock parallelisation and concurrency, making your OpenClaw deployment more powerful.
