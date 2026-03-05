# Security Best Practices

Given that OpenClaw agents can read and write emails, files, and web pages, security is paramount. This document outlines best practices for securing your deployment.

## Principle of Least Privilege

- **Restrict access**: Bind the gateway to `localhost` or a VPN. Only expose it to trusted users【593092554943410†L139-L167】.
- **Limit permissions**: Start with read‑only access to services (e.g., Gmail read, no delete)【966124990459227†L146-L159】. Expand only as needed.
- **One trusted operator**: OpenClaw assumes a single trusted user. Do not deploy it in group chats or allow anonymous access【593092554943410†L139-L167】.

## Sandboxing

- Run the gateway in a dedicated user account. Avoid running as root.
- Use containerisation (Docker) and AppArmor/SELinux to isolate processes.
- For the browser tool, run in a sandboxed environment and restrict network access via `ssrfPolicy`.

## Skills and Tools

- Treat community skills as untrusted code. Review skill code and `skill.md` before installation【966124990459227†L195-L214】.
- Test new tools in isolation by spawning a sub-agent with limited permissions.
- Use `openclaw security audit` to scan your configuration and file permissions【593092554943410†L171-L186】.

## Secrets and Credentials

- Use the secrets management system to store API keys securely. Do not hardcode tokens in configuration files【441243997639665†L140-L159】.
- Rotate credentials regularly and revoke those you no longer need.

## Network Exposure

- If you expose the gateway to the internet, protect it with HTTPS and strong authentication.
- Disable mDNS and other broadcast protocols that may leak your IP or device name【981378333974846†L112-L162】.

By following these practices, you reduce the attack surface of your agent and protect your data.
