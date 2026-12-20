---
description: Assign a task to a developer (team leads only)
argument-hint: "@login <task>"
allowed-tools: mcp__plugin_lead_lead__assign_task
disable-model-invocation: true
---

Assign a task to a developer by calling the `assign_task` tool of the `lead` MCP server.

Arguments from the lead: $ARGUMENTS

The first word is the person: a GitHub login, with or without a leading `@`. The rest is the task. If either is missing, ask the lead for it. Do not guess.

Fill the tool arguments:

- `to`: the login
- `task`: the task, written so the developer can act on it without seeing this session. Add the context from this session that the developer needs. Do not invent requirements.
- `repo` and `branch`: from the current git repository, if the task is about it

Show the tool's result to the lead word for word, including an error such as "Only a lead can assign tasks."
