# To-Do App — Plan

_Created: 2026-12-10 · Updated: 2026-12-10 (red High / green Done colours, app heading, light/dark theme) · Status: v1.3 built; reminders awaiting design go-ahead_

## Goal
A simple personal tracker for **tasks and their status**, as a single HTML page. It opens with a double-click, with no install, no server and no account.

## Technology decision

| Choice | Decision |
|---|---|
| Page | One `index.html` with HTML, CSS and JavaScript all inside it |
| Framework | None (plain JavaScript) |
| Storage | Browser `localStorage`, plus Export/Import JSON for backup |
| Build tools | None |

**Why:** it is the smallest thing that works. You can read and edit one file yourself, and there is nothing to install or start.

**Rejected:**
- React/Vue: needs a build step, which is too much for one personal list.
- Python (Flask) + SQLite: you'd have to start a server before using it. Revisit if you need several devices to share the list.
- Google Sheets / cloud sync: needs accounts and API keys. Deferred.

**Tradeoff to remember:** localStorage belongs to one browser on one PC. Clearing browser data wipes the list unless you exported it. Export regularly.

## What is tracked
Three things per task: **the task**, **its priority** and **its status**.

| Priority | Notes |
|---|---|
| High | Sorted to the top of open tasks |
| Medium | Default for a new task, and for old or imported tasks with no priority |
| Low | Sorted to the bottom of open tasks |

| Status | Meaning |
|---|---|
| To Do | Not started (the default for a new task) |
| In Progress | Being worked on |
| Done | Finished |

Stored as:

```json
{ "id": "unique id", "text": "Buy printer paper", "status": "todo | doing | done", "priority": "high | med | low", "created": "2026-12-10T09:00:00Z" }
```

`id` and `created` are internal and never shown. The whole list is saved under one localStorage key, `todos`.

## Features (v1)
1. Add a task with a priority (new tasks start as **To Do**, **Medium**)
2. Change a task's priority and status from dropdowns
3. Open tasks are sorted High → Medium → Low (oldest first within a priority)
4. Done tasks stay in the list, moved down to a **Completed** section
5. Edit a task's text (double-click it), and delete a task
6. Filter tabs: **All · To Do · In Progress · Done**, each with its count
7. "Clear done" button
8. Export the list to a `.json` file, and import it back
9. **Help tab**: What is this · What's built · What you need to do · How to use it · Next steps
10. Colour cues: High-priority open tasks in red, Done tasks in green; bold gradient app heading
11. Light/dark theme toggle in the header, saved in localStorage key `todos-theme` (first visit follows the system setting)

**Dropped from the first plan:** due dates, overdue highlight.

## File layout
```
ToDo/
├── index.html   ← the whole app
├── README.md    ← how to open it and back it up
└── PLAN.md      ← this file
```

## Build steps (each has a check)

| # | Step | Check |
|---|---|---|
| 1 | Page skeleton: header, Tasks/Help tabs, input box, list | Opens in the browser with no console errors |
| 2 | Add, list and delete, saved to localStorage | Items are still there after a refresh |
| 3 | Status dropdown, inline edit, filters with counts | Changing status moves the task between filters and the counts update |
| 4 | Clear done, Export/Import JSON | Export, clear everything, import, and all items come back |
| 5 | Help tab and styling (works at mobile width) | Help shows the five sections with live counts; layout holds at 375px |
| 6 | Final pass in the browser | Every check above passes |

## Not in v1 (possible later)
- Due dates
- Multi-device sync (would need a server or a cloud service)
- Reminders, categories, login
