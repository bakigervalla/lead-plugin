# Lead plugin

The Claude Code plugin for Lead Bridge. It lets a session ask the team lead for a decision and get the answer back in the same session.

- `/lead:ask [@person] [question]` sends a question and waits for the answer. Without a person it goes to all leads.
- `/lead:share [note]` sends the session's last output to the dashboard. It does not wait.
- `/lead:inbox` shows everything waiting on you: decisions that arrived after the session that asked had closed, requests sent to you, and new replies.
- `/lead:request <bug|feature|task> [@person] <text>` sends a bug, a feature request or a task. Without a person a bug or a feature request goes to the leads. A task needs a person and a lead.
- `/lead:reply <id> <text>` replies on a request. Start the text with `done` to mark it done. A lead, or the person a question was sent to, starts the text with `decide` to record it as the decision or answer. Write `@username` in the text to add that person as a watcher; the dashboard alerts them that they were mentioned.
- `/lead:team` shows the people on the team and their usernames.
- `/lead:watch <id> [stop] [@person]` adds you as a watcher: the request shows in your Watching view, and the dashboard alerts you about replies, decisions and status changes on it. Add `stop` to stop watching, or `@person` to add someone else.

In a terminal, typing `@` lists the team next to files, as entries like `lead://people/<login>`. Pick one, or just type `@username` or part of a name.

It also does two things on its own:

- **Escalation rule.** The server tells the agent to ask the lead before it decides on architecture, database schema, dependencies, public API contracts or security.
- **Question log.** Each question the agent asks you through its question tool is sent to the dashboard with your answer, so the lead can see what agents ask. This needs Windows PowerShell. Questions the agent writes as plain text are not logged.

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

Sessions started after that have the seven commands.
