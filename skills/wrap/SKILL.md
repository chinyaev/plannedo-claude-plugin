---
name: wrap
description: Wrap up a work session in Plannedo — mark the tasks that got done, capture what is left open, and add a short note to today's journal. Run it at the end of a session or the working day.
disable-model-invocation: true
---

Close out the user's work session in Plannedo. This command changes the planner, so it works in two phases: propose, then apply.

## 1. Gather

- Call the Plannedo `get-day` tool with no arguments for today's tasks, overdue tasks and journal.
- Work out what was actually done in this session from the conversation itself. If the working directory is a git repository, also look at today's commits on the current branch (`git log --since=midnight --oneline`); treat them as evidence, not as the full story.

## 2. Propose

Show one compact proposal with three parts. Leave out a part that would be empty.

- **Mark done** — open or overdue tasks that this session clearly finished. Match on meaning, not exact wording, but only include a task when the evidence is unambiguous. If a task is only partly done, do not list it here.
- **Add for later** — work that was started or discovered and left open. One line each, with the day you suggest (tomorrow by default).
- **Journal** — two or three plain sentences about what got done today, written in first person as the user would write it. Facts only: no praise, no filler, no mention of Claude. If today's journal already says the same thing, propose nothing.

Then ask the user to confirm, and let them drop or edit any line. Do not change anything in Plannedo before they answer.

## 3. Apply

After the user confirms, and only for the lines they kept:

- `complete-task` for each task to mark done.
- `add-task` for each new task, with the agreed date.
- `schedule-tasks` once, if the user asked to carry unfinished tasks over to another day.
- `write-journal` once with the agreed text. It appends to the entry; it never replaces what is there.

Finish with one line saying what was marked done, what was added and whether the journal was updated.

## Limits

- Nothing can be deleted through Plannedo's tools. If the user wants a task removed, tell them to delete it in the app.
- Do not put source code, secrets or customer data into tasks or the journal. They are stored in the user's Plannedo account, outside this machine.
