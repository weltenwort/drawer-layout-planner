# 03 — Geometry & Validation

## 1. Footprint

```
rot = 0                      rot = 90
┌──────────┐ w               ┌────┐
│          │                 │    │ d
│          │ d               │    │
└──────────┘                 └────┘
       y                     w
```

`footprint(dev)` returns `{x, y, w: dev.d, h: dev.w}` when `rot === 90`, else `{x, y, w: dev.w,
h: dev.d}`. `x, y` is the top-left of the footprint in both cases.

Rotating about the centre (`rotateSubtree`) keeps the stack visually in place:

```
c   = centre of the root's old footprint
for each member:  (dx, dy) = its centre − c
   toggle rot
   new centre = (c.x − dy, c.y + dx)      // +90° clockwise in screen coordinates
```

## 2. Cable zones

A zone is a strip along one edge of the footprint, `depth` mm thick, spanning the **full edge
length**. Sides are given in the device's unrotated frame and are mapped through the rotation.

### `rot = 0` — sides map to themselves

| `side` | Rectangle |
|---|---|
| `back` | `(fx, fy − depth, fw, depth)` |
| `front` | `(fx, fy + fh, fw, depth)` |
| `left` | `(fx − depth, fy, depth, fh)` |
| `right` | `(fx + fw, fy, depth, fh)` |

### `rot = 90` — sides rotate clockwise

| declared `side` | ends up on | Rectangle |
|---|---|---|
| `back` | right | `(fx + fw, fy, depth, fh)` |
| `front` | left | `(fx − depth, fy, depth, fh)` |
| `left` | back | `(fx, fy − depth, fw, depth)` |
| `right` | front | `(fx, fy + fh, fw, depth)` |

Zones carry their `side` (post-rotation) and `depth` so the renderer can print the number and the
validator can name them in messages.

**Zones inherit the device's vertical band.** A cable leaving a device at elevation 40 mm is
assumed to travel horizontally at that height; the model has no separate vertical extent for a
cable, no bend radius, and no routing path.

## 3. Overlap test

```js
overlap(a, b) =
    a.x + EPS < b.x + b.w   &&  b.x + EPS < a.x + a.w
 && a.y + EPS < b.y + b.h   &&  b.y + EPS < a.y + a.h
```

`EPS = 0.02 mm`. Devices that merely **touch** (share an edge) do **not** overlap — flush packing
is legal and is exactly what auto-arrange produces. `EPS` exists only to absorb floating-point
noise from rotation arithmetic.

## 4. Vertical bands

```
band(dev) = [ z , z + h )        z = zOf(dev)
```

Two devices can only conflict if their bands overlap:

```js
bandsOverlap = (a.z < b.top - EPS) && (b.z < a.top - EPS)
```

If `bandsOverlap` is false, **no check is performed at all** for that pair — no footprint overlap,
no cable-zone collision, nothing. That is the whole point of stacking: the same floor area may be
reused at a different height.

If bands do overlap, the pair is checked with the 2D rules in §5.

> **Consequence to be aware of:** a device at elevation 40 whose cable zone passes over a 25 mm
> tall floor device is accepted, because the bands `[0,25)` and `[40,55)` are disjoint. This is
> correct under the assumption that cables run at their device's height.

## 5. Rule catalogue

`analyze()` runs four phases in this order and returns
`{ errors: string[], warns: string[], devErr: Map<id, count> }`.

### Phase 1 — per-device (iterates the active layout's `state.devices` composed-instance order)

| ID | Condition | Severity | Message |
|---|---|---|---|
| `E-HEIGHT-STACKED` | `z + h > drawer.h` and `z > 0` | Error | `"NAME" tops out at T mm — the drawer is H mm (it sits at Z mm, h mm tall, G mm gap)` |
| `E-HEIGHT-FLAT` | `z + h > drawer.h` and `z == 0` | Error | `"NAME" is h mm tall — drawer height is H mm` |
| `E-OUT` | footprint leaves the drawer floor | Error | `"NAME" sticks out of the drawer` |
| `E-CABLE-OUT` | a cable zone leaves the floor, `constrainInside === true` | Error | `Cable space of "NAME" (side) extends past the drawer edge` |
| `W-CABLE-OUT` | same, `constrainInside === false` | Warning | same text |

### Phase 2 — support

| ID | Condition | Severity | Message |
|---|---|---|---|
| `E-OVERHANG` | a child instance's footprint (the child key in the layout's `stacks` map) is not fully contained in its host instance's footprint | Error | `"CHILD" overhangs "HOST" — brackets below can only carry it inside that footprint` |

Containment is tested with the same `EPS`, per edge. A child may be smaller than its host and may
sit anywhere inside it; it may not extend past any of the four edges, because the brackets are
printed to clip onto the host's own outline.

### Phase 3 — pairwise, only where bands overlap

For every unordered pair `i < j`:

| ID | Condition | Severity | Message |
|---|---|---|---|
| `E-OVERLAP` | footprints overlap | Error | `"A" and "B" overlap` + ` at the same height` when either is elevated |
| `E-BLOCKED-A` | a zone of A overlaps B's footprint | Error | `Cable space of "A" (side) is blocked by "B"` |
| `E-BLOCKED-B` | a zone of B overlaps A's footprint | Error | `Cable space of "B" (side) is blocked by "A"` |
| `W-CABLE-CABLE` | a zone of A overlaps a zone of B | Warning | `Cable space of "A" and "B" overlap` |

Cable space may freely overlap the **drawer floor** — only devices block cables. Two devices'
cable zones sharing floor space is a warning, not an error: cables are flexible and can normally be
dressed around each other, but you probably did not intend it.

### Phase 4 — bookkeeping

- `devErr` counts errors per device id; the renderer draws those devices with a red outline.
- Warnings are de-duplicated by text; errors are not.
- The banner shows the first **7** errors, then `… and N more`.

## 6. What is deliberately *not* validated

- Cable-vs-cable overlap **within one device** (two slots on the same side produce two identical
  zones and are never compared — see doc 07).
- Any clearance between devices that merely touch. Zero gap is legal.
- Weight, centre of gravity, deflection, tilt, thermal load.
- Whether the drawer, its rails or its brackets can physically exist.
- Whether a cable can actually bend within its declared depth.

## 7. Statistics (`updateStats`)

Computed on every change, independent of validation:

| Metric | Definition |
|---|---|
| Floor used (%) | Union area of every footprint **and** every cable zone, clipped to the drawer, sampled on a **4 mm grid**, divided by `drawer.w × drawer.d` |
| Devices (mm²) | `Σ dev.w × dev.d` — naive sum, counts each device once |
| Cable space (mm²) | `Σ zone.w × zone.h` — see caveat in doc 07 |
| Max height | `max over devices of (zOf(dev) + dev.h)` |
| Stacked | Number of active instances with an entry as a child in the layout's `stacks` map |
| Floor (mm²) | `drawer.w × drawer.d` |

The 4 mm sampling grid means the percentage is accurate to roughly ±1 % on small drawers and is
computed in one pass, so it is cheap enough to run during a drag.
