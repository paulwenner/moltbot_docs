# Architecture

OpenClaw's architecture revolves around a Gateway that manages messages, secrets, tools, memory, and scheduling. Agents run inside this Gateway and interact with the world through tools. This section dives into the core design patterns and internal loops.

## Gateway and Agent Loop

The Gateway acts as the orchestrator. It binds to messaging channels, loads configuration from YAML and Markdown files, and runs the agent loop. Each iteration of the loop includes:

- Loading the latest system and user files (`AGENTS.md`, `SOUL.md`, `MEMORY.md`).
- Receiving incoming messages from channels (e.g., Telegram, Slack) and pushing them into the agent context.
- Invoking the model to think, respond, or call tools.
- Executing tool calls through safe wrappers and returning results to the model.
- Writing memory logs and updating durable files.

## Tools and Integration

Tools are functions that the agent can call. They are registered at startup. Each tool defines a JSON schema for inputs and outputs. When the agent calls a tool, the Gateway validates parameters, executes the function, and returns the result.

Common built-in tools include:

- **browser**: Launches a managed browser and performs actions (open page, click, type, snapshot). The managed profile isolates agent browsing from the user's personal browser【73166012853139†L144-L164】.
- **cron**: Schedules tasks to run at specific times or intervals【574368888171861†L181-L211】.
- **memory_search**: Searches memory files using hybrid retrieval【666804408485019†L95-L110】.
- **subagents**: Spawns sub-agents for parallel tasks.

## Event Loop Steps

1. **Preflight** – The Gateway loads configuration, secrets, and agent definitions. It creates or updates tool instances.
2. **Message Ingestion** – Incoming messages from chat channels are appended to the session buffer.
3. **Context Assembly** – The agent assembles context: system prompts, recent messages, memory retrievals, and tool results. Session caching helps reuse tokens across rounds.
4. **Model Invocation** – The agent sends the assembled context to the LLM. The model returns a reply, optionally containing tool calls.
5. **Tool Execution** – The Gateway executes tool calls sequentially, capturing outputs. It pushes results back into the context for the model to continue reasoning.
6. **Memory Flush** – When the context size approaches the limit, the Gateway triggers a memory flush, writing important facts to long-term memory【666804408485019†L144-L170】.
7. **Output Delivery** – The final reply is sent to the user via the channel.

## Extensibility

OpenCore allows for custom tools and plugins:

- **Secret Providers** – Use environment variables, files, or exec commands to resolve secrets securely【441243997639665†L229-L296】.
- **Memory Backends** – Replace the default file-based memory with other storage systems, such as vector databases or QMD【872710123170243†L177-L234】.
- **External Integrations** – Connect to n8n, Zapier, or other workflow engines to delegate complex workflows【516825096303747†L338-L369】.

Understanding this architecture helps you debug your agent and extend functionality. Refer to the official architecture guide for diagrams and further explanation【496090997247063†L114-L139】.
