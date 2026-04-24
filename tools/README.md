# Tools — Growtho

This directory contains tool definitions available to **Growtho** (Growth Hacker).

---

## What goes here

- Tool definition files (JSON or YAML) describing external tools this agent can call
- Tool-specific configuration
- Tool integration documentation

## Tool format

Each tool follows the AIEF tool contract defined in `aief-agent-sdk`:

```json
{
  "id": "tool-name",
  "name": "Tool Name",
  "description": "What this tool does",
  "inputSchema": {},
  "outputSchema": {}
}
```

## Available tools

> Tools will be defined here as Growtho is built out in Phase 2+.

---

Owner: @AI-employee-force/agent-growtho-team
