# v2 Implementation Spec — 5 features

_Written 2026-12-10 by the planner agent; approved for build by Vinai. Implementers follow it literally. Rounds: A = due dates + reminders, B = search/shortcuts/undo, C = tags, D = subtasks + notes._

**Pre-existing issues to fix in Round A:** `load()` only defaults `priority`, not `status` (fixed by `normalize()`). Every mutation calls `render()` which rebuilds all rows, so a timer re-render would destroy an input the user is typing in (see R4, `safeRender()`).

## 1. Data shape

```json
{
  "id": "lq3k9x2ab1c",
  "text": "Send invoice to ACME #work #finance",
  "status": "todo",
  "priority": "high",
  "created": "2026-12-10T09:00:00.000Z",
  "due": "2026-12-12",
  "remindAt": "2026-12-12T09:30",
  "reminded": false,
  "notes": "Use the new template.",
  "subtasks": [ { "id": "lq3kaa01xyz", "text": "Draft", "done": true } ]
}
```

- `due`: local `YYYY-MM-DD` or `null`. Never `new Date(due)` (R1).
- `remindAt`: raw `datetime-local` value `YYYY-MM-DDTHH:MM` (local, no tz) or `null`. `new Date(remindAt)` parses as local — correct.
- `reminded`: `true` once fired or silenced.
- Tags are NOT stored; parsed from `text`.

### Defaulting: one `normalize(raw, fromImport)` used by both `load()` and Import. Builds a new object with only known fields (never `...raw`). Each round adds its fields.

| Field | Rule |
|---|---|
| entry | load: skip non-objects / non-string `text`. Import: keep current rule (non-empty trimmed text). |
| `id` | load: keep non-empty string else `uid()`. Import: always `uid()`. |
| `text` | load: as stored. Import: `.trim()`. |
| `status` | `STATUSES[raw.status] ? raw.status : 'todo'` (now in load too) |
| `priority` | `PRIORITIES[raw.priority] ? raw.priority : 'med'` |
| `created` | string else `new Date().toISOString()` |
| `due` | keep if `/^\d{4}-\d{2}-\d{2}$/` AND real date (`new Date(y,m-1,d)` parts round-trip); else `null` |
| `remindAt` | keep if `/^\d{4}-\d{2}-\d{2}T\d{2}:\d{2}$/`; else if string with valid `new Date(s)` → `toLocalInput(date)`; else `null` |
| `reminded` | `raw.reminded === true`; forced `false` if `remindAt` null |
| `notes` (D) | string → `.slice(0,2000)`; else `''` |
| `subtasks` (D) | array → keep items with non-empty string `text` → `{ id: (load && non-empty string s.id) ? s.id : uid(), text: s.text.trim().slice(0,200), done: s.done === true }`; else `[]` |

New tasks from the add form set `due`, `remindAt`, `reminded:false`, `notes:''`, `subtasks:[]` explicitly. Export unchanged.

## 2. Filters and layout

Four independent, non-persisted filters: `filter` (status, existing), `dateView` (`'all'|'today'|'week'|'overdue'`), `tagFilter` (string|null), `searchQuery` (lowercased, trimmed). Visible = passes all four (AND). One `passes(t, skip)` where `skip` names a filter to leave out:
- status button count for k: tasks with status k (or all) that pass `passes(t,'status')`
- date view count for v: tasks in v that pass `passes(t,'date')`
- list: `passes(t)`

Date predicates via `todayStr()`: `today`: `due === today`; `week`: `today <= due <= addDays(today,6)` (string compare); `overdue`: `due < today && status !== 'done'`.
**Decision:** "This week" = rolling 7 days (title "next 7 days"). Rejected: Mon–Sun calendar week (empty on Sundays).

Open-task sort: priority rank, then `due` ascending (no due last), then existing order (stable).

