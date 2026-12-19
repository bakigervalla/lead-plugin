---
description: Ask the team lead to decide a technical question and wait for the answer
argument-hint: "[question]"
allowed-tools: mcp__plugin_lead_lead__ask_team_lead
---

Ask the team lead for a decision by calling the `ask_team_lead` tool of the `lead` MCP server.

Question from the developer: $ARGUMENTS

If no question is given above, send the decision you were about to ask the developer.

Fill the tool arguments:

- `question`: the decision needed, with enough context to answer without seeing this session
- `options`: the options you considered, one per line
- `recommendation`: your pick and why, in one or two sentences
- `repo` and `branch`: from the current git repository, if there is one
- `session`: ${CLAUDE_SESSION_ID}

The call returns when the team lead answers, which can take a long time. Do not decide the question yourself while you wait.

When the answer arrives, show it to the developer word for word. Then ask whether to apply it, decline it or modify it, and act only on their choice.
