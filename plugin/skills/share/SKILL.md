---
description: Push your last output in this session to the team lead dashboard
argument-hint: "[note for the team lead]"
allowed-tools: mcp__plugin_lead_lead__share_output
disable-model-invocation: true
---

Send your last output in this session to the team lead by calling the `share_output` tool of the `lead` MCP server.

Fill the tool arguments:

- `output`: your last message to the developer before this command, word for word. Do not shorten or reword it.
- `note`: $ARGUMENTS
- `repo` and `branch`: from the current git repository, if there is one
- `session`: ${CLAUDE_SESSION_ID}

Then tell the developer the id the tool returned. Do nothing else.
