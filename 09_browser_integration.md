# Browser Integration

OpenClaw includes a built-in browser tool that allows agents to navigate the web, click links, fill forms, and capture screenshots. This file summarises how it works and how to configure it.

## Managed vs. System Browser

OpenClaw supports two browser profiles【73166012853139†L182-L189】:

- **openclaw (managed)**: The default. OpenClaw runs a dedicated Chromium profile controlled via the Chrome DevTools Protocol. It is isolated from your personal browser and uses a local control service inside the Gateway【73166012853139†L144-L166】.
- **chrome (extension)**: Uses your system browser with an extension that relays commands. This mode is convenient but less isolated and not recommended for unattended automation.

## Quick Start

To enable the managed browser, set `browser.enabled: true` in `openclaw.yaml`. Then run:

```bash
openclaw browser --browser-profile openclaw start
openclaw browser open https://example.com
openclaw browser snapshot
```

You can select the default profile with `browser.defaultProfile`【73166012853139†L182-L189】. Use `snapshot` to capture a screenshot and store it in `~/.openclaw/browser`.

## Configuration Options

The browser tool exposes many settings【73166012853139†L194-L291】:

- **enabled**: Whether the browser is available.
- **ssrfPolicy**: Controls access to private networks (`off`, `warn`, or `block`).
- **remoteCdpTimeoutMs**: Timeout when connecting to remote Chrome instances.
- **defaultProfile**: Default profile (`openclaw` or `chrome`).
- **profiles**: Define multiple profiles with different user data directories.
- **executablePath**: Override the Chrome binary path on macOS, Windows, or Linux.

## Remote Browsers

You can connect to a remote browser using a WebSocket URL. For example, integrate with Browserless or a headless Chrome service. Use a secret provider to store the WebSocket token and set `browser.remoteCdpUrl`. Remote control is useful for serverless deployments【73166012853139†L295-L313】.

## Security Considerations

- Restrict private network access via `ssrfPolicy`. Only allow domains the agent needs.
- Run the browser in a sandboxed container or VM to isolate it from your host.
- Avoid logging sensitive data captured by the browser.

With the browser tool, your agent can perform web automation tasks like scraping, filling forms, and verifying purchases.
