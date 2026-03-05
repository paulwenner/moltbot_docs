# Efficiency and Cost Optimisation

OpenClaw agents interact with language models that bill per token. Without optimisation, costs can spiral. This file outlines why agents consume tokens and how to reduce usage.

## Why Agents Burn Tokens

An article analysing token consumption identified several culprits【482608063507515†L72-L81】:

1. **Context accumulation**: Sessions accumulate previous messages and tool results, increasing context size.
2. **Tool outputs**: Full HTML pages or CSV results may be pasted into context instead of summaries.
3. **System prompt repetition**: Repeating system and tool descriptions in every round wastes space.
4. **Multi-round reasoning**: Some tasks require iterative reasoning, causing multiple LLM calls.
5. **Model selection**: Using Opus for simple tasks is overkill; cheaper models suffice【482608063507515†L166-L178】.
6. **Heartbeat misconfiguration**: Frequent heartbeats can wake the agent unnecessarily.

## Optimisation Strategies

- **Session resets**: Start a new session for each major task to avoid carrying unnecessary context.
- **Isolate large outputs**: Save tool results to files or memory and provide references instead of raw content.
- **Model tiering**: Use a cheaper model (e.g., Haiku) for non-critical tasks and reserve expensive models (e.g., Opus) for complex reasoning【482608063507515†L166-L178】. Example configuration:
  ```yaml
  models:
    default: anthropic/haiku
    overrides:
      code: anthropic/copus
  ```
- **Reduce heartbeats**: Increase the heartbeat interval or disable heartbeats when not needed.
- **Prompt caching**: Save system and tool prompts in memory and reuse them across runs.
- **Hybrid search**: Use index1, QMD, or vector databases to improve memory retrieval efficiency【521349111808883†L165-L210】.
- **Delegate deterministic tasks**: Offload heavy data processing to n8n workflows or Python scripts.

## Cost Comparison

Using the model cost table, you can estimate savings:

| Model | Price (per million tokens) | Use Case |
|------|---------------------------|---------|
| **Claude Haiku** | Approx. $0.25 | Summarisation, classification |
| **Claude Sonnet** | Approx. $3.00 | General reasoning |
| **Claude Opus** | Approx. $15.00 | Complex reasoning and coding |

Switching from Opus to Haiku for mundane tasks can reduce costs by over 20×【482608063507515†L166-L178】.

## Monitoring Usage

Enable logging of token usage with `metrics.enabled: true` in the config. Review logs to identify high‑consumption tasks. Combine with sub-agent patterns to isolate expensive calls.

Being deliberate about context size and model choice keeps your OpenClaw deployment affordable.
