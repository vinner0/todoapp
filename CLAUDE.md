# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A single-file personal to-do app: `index.html` holds all HTML, CSS and plain JavaScript. No framework, no build step, no server, no package manager, no tests. `PLAN.md` is the design record (decisions, rejected alternatives, build-step checks); `README.md` is the user-facing how-to.

## Running / checking

- Open `index.html` directly in a browser (`file://`). There is nothing to build or install.
- Verification is manual in the browser, using the per-step checks in the `PLAN.md` "Build steps" table (no console errors, data survives refresh, filter counts update, Export → clear → Import round-trips, layout holds at 375px width).
- `todos-*.json` files are Export backups / import test fixtures, not app source.

## Architecture (all in the `<script>` block of `index.html`)

- **State:** one in-memory array `todos`, persisted whole to `localStorage` key `todos` via `save()` after every mutation. `todos-last-export` stores the last Export timestamp (shown in Help).
- **Backward compatibility:** `load()` and Import both default a missing/invalid `priority` to `med` and invalid `status` to `todo`. Import regenerates `id`s and **replaces** the list (after confirm). Keep these defaults when changing the schema so older exports still load.
- User text is always set via `textContent`, never `innerHTML` — keep it that way.

## Conventions

- Keep it one file with no dependencies; `PLAN.md` explicitly rejects frameworks, servers and cloud sync for now.
- The **Help tab** (`#help` section) must be updated in the same change as any feature change: add a dated line to "What's built" (newest first), and update "How to use it" / "Next steps". Its "What you need to do" list is generated live by `renderHelpTodo()`.
- When the design changes, update `PLAN.md` (header date/status, features, data shape) and `README.md` if user-facing behaviour changes.