### `#tasks` layout, top to bottom (holds at 375px)
1. `#add-form` wraps to two rows (`flex-wrap: wrap`; `#new-task` `flex: 1 1 100%` at ≤480px). Row 1: `#new-task` + Add. Row 2: `#new-priority`, `<label class="mini">Due <input type="date" id="new-due"></label>`, `<label class="mini">Remind <input type="datetime-local" id="new-remind"></label>`.
2. `#filter-bar` one row: `<input type="search" id="search" placeholder="Search  ( / )">` (`flex:1; min-width:0`) + `<select id="date-view">` options "Any date", "Today (2)", "This week (5)", "Overdue (1)".
3. `#filters` status buttons with counts (existing).
4. `#active-filters` shown only when tag filter or search active: tag pill `#work ✕` (Round C) + "Clear filters" button (resets `dateView`, `tagFilter`, `searchQuery`, empties `#search`; keeps status filter).
5. Lists. `#empty` text: "No tasks match these filters." when any filter active, else "No tasks here."

**Decision:** date view is a `<select>`. Rejected: a second row of 4 buttons (extra wrapped lines at 375px).

`#toasts` fixed container for reminder banners + undo toast: `position:fixed; bottom:12px; left:50%; transform:translateX(-50%); width:min(480px, calc(100% - 24px))`, `role="status"`, `aria-live="polite"`; toasts use `var(--card)`, `var(--line)`, `var(--text)`.

## 3. Features

### Feature 1 — Due dates (Round A)
UI:
- `#new-due` on add form.
- Row badge after text: `.badge.overdue` "Overdue · 8 Dec" (`var(--danger)`, border `var(--high-line)`), only when not Done. `.badge.due` "Today" / "Tomorrow" / "Fri 12 Dec", muted; bold/accent when today. Done rows: muted `.badge.due`, never Overdue.
- Detail panel line: `Due [date] [✕ clear]`.
- `#date-view` select.

Functions — add: `todayStr()` (local getFullYear/getMonth/getDate, zero-padded); `addDays(str,n)` (`new Date(y,m-1,d+n)` → format); `formatDue(str)` (`toLocaleDateString(undefined,{weekday:'short',day:'numeric',month:'short'})` on `new Date(y,m-1,d)`); `dueState(t)` → `'overdue'|'today'|'week'|'later'|null`; `normalize()`; `passes()`.
Change: `load()`/Import use `normalize`; `render()` date-view counts, sort, empty text; `fillList()` badge + `li.dataset.id = t.id`; add `onsubmit` reads/clears `#new-due` + `#new-remind`, and if `!passes(newTask)` resets all filters; `renderHelpTodo()` adds "N overdue task(s)." / "Nothing overdue." and "N due today."
Midnight rollover: the 30s reminder tick stores `lastDay`; if `todayStr()` changed → `safeRender()`.
Edge: empty date input → `null`; clearing in panel → `null`; Done task due today counts under Today but sits in Completed.

### Feature 2 — Reminders (Round A)
UI:
- `#new-remind` on add form; panel line `Remind [datetime-local] [✕ clear]`.
- Row `.badge.bell` "🔔 12 Dec 09:30" only when `remindAt && !reminded && status !== 'done'`.
- Reminder banner: toast "🔔 Reminder: <task text>", plus "(was due 09:30)" if >60s late; buttons **Show** and **Dismiss**; does NOT auto-hide.
- Help line about desktop alerts with `#notify-enable` ("Enable desktop alerts") visible only when `notifyState()==='default'`.

Detail panel (built in A, extended in D):
- Each row gets a leading `.expand` button ▸/▾ with `aria-expanded`, `aria-label="Details"`.
- One open at a time: `openId`.
- li always `flex-wrap: wrap`; panel `.detail` with `flex-basis:100%`, bg `var(--bg)`, border `var(--line)`, built by `renderDetail(t)`.
- Date/remind inputs in panel and on add form share one helper `dateField(labelText, type, value, onChange)`.
**Decision:** explicit ▸ button. Rejected: single-click on text (conflicts with double-click edit).

