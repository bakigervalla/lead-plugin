---
description: Show everything waiting on you - questions to decide, decisions, requests sent to you and new replies
allowed-tools: mcp__plugin_lead_lead__list_waiting_on_me, mcp__plugin_lead_lead__reply
---

Call the `list_waiting_on_me` tool of the `lead` MCP server.

If it says nothing is waiting, say so.

Otherwise show each item to the user word for word, with its number. Then ask, per item:

- a question that waits for a lead's decision: what the decision is. Do not decide it yourself. Send the user's decision with `reply` and `decision` true; without `decision` the text is a plain reply.
- a decision: whether to apply it, decline it or modify it
- a task, a bug or a feature request: whether to start on it now
- new replies: whether to answer

Act only on the user's choice. Use the `reply` tool only when the user asks to reply or to mark something done.
