---
name: web-white-screen-undefined-tolowercase
description: Fix React/Vite webapp white-screen crashes caused by calling string methods (especially toLowerCase) on undefined/null. Use when console shows "Cannot read properties of undefined (reading 'toLowerCase')" or similar, and you need: (1) minimal repro steps, (2) map minified bundle error to source, (3) implement guards/schema cleaning/fallbacks, and (4) provide F5 verification steps + evidence.
---

# Workflow

## 1) Minimal repro

1. Open the app.
2. Navigate to the failing module/page (e.g. **MeetingRoom** or **Projects → click a project**).
3. Observe the white screen and console error:
   - `Uncaught TypeError: Cannot read properties of undefined (reading 'toLowerCase')`

Record:
- URL/route
- the click path
- the exact console stack (file + line/col)

## 2) Map bundle location → source

If the stack points to a built asset (e.g. `dist/assets/index-xxxx.js:209`):

1. In repo, search for risky calls in source:
   - `toLowerCase(`
   - also check `trim(`, `includes(`, `split(` on values that may be missing
2. Narrow candidates by feature/module name (component filename, route, UI label).
3. Open the likely component and locate the exact code path that would run on page open/click.

## 3) Identify the undefined field

Typical culprits:
- `task.title`, `discussion.topic`, `project.name`, `id`, `tag` arrays
- message/log fields that may be missing in older data

Confirm by:
- adding a temporary `console.log` for the suspected field(s), or
- reproducing with a record that has missing/empty fields.

## 4) Fix patterns (choose one or combine)

Prefer centralized coercion + safe string ops:

- Safe lower helper:
  - `const lower = (v: unknown) => (v == null ? '' : String(v).toLowerCase());`
- Guard each field:
  - `if (x != null) lower(x)`
- Fallback to empty string before calling string methods:
  - `(maybeStr || '').toLowerCase()`

If the data shape is unreliable, add schema cleaning at the boundary (API/event bus/local storage restore).

## 5) Prevention

- Never call `something.toLowerCase()` unless `something` is known string.
- When composing search blobs: coerce all parts via `String(...)` and default `''`.
- Add a lightweight regression check:
  - create a fixture with missing fields (title/topic/id) and ensure UI renders.

## 6) Acceptance (F5)

1. Hard refresh (F5).
2. Repeat the repro click path.
3. Pass criteria:
   - no white screen
   - no `toLowerCase` TypeError in console
   - page content renders (drawer/list/etc.)

## Example (real incident)

- Root cause: calling `.toLowerCase()` on undefined fields when building search needles for activity filtering.
- Fix direction: sanitize/coerce all values before `.toLowerCase()` and guard optional fields.