Functions:
- `notifyState()`: `'unavailable'` if `!('Notification' in window)` or `!window.isSecureContext` (file: in Chrome gives `'denied'`); else `Notification.permission`.
- `askNotifyPermission()`: only from user-gesture handlers (add submit with remind set, panel remind `change`, `#notify-enable`); only when state `'default'` and localStorage `todos-notify-asked` unset; set flag, then `Promise.resolve(Notification.requestPermission()).catch(()=>{}).then(renderHelpTodo)`; all in try/catch.
- `checkReminders()`: after first `render()`, `setInterval(checkReminders,30000)`, and on `visibilitychange` → visible. For each `t` with `remindAt && !reminded && status!=='done' && new Date(t.remindAt) <= Date.now()` → `fireReminder(t)`. If any fired: `save()` then `safeRender()`. Also does midnight rollover.
- `fireReminder(t)`: set `t.reminded = true` FIRST; `showBanner`; if `notifyState()==='granted'`: `try { const n = new Notification('To-Do reminder',{body:t.text, tag:t.id}); n.onclick = () => { window.focus(); showTask(t.id); n.close(); }; } catch {}`. Banner always shows.
- `showTask(id)`: switch to Tasks tab; if task fails `passes`, reset filters; `openId = id`; render; `scrollIntoView({block:'center'})`; add `.flash` (2s outline animation, `var(--accent)`).
- `removeBanner(id)` on delete or Done.
- `setStatus(t,v)` replaces inline `sel.onchange`; when `v==='done'` → `t.reminded = true`, `removeBanner(t.id)`.
- Changing `remindAt` (panel or add) sets `reminded=false`; a past time fires on next check (correct).

Toasts: generic `showToast({ key, text, actions:[{label,fn}], timeout })`; non-zero timeout auto-hides; `key` dedups. More than 3 reminder banners → collapse oldest into "…and N more reminders".
**Decision:** Done silences (`reminded=true`) but keeps `remindAt`. Rejected: deleting `remindAt` on Done.
Edge: several missed reminders all fire on open (capped as above); hidden tab throttling covered by `visibilitychange`; denied/unavailable → banner only, no errors; imported past reminders with `reminded:false` fire (intended).

