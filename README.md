# Daily Planner — v1.2

A personal daily planner with weekday, Saturday and Sunday routines, a daily dashboard and weekly progress, synced across devices.

**Live site:** https://dailyplanner.dpdns.org/ (also https://tinyurl.com/gp-planner and the old github.io address, which forward here)

## New in v1.2 — Night Review page
- The dashboard shows a compact **Tonight's Review · OPEN** card; the review now has its own page.
- **Focus:** today's fix with "Did I do it today?" (Kept it / Not yet), how many days it has been the focus, and how often it was kept in the last 5 reviews.
- **Kept it →** Keep same / Next step / New task (pick the task). **Not yet →** Try again / Make it smaller.
- **What to improve:** Purpose, Amount, Method, Quality or Mind, each with a guiding question and an example fix.
- **Tomorrow's fix** (task + "When ___, I will ___") and **Tomorrow starts with** (first three tasks), then Save.

## v1.1 — Night review
- **Tonight's review** card on the dashboard: mark whether you kept yesterday's fix (Kept it / Not yet), pick the task that slipped most, write your fix ("When ___, I will ___") and save. Saving also ticks your "Night review" task.
- **Today's fix** appears the next day right under the task that slipped.
- Tasks are grouped into **Morning · Day · Evening · Night** sections by start time, each with an editable subtitle. A task's section can be set by hand in its details.
- Progress card shows the selected day's completion; History lists recent night reviews.
- Green accent option, matching the "Right Routine" design.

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
