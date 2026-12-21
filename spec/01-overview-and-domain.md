# 01 — Overview & Domain

## 1. Purpose

The tool answers one question: **"Do my devices, including the space their cables need, fit into
this under-desk drawer — possibly with some of them stacked on 3D-printed brackets?"**

It is a planning aid, not a CAD system. It works with axis-aligned bounding boxes and derived
clearance strips. It is deliberately conservative: every clearance you declare is reserved
exclusively, so if the tool says it fits, it fits with that much slack everywhere you asked for it.

## 2. Hardware context

The reference product is a height-adjustable under-desk tray that clamps to a desktop:

- **Depth** is set by the rail length: `300`, `400` or `500 mm` (the `X` dimension in the
  manufacturer's drawing — the rail including its telescopic travel).
- **Width** is the tray board: `390`, `600` or `800 mm`.
- **Usable interior height** is assumed to be **69 mm** (the free gap stated in the installation
  diagram between the underside of the desktop and the top of the tray). The diagram's `92 mm`
  figure is the overall bracket/rail height and the `16 mm` figure is the tray board thickness;
  neither is modelled directly.
- Orientation is fixed: the **back** edge of the tray is the wall/desktop side, the **front** edge
  is where you reach in. Only the drawer's edges are anchored to anything — front is always `+y`.

Only the eight combinations the product is sold in are offered as presets. Any other size can be
typed in directly.

### Preset list (`PRESETS`, stored as `[depth, width]`)

| Depth (mm) | Width (mm) | Floor area (mm²) |
|---|---|---|
| 300 | 390 | 117 000 |
| 300 | 600 | 180 000 |
| 300 | 800 | 240 000 |
| 400 | 390 | 156 000 |
| 400 | 800 | 320 000 |
| 500 | 390 | 195 000 |
| 500 | 600 | 300 000 |
| 500 | 800 | 400 000 |

The preset dropdown is a shortcut only. Editing any dimension field switches the dropdown to
"Custom…" whenever the current `(width, depth)` is not one of the eight.

## 3. Coordinate system

```
        y = 0   ┌───────────────────────────────┐
   BACK  ▲      │                               │
         │      │            DRAWER             │
         │      │      origin (0,0) here        │
         │      │                               │
   FRONT ▼      └───────────────────────────────┘
                  x = 0  ────────────────►  x = width
        y = depth
```

- Origin `(0, 0)` is the **back-left** corner of the drawer floor.
- `x` increases to the right, `y` increases toward the front (the user).
- Because SVG also has `y` growing downward, plan coordinates map to the canvas with no sign flips.
- All geometry is in millimetres. There is no scaling factor between model and drawing — the SVG
  `viewBox` is expressed directly in millimetres.
- Devices carry an integer `(x, y)` which is the **top-left corner of their own rotated footprint**
  — i.e. `x, y` always means the same thing regardless of rotation, and rotating swaps the
  bounding-box extents around the old centre (see doc 03).

## 4. Glossary

| Term | Meaning |
|---|---|
| **Drawer** | The usable interior box: width `w`, depth `d`, height `h`, plus the stack clearance `gap`. |
| **Device definition** | The shared physical device: name, dimensions `(w, d, h)` and up to two cable slots. Stored once in the library catalog. |
| **Instance** | One occurrence of a definition in a layout: reference to the definition, position `(x, y)`, rotation, colour, and tie-break `rank`. Multiple instances of one definition may exist. |
| **Footprint** | The instance's rectangle projected onto the drawer floor, *after* rotation. |
| **Cable zone** | A strip of reserved floor space along one edge of a device's footprint, of width `depth`. |
| **Cable depth** | How far the cable zone must stick out from that edge: plug + bend radius + slack, in mm. |
| **Support forest** | The runtime, geometry-derived parent/child relation: a child sits on its direct host when its footprint is fully contained in the host's footprint. Never persisted. |
| **Stack** | A chain/tree of instances in the derived support forest. A root sits on the drawer floor; its descendants sit above it. |
| **Root** | An instance with no derived host — it rests on the drawer floor at `z = 0`. |
| **Host / parent** | The smallest-footprint instance whose footprint fully contains a given instance's footprint. |
| **Child** | An instance whose direct derived host is a given instance. Multiple non-overlapping children per host are allowed. |
| **Tie-break `rank`** | Persisted numeric ordering used when identical footprints stack on each other: lower rank sits lower (host); higher rank sits on top. “Send to back” / “Bring to top” adjust it. |
| **Descendant** | Anything transitively above an instance (child, grandchild, …). |
| **Elevation `z`** | Derived underside height above the drawer floor, in mm. Never stored. |
| **Band** | The vertical interval `[z, z + h)` occupied by a device. |
| **Gap / stack clearance** | Vertical distance inserted between a host's top face and its child's underside — bracket thickness plus ventilation. One global value per drawer. |
| **Stack item** | The composite bounding box of a root plus all its derived descendants, used by auto-arrange. |
| **Layout** | One named entry: a drawer and its placed instances (positions, rotations, colours, ranks). Stacking relationships are derived from geometry, not stored. |
| **Library** | The shared device-definition catalog plus the dictionary of named layouts, persisted as a whole. |

## 5. In scope

- A shared catalog of device definitions, each with a bounding box and up to two cable clearance sides, reusable across layouts and multiple instances.
- Axis-aligned instance placement with quarter-turn rotations (0°, 90°, 180°, 270°).
- Per-layout stacking derived from geometry: containment-based support forest with arbitrary depth (device on device on device…), multiple non-overlapping children per host, and a global vertical gap.
- 3D-aware collision and height validation.
- Live feedback: red-outlined offenders, a verdict banner, floor-usage percentage, and live drag host/floor affordance.
- Named layout library in `localStorage` plus JSON export/import.
- Heuristic auto-arrange and auto-stack.

## 6. Out of scope (see doc 07 for the full list)

- Real 3D bracket geometry, bend radii, cable routing paths, weights, heat.
- Non-rectangular or tilted devices, rotations other than 0°/90°/180°/270°.
- Multi-user sync, undo/redo, server storage.
- Any statement about structural strength of the drawer or the brackets.

## 7. Runtime platform

A single `.html` file. No build step, no bundler, no dependencies, no network access. Vanilla JS
inside one IIFE, `'use strict'`. Renders with inline SVG. All state is a module-level `state`
object; nothing is stored on `window`.
