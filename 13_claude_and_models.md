# Claude and Model Selection

OpenClaw is model-agnostic. You can plug in models from Anthropic, OpenAI, Google, or other providers. This document focuses on Anthropic Claude and considerations when integrating different models.

## Integrating Claude

Anthropic’s Claude models (Haiku, Sonnet, Opus) are fully supported. To configure:

```yaml
models:
  default: anthropic/sonnet
  anthopic:
    apiKey: { ref: { env: ANTHROPIC_API_KEY } }
```

Set `default` to the desired model. Use model overrides for specific tasks in `agents.md` or `subagents spawn` commands.

## Comparison of Models

The DataCamp article notes that OpenClaw has persistent memory and can access a wide range of tools, while Claude Code (Anthropic’s built-in environment) is more secure but resets memory between sessions【731297139257170†L296-L317】. Consider the trade-offs:

- **OpenClaw + Claude**: Offers flexibility and autonomy but requires careful security and setup. You handle your own environment and secrets.
- **Claude Code**: Managed by Anthropic; easier to use but limited in integrations and persistent memory【731297139257170†L262-L276】.

## Model Selection Tips

- Use **Haiku** for summarisation and simple classification. It is fast and cheap.
- Use **Sonnet** for general reasoning and daily tasks.
- Use **Opus** for complex code generation, multi-step reasoning, or tasks requiring high context windows.

You can also integrate models like GPT‑4 or Google Gemini by configuring the corresponding API keys in the models section and selecting them in your agent’s configuration. Always consider cost, context window size, and latency.

## Fallbacks and Error Handling

Configure fallback models in case your preferred model is unavailable. Use the `models.fallback` option to specify a secondary model. Monitor API quotas and handle `RateLimitError` responses gracefully.

By carefully selecting and configuring models, you ensure that your agent delivers the right performance and stays within budget.
