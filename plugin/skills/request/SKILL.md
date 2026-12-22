---
description: Send a bug, a feature request or a task to the team
argument-hint: "<bug|feature|task> [@person] <text>"
allowed-tools: mcp__plugin_lead_lead__create_request
disable-model-invocation: true
---

Create a request by calling the `create_request` tool of the `lead` MCP server.

Arguments from the user: $ARGUMENTS

The first word is the type: `bug`, `feature` or `task`. If the next word starts with `@`, it is the person the request goes to. The rest is the text. If the type or the text is missing, ask for it. Do not guess. A question is not sent here: for a question, tell the user to use `/lead:ask`, which waits for the answer.

Fill the tool arguments:

- `type`: `Bug`, `Feature` or `Task`
- `text`: the request, written so the reader can act on it without seeing this session. The first line is the title. Add the context from this session that the reader needs. Do not invent requirements.
- `to`: the person word as typed, when there is one. A task needs a person. Without a person a bug or a feature request goes to the leads.
- `repo` and `branch`: from the current git repository, if the request is about it

Show the tool's result to the user word for word, including an error such as "Only a lead can assign tasks."

If the tool says several people match, show the matches, let the user pick one, and call again with that username. If it says no active user, say so and suggest `/lead:team`.
