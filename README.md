# Lead plugin

The Claude Code plugin for Lead Bridge. It lets a session ask the team lead for a decision and get the answer back in the same session.

- `/lead:ask [@person] [question]` sends a question and waits for the answer. Without a person it goes to all leads.
- `/lead:share [note]` sends the session's last output to the dashboard. It does not wait.
- `/lead:inbox` shows everything waiting on you: decisions that arrived after the session that asked had closed, requests sent to you, and new replies.
- `/lead:request <bug|feature|task> [@person] <text>` sends a bug, a feature request or a task. Without a person a bug or a feature request goes to the leads. A task needs a person and a lead.
- `/lead:open <id>` shows one request in full, with its replies and the names of its files, and asks what to do with it. The dashboard's **Open in Claude Code** button types this command into a new terminal for you.
- `/lead:reply <id> <text>` replies on a request. Start the text with `done` to mark it done. A lead, or the person a question was sent to, starts the text with `decide` to record it as the decision or answer. Write `@username` in the text to add that person as a watcher; the dashboard alerts them that they were mentioned.
- `/lead:team` shows the people on the team and their usernames.
- `/lead:watch <id> [stop] [@person]` adds you as a watcher: the request shows in your Watching view, and the dashboard alerts you about replies, decisions and status changes on it. Add `stop` to stop watching, or `@person` to add someone else.

In a terminal, typing `@` lists the team next to files, as entries like `lead://<login>`. Pick one, or just type `@username` or part of a name.

It also does three things on its own:

- **Escalation rule.** The server tells the agent to ask the lead before it decides on architecture, database schema, dependencies, public API contracts or security.
- **Question log.** Each question the agent asks you through its question tool is sent to the dashboard with your answer, so the lead can see what agents ask. This needs Windows PowerShell. Questions the agent writes as plain text are not logged.
- **Notice.** When a session starts it says which requests wait on you, and before a prompt, at most once a minute, it says which ones are new since the last check: `Lead Bridge: 1 new request waits on you: #12 Bug from Clara.` The notice has the number, the type and the sender only; the text of a request reaches the session when you run `/lead:inbox` or `/lead:open`. A request that arrives while the session is idle shows with your next prompt. This needs Windows PowerShell.

## Open in Claude Code

On the dashboard a request has **Open in Claude Code**. It opens a new terminal window with `/lead:open <id>` typed in; press Enter there. It starts in your clone of the project's repository when the project's repository is set as `owner/name` and you have run `claude` in that clone before; otherwise it starts in your home folder. The link works after you have sent at least one prompt in a terminal session of Claude Code. It cannot reach a session that is already open, and it does not open the desktop app: there, use **Copy command** and paste.

## Status line (optional)

A terminal session can show the count all the time. Add this to `~/.claude/settings.json`; it replaces a status line you already have:

```json
"statusLine": {
  "type": "command",
  "command": "powershell.exe -NoProfile -Command \"try { $r = Invoke-RestMethod ($env:LEAD_URL.TrimEnd('/') + '/api/agent-inbox') -Headers @{ Authorization = 'Bearer ' + $env:LEAD_TOKEN } -TimeoutSec 4; if ($r.count) { 'Lead: ' + $r.count + ' waiting' } } catch { }\"",
  "refreshInterval": 60
}
```

## Setup

1. Sign in to the Lead Bridge dashboard and create a token on the Settings page.
2. Set two user environment variables, then restart the terminal or the desktop app:

   ```powershell
   [Environment]::SetEnvironmentVariable('LEAD_URL', 'https://<dashboard address>', 'User')
   [Environment]::SetEnvironmentVariable('LEAD_TOKEN', '<your token>', 'User')
   ```

3. Install the plugin:

   ```powershell
   claude plugin marketplace add bakigervalla/lead-plugin
   ```

   ```powershell
   claude plugin install lead@lead-bridge
   ```

Sessions started after that have the eight commands.
