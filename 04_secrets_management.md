# Secrets Management

OpenClaw uses the OpenCore secrets system to manage API keys, OAuth tokens, and other sensitive values. Mismanaging secrets can lead to data breaches, so understanding this system is crucial.

## Risks of Plaintext Secrets

Storing secrets in cleartext configuration files is dangerous. Tokens can leak through:

- **Git commits**: Accidentally committing a config file with API keys exposes them publicly.
- **Backups**: Configuration files included in backups could be accessed by attackers.
- **Logs**: Tokens may appear in debug logs if tools echo environment variables.
- **Memory files**: Without proper filtering, secrets may be written to memory logs.
- **World-readable files**: Misconfigured file permissions may expose secrets【441243997639665†L140-L159】.

## Secret Providers

To mitigate these risks, OpenCore introduces the `SecretRef` system. Instead of storing secrets directly in YAML files, you reference them. When the Gateway starts, it resolves references into an in-memory snapshot. Providers include【441243997639665†L229-L296】:

- **Environment (`env`)**: Pull secrets from environment variables. Example:
  ```yaml
  telegram:
    botToken: { ref: { env: TELEGRAM_BOT_TOKEN } }
  ```
  Only variables listed in an allowlist can be accessed【441243997639665†L246-L254】.
- **File (`file`)**: Read secrets from a secure file. Example:
  ```yaml
  openai:
    apiKey: { ref: { file: ~/.secrets/openai_key } }
  ```
  The file must be readable only by the owner and is not synced to Git【441243997639665†L255-L265】.
- **Command (`exec`)**: Invoke a command to fetch a secret. Example:
  ```yaml
  slack:
    token: { ref: { exec: [ 'pass', 'show', 'slack/token' ] } }
  ```
  The Gateway caches the result for the lifetime of the process【441243997639665†L269-L281】.

## Migration and Scrubbing

If you currently have secrets in your configuration files, run:

```bash
openclaw secrets migrate
```

This command scans YAML files, extracts secrets into your chosen provider (env or file), and replaces them with references. It also scrubs plaintext tokens from memory and Git history【441243997639665†L289-L304】.

## Best Practices

- Use environment variables or a secret manager such as Vault or AWS Secrets Manager to store sensitive values【241324501252332†L115-L129】.
- Do not print secrets in logs or send them to the model. The Gateway filters secrets from the model’s active context.
- Rotate keys regularly and revoke unused credentials.
- Restrict network access to secret-providing services.

Properly configured secrets management protects your data and ensures compliance with security policies.
