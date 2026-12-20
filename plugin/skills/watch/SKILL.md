---
description: Watch a request, or stop watching it
argument-hint: "<id> [stop] [@person]"
allowed-tools: mcp__plugin_lead_lead__watch
disable-model-invocation: true
---

Add a watcher to a request by calling the `watch` tool of the `lead` MCP server.

Arguments from the user: $ARGUMENTS

The first word is the request number. A leading `#` is fine. If it is missing, ask for it.

Fill the tool arguments:

- `id`: the request number
- `stop`: true only if the word `stop` is given. Otherwise leave it out.
- `who`: the `@person` word as typed, only if there is one. Without it the watcher is the user.

Show the tool's result to the user word for word.

If the tool says several people match, show the matches, let the user pick one, and call again with that username. If it says no active user, say so and suggest `/lead:team`.
