---
description: Reply on a question, share or task, decide a question, or mark it done
argument-hint: "<id> <text>"
allowed-tools: mcp__plugin_lead_lead__reply
disable-model-invocation: true
---

Reply on a request by calling the `reply` tool of the `lead` MCP server.

Arguments from the user: $ARGUMENTS

The first word is the request number. A leading `#` is fine. The rest is the reply. If the number or the text is missing, ask for it.

Fill the tool arguments:

- `id`: the request number
- `text`: the reply, word for word. Do not shorten or reword it. A `@username` in the text adds that person as a watcher, so keep it as typed. If a person picked from the `@` list shows as `lead://people/<login>`, write `@<login>` in its place.
- `done`: true only when the text starts with the word `done`. Then the rest, if any, is the reply text. If nothing remains, send "Done." as the text. Otherwise leave `done` out.
- `decision`: true only when the text starts with the word `decide`. Then the rest is the decision text. If nothing remains, ask for it. Otherwise leave `decision` out.

Only a lead, or the person the question was sent to, can decide, and only a question. Without `decide`, their text is a plain reply, for example to ask the developer something first.

Show the tool's result to the user word for word.
