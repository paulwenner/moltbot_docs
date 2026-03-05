# Personality and Identity

OpenClaw agents have a configurable personality and identity defined in Markdown files. Editing these files tailors how your agent speaks and behaves.

## Core Files

- **AGENTS.md**: Defines the system prompt, role, and default behaviour of the agent. It contains sections like `## Name`, `## Description`, `## Behavior`, `## Tools`. Use this file to instruct the agent on how to act and what tools to call.
- **SOUL.md**: Provides the agent’s personality, values, and voice. It might say, "Speak plainly, crack occasional jokes, and don’t be a corporate drone"【445768238405750†L14-L32】. You can add rules like "If you don’t know how, search for it and try three approaches"【459978821420904†L96-L127】.
- **IDENTITY.md**: Stores factual information about the agent’s persona (name, company, mission) and is used for self-reference【459978821420904†L137-L152】.
- **USER.md**: Contains facts about you – your name, company, goals, preferences – that the agent can use to personalise responses【459978821420904†L156-L173】.
- **TOOLS.md**: Lists available tools, what they do, and when to call them【459978821420904†L177-L200】.
- **MEMORY.md**: Durable memory; see the memory file for details【459978821420904†L206-L210】.

## Customising Personality

The SOUL system encourages you to inject life into your agent. Instead of generic phrases like "I’d be happy to help," instruct it to use strong opinions and natural wit【445768238405750†L14-L32】. Use the `figure out` directive to force the agent to research unknown topics and attempt solutions before giving up【459978821420904†L96-L127】.

## Setting Boundaries

Define what the agent should not do: avoid financial transactions, respect user privacy, and ask for confirmation before taking actions that alter data. Boundaries go into AGENTS.md under a `## Boundaries` section【459978821420904†L96-L127】.

## Version Control

Use Git to version your agent files. Commit each change with a message explaining the intent. This allows you to roll back experiments and track how your agent evolves【459978821420904†L96-L127】.

Customising these files transforms OpenClaw from a generic chatbot into a personalised digital coworker.
