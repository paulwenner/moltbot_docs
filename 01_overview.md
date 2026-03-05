# Overview of OpenClaw and OpenCore

OpenClaw is an open-source AI agent framework built around the concept of giving large language models the ability to act in the world. It sits on top of OpenCore, a modular core that handles configuration, secrets management, scheduling, memory, and tool integrations. This file provides a broad overview, linking to further documentation in the rest of this collection.

## What is OpenClaw?

OpenClaw wraps a large language model in a persistent agent loop. It connects the agent to messaging channels like Telegram and Slack and exposes tools such as web browsers, file systems, email, and APIs. The agent can read and write to these tools, schedule tasks, and persist information between sessions.

- **Gateway**: A persistent process that routes messages and runs tools. Each agent lives inside a gateway and communicates via channels.
- **Agents**: The reasoning core of OpenClaw. Agents read their configuration from editable Markdown files such as `AGENTS.md`, `SOUL.md`, and `MEMORY.md`.
- **Tools**: External capabilities like browsing, email, calendar, file I/O, and custom scripts. OpenClaw registers tools and makes them available to the agent.
- **Memory**: A file-based system using daily logs and a durable `MEMORY.md` file. Memory search uses hybrid retrieval to recall relevant information.
- **Scheduling**: Cron and heartbeat systems allow tasks to run on a schedule or periodically check conditions.

## Key Benefits

- Persistent identity and context across sessions.
- Extensive integrations with chat apps, productivity tools, and cloud services.
- Ability to host locally for privacy, or deploy on a server for remote access.
- Fine-grained control over secrets through OpenCore's secrets providers.

## Referenced Documentation

For more details, see:

- The official OpenClaw architecture guide: it explains the Gateway, agent loop, and how tools are integrated【496090997247063†L80-L105】.
- The secrets management doc describing SecretRef providers and token handling【441243997639665†L167-L181】.
- Guides on memory and context storage explaining how `MEMORY.md` and daily logs work【666804408485019†L95-L110】.
- OpenClaw scheduling docs for cron and heartbeat differences【574368888171861†L181-L211】【472710781070005†L144-L174】.

## Further Reading

Consult the other Markdown files in this documentation set:

1. **Architecture** – deeper dive into gateway design and agent loop.
2. **Installation** – step-by-step instructions for setting up OpenClaw.
3. **Secrets Management** – how to store API keys securely.
4. **Memory and Context** – how OpenClaw persists knowledge across sessions.
5. **Efficiency and Cost** – optimising your agent to reduce token burn.
6. **Scheduling and Automation** – using cron and heartbeat effectively.
7. **Sub-Agents** – parallelising work with sub-agents.
8. **Browser Integration** – using the managed browser for web automation.
9. **n8n Integration** – delegating tasks to n8n workflows.
10. **Hosting and Deployment** – running OpenClaw on your own infrastructure.
11. **Security Best Practices** – locking down your deployment.
12. **Claude and Models** – selecting models and integrating with Anthropic Claude.
13. **Personality and Identity** – customising SOUL.md and AGENTS.md.
14. **Integrations and Use Cases** – catalog of supported services.
15. **Antigravity Considerations** – warnings about using OpenClaw with third-party services like Google Antigravity.

By reading these files, you'll gain a comprehensive understanding of how to build, configure, and operate your own OpenClaw agents.
