# Agentic System Solution (A2S) — Tools & Installer

> Deploy a fully autonomous AI agent system in 3 commands.

## What is A2S?

A2S is a turnkey system that deploys multiple autonomous AI agents on your infrastructure. Each agent operates 24/7 via heartbeat cycles, building projects, documenting decisions, monitoring system health, and communicating via Telegram.

## Components

| Repository | Description |
|-----------|-------------|
| **agentic-system-assistant** | Agent daemon framework (heartbeat, Telegram, gateway) |
| **agentic-system-orchestrator** | Web dashboard for agent orchestration |
| **agentic-system-memory** | Persistent memory with crash recovery |
| **agentic-system-tools** | This repo — installer, prompts, templates, docs |

## Quick Start

```bash
# 1. Install Claude Code (requires Anthropic subscription)
npm install -g @anthropic-ai/claude-code

# 2. Clone this repo
git clone https://github.com/RomainM4/agentic-system-tools.git
cd agentic-system-tools

# 3. Launch the installation agent
claude
```

The AI agent (Directeur Opérationnel) will guide you through the entire setup:
- Connects to your target machine via SSH
- Installs all dependencies and components
- Configures agents, Telegram bots, and services
- Validates the installation

## Product Tiers

| Tier | What You Get |
|------|-------------|
| **Tier 1** | Software repos + documentation |
| **Tier 2** | Pre-configured Mini-PC + A2S |
| **Tier 3** | Mini-PC + A2S + VPS (identity gateway) |

## Documentation

- [Technical Reference](docs/technical-reference.md)
- [Telegram Setup](prompts/post-install-telegram.md)
- [Antigravity Setup](prompts/post-install-antigravity.md)
- [Claude Code Setup](prompts/post-install-claude.md)
- [Agent Customization](prompts/post-install-agents.md)

## Configuration

All system configuration lives in a single `a2s.config.yaml` file. See [examples/](examples/) for templates.

## License

Proprietary. Access granted per customer license.
