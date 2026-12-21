# 05 — Persistence & File Format

## 1. Storage keys

| Key | Format | Status |
|---|---|---|
| `drawer-planner-v3` | library, schema 3 | **current**, written on every save |
| `drawer-planner-v2` | library, schema 2 | read once for migration if v3 is absent |
| `drawer-planner-v1` | single layout, schema 1 | read once for migration if v3 and v2 are absent |

Migration is lazy: nothing is written until the first save after a successful load. A migrated
library is re-saved in v3 shape on the next mutation.

### `drawer-planner-v3` value

```json
{
  "v": 3,
  "app": "drawer-planner",
  "currentLayout": "Sample devices",
  "layouts": {
    "Sample devices": {
      "drawer":  { "w": 600, "d": 300, "h": 69, "gap": 10, "constrainInside": true },
      "devices": [ { "id": "d1", "name": "Power strip", "w": 320, "d": 55, "h": 40,
                     "rot": 0, "x": 0, "y": 0, "below": null, "ci": 0,
                     "cables": [ {"side":"right","depth":50}, {"side":"none","depth":0} ] } ],
      "nextId": 6,
      "snap": 5,
      "updated": 1767261600000
    }
  }
}
```

`updated` is a snapshot timestamp only; nothing reads it. There is no schema migration function —
version differences are absorbed entirely by `normLayout()`'s defaulting and coercion.

## 2. Save behaviour

- Every mutation funnels through `drawCanvas()`, which calls `scheduleSave()`.
- `scheduleSave()` sets a 400 ms debounce timer; `flushSave()` writes immediately if a save is
  pending.
- `flushSave()` is also called on `beforeunload`, on `visibilitychange` when the tab becomes
  hidden, before switching / creating / copying / exporting a layout.
- A write always snapshots the **active** working state into `state.layouts[currentLayout]` first,
  so the in-memory library and the working copy cannot drift.
- On a `QuotaExceededError` or a blocked store (private mode) the `savedNote` line switches to
  `⚠ Auto-save unavailable (storage blocked or full) — use Export JSON.` and the app keeps working.
- On success `savedNote` shows `Auto-saved "<layout>" at HH:MM:SS · N layouts in this browser.`

## 3. Load behaviour

`loadStore()` tries, in order: v3 → v2 → v1.

1. Parse; reject if `layouts` is missing/empty (v3/v2) or if the object is not a layout (v1).
2. `normLayout()` every entry.
3. `currentLayout` = stored name if it still exists, else the first key.
4. `adoptLayout()` copies the entry into the working `state` and selects the first device.
5. Return `true`.

If all three keys are absent or unusable, the app seeds the library with the built-in example
layout (`Sample devices`), which is then written on the next save.

## 4. Layout library operations

| Operation | Semantics |
|---|---|
| **Open** | Flush current, adopt the target, refresh. A no-op if the name does not exist. |
| **+ New** | Blank device list, **same drawer dimensions and gap** as the current layout, snap preserved. Name `New layout`, suffixed if taken. |
| **Duplicate** | Deep copy of the current layout. Name `"<current> copy"`. |
| **Rename** | Delete the old key, write under the new one. Empty input reverts. A taken name is suffixed rather than overwriting. |
| **Delete** | Refused if it is the last layout (with an explanatory alert). Otherwise confirmed, then the first remaining layout is adopted. |
| **Load example** | Creates a *new* layout rather than replacing the current one, so user work is never clobbered. |

`uniqueName(base)` appends `" 2"`, `" 3"`, … until free.

Layout names are the dictionary keys, so they are unique by construction; collisions are resolved
by renaming, never by overwriting (except on an explicit import overwrite).

## 5. Export

The **Export JSON** button downloads the whole library:

- Filename: `drawer-layouts-YYYY-MM-DD.json`
- Pretty-printed with 2-space indent, `application/json`
- Includes every layout, plus `currentLayout`, `app`, `v`, `exported`
- Object URLs are revoked 2 s after the click

Export is the only durable backup: clearing site data destroys the `localStorage` copy.

## 6. Import

`normalizeImport()` accepts two shapes:

1. **Library** — top-level `layouts` object → imported as-is.
2. **Bare layout** — top-level `drawer` + `devices` array → wrapped as a single layout named after
   the file (extension stripped).

Anything else throws `Unrecognised file — expected a drawer-planner export.` and the error is shown
in an alert; the existing library is untouched.

Merge algorithm:

1. For every incoming name, `normLayout()` it.
2. If any incoming name already exists, ask once:
   - **OK** → overwrite the clashing entries.
   - **Cancel** → keep both; the incoming entry is renamed with `uniqueName()`.
3. Import non-clashing entries under their own names.
4. Adopt `currentLayout` from the file if it survived, else the last imported layout.
5. Save, refresh, and report `Imported N layout(s); R renamed to avoid clashes.` in `savedNote`.

The file input's value is cleared afterwards so the same file can be re-imported in one session.

Compatibility: v1 and v2 exports import cleanly. v1/v2 devices have no `below` field → normalised
to `null` (floor). v1/v2 drawers have no `gap` → normalised to `10`.

## 7. Data-loss risks

| Risk | Mitigation |
|---|---|
| Clearing site data / "clear browsing history" | Export JSON |
| Private window | Export JSON (autosave warns) |
| Hard crash inside the 400 ms debounce window | `beforeunload` + tab-hide flush cover normal cases; a killed tab may lose the last keystrokes |
| Different browser or profile | Layouts do not sync; export/import |
| Opening the file from `file://` in browsers that scope storage per path | Serve over `http://localhost` or export |
| Two tabs open at once | Last write wins; no locking or merge. Avoid parallel editing of the same library |
