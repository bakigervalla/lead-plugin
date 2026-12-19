---
description: Fetch team lead decisions that arrived after the session that asked had closed
allowed-tools: mcp__plugin_lead_lead__list_my_decisions
---

Call the `list_my_decisions` tool of the `lead` MCP server.

If it returns decisions, show each one to the developer word for word, with its number and the question it answers. Then ask, for each, whether to apply it, decline it or modify it, and act only on their choice.

If it returns none, say there are no new decisions.
