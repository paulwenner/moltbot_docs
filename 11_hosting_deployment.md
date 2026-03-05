# Hosting and Deployment

This document explains how to deploy OpenClaw on various platforms, including your own server, Hostinger, and cloud environments.

## Self‑Hosting on VPS

A private server gives you full control over your agent. Steps:

1. **Provision a VPS** with Ubuntu 22.04 or similar, at least 2 vCPUs and 4 GB RAM.
2. **Install Docker and Docker Compose**: `curl -fsSL https://get.docker.com | sh` and install docker-compose.
3. **Clone and configure**: `git clone` the OpenClaw repository, run the `docker-setup.sh` script, and edit `openclaw.yaml` as described in the installation guide【817294152386695†L128-L214】.
4. **Open ports**: Expose ports 8123 (gateway) and 3000 (control UI). Use UFW or your provider’s firewall to restrict access to trusted IPs.
5. **Run**: `docker compose up -d` and monitor logs with `docker compose logs -f`.

## Deployment on Hostinger

Hostinger offers a one‑click OpenClaw template. After launching it【817294152386695†L401-L433】:

- Log in to the control UI.
- Follow the wizard to set up your Telegram bot, secrets, and model choice.
- The template configures Docker, environment variables, and TLS certificates automatically.
- Use Hostinger’s dashboard to scale CPU and memory as needed.

## Cloud Providers

You can deploy OpenClaw on AWS, GCP, or Azure:

- **AWS EC2**: Use an EC2 instance (t3.medium or better). Store secrets in AWS Secrets Manager and mount them via SecretRef exec provider.
- **GCP Compute Engine**: Deploy on a Compute instance; use Cloud Run for stateless components.
- **Azure**: Use a VM with Docker. Store secrets in Azure Key Vault.

## Container Orchestration

For high availability, run OpenClaw on Kubernetes. Use a stateful set for the gateway and attach a persistent volume. Create ConfigMaps for YAML files and Secrets for credentials. Expose the gateway via an Ingress controller.

## Monitoring and Scaling

- Use Prometheus and Grafana to monitor CPU, memory, and token usage.
- Configure auto-scaling based on CPU or network load.
- Use separate nodes for the model API if hosting your own inference server.

Proper deployment ensures reliability and performance for your agent.
