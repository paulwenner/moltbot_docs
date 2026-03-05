# Installation

Setting up OpenClaw involves preparing your environment, obtaining the source code, installing dependencies, and configuring your agent. This section outlines installation on a local machine and on a remote server such as Hostinger.

## Requirements

- **Operating System**: Ubuntu 22.04 LTS or another modern Linux distribution. macOS and Windows are supported but require additional configuration.
- **Hardware**: At least 4 GB RAM, dual-core CPU, and 10 GB of free disk space. More resources improve performance for large models.
- **Docker**: The recommended installation uses Docker Compose to orchestrate services like the gateway and Redis【817294152386695†L128-L214】.
- **Git**: To clone the repository.

## Local Installation Steps

1. **Clone the repository**: `git clone https://github.com/openclaw/openclaw.git` and `cd openclaw`.
2. **Run the setup script**: Execute `./docker-setup.sh` to build Docker images and set up configuration files【817294152386695†L128-L214】.
3. **Start services**: Use `docker compose up -d` to start the gateway, Redis, and other components.
4. **Onboarding wizard**: After the gateway starts, run `openclaw onboarding` to generate a new workspace with default files (`AGENTS.md`, `SOUL.md`, etc.).
5. **Connect Telegram**: Create a Telegram bot, disable group privacy, and approve the pairing code via direct message【817294152386695†L337-L354】.

## Remote Deployment on Hostinger

Hostinger provides affordable VPS hosting that can run OpenClaw. To deploy:

1. **Create a VPS**: Choose an Ubuntu template with at least 2 CPU cores and 4 GB RAM.
2. **Install Docker**: Run `curl -fsSL https://get.docker.com | sh` followed by `sudo usermod -aG docker $USER`.
3. **Clone and configure**: Follow the same steps as local installation, but open ports 8123 and 3000 for HTTP and WebSocket access.
4. **Verify containers**: Use `docker ps` to ensure services are running. Access the control UI via `http://<IP>:8123`【817294152386695†L401-L433】.
5. **One-click deployment**: Hostinger offers a one-click OpenClaw template. Launch the template and follow the on-screen instructions to set up secrets, connect channels, and start the agent【817294152386695†L401-L433】.

## Environment Configuration

Configuration lives in `openclaw.yaml`. Key settings include:

- `gateway.port`: HTTP port for the gateway.
- `channels.telegram.botToken`: Your bot token, stored via the secrets provider.
- `models.default`: The default LLM (e.g., anthropic/haiku).
- `browser.enabled`: Enable the managed browser.
- `memory.flush`: Control when memory flush occurs.

After installation, edit `AGENTS.md` and `SOUL.md` to customise your agent. See the other files in this documentation set for details.
