# MCP Servers Documentation

Comprehensive documentation of all 4 MCP servers used in this development environment.

---

## 1. Rolldice MCP Server

**Purpose:** Demonstration and testing MCP server  
**Transport:** stdio  
**Source:** Community MCP server example

### Description
Rolldice is a lightweight MCP server designed as a learning tool. It exposes a simple `roll_dice` tool that generates random dice rolls. While basic in functionality, it serves an important purpose: verifying that your MCP client (VS Code Copilot) can properly discover, connect to, and invoke tools on an MCP server.

### Tools Provided
| Tool | Parameters | Description |
|------|-----------|-------------|
| `roll_dice` | `sides` (number), `count` (number) | Rolls one or more dice with the specified number of sides |

### Configuration (VS Code)
```json
{
  "servers": {
    "rolldice": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "@anthropic-ai/rolldice-mcp"]
    }
  }
}
```

### Use Case
- Verifying MCP connectivity
- Understanding the tool discovery and invocation pattern
- Testing that the MCP protocol handshake works correctly

---

## 2. Bootcamp AI Agent MCP Server

**Purpose:** Educational support for the Ausbiz Consulting bootcamp  
**Transport:** SSE (Server-Sent Events)  
**Source:** Ausbiz Consulting custom server

### Description
The Bootcamp AI Agent is a custom MCP server built specifically for the Full Stack Gen2 Bootcamp and AI Agent Developer Workshop. It provides AI-powered learning assistance, bootcamp-specific resources, and interactive tools to support participants throughout the program.

### Tools Provided
| Tool | Description |
|------|-------------|
| Bootcamp content lookup | Access curriculum materials and learning resources |
| Exercise guidance | Get hints and guidance for bootcamp exercises |
| Progress tracking | Track learning milestones |

### Configuration (VS Code)
```json
{
  "servers": {
    "bootcamp-ai-agent": {
      "type": "sse",
      "url": "https://bootcamp-ai-agent.ausbizconsulting.com.au/sse"
    }
  }
}
```

### Use Case
- Getting contextual help during bootcamp exercises
- Accessing curriculum content through AI conversation
- Bridging learning resources with AI-assisted development

---

## 3. Calendar Booking MCP Server

**Purpose:** Scheduling and calendar management  
**Transport:** SSE (Server-Sent Events)  
**Source:** Ausbiz Consulting custom server

### Description
The Calendar Booking MCP server demonstrates how MCP can bridge AI agents with real-world scheduling systems. It enables AI assistants to check availability, create bookings, and manage calendar events — showcasing practical enterprise integration patterns.

### Tools Provided
| Tool | Description |
|------|-------------|
| Check availability | Query available time slots |
| Create booking | Schedule a new calendar event |
| List bookings | View existing bookings |
| Cancel booking | Remove a scheduled event |

### Configuration (VS Code)
```json
{
  "servers": {
    "calendar-booking": {
      "type": "sse",
      "url": "https://calendar-booking.ausbizconsulting.com.au/sse"
    }
  }
}
```

### Use Case
- Understanding how AI agents interact with scheduling systems
- Demonstrating real-world MCP server integration
- Enterprise workflow automation examples

---

## 4. GitHub MCP Server

**Purpose:** Repository management and Git operations  
**Transport:** stdio  
**Source:** Official GitHub MCP Server ([github.com/github/github-mcp-server](https://github.com/github/github-mcp-server))

### Description
The GitHub MCP server is the official Model Context Protocol server for GitHub. It enables AI agents to interact with GitHub repositories, issues, pull requests, and more through natural language. This is one of the most powerful MCP integrations, allowing AI-assisted development workflows directly from your editor.

### Tools Provided (Selection)
| Tool | Description |
|------|-------------|
| `create_repository` | Create new GitHub repositories |
| `search_repositories` | Search for repositories |
| `get_file_contents` | Read files from repositories |
| `create_or_update_file` | Create or modify files in repos |
| `create_issue` | Create GitHub issues |
| `create_pull_request` | Open pull requests |
| `list_commits` | View commit history |
| `create_branch` | Create new branches |

### Configuration (VS Code)
```json
{
  "servers": {
    "github": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": {
        "GITHUB_PERSONAL_ACCESS_TOKEN": "<your-token>"
      }
    }
  }
}
```

### Use Case
- Managing repositories through AI conversation
- Automating Git workflows (create branches, PRs, issues)
- Reading and analyzing code across repositories
- Demonstrating enterprise-grade MCP integration

---

## Architecture Overview

```
┌─────────────────────────┐
│   VS Code + Copilot     │  ← MCP Host/Client
│   (Agent Mode)          │
└─────┬───┬───┬───┬───────┘
      │   │   │   │
      │   │   │   └──── stdio ──── GitHub MCP Server
      │   │   │
      │   │   └──── SSE ──── Calendar Booking Server
      │   │
      │   └──── SSE ──── Bootcamp AI Agent Server
      │
      └──── stdio ──── Rolldice Server
```

**Transport types:**
- **stdio:** Server runs as a local process. VS Code spawns it and communicates via standard input/output. Best for local tools.
- **SSE (Server-Sent Events):** Server runs remotely. VS Code connects over HTTP. Best for shared/cloud servers.
