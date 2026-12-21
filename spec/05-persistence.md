# 05 — Persistence & File Format

## 1. Storage keys

| Key | Format | Status |
|---|---|---|
| `drawer-planner-v5` | library, schema 5 | **current**, written on every save |
| `drawer-planner-v4` | library, schema 4 | read once for migration if v5 is absent |
| `drawer-planner-v3` | library, schema 3 | read once for migration if v5 and v4 are absent |
| `drawer-planner-v2` | library, schema 2 | read once for migration if v5, v4 and v3 are absent |
| `drawer-planner-v1` | single layout, schema 1 | read once for migration if all newer keys are absent |

Migration is lazy: nothing is written until the first save after a successful load. A migrated
library is re-saved in v5 shape on the next mutation.

### `drawer-planner-v5` value

```json
{
  "v": 5,
  "app": "drawer-planner",
  "currentLayout": "Sample devices",
  "nextDefId": 6,
  "devices": {
    "d1": { "id": "d1", "name": "Power strip", "w": 320, "d": 55, "h": 40,
            "cables": [ {"side":"right","depth":50}, {"side":"none","depth":0} ] }
  },
  "layouts": {
    "Sample devices": {
      "drawer":  { "w": 600, "d": 300, "h": 69, "gap": 10, "constrainInside": true },
      "instances": [
        { "id": "i1", "defId": "d1", "x": 0, "y": 0, "rot": 0, "ci": 0, "rank": 0 }
      ],
      "nextId": 2,
      "snap": 5,
      "updated": 1767261600000
    }
  }
}
```

`updated` is a snapshot timestamp only; nothing reads it. `devices` is the shared definition
catalog; layout entries store only placement instances (`id`, `defId`, `x`, `y`, `rot`, `ci`,
`rank`). There is **no persisted stack map** — support is derived from geometry and `rank` at
runtime. There is no schema-version switch function — `normalizeLibrary()` handles v5, v4 and
legacy shapes, defaulting/coercing fields, ignoring legacy `stacks`/`below` links, and migrating
old layouts.

## 2. Save behaviour

- Every mutation funnels through `drawCanvas()`, which calls `scheduleSave()`.
- `scheduleSave()` sets a 400 ms debounce timer; `flushSave()` writes immediately if a save is
  pending.
- `flushSave()` is also called on `beforeunload`, on `visibilitychange` when the tab becomes
  hidden, before switching / creating / copying / exporting a layout.
- A write always snapshots the **active** working state into `state.layouts[currentLayout]` first,
  so the in-memory library and the working copy cannot drift. The shared definition catalog and
  `nextDefId` are written alongside the layouts.
- On a `QuotaExceededError` or a blocked store (private mode) the `savedNote` line switches to
  `⚠ Auto-save unavailable (storage blocked or full) — use Export JSON.` and the app keeps working.
- On success `savedNote` shows `Auto-saved "<layout>" at HH:MM:SS · N layouts in this browser.`

## 3. Load behaviour

`loadStore()` tries, in order: v5 → v4 → v3 → v2 → v1.

1. Parse; reject if `layouts` is missing/empty (v5/v4/v3/v2) or if the object is not a layout (v1).
2. `normalizeLibrary()` builds a normalized `{ devices, nextDefId, layouts }`. v4 `stacks` maps
   are dropped and `rank` is filled in instance order; legacy layouts with a `devices[]` array are
   migrated per doc 02 §8: definitions are hoisted into the shared catalog, placements become
   instances, and old `below` pointers are ignored. In both cases geometry is re-derived:
   valid containment stacks survive, while stale/overhanging links disappear or become normal
   floor overlap errors.
3. `currentLayout` = stored name if it still exists, else the first key.
4. `adoptLayout()` copies the entry into the working `state` and composes active instances with
   their definitions; selects the first instance.
5. Return `true`.

If all keys are absent or unusable, the app seeds the library with the built-in example layout
(`Sample devices`), which is then written on the next save.

## 4. Layout library operations

