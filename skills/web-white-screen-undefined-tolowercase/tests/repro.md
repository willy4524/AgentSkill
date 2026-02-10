# Minimal repro (reference)

## Symptom

White screen after navigation/click.

Console:

- `Uncaught TypeError: Cannot read properties of undefined (reading 'toLowerCase')`

## Repro steps (example)

1. Open **Executive View / 總控**.
2. Go to **Projects**.
3. Click a project row to open the detail drawer.
4. Observe: white screen; console shows `undefined.toLowerCase`.

## Root cause (example mapping)

Source:
- `components/ProjectDetailDrawer.tsx` activity computation
- problematic fields included `task.title`, `discussion.topic`, etc. which can be missing in dirty/partial data

Fix:
- sanitize/coerce via `lower(v)` and guard each optional field before pushing into needles

## Verification

1. F5.
2. Repeat the click path.
3. Confirm:
   - UI renders
   - no `toLowerCase` TypeError

## Evidence to attach

- Screenshot of console before/after
- Commit hash / PR link

