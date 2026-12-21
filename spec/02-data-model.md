# 02 — Data Model

All structures are plain JSON-serialisable objects. `state` (in memory) is the single source of
truth for the **active** layout plus the shared device-definition catalog; `state.layouts` holds
the whole layout library.

## 1. `state`

| Field | Type | Notes |
|---|---|---|
| `drawer` | Drawer | The active drawer (see §2) |
| `catalog` | `{ [defId: string]: DeviceDef }` | Library-wide shared physical device definitions |
| `devices` | DeviceView[] | Active layout's instances, each composed with its definition's physical fields, in draw order |
| `selId` | string \| null | Instance id of the currently selected device |
| `selDefId` | string \| null | Definition id currently open in the library editor (UI selection only; not persisted) |
| `nextId` | number | Next numeric suffix for **instance** ids in the active layout; monotonically increasing |
| `nextDefId` | number | Next numeric suffix for shared **definition** ids; library-wide, monotonically increasing |
| `snap` | number | Snap grid in mm; `0` disables snapping |
| `currentLayout` | string | Name of the active entry in `state.layouts` |
| `layouts` | `{ [name: string]: LayoutEntry }` | The whole library |

## 2. Drawer

| Field | Type | Default | Constraints | Meaning |
|---|---|---|---|---|
| `w` | number | 600 | ≥ 50 (UI: 50…4000) | Interior width, mm — the `x` axis |
| `d` | number | 300 | ≥ 50 (UI: 50…4000) | Interior depth, mm — the `y` axis |
| `h` | number | 69 | ≥ 10 (UI: 10…500) | Usable interior height, mm |
| `gap` | number | 10 | ≥ 0 (UI: 0…200) | Vertical clearance inserted between stacked layers: bracket thickness **plus** ventilation allowance |
| `constrainInside` | boolean | `true` | — | If true, a cable zone that leaves the drawer is an **error**; if false it is a **warning** |

There is **no** per-stack gap. One global `gap` applies to every stacked pair in the drawer.
This is intentional: all parts come off the same printer with the same bracket profile.

## 3. Device definition (`DeviceDef`)

A definition is the reusable physical device: name, dimensions and cable requirements. It is shared
by every instance of that device, in any layout. Editing it updates all instances everywhere.

| Field | Type | Default | Meaning |
|---|---|---|---|
| `id` | string | `"d" + nextDefId` | Unique within the whole library. Convention `d1`, `d2`, … |
| `name` | string | `"Device"` | Free text, shown in the list and on the plan |
| `w` | number | 120 | Bounding-box width in its **unrotated** frame, mm |
| `d` | number | 80 | Bounding-box depth in its unrotated frame, mm |
| `h` | number | 30 | Bounding-box height, mm — unaffected by rotation |
| `cables` | Cable[2] | — | Exactly two cable slots after normalisation |

### 3.1 Cable slot

| Field | Type | Meaning |
|---|---|---|
| `side` | `"none"` \| `"back"` \| `"front"` \| `"left"` \| `"right"` | Edge of the **unrotated** bounding box the cable leaves from. `none` = slot unused |
| `depth` | number ≥ 0 | Clearance strip thickness in mm: plug + bend + slack |

Semantics:

- Sides are expressed in the device's **own** frame. Rotating the instance rotates the zones with it
  (`back → right → front → left → back` going clockwise).
- The clearance strip runs the **full length of that edge**. A 320 mm wide device with a `back`
  cable reserves a 320 × depth strip, even if only one small plug exits near a corner.
- `depth = 0` or `side = none` reserves nothing.
- Only **two** slots exist. One device cannot declare three cable directions.

## 4. Device instance (`DeviceView`)

An instance is one occurrence of a definition in a layout. A definition may have several instances
in the same layout and in different layouts.

Stored per layout (`LayoutEntry.instances[]`):

| Field | Type | Default | Meaning |
|---|---|---|---|
| `id` | string | `"i" + nextId` | Unique within the layout. Convention `i1`, `i2`, … |
| `defId` | string | — | Id of the shared `DeviceDef` this instance uses |
| `rot` | `0` \| `90` \| `180` \| `270` | 0 | In-plane rotation, clockwise, about the footprint centre (all four quarter-turn orientations) |
| `x`, `y` | number | 0 | Top-left of the **rotated footprint**, integer mm |
| `ci` | number | index | Colour palette index, taken `mod 10`; visual and per-instance |
| `rank` | number | instance order | Tie-break order for identical/equal footprints: lower rank is lower in the stack (host); higher rank sits on top. Persisted per instance; defaults to a free non-negative integer assigned in instance order when missing/legacy. |

