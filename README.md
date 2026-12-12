# Plannedo for Claude Code

Your [Plannedo](https://plannedo.com) planner inside Claude Code. See what is on today, capture a to-do the moment it comes up, plan the week and wrap up the day — without leaving the terminal.

## Install

```bash
claude plugin marketplace add chinyaev/plannedo-claude-plugin
```

```bash
claude plugin install plannedo@plannedo
```

Then start Claude Code, run `/mcp`, pick **plannedo** and sign in. A browser tab opens on plannedo.com; sign in the way you usually do (email, Google or Apple) and press **Allow access**. You do this once.

You need a Plannedo account.

## Commands

| Command | What it does |
| --- | --- |
| `/plannedo:today` | Shows today: open tasks, overdue tasks, habits left, what is done. Add `tomorrow` or a date to see another day. |
| `/plannedo:capture fix the flaky login test` | Adds a task. It lands on today unless you name another day; say "later" to park it in the Inbox. Run it with no text and it offers the TODOs and follow-ups left open in the current session. |
| `/plannedo:wrap` | End of session: proposes which tasks to mark done, what to carry over, and a short journal note. Nothing changes until you confirm. |
| `/plannedo:plan-week` | Spreads Inbox and overdue tasks across the week and shows the plan as a table. Nothing moves until you confirm. |

You can also just ask:

- "What's left for today?"
- "Add a task for Friday at 10: call the accountant."
- "Mark the release notes task done."
- "Check off my reading habit."
- "Move everything overdue to tomorrow."
- "How are my habits going this month?"
- "I want to run a half marathon in May. Set it up as a goal and break it into tasks."
- "Read my journal for the last week and tell me what kept coming up."

## What it can and cannot do

It can:

- read your tasks, habits, goals and journal;
- add tasks with a day, time, priority, repeat, list and subtasks, and edit them;
- move tasks between days and the Inbox, one at a time or a whole week at once;
- mark tasks and habits done, or undo that;
- create goals and habits;
- add text to the end of a journal entry.

It cannot:

- delete anything;
- replace what you wrote in your journal;
- edit, archive or complete goals and habits;
- touch your settings, subscription or billing.

To remove access, open **Settings → Connected apps** in Plannedo and press **Disconnect**. You can also run `/mcp` in Claude Code, pick **plannedo** and clear the authentication.

Help page: <https://plannedo.com/help/assistants/overview/>.

## Privacy

The plugin connects Claude Code to `https://plannedo.com/mcp` with a token issued for your account when you sign in. Claude Code sees the planner data it asks for, and what it adds is stored in your Plannedo account like anything you type in the app. The commands are written to keep source code and secrets out of task notes — a note gets a pointer such as `repo/path/file.ts:42`, not the code itself.

Plannedo's privacy policy: <https://plannedo.com/privacy>.

## Codex and other MCP clients

The commands above are specific to Claude Code, but the server behind them is a standard remote MCP server with OAuth. In OpenAI's Codex:

```bash
codex mcp add plannedo --url https://plannedo.com/mcp
```

```bash
codex mcp login plannedo
```

To get the same commands as skills in Codex, add this repository as a plugin marketplace, then open `/plugins` in Codex and install Plannedo:

```bash
codex plugin marketplace add chinyaev/plannedo-claude-plugin
```

In Gemini CLI, install this repository as an extension, then run `/mcp auth plannedo` inside Gemini CLI to sign in:

```bash
gemini extensions install https://github.com/chinyaev/plannedo-claude-plugin
```

Any other client that supports remote MCP servers can connect to:

```text
https://plannedo.com/mcp
```

## License

MIT