### Feature 3 — Search, shortcuts, undo (Round B)
- `#search` on `input`: `searchQuery = value.trim().toLowerCase()`, `render()`. Match: `t.text` (incl. #tags) contains query; from Round D also `t.notes` and subtask texts. Plain case-insensitive substring.
- Undo toast: `Deleted "<text>" · Undo` or `Removed N Done task(s) · Undo`, timeout 8000.
- `deleteTasks(ids, label)`: record `lastUndo = { items:[{task,index}] }` (ascending index); remove; `save()`; `render()`; remove their banners; if `openId` among them → `null`; show toast key `'undo'` (replaces previous); 8s timer sets `lastUndo = null`.
- `undo()`: for each item ascending, if id not already in `todos`, `splice(Math.min(index, todos.length), 0, task)`; `save()`; `render()`; hide toast; `lastUndo = null`.
- ✕ → `deleteTasks([t.id], ...)` with NO `confirm()`. Clear done: none → toast "No Done tasks to clear." (no alert); else `deleteTasks(doneIds)` no confirm. Import keeps its `confirm()`.
**Decision:** single-level undo valid for 8s. Rejected: multi-level stack.
- Keyboard: one `document.addEventListener('keydown', onGlobalKey)`; `isTypingTarget(el)` = INPUT/TEXTAREA/SELECT/isContentEditable.
  - Ctrl/Cmd+Z: if not typing target and `lastUndo` → `preventDefault()`, `undo()`. Inside fields leave native undo.
  - Then ignore if ctrl/meta/alt, `isComposing`, or typing target.
  - `/`: preventDefault, `showTab('tasks')`, focus `#search`.
  - `n`/`N`: preventDefault, `showTab('tasks')`, focus `#new-task`.
  - `Escape`: if searchQuery → clear; else if tagFilter → clear; else if `openId` → close panel; else dismiss undo toast.
  - `#search` own keydown: Escape → preventDefault, clear value + `searchQuery`, `render()`, `blur()`.
  - Extract `showTab(name)` and reuse in `.tab[data-tab]` handler.
- Edge: new delete replaces earlier undo; storage event during undo window → duplicate-id guard.
- How to use it: shortcuts line `/` search, `n` new task, `Esc` clear, `Ctrl+Z` undo delete.

### Feature 4 — Tags (Round C)
**Decision:** tags are `#word` tokens in task text, parsed each time, never stored. Rejected: separate tag field (clutters add form, needs own defaulting).
- `parseTags(text)`: regex `/(^|\s)#(\p{L}[\p{L}\p{N}_-]{0,29})/gu` (must start with letter, so "#1" isn't a tag); lowercase, dedupe, first-seen order.
- `displayText(text)`: remove tag tokens, collapse whitespace; if empty → raw text. `.text` span shows it; inline edit edits raw `t.text`.
- `makeChip(tag)`: `<button type="button" class="tag">` with `textContent = '#' + tag`, placed after the text.
- `tagHue(tag)`: djb2 hash `% 12 * 30`; `chip.style.setProperty('--hue', h)`.
- CSS: `.tag { background: hsl(var(--hue) 70% var(--tag-bg-l)); color: hsl(var(--hue) 65% var(--tag-fg-l)); border:none; border-radius:999px; padding:0 8px; font-size:.8rem; }`; `:root` `--tag-bg-l:90%; --tag-fg-l:28%`; dark `--tag-bg-l:24%; --tag-fg-l:82%`. Chips keep colours in High/Done rows; Done line-through on `.text` only.
- Chip click: `tagFilter = (tagFilter===tag ? null : tag)`, `render()`. Predicate `parseTags(t.text).includes(tagFilter)`. `#active-filters` pill "#tag ✕" clears; so do "Clear filters" and Esc chain.
- Add form keeps tag filter if new text contains it (via the `passes` rule).

### Feature 5 — Subtasks and notes (Round D)
Panel, below Due/Remind:
- Notes `<textarea class="notes" maxlength="2000" rows="3" placeholder="Notes">` width 100%; `input` → `t.notes = value` + debounced `save()` (400ms); NEVER `render()` while typing; `blur` → `save()` + `safeRender()`.
- Checklist rows: checkbox, text span (`textContent`, line-through when done), ✕. Add input `.sub-add` maxlength 200, placeholder "Add a step, press Enter".
Row: `.badge.progress` "3/5" when subtasks exist (`var(--done)` when all done; click toggles panel); 📝 icon with `title="Has notes"` when `notes.trim()`.
Functions: `addSubtask(t,text)` (ignore empty; push `{id:uid(), text, done:false}`; save; render; refocus `document.querySelector('[data-id="'+CSS.escape(t.id)+'"] .sub-add')`); `toggleSubtask(t,sid)`; `deleteSubtask(t,sid)` (no undo). Extend `normalize()` and search.
**Decision:** all subtasks ticked does NOT mark task Done. Rejected: auto-complete.
Edge: deleting a task with open panel → `openId = null`; undo restores notes + subtasks (whole object kept).

### Help tab, every round
Dated "What's built" line at top (one per round, newest first); update "How to use it" (Add, Delete, Filter, plus Dates, Reminders, Search & shortcuts, Tags, Details) and "Next steps". `renderHelpTodo()` adds: overdue count; due-today count; "Desktop alerts: on / off – click Enable / blocked in browser settings / not available here (in-page banners only)"; Round D optionally "N task(s) with unfinished steps".

## 4. Browser tests per round
All rounds: no console errors; data survives refresh; light + dark; layout holds at 375px.

**Round A**
1. Add "A" Due=today → row "Today"; date view "Today (1)" lists it.
2. ▸ a task, Due=yesterday → red "Overdue · <date>"; "Overdue (1)"; Help "1 overdue task(s)".
3. Set it Done → no Overdue badge, overdue 0, muted due in Completed.
4. Due today+6 and another today+7 → only first in "This week"; status × date counts agree (e.g. To Do + Overdue).
5. Remind = now+1 min (allow notifications if asked) → within ~90s banner (+ desktop notification if http(s) and allowed); Show scrolls + flashes; refresh doesn't re-fire.
6. Over file:// → no crash, Help says alerts not available, banner still fires.
7. Missed: Remind now+1 min, close tab, wait 2 min, reopen → banner "(was due HH:MM)", once.
8. Remind in future, mark Done before → never fires, bell gone; back to To Do doesn't fire.
9. Back-compat: Import an old v1.3 export and `localStorage.todos='[{"text":"x"}]'` + refresh → To Do, Medium, no due, no reminder. Export→Import round-trips `due` and `remindAt`.
10. 375px: add form row 2 wraps cleanly; open panel fits; banners fit.

**Round B**
1. Type "inv" → filters per keystroke, counts update; Esc in box clears + blurs.
2. Focus on body: `/` focuses search (no "/" typed); `n` focuses new-task (no "n").
3. Typing "/n" in new-task types it, focus doesn't jump.
4. ✕ → no confirm; gone; toast "Deleted … · Undo"; Undo restores at original position with due + reminder.
5. Delete, Ctrl+Z on body → restored. Ctrl+Z in search → native, no restore.
6. 3 Done → Clear done → Undo → all 3 back. Clear done with none → "No Done tasks" toast.
7. Delete, wait 9s, Ctrl+Z → nothing; toast gone.
8. On Help tab press `/` → Tasks tab, search focused.

**Round C**
1. Add "Pay rent #home #urgent" → "Pay rent" + 2 chips; dbl-click edit shows raw text.
2. Second "#home" task → same colour, after refresh, both themes.
3. Click #home → only #home tasks, pill "#home ✕"; ✕ or chip again clears.
4. #home + search "rent" + status To Do = AND; "Clear filters" resets all but status.
5. "Fix #1 bug" no chip; "#café" chip; "#Work" == "#work".
6. Text only "#idea" → shows "#idea" + chip (not blank).
7. `#a<b>` renders literally, no injection.

**Round D**
1. ▸, type notes 10s while a reminder fires → focus/text kept; after refresh notes kept, 📝 shows.
2. Add 3 subtasks with Enter → focus stays in add box; row "0/3".
3. Tick 2 → "2/3"; tick third → green "3/3"; task NOT Done.
4. Delete a subtask → count updates.
5. Search word only in notes/subtask → matches.
6. Delete task with notes+subtasks, Undo → all restored.
7. Export→Import → notes/subtasks round-trip with new ids; `subtasks:"junk"` or text-less items → `[]` / dropped.
8. 375px panel fits; notes `<script>` literal.

## 5. Risks
- **R1** `new Date('2026-12-12')` parses as UTC → wrong day / early overdue in UTC+. Compare strings vs `todayStr()`; build with `new Date(y,m-1,d)`; never `toISOString().slice(0,10)` for today.
- **R2** Don't store `remindAt` as ISO-with-Z; store raw input value.
- **R3** Buttons inside `#add-form` need `type="button"` or they submit.
- **R4** Re-render while typing: timers, storage events, reminder ticks use `safeRender()` — skips and sets `pendingRender = true` when `document.activeElement` is inside `#list`/`#done-list`, renders on next `focusout` from the list. User actions still use `render()`.
- **R5** New fields in both load and Import → `normalize()`; never spread `...raw`.
- **R6** `Notification.requestPermission()` only from click/submit/change; wrap in `Promise.resolve`; file:// unavailable → banner alone.
- **R7** Set `reminded = true` before showing, then `save()`.
- **R8** Shortcuts must not fire while typing (incl. inline edit, datetime picker); search needs own Esc.
- **R9** No `innerHTML` for task text, notes, subtasks, chips, toasts. `el.innerHTML = ''` to clear is fine.
- **R10** New task hidden by filters → reset filters when `!passes(newTask)`.
- **R11** Undo: clamp index, skip existing ids.
- **R12** No hard-coded colours; theme variables; tag colours via `--hue` + per-theme lightness.
- **R13** Real build date in Help; PLAN.md, README.md updated in the same change.