In memory the active layout keeps `state.devices` as **composed views**: each has the instance's
`id`, `defId`, `x`, `y`, `rot`, `ci`, `rank` plus the definition's `name`, `w`, `d`, `h`, `cables`.
Only the minimal instance fields are persisted in layout entries; the composition is rebuilt on
layout adoption via `materializeInstance()`. There is no active `state.stacks` map: the support
forest is always derived from the active devices' footprints and ranks.

## 5. Layout entry

What gets stored per named layout:

| Field | Type | Meaning |
|---|---|---|
| `drawer` | Drawer | Full drawer including `gap` and `constrainInside` |
| `instances` | Instance[] | Instances placed in this layout; `defId` references the shared catalog and `rank` stores tie-break order |
| `nextId` | number | Preserved so instance ids keep climbing after reload |
| `snap` | number | Snap grid is a per-layout preference |
| `updated` | number | Epoch ms, set on every snapshot |

Support relationships are **not stored**; they are derived from instance footprints at runtime.
Stacking is still a property of the layout's geometry, not of the definition: copying/moving the same
physical device to a different position can put it on the floor or on another device.

## 6. Library file

```json
{
  "app": "drawer-planner",
  "v": 5,
  "exported": "2026-01-01T10:00:00.000Z",
  "currentLayout": "600x300",
  "nextDefId": 2,
  "devices": {
    "d1": {
      "id": "d1", "name": "USB-C hub",
      "w": 110, "d": 60, "h": 18,
      "cables": [{ "side": "back", "depth": 30 }, { "side": "none", "depth": 0 }]
    }
  },
  "layouts": {
    "600x300": {
      "drawer": { "w": 600, "d": 300, "h": 69, "gap": 10, "constrainInside": true },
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

`app`, `v` and `exported` are informational. `devices`, `nextDefId`, `layouts` and optionally
`currentLayout` are read back on import.

## 7. Invariants

These hold after normalisation has run on any input:

1. **No persisted stacking map.** Layout entries contain instances only; any legacy `stacks`
   property is dropped/ignored. The support forest is rebuilt from geometry and `rank`.
2. **Derived support is a finite forest, never a cycle.** Every instance has at most one direct
   host; containment plus the deterministic bottom-first total order guarantees acyclicity, so
   following hosts reaches the floor in finitely many steps.
3. **Every instance references an existing definition.** Instances whose `defId` is unknown or
   missing are dropped during normalisation.
4. **Instance ids are unique within a layout**; definition ids are unique library-wide.
5. **`rot` ∈ {0, 90, 180, 270}** — anything else is coerced to `0`.
6. **`w, d, h ≥ 1`**; `depth ≥ 0`; `gap ≥ 0`.
7. **`cables.length === 2` always** — missing slots are filled with `{side: "none", depth: 0}`.
8. **`side` ∈ the five valid keywords**, else coerced to `none`.
9. **`x, y` are integers** (rounded).
10. **`ci` ∈ 0…9** (modulo with a positive-correction).
11. **`rank` is a finite number** for every instance (missing/legacy values get free non-negative
    integers in instance order; explicit finite values are preserved).
12. **`nextId` ≥ (highest numeric instance id suffix + 1)** per layout; **`nextDefId` ≥ (highest
    numeric definition id suffix + 1)** for the library.
13. **`selId`** either names an existing active instance or is `null`.
14. **`selDefId`** either names an existing catalog definition or is `null`.
15. **`name` is a non-empty string** (falls back to `"Device"`).

No user-facing action can leave a dangling support link or cycle: support is never stored, and
containment/tie-break resolution always yields a valid forest.

## 8. Normalisation and migration

Applied to every library that enters the system: on load from `localStorage`, on import, and when
adopting a layout.

1. **Drawer** — `normDrawer()` applies defaults `{w:600, d:300, h:69, gap:10, constrainInside:true}`
   and coerces each field (`>= 50` for `w`/`d`, `>= 10` for `h`, `>= 0` for `gap`).
2. **Definitions** — `normDef()` defaults/coerces a catalog entry: non-empty name, positive `w/d/h`,
   exactly two normalised cable slots, string id.
3. **Layouts** — `normLayout(layout, catalog)` normalises drawer, instances (`x/y/rot/ci/rank`),
   `nextId`, `snap` and `updated`, dropping any legacy `stacks` property. Unknown `defId`
   references are dropped; duplicate/missing instance ids are regenerated from `nextId`.
   Missing/legacy `rank` values are filled with free non-negative integers in instance order.
4. **Legacy v1–v3 migration** — `normalizeLibrary()` detects old entries that have a `devices[]`
   array and migrates them via `migrateLegacyLayout()`:
   - each old device's physical fields are hoisted into a catalog definition;
   - copies with the same old id **and identical physical fields** across layouts share one
     definition; diverged copies receive distinct definition ids;
   - placements become instances with fresh `i1`, `i2`, … ids and sequential `rank` values;
   - old `below` pointers are **not** copied forward as stacking links; after migration, valid
     geometric containment stacks survive automatically and stale/overhanging links disappear;
   - `ci`, `rot`, `x`, `y`, drawer, `snap` and `updated` are preserved.
5. **v4 migration** — v4 layout entries already have shared catalog definitions and instances;
   their `stacks` maps are ignored, `rank` is filled in instance order, and stacking is re-derived
   from geometry. A stale/overhanging v4 stack link therefore becomes a floor-level device (or
   normal floor overlap error), while valid containment stacks remain stacked.
6. **Library-level fields** — `normalizeLibrary()` returns `{ devices, nextDefId, layouts }` with
   `nextDefId` at least the highest definition suffix + 1.

Coercion is tolerant by design: unknown keys are dropped, missing keys are defaulted, wrong types
are converted with `Number()` / `String()`, and `NaN` becomes the default. Import never throws on
merely-odd data — it throws only when the file has neither `layouts` nor a top-level
`drawer`+`devices` pair.

## 9. Derived values (never stored)

| Function | Definition |
|---|---|
| `materializeInstance(inst)` | Active view combining an instance with its definition's `name`, `w`, `d`, `h`, `cables` plus its persisted `rank` |
| `footprint(dev)` | `{x, y, w: dev.d, h: dev.w}` when `rot` is `90` or `270`; else `{x, y, w: dev.w, h: dev.d}` (rotations `0` and `180` share the same footprint extents, as do `90` and `270`) |
| `cableZones(dev)` | Zero to four strip rectangles, one per active cable slot, with physical sides advanced clockwise by `rot / 90` around `back → right → front → left` (so all four orientations can have different cable zones) per §3.1 in doc 03 |
| `containedIn(inner, outer)` | `inner` rectangle lies within `outer` per edge with `EPS` tolerance (edge-touching allowed) |
| `supportSig()` / `getSupport()` | Cache key over every active instance's id, footprint and rank; rebuilds the forest when geometry/rank/order changes |
| `buildSupport(sig)` | Sorts instances bottom-first (footprint area ↓, width ↓, height ↓, `rank` ↑, id/order), then for each instance picks the smallest enclosing earlier footprint as its direct host; ties use width/height then the closest-below earlier footprint. Stores parent/children id maps |
| `parentOf(dev)` | The active instance that directly hosts `dev` (smallest containing footprint), or `null` |
| `childrenOf(id)` | Instances whose direct derived host is `id`, in layout order; multiple non-overlapping children are supported |
| `descendants(id)` | Transitively above `id` via derived children; iterative, cycle-safe |
| `zOf(dev)` | `0` if no parent, else `zOf(parent) + parent.h + gap`. Guarded at 200 steps |
| `levelOf(dev)` | Number of hops to the floor — 0 for a root |
| `stackHeight(dev)` | `dev.h + max over children of (gap + stackHeight(child))`; `dev.h` if childless |
| `stackRoots()` | Instances with no derived host (`parentOf(d) === null`) |
| `translateSubtree(dev, dx, dy)` | Adds `(dx, dy)` to the instance and every derived descendant |
| `rotateSubtreeBy(dev, delta)` / `rotateSubtree(dev)` | Rigid clockwise rotation of the whole derived stack by a multiple of 90° (`rotateSubtree` is the +90° case) about the root's footprint centre; advances every member's `rot` modulo 360° |
| `centerOnHost(dev, host)` / `centerOnParent(dev)` | Moves the device's subtree so the device is centred on a chosen host / its current derived host |
| `defUsage(defId)` | Number of instances referencing that definition across all layouts (active state included) |

**Elevation is always derived.** Editing a definition's `h`/`w`/`d`, moving/rotating an instance,
or changing the drawer's `gap` instantly changes both the support forest (for size/position changes)
and elevations. There is no way to type an absolute `z` and no persisted stack map to invalidate.
