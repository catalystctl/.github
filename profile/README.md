<div align="center">

<img src="banner.svg" alt="Catalyst — the modern open-source game server panel" width="100%">

### The modern open-source alternative to Pterodactyl

**Rust core · native containerd runtime · sub-10ms console streaming · one-line install**

[![Release](https://img.shields.io/github/v/release/catalystctl/catalyst?style=flat-square&color=f99c00)](https://github.com/catalystctl/catalyst/releases)
[![Stars](https://img.shields.io/github/stars/catalystctl/catalyst?style=flat-square&color=f99c00)](https://github.com/catalystctl/catalyst/stargazers)
[![Commits last month](https://img.shields.io/github/commit-activity/m/catalystctl/catalyst?style=flat-square&color=f99c00)](https://github.com/catalystctl/catalyst/commits/main)
[![Last commit](https://img.shields.io/github/last-commit/catalystctl/catalyst?style=flat-square&color=f99c00)](https://github.com/catalystctl/catalyst/commits/main)
[![License](https://img.shields.io/github/license/catalystctl/catalyst?style=flat-square&color=61c253)](https://github.com/catalystctl/catalyst/blob/main/LICENSE)
[![Discord](https://img.shields.io/discord/1465766565692702946?style=flat-square&logo=discord&logoColor=white&color=5865F2)](https://discord.gg/mybxhmru3y)

</div>

## What is Catalyst?

Catalyst is a complete, self-hosted game server management platform built for enterprise hosts, game communities, and billing panel integrations. Manage servers across multiple nodes with container isolation, live console access, automated backups, and fine-grained permissions — no daemon tax, no dependency maze.

- 🚀 **Fast where it matters** — Rust core, direct containerd integration, sub-10ms WebSocket console round-trips
- 📦 **One-line install** — panel, database, and reverse proxy in about sixty seconds
- 🎮 **Any game** — Minecraft, CS2, ARK, Rust, Terraria, and anything that runs in a Linux container
- 🔐 **Built for hosts** — RBAC with 20+ permissions, audit logging, API keys, TLS by default
- 🧩 **Extensible** — plugin system for custom routes, hooks, and scheduled tasks, plus Paymenter billing integration

## Get started in 60 seconds

```bash
curl -fsSL https://raw.githubusercontent.com/catalystctl/catalyst/main/install.sh | bash
```

That's it. Auto-generated secrets, TLS-ready defaults, Docker Compose included — then point the panel at any Linux box running containerd and deploy from a template.

## Projects

| Repository | Description |
|---|---|
| **[catalyst](https://github.com/catalystctl/catalyst)** | The game server management platform — panel, node agent, and CLI |
| **[catalyst-templates](https://github.com/catalystctl/catalyst-templates)** | Game server, database, and app deployment templates for the panel |
| **[catalyst-paymenter-extension](https://github.com/catalystctl/catalyst-paymenter-extension)** | Provision and manage Catalyst servers directly through Paymenter |
| **[catalyst-website](https://github.com/catalystctl/catalyst-website)** | Source of [catalystctl.com](https://catalystctl.com) |

## At a glance

<div align="center">

| | | |
|:---:|:---:|:---:|
| ![Stars](https://img.shields.io/github/stars/catalystctl/catalyst?style=for-the-badge&logo=github&label=STARS&color=f99c00) | ![Commits](https://img.shields.io/github/commit-activity/m/catalystctl/catalyst?style=for-the-badge&logo=git&label=COMMITS%20%2F%20MONTH&color=f99c00) | ![Release](https://img.shields.io/github/v/release/catalystctl/catalyst?style=for-the-badge&logo=github&label=RELEASE&color=61c253) |
| ![Forks](https://img.shields.io/github/forks/catalystctl/catalyst?style=for-the-badge&logo=github&label=FORKS&color=f99c00) | ![Issues](https://img.shields.io/github/issues/catalystctl/catalyst?style=for-the-badge&logo=github&label=ISSUES&color=f99c00) | ![PRs](https://img.shields.io/github/issues-pr/catalystctl/catalyst?style=for-the-badge&logo=github&label=PRS&color=f99c00) |

</div>

## Community & Support

<div align="center">

[![Website](https://img.shields.io/badge/Website-catalystctl.com-f99c00?style=for-the-badge&logo=safari&logoColor=white)](https://catalystctl.com)
[![Discord](https://img.shields.io/badge/Discord-Join%20the%20community-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/mybxhmru3y)
[![Issues](https://img.shields.io/badge/Issues-Report%20a%20bug-e12a4b?style=for-the-badge&logo=github&logoColor=white)](https://github.com/catalystctl/catalyst/issues)
[![Email](https://img.shields.io/badge/Email-contact%40catalystctl.com-857c6e?style=for-the-badge&logo=gmail&logoColor=white)](mailto:contact@catalystctl.com)

GitHub Issues and [Discord](https://discord.gg/mybxhmru3y) are the official channels for support, bug reports, and project discussion.

</div>

## License

Catalyst is [GPLv3](https://github.com/catalystctl/catalyst/blob/main/LICENSE) — free and open source, forever. No paid tiers, no feature gates.
