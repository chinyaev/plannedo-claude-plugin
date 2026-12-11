---
name: capture
description: Add a task to Plannedo — from the text the user gives, or from a TODO or follow-up that came up in the current work. Use when the user says to remember, note, capture or add a task or to-do.
argument-hint: "[what to do, optionally when]"
---

Capture a task in the user's Plannedo planner.

## With text in `$ARGUMENTS`

Turn the text into one task and add it with the Plannedo `add-task` tool.

- **title** — a short imperative phrase in the user's own words. Do not rephrase beyond trimming.
- **date** — if the text names a day ("tomorrow", "Friday", "Dec 20"), work out the calendar date and pass it. To resolve a weekday or relative day, first call `get-day` with no arguments: its `today` field is the user's current date in their timezone. If the text says "later", "someday" or "inbox", pass `inbox`. If it names no day, omit `date` — the task lands on today.
- **time** — only if the text states one, as 24-hour `HH:MM`.
- **note** — only for detail that does not fit the title.
- Several steps under one piece of work become `subtasks` of a single task, not separate tasks.

Add it right away without asking for confirmation, then reply with one line: the title and where it landed (today, the date, or the Inbox).

## Without text

Look at what just happened in this session for work that was left open: a `TODO` or `FIXME` that was written or noticed, a follow-up that was agreed on but not done, a failing test that was set aside, a review comment still to address.

- Propose at most three tasks, each as a one-line title, and ask which to add. Add nothing until the user answers.
- If nothing in the session is clearly left open, say so and ask what to capture instead of inventing tasks.

## Notes that point at code

When a task comes from the codebase, put a pointer in `note` so the user can find it again: the repository name and `path/to/file:line`, or the branch or pull request. Keep it to that pointer. Never put source code, secrets, tokens or customer data into a task — the note is stored in the user's Plannedo account, outside this machine.

## Goals, lists and tags

- Link a task to a goal only when the user names the goal. Call `list-goals` to get its id and pass it as `goal_id`.
- When the user names one of their lists, pass its name as `list`.
- Tags are `#hashtags` in the title or note. Keep the ones the user typed; do not add your own.
