<p align="center">
  <img src="https://raw.githubusercontent.com/vectora-os/.github/main/assets/vectora-logo.svg" alt="Vectora" width="420">
</p>

<p align="center"><b>Open-source infrastructure for teams of developers and AI coding agents.</b></p>

Vectora gives humans and coding agents (Claude Code, Codex and others) one shared, versioned and verifiable project context: issues, documents, decisions, indexed knowledge, agent handoffs, evidence and approvals. Agents work in their own environment and report what they did; humans accept the result.

## Projects

| Repository | What it is | License | Status |
| --- | --- | --- | --- |
| [**core**](https://github.com/vectora-os/core) | **Vectora OS** — self-hosted workspace for developers and coding agents. One `docker compose up`, data stays on your machine or server, agents connect over MCP. | AGPL-3.0, contracts Apache-2.0 | pre-alpha |
| [**kit**](https://github.com/vectora-os/kit) | **Vectora Kit** — an AI engineering organization for any repository: agents, skills, workflows, councils, Project Brain and quality gates for Claude Code, Codex, Cursor, OpenCode, Windsurf and Copilot. Works on its own, no Vectora server needed. | MIT | 1.x |

Start with Kit in any repository:

```bash
npx vectora-os/kit init
```

## How the pieces fit

- **Vectora Kit** — how agents work: roles, skills, workflows, review and quality gates inside your repository.
- **Vectora OS (core)** — where the team's shared context lives: tasks, documents, ADRs and knowledge that every agent reads and writes over MCP, with approvals from humans.
- **Vectora Cloud and Enterprise** — planned hosted and enterprise editions on top of the open core.

## Contributing

Every repository has its own `CONTRIBUTING.md`; the defaults for the organization are in [CONTRIBUTING.md](https://github.com/vectora-os/.github/blob/main/CONTRIBUTING.md). Security issues — see [SECURITY.md](https://github.com/vectora-os/.github/blob/main/SECURITY.md), never a public issue.
