# Daily Planner — v1.0

A personal daily planner with weekday, Saturday and Sunday routines, a daily dashboard and weekly progress, synced across devices.

**Live site:** https://biz4pradip-cyber.github.io/daily-planner/ (short link: https://tinyurl.com/gp-planner)

## Features in v1.0

**Dashboard**
- Opens straight to today's tasks, with Yesterday / Today / Tomorrow buttons
- Weekly progress card: efficiency %, total and completed tasks, status, and a bar chart for each day
- History tab with past weeks; tap any day to open it

**Routines**
- Weekday routine (Mon–Fri) that repeats automatically
- Separate Saturday and Sunday routines, each with an "add to week" switch and a "take the day off" option
- Week planner: add tasks for one weekday only, skip a repeating task on a day, or edit a repeating task for one weekday (with Reset)
- Each task has a start/end time, an activity checklist, and optional notes per activity
- Sort by time, drag to reorder, undo on delete

**Editing**
- Setup mode where every label, task and the accent colour can be edited
- "Update template" returns to the dashboard

**Sync and security**
- Data syncs between devices through a Supabase database (one shared copy)
- PIN lock: the planner asks for the PIN every time it's opened; Lock button on the dashboard
- The database only accepts reads and writes through PIN-checked functions; 8 wrong tries lock it for 15 minutes

## Notes
- Everything is in `index.html`; there is no build step.
- The Supabase key in the page is the public "anon" key. Access to the data is protected by the PIN check in the database, not by the key.
