---
name: today
description: Show the user's Plannedo day — open tasks, overdue tasks, habits left and what is already done. Use when the user asks what is on their plate, what is planned for today or another day, or what is left to do.
argument-hint: "[today | tomorrow | YYYY-MM-DD]"
---

Show the user their day in Plannedo.

1. Call the Plannedo `get-day` tool. If the user gave a day in `$ARGUMENTS`, pass it as `date`; otherwise call it with no arguments to get today.
2. Reply with a short plain summary, in this order, skipping any part that is empty:
   - **To do** — open tasks in the order returned. Show the time first when a task has one, and mark high priority. Indent open subtasks under their task.
   - **Overdue** — tasks carried over from earlier days, each with its original date.
   - **Habits** — the habits not yet checked off.
   - **Done** — one line with the count, and the titles if there are five or fewer.
3. If the journal entry for the day is not empty, mention that there is one; do not print it unless the user asks.

Keep it scannable: task titles exactly as written, no commentary on the user's workload, no advice unless asked.

This command only reads. Do not add, change or complete anything. If the day has no tasks at all, say so in one line and offer to add one.
