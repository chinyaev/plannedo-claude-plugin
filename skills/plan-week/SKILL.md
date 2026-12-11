---
name: plan-week
description: Plan the week in Plannedo — spread Inbox and overdue tasks across the days of the week and show the plan before applying it. Run it at the start of the week or whenever the Inbox has piled up.
argument-hint: "[this week | next week]"
disable-model-invocation: true
---

Help the user plan a week in Plannedo. This command moves tasks, so it works in two phases: propose, then apply.

## 1. Gather

Call these Plannedo tools:

- `get-week` — for the current week, or with a `date` seven days after today when `$ARGUMENTS` asks for next week. It returns each day with its tasks and the user's `today`.
- `list-inbox` — tasks waiting for a day. If it reports more tasks than it returned, say how many are left for a second pass.
- `find-tasks` with `status` set to `overdue` — open tasks whose day has passed.
- `list-goals` — active goals, to show which goal a task serves.

If the Inbox is empty and nothing is overdue, show the week as it stands in a few lines and stop.

## 2. Propose

Suggest a day for each Inbox task and each overdue task.

- Never schedule anything in the past. For the current week, use today and the days after it.
- Even out the load: prefer days that have fewer tasks. Leave a task with a fixed time on its day.
- Keep related tasks together, and put a task that unblocks others earlier.
- Do not guess how long a task takes, and do not invent priorities. If a task is too vague to place, list it under "Needs a decision" instead of scheduling it.
- A task that does not belong in this week stays in the Inbox; say so.

Show the result as a table with one row per day — the tasks already there, then the tasks you propose to add, marked as new. Below it, list what stays in the Inbox.

Then ask the user to confirm, and let them move or drop any line. Do not change anything in Plannedo before they answer.

## 3. Apply

After the user confirms, call `schedule-tasks` once with every move as an item (`task_id` and `date`). It applies all of them or none. Change nothing else on the tasks: no new titles, notes or priorities unless the user asked for them.

Finish with one line: how many tasks were scheduled and how many remain in the Inbox.

## Limits

Nothing can be deleted through Plannedo's tools. If the user wants to drop a task entirely, tell them to delete it in the app.
