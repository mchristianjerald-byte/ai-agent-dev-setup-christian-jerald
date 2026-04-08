# AI Agent Development Environment Setup

**Name:** Christian Jerald U. Martinez  
**Workshop Cohort:** Full-Stack AI Agent Development & MCP Server Architecture — Weeks 1–4  
**GitHub:** [mchristianjerald-byte](https://github.com/mchristianjerald-byte)  
**Date:** April 2026

---

## Development Environment Checklist

### ✅ Node.js Installed

```
node --version
v22.18.0
```

> *Screenshot: See [VERIFICATION.md](VERIFICATION.md) for screenshot evidence.*

### ✅ Git Installed

```
git --version
git version 2.53.0.windows.2
```

> *Screenshot: See [VERIFICATION.md](VERIFICATION.md) for screenshot evidence.*

### ✅ Visual Studio Code with GitHub Copilot Enabled

- **VS Code:** Standard edition (stable)
- **GitHub Copilot:** Active and configured
- **MCP Server Integration:** Configured via `.vscode/mcp.json`

> *Screenshot: See [VERIFICATION.md](VERIFICATION.md) for screenshot evidence.*

### ✅ MCP Servers Connected (via VS Code Copilot)

Instead of Claude Desktop, MCP servers are integrated directly through **VS Code's GitHub Copilot Agent Mode** using the `.vscode/mcp.json` configuration file.

Connected servers:
1. **Rolldice** — Demo MCP server for testing random dice rolls
2. **Bootcamp AI Agent** — Custom MCP server for bootcamp interaction
3. **Calendar Booking** — MCP server for scheduling and calendar operations
4. **GitHub** — Repository management and Git operations through MCP

> *Screenshot: See [VERIFICATION.md](VERIFICATION.md) for screenshot evidence.*

---

## MCP Server Overview

### What is MCP (Model Context Protocol)?

MCP is an open protocol that standardizes how AI applications (like GitHub Copilot, Claude Desktop, or ChatGPT) connect to external data sources and tools. Think of it as a **universal adapter** — instead of building custom integrations for every AI tool, MCP provides a single protocol that any AI client can use to communicate with any MCP-compatible server.

**Key concepts:**
- **MCP Host/Client:** The AI application (e.g., VS Code with Copilot) that connects to servers
- **MCP Server:** A lightweight service that exposes tools, resources, or prompts to the AI
- **Transport:** Communication layer (stdio for local servers, SSE/HTTP for remote)

### Server Descriptions

| Server | Purpose | Transport | Description |
|--------|---------|-----------|-------------|
| **Rolldice** | Demo/Testing | stdio | A simple demonstration server that generates random dice rolls. Used to verify MCP connectivity and understand the request/response pattern. |
| **Bootcamp AI Agent** | Education | SSE | Custom server built for the Ausbiz Consulting bootcamp. Provides AI-assisted learning tools and bootcamp-specific resources. |
| **Calendar Booking** | Scheduling | SSE | Manages calendar events and booking operations. Demonstrates how MCP servers can interact with real-world scheduling systems. |
| **GitHub** | Repository Mgmt | stdio | Official GitHub MCP server. Enables AI agents to create repos, manage issues, read code, create branches, and perform Git operations through natural language. |

> Detailed documentation for each server is in [mcp-configs/mcp-servers-list.md](mcp-configs/mcp-servers-list.md).

---

## Repository Structure

```
ai-agent-dev-setup-christian-jerald/
├── README.md                    # This file — environment overview
├── reflection.md                # 500-word reflection on AI Agent Developer mindset
├── VERIFICATION.md              # Screenshots and proof of functionality
├── .vscode/
│   └── mcp.json                 # VS Code MCP server configuration
└── mcp-configs/
    ├── mcp-servers-list.md      # Detailed documentation of all 4 MCP servers
    └── connection-test.md       # Evidence of each MCP server working
```

---

## Troubleshooting Notes

| Issue | Solution |
|-------|----------|
| Using VS Code (stable) instead of Insider | MCP server support is available in VS Code stable via GitHub Copilot agent mode. No Insider edition needed. |
| Not using Claude Desktop | All MCP server connections configured through VS Code's `.vscode/mcp.json` instead. Copilot's agent mode supports the same MCP protocol. |
| Git configured for different account | Used per-project `git config` (local scope) to set correct identity without affecting global config. |

---

## How to Reproduce This Setup

1. **Install Node.js** (v22+): https://nodejs.org/
2. **Install Git**: https://git-scm.com/
3. **Install VS Code** with GitHub Copilot extension
4. **Configure MCP servers** by creating `.vscode/mcp.json` in your project (see this repo's config)
5. **Enable Agent Mode** in VS Code Copilot Chat to use MCP tools
