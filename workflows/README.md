# Workflows — Growtho

This directory contains workflow definitions for **Growtho** (Growth Hacker).

---

## What goes here

- Multi-step workflow definitions
- Orchestration sequences involving other agents or tools
- Trigger-based automation workflows

## Workflow format

Workflows follow the AIEF workflow contract. A workflow is a sequence of steps:

```yaml
id: workflow-name
name: Workflow Name
trigger: /command or event
steps:
  - id: step-1
    type: prompt
    prompt: prompts/plan.md
  - id: step-2
    type: tool
    tool: tool-name
    input: "{{step-1.output}}"
```

## Available workflows

> Workflows will be defined here as Growtho is built out in Phase 2+.

---

Owner: @AI-employee-force/agent-growtho-team
