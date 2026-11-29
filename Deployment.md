# ☁️ Deployment

The repository includes a complete setup for a small VPS with automatic deployments. The step-by-step guide is [`docs/deployment.md`](https://github.com/app-torq/torq/blob/main/docs/deployment.md); this page summarises it.

## Architecture & pipeline

```mermaid
flowchart LR
    A["git push"] --> B["GitHub Actions\n(lint, tests, e2e)"]
    B --> C["Publish multi-arch\nghcr.io/<owner>/torq"]
    C --> D["SSH to VPS\ndocker compose pull && up -d"]
    E["Browser"] --> F["https://torq.<your-domain>"]
    F --> G["Cloudflare Tunnel\n(cloudflared on VPS)"]
    G --> D
```

## Components

| Component | Details |
|---|---|
| **Server** | Any small Linux VPS with Docker, e.g. a Hetzner CAX11 (ARM, about €4 a month). Only SSH needs to be reachable. |
| **HTTPS and domain** | A Cloudflare Tunnel connects your domain to the container — no open web ports and no certificates to manage. Optionally put Cloudflare Access in front. |
| **Stack** | [`deploy/docker-compose.yml`](https://github.com/app-torq/torq/blob/main/deploy/docker-compose.yml) with torq and `cloudflared`; settings in `/opt/torq/torq.env` from [`deploy/env.example`](https://github.com/app-torq/torq/blob/main/deploy/env.example). |
| **CI/CD** | The deploy job runs only when the repository variable `DEPLOY_HOST` is set, with an SSH deploy key and known-hosts entry as secrets. |

> [!TIP]
> Not using the deployment pipeline? Run the published image anywhere Docker runs (see [Installation](Installation)) and put any reverse proxy in front of it.

---
**Related:** [Installation](Installation) · [Configuration](Configuration) · [Data and backups](Data-and-Backups)
