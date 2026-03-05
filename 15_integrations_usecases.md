# Integrations and Use Cases

OpenClaw supports a wide array of integrations via built-in tools and community skills. This document lists categories and gives examples of how you can automate tasks across different services.

## Categories of Integrations

- **Chat and Messaging**: Telegram, Slack, Discord, Microsoft Teams. Use them to interact with your agent and receive notifications.
- **AI Models**: Anthropic Claude, OpenAI GPT‑3.5/4, Google Gemini. Select the model that fits your use case.
- **Productivity**: Gmail, Google Calendar, Google Drive, Notion, Trello, Asana. Manage emails, meetings, files, notes, and tasks directly from your agent【351735325538824†L13-L30】.
- **Code and DevOps**: GitHub, GitLab, Jira. Automate issue tracking, code reviews, and deployment pipelines.
- **Automation Platforms**: n8n, Zapier. Delegate deterministic workflows to these engines.
- **Media and Creative**: YouTube, Figma. Summarise videos or automate design tasks.
- **Finance**: Stripe, QuickBooks. Send invoices, reconcile payments, generate expense reports.
- **Social**: Twitter/X, LinkedIn. Post updates, schedule tweets, analyse engagement.
- **Other**: Twilio for SMS, 1Password for secure credential retrieval, smart home devices for IoT.

## Sample Workflows

1. **Daily Briefing**: A cron job gathers news from RSS feeds, summarises it, checks your calendar for events, and delivers a morning briefing via Telegram. Integrates browser, calendar, and email tools.
2. **Project Management**: Create a Trello board and tasks based on a conversation. Invite teammates via Slack. Use n8n to synchronise tasks with Notion.
3. **Email Triage**: Use the Gmail integration to summarise unread emails and draft replies. Accept or edit drafts in the chat before sending【351735325538824†L13-L30】.
4. **Code Review**: When a pull request is opened on GitHub, a webhook triggers a sub-agent to review the diff, comment on improvements, and summarise findings in Slack.
5. **Data Pipeline**: Use the browser tool to scrape pricing data from competitors, store it in Google Sheets, and notify you if prices drop below a threshold.

## Extending Integrations

To add a new integration:

1. Search for an existing skill on Clawhub or GitHub.
2. Review the skill code and security scan. Avoid skills with suspicious behaviour.
3. Install via `openclaw skills install <skill>`.
4. Configure API keys via secret providers.
5. Test the skill in a sub-agent before using it in production.

With a rich ecosystem of integrations, OpenClaw can act as the glue between your digital services.
