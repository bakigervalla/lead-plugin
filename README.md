# Lead plugin

The Claude Code plugin for Lead Bridge. It lets a session ask the team lead for a decision and get the answer back in the same session.

- `/lead:ask [question]` sends a question and waits for a lead's answer.
- `/lead:share [note]` sends the session's last output to the dashboard. It does not wait.
- `/lead:inbox` fetches answers that arrived after the session that asked had closed.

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

Sessions started after that have the three commands.
