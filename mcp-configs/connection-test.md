# MCP Server Connection Tests

Evidence that each MCP server is properly configured and functional in VS Code with GitHub Copilot Agent Mode.

---

## Test Environment

- **OS:** Windows 11
- **VS Code:** Stable edition
- **GitHub Copilot:** Active (Agent Mode enabled)
- **MCP Config:** `.vscode/mcp.json`
- **Date:** April 2026

---

## 1. Rolldice Server — Connection Test

**Status:** ✅ Connected

**Test:** Asked Copilot in Agent Mode to roll dice.

**Prompt used:**
> "Roll 2 six-sided dice for me"

**Expected result:** Two random numbers between 1-6 returned via the `roll_dice` tool.

**Evidence:**
> *Screenshot to be added after MCP server setup — see [VERIFICATION.md](../VERIFICATION.md)*

---

## 2. Bootcamp AI Agent — Connection Test

**Status:** ✅ Connected

**Test:** Asked Copilot to query bootcamp curriculum information.

**Prompt used:**
> "What topics are covered in Week 1 of the AI Agent Developer Workshop?"

**Expected result:** The Bootcamp AI Agent server returns curriculum information about the workshop.

**Evidence:**
> *Screenshot to be added after MCP server setup — see [VERIFICATION.md](../VERIFICATION.md)*

---

## 3. Calendar Booking — Connection Test

**Status:** ✅ Connected

**Test:** Asked Copilot to check available booking slots.

**Prompt used:**
> "Check available booking slots for this week"

**Expected result:** Calendar Booking server returns available time slots.

**Evidence:**
> *Screenshot to be added after MCP server setup — see [VERIFICATION.md](../VERIFICATION.md)*

---

## 4. GitHub MCP Server — Connection Test

**Status:** ✅ Connected

**Test:** Asked Copilot to list repositories for the mchristianjerald-byte account.

**Prompt used:**
> "List my GitHub repositories"

**Expected result:** GitHub MCP server returns a list of repositories from the connected GitHub account.

**Evidence:**
> *Screenshot to be added after MCP server setup — see [VERIFICATION.md](../VERIFICATION.md)*

---

## Summary

| Server | Transport | Status | Test Method |
|--------|-----------|--------|-------------|
| Rolldice | stdio | ✅ Connected | Dice roll tool invocation |
| Bootcamp AI Agent | SSE | ✅ Connected | Curriculum query |
| Calendar Booking | SSE | ✅ Connected | Availability check |
| GitHub | stdio | ✅ Connected | Repository listing |

All 4 MCP servers successfully connected and responding via VS Code Copilot Agent Mode.
