# Memory and Context

OpenClaw’s memory system enables agents to recall past conversations, facts, and user preferences across sessions. This section describes how memory is stored, searched, and managed.

## Memory Layers

OpenClaw uses a two-tier memory design【872710123170243†L147-L167】:

1. **Ephemeral (daily logs)**: Each day, conversation transcripts are written to files like `memory/2026-03-03.md`. These files capture the last 20–50 messages per conversation and provide short-term recall.
2. **Durable (`MEMORY.md`)**: Long-term knowledge and curated facts are stored here. The agent writes to `MEMORY.md` when you instruct it to remember something important.

## Memory Tools

- **memory_search**: Performs hybrid retrieval across daily logs and durable memory. It combines BM25 lexical scoring with vector similarity to surface relevant chunks【666804408485019†L144-L170】.
- **memory_get**: Retrieves a specific memory chunk by ID and returns the text.

## Automatic Memory Flush

When the agent’s context window is almost full, the Gateway triggers a pre-compaction ping. This instructs the agent to summarise the recent conversation and write salient facts to long-term memory【666804408485019†L144-L170】. Memory flush helps reduce context bloat and ensures key information survives session resets.

## Session Pruning

Session pruning removes stale tool outputs from memory to reduce token usage. It runs when a session has been idle longer than a configurable TTL (default 2 hours)【192034784995257†L85-L123】. Only tool results are pruned; conversation messages remain. If you need to preserve tool outputs, adjust `session.pruning.enabled` and `session.pruning.ttl` in the config.

## Best Practices

- Encourage the agent to write important information to `MEMORY.md`, especially tasks, project briefs, and preferences.
- Use `memory_search` before asking the model to recall a fact. Provide the search results back into the context.
- Periodically run audits of `agents.md` and `soul.md` to remove redundant instructions.
- Consider using external memory backends like Milvus or Qdrant if you have large datasets. The `memOS` plugin provides a hybrid search index that reduces token usage【288195760701230†L76-L87】.

By managing memory effectively, you keep context lean and reduce costs.
