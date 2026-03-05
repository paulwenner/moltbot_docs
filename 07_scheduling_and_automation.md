# Scheduling and Automation

Automation turns your OpenClaw agent from a reactive chatbot into a proactive assistant that works while you sleep. This document covers cron jobs, heartbeats, and automation loops.

## Cron Jobs

The `cron` tool schedules tasks at specific times. Jobs persist across restarts and wake up the agent at the desired moment【574368888171861†L229-L270】.

- **One-shot jobs**: Run once at a given date and time using `--at`. Example: remind you to call a client tomorrow at 14:00.
- **Recurring jobs**: Use `--every` or a cron expression to run repeatedly. Example: send a daily briefing at 08:00 every weekday.
- **Execution contexts**: Jobs can run in the main session (to access current context) or in an isolated session (clean context). Use `--isolated` for long-running tasks【574368888171861†L229-L270】.

Add a job via CLI:

```bash
openclaw cron add --every "1 day" --isolated -- agent.sendMorningBrief
```

Delete a job after completion with `--remove-on-success`.

## Heartbeats

Heartbeats are periodic pings that wake the agent at a fixed interval (default 30 minutes)【472710781070005†L144-L174】. They are used for tasks that check state or poll an inbox. Benefits include:

- **Batching**: Multiple checks are combined into one context, reducing API calls.
- **Context continuity**: Because heartbeats run in the main session, the agent retains recent context.

Use heartbeats to monitor email, social media, or system status. Set the interval in `gateway.heartbeat.interval`.

## Automation Loops

A key insight from advanced users is to build self-improving loops. Instead of only reacting to prompts, instruct your agent to:

1. **Perform scheduled tasks**: For example, at 04:00 scrape the latest AI news and summarise it. Use cron jobs for precise timing.
2. **Iterate workflows**: Each night, ask the agent to review its performance and propose new automations. This creates a feedback loop where the agent invents tools while you sleep.
3. **Log corrections**: Maintain a `corrections.md` file where mistakes and improvements are recorded. The agent should read this file on startup and avoid repeating errors.

### Example Loop from Transcript

A video tutorial emphasises how to set up a morning briefing loop: schedule a cron job at 04:00 to gather news, and deliver a formatted report to Telegram at 08:00. Adding a "surprise me" directive encourages the agent to invent new tasks each day. To connect to Google Workspace safely, instruct the agent to read the API docs and build its own skills rather than downloading untrusted community scripts. This approach reduces security risks and fosters self-improvement.

## Best Practices

- Keep heartbeat intervals reasonable to avoid unnecessary model calls.
- Use isolated cron jobs for tasks that might alter context or require heavy reasoning.
- Document your loops in `agents.md` so the agent remembers to run them.

Automation allows OpenClaw to operate autonomously and deliver value proactively.
