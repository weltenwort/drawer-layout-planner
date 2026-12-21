# 02 — Data Model

All structures are plain JSON-serialisable objects. `state` (in memory) is the single source of
truth for the **active** layout; `state.layouts` holds the whole library.

## 1. `state`

| Field | Type | Notes |
|---|---|---|
| `drawer` | Drawer | The active drawer (see §2) |
| `devices` | Device[] | The active device list, in draw/stack order |
| `selId` | string \| null | Id of the currently selected device |
| `nextId` | number | Next numeric suffix for device ids; monotonically increasing |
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

There is **no** per-stack gap. One global `gap` applies to every parent/child link in the drawer.
This is intentional: all parts come off the same printer with the same bracket profile.

## 3. Device

| Field | Type | Default | Meaning |
|---|---|---|---|
| `id` | string | `"d" + nextId` | Unique within the layout. Convention `d1`, `d2`, … |
| `name` | string | `"Device N"` | Free text, shown in the list and on the plan |
| `w` | number | 120 | Bounding-box width in its **unrotated** frame, mm |
| `d` | number | 80 | Bounding-box depth in its unrotated frame, mm |
| `h` | number | 30 | Bounding-box height, mm — unaffected by rotation |
| `rot` | `0` \| `90` | 0 | In-plane rotation, clockwise, about the footprint centre |
| `x`, `y` | number | 0 | Top-left of the **rotated footprint**, integer mm |
| `below` | string \| null | `null` | Id of the host device, or `null` for the drawer floor |
| `ci` | number | index | Colour palette index, taken `mod 10` |
| `cables` | Cable[2] | — | Exactly two cable slots after normalisation |

### 3.1 Cable slot

| Field | Type | Meaning |
|---|---|---|
| `side` | `"none"` \| `"back"` \| `"front"` \| `"left"` \| `"right"` | Edge of the **unrotated** bounding box the cable leaves from. `none` = slot unused |
| `depth` | number ≥ 0 | Clearance strip thickness in mm: plug + bend + slack |

Semantics:

- Sides are expressed in the device's **own** frame. Rotating the device rotates the zones with it
  (`back → right → front → left → back` going clockwise).
- The clearance strip runs the **full length of that edge**. A 320 mm wide device with a `back`
  cable reserves a 320 × depth strip, even if only one small plug exits near a corner.
- `depth = 0` or `side = none` reserves nothing.
- Only **two** slots exist. One device cannot declare three cable directions.

## 4. Layout entry

What gets stored per named layout:

| Field | Type | Meaning |
|---|---|---|
| `drawer` | Drawer | Full drawer including `gap` and `constrainInside` |
| `devices` | Device[] | Full device list including `below` links |
| `nextId` | number | Preserved so ids keep climbing after reload |
| `snap` | number | Snap grid is a per-layout preference |
| `updated` | number | Epoch ms, set on every snapshot |

## 5. Library file

```json
{
  "app": "drawer-planner",
  "v": 3,
  "exported": "2026-01-01T10:00:00.000Z",
  "currentLayout": "500x800",
  "layouts": {
    "500x800": { "drawer": {…}, "devices": […], "nextId": 7, "snap": 5, "updated": 1767261600000 }
  }
}
```

`app`, `v` and `exported` are informational. Only `layouts` (and optionally `currentLayout`) are
read back on import.

## 6. Invariants

These hold after `normLayout()` has run on any input:

1. **`below` forms a forest, never a cycle.** Each device has at most one parent; following `below`
   reaches `null` in finitely many steps.
2. **No dangling parents.** `below` is either `null` or the id of a device present in the same
   layout.
3. **No self-parenting.** `below !== id`.
4. **`rot` ∈ {0, 90}** — anything else is coerced to `0`.
5. **`w, d, h ≥ 1`**; `depth ≥ 0`; `gap ≥ 0`.
6. **`cables.length === 2` always** — missing slots are filled with `{side: "none", depth: 0}`.
7. **`side` ∈ the five valid keywords**, else coerced to `none`.
8. **`x, y` are integers** (rounded).
9. **`ci` ∈ 0…9** (modulo with a positive-correction).
10. **`nextId` ≥ (highest numeric id suffix + 1)** — so a fresh device cannot collide with an
    imported one.
11. **`selId`** either names an existing device or is `null`.
12. **`name` is a non-empty string** (falls back to `"Device"`).

Invariants 1–2 are the only ones that can be violated by *user-facing* actions, because the UI
prevents them: the "sits on top of" dropdown hides the device itself and all its descendants.

## 7. Normalisation (`normLayout`)

Applied to every layout that enters the system: on load from `localStorage`, on import, on
migration from older versions, and when adopting a layout.

1. **Drawer** — `Object.assign` over defaults `{w:600, d:300, h:69, gap:10, constrainInside:true}`,
   then coerce each field (`>= 50` for `w`/`d`, `>= 10` for `h`, `>= 0` for `gap`).
   *Consequence:* a v1/v2 layout, which never stored `gap`, receives `gap = 10`.
2. **Devices** — `Object.assign` over per-device defaults, then coerce each field; snapshot
   `cables.slice(0, 2)`, push `{none,0}` slots until length 2, coerce `rot`, `x`, `y`, `ci`, ids
   and names.
3. **Cycle/dangling repair** —
   - Pass A: any `below` that is the device's own id or references an unknown id becomes `null`.
   - Pass B: for each device, walk up the chain with a step guard (300). If the walk returns to the
     starting device, sever the link at the last node visited. This turns any cycle into a chain
     rooted on the floor.
4. **`nextId`** — `max(stored nextId, 1, max numeric id suffix + 1)`.

Coercion is tolerant by design: unknown keys are dropped, missing keys are defaulted, wrong types
are converted with `Number()` / `String()`, and `NaN` becomes the default. Import never throws on
merely-odd data — it throws only when the file has neither `layouts` nor a top-level
`drawer`+`devices` pair.

## 8. Derived values (never stored)

| Function | Definition |
|---|---|
| `footprint(dev)` | `rot === 90` → `{x, y, w: dev.d, h: dev.w}`; else `{x, y, w: dev.w, h: dev.d}` |
| `cableZones(dev)` | Zero to four strip rectangles, one per active cable slot, positioned per §3.1 |
| `childrenOf(id)` | Devices whose `below === id` |
| `descendants(id)` | Transitively above `id`; iterative, cycle-safe, order unspecified |
| `zOf(dev)` | `0` if `below === null`, else `zOf(parent) + parent.h + gap`. Guarded at 200 steps |
| `levelOf(dev)` | Number of hops to the floor — 0 for a root |
| `stackHeight(dev)` | `dev.h + max over children of (gap + stackHeight(child))`; `dev.h` if childless |
| `stackRoots()` | Devices that are floor-mounted or whose parent id is unknown |
| `translateSubtree(dev, dx, dy)` | Adds `(dx, dy)` to the device and every descendant |
| `rotateSubtree(dev)` | Rigid 90° rotation of the whole stack about the root's footprint centre |
| `centerOnParent(dev)` | Moves the device's subtree so the device is centred on its host's footprint |

**Elevation is always derived.** Editing a device's `h`, or the drawer's `gap`, instantly moves
everything above it. There is no way to type an absolute `z`, and no cache to invalidate.