| Operation | Semantics |
|---|---|
| **Open** | Flush current, adopt the target, refresh. A no-op if the name does not exist. |
| **+ New** | Blank instance list, **same drawer dimensions and gap** as the current layout, snap preserved. Shares the existing device catalog. Name `New layout`, suffixed if taken. |
| **Duplicate** | Deep copy of the current layout's drawer, placements and `nextId` (including per-instance `rank`). References the **same** device definitions rather than duplicating the catalog. Geometric stacks copy naturally because geometry is copied. Name `"<current> copy"`. |
| **Rename** | Delete the old key, write under the new one. Empty input reverts. A taken name is suffixed rather than overwriting. |
| **Delete** | Refused if it is the last layout (with an explanatory alert). Otherwise confirmed, then the first remaining layout is adopted. Definitions remain in the catalog until explicitly deleted there. |
| **Load example** | Creates a *new* layout and adds its five definitions to the catalog, rather than replacing the current layout or catalog, so user work is never clobbered. |

`uniqueName(base)` appends `" 2"`, `" 3"`, … until free.

Layout names are the dictionary keys, so they are unique by construction; collisions are resolved
by renaming, never by overwriting (except on an explicit import overwrite).

### Device definition deletion

Deleting a definition from the Device library removes every instance that references it across all
layouts; the derived support forest is then re-evaluated (children re-parent to another enclosing
device or fall to the floor automatically). It then deletes the catalog entry. If any instances use
it, a confirmation shows the usage count first.

## 5. Export

The **Export JSON** button downloads the whole library:

- Filename: `drawer-layouts-YYYY-MM-DD.json`
- Pretty-printed with 2-space indent, `application/json`
- Includes the shared `devices` catalog, `nextDefId`, every layout (placements and `rank`, no stack
  map), plus `currentLayout`, `app`, `v: 5`, `exported`
- Object URLs are revoked 2 s after the click

Export is the only durable backup: clearing site data destroys the `localStorage` copy.

## 6. Import

`normalizeImport()` accepts two shapes and normalizes/migrates them with `normalizeLibrary()`:

1. **Library** — top-level `layouts` object (v5 with catalog, v4, or legacy v1–v3) → normalized.
2. **Bare legacy layout** — top-level `drawer` + `devices` array → wrapped as a single layout
   named after the file (extension stripped) and migrated.

Anything else throws `Unrecognised file — expected a drawer-planner export.` and the error is shown
in an alert; the existing library or catalog is untouched.

Merge algorithm:

1. Normalize/migrate the incoming library (`devices`, `nextDefId`, `layouts`).
2. Merge the incoming **device definitions** into `state.catalog`:
   - an unused definition id is kept as-is;
   - if the id already exists with identical physical fields (`name`, `w`, `d`, `h`, `cables`),
     the existing definition is reused;
   - if the id collides with a different definition, the incoming definition receives a fresh
     library-wide id and references in the incoming layouts are remapped.
3. If any incoming layout name already exists, ask once:
   - **OK** → overwrite the clashing entries.
   - **Cancel** → keep both; the incoming entry is renamed with `uniqueName()`.
4. Import non-clashing entries under their own names, remapping instance `defId`s as needed.
5. Adopt `currentLayout` from the file if it survived (following any rename), else the last
   imported layout.
6. Save, refresh, and report `Imported N layout(s); R renamed to avoid clashes.` in `savedNote`.

The file input's value is cleared afterwards so the same file can be re-imported in one session.

Compatibility: v1–v4 exports import cleanly. Legacy devices are hoisted into shared definitions:
copies with the same old id and identical physical fields share a definition, while diverged copies
get separate definitions so existing layouts keep their current dimensions. Old `below` links and
v4 `stacks` maps are **not** carried forward: old `x/y/rot/ci` become instances (with `rank` filled
in order), and the geometry-derived support forest decides what is stacked. Valid containment stacks
(including a v4 child fully inside its old host) therefore survive as stacks; stale/overhanging
links disappear and may surface as normal floor overlap errors. v1/v2 drawers have no `gap` →
normalised to `10`.

## 7. Data-loss risks

| Risk | Mitigation |
|---|---|
| Clearing site data / "clear browsing history" | Export JSON |
| Private window | Export JSON (autosave warns) |
| Hard crash inside the 400 ms debounce window | `beforeunload` + tab-hide flush cover normal cases; a killed tab may lose the last keystrokes |
| Different browser or profile | Layouts do not sync; export/import |
| Opening the file from `file://` in browsers that scope storage per path | Serve over `http://localhost` or export |
| Two tabs open at once | Last write wins; no locking or merge. Avoid parallel editing of the same library |
