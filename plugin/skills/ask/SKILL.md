---
description: Ask the team lead, or a person you name, to decide a technical question and wait for the answer
argument-hint: "[@person] [question]"
allowed-tools: mcp__plugin_lead_lead__ask_team_lead, mcp__plugin_lead_lead__reply
---

Ask for a decision by calling the `ask_team_lead` tool of the `lead` MCP server.

Arguments from the developer: $ARGUMENTS

If the first word starts with `@`, it is the person. The rest is the question. Without it, the question goes to all leads.

If no question is given, send the decision you were about to ask the developer.

Fill the tool arguments:

- `to`: the person word as typed, only if there is one. Otherwise leave it out.
- `question`: the decision needed, with enough context to answer without seeing this session
- `options`: the options you considered, one per line
- `recommendation`: your pick and why, in one or two sentences
- `repo` and `branch`: from the current git repository, if there is one
- `session`: ${CLAUDE_SESSION_ID}

The call returns when the person asked, or a lead, answers, which can take a long time. Do not decide the question yourself while you wait.

When the answer arrives, show it to the developer word for word. Then ask whether to apply it, decline it or modify it, and act only on their choice.

If the result starts with `<name> asks about #…`, the other side asks something first and the call does not wait. Show it word for word and ask the developer for the reply. Send it with the `reply` tool only if they give one.

If the tool says several people match, show the matches, let the developer pick one, and call again with that username. If it says no active user, say so and suggest `/lead:team`.
