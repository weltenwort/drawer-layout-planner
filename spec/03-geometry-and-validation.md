# 03 — Geometry & Validation

## 1. Footprint

```
rot = 0 / 180                rot = 90 / 270
┌──────────┐ w               ┌────┐
│          │                 │    │ d
│          │ d               │    │
└──────────┘                 └────┘
       y                     w
```

`footprint(dev)` returns `{x, y, w: dev.d, h: dev.w}` when `rot` is `90` or `270`, else
`{x, y, w: dev.w, h: dev.d}`. `x, y` is the top-left of the footprint in all four orientations.
The two orientations that share a footprint shape are not equivalent: a `180°` turn keeps the
`0°` extents but changes which edges the device's declared cable sides occupy (and similarly
`270°` versus `90°`).

Rotating about the centre (`rotateSubtreeBy`) keeps the stack visually in place:

```
c   = centre of the root's old footprint
for each member:  (dx, dy) = its centre − c
   rot = (rot + delta) mod 360
   new centre = rotate(dx, dy, delta) about c   // clockwise in screen coordinates
```

For the 90° case `rotate(dx, dy, 90) = (−dy, dx)`; `180°` maps to `(−dx, −dy)` and `270°` to
`(dy, −dx)`.

### 1.1 Derived support forest

Stacking is derived from footprints, never from a stored map. For rectangles `A` and `B`:

```js
containedIn(A, B) =
    A.x >= B.x - EPS && A.y >= B.y - EPS
 && A.x + A.w <= B.x + B.w + EPS
 && A.y + A.h <= B.y + B.h + EPS
```

- **Support rule:** instance `C` sits on instance `H` when `containedIn(footprint(C), footprint(H))`.
  Edge-touching is allowed (same `EPS = 0.02 mm` as overlap).
- **Direct host:** among enclosing footprints, the smallest footprint wins. If two enclosing
  footprints have equal area, the deterministic tie-break is width, then height, then the
  closest-below instance in the bottom-first total order.
- **Acyclicity:** all instances are sorted bottom-first: larger footprint area first, then larger
  width, larger height, lower `rank`, then id/index. Each instance only looks for a host among
  instances earlier in that order. A host therefore always precedes its child, making cycles
  impossible.
- **Identical footprints:** the first instances in that order sit lower. For same-size footprints the
  stored `rank` is the user-facing control: lower `rank` sits below (host); higher `rank` sits on
  top. “Bring to top” / “Send to back” change `rank`.
- **Partial overlap is not support:** if `C` extends past any edge of `H`, it has no host relation
  with `H`; both are floor-level (unless another device encloses one) and their overlapping bands
  trigger the normal `E-OVERLAP` rule.
- **Multiple children:** a host may directly support several children as long as their footprints
  do not cause a same-band overlap. Siblings sit at the same elevation and must not overlap each
  other.
- **No overhang state:** because containment defines support, a supported child is always inside its
  host's footprint. There is no `E-OVERHANG` error in the current model; moving a child out simply
  removes the support link and re-derives its host (often the floor).

## 2. Cable zones

A zone is a strip along one edge of the footprint, `depth` mm thick, spanning the **full edge
length**. Sides are given in the device's unrotated frame and are mapped through the rotation:
advance the side clockwise along `back → right → front → left → back` by `rot / 90` quarter-turns.

| declared `side` | `rot = 0` | `rot = 90` | `rot = 180` | `rot = 270` |
|---|---|---|---|---|
| `back` | back | right | front | left |
| `front` | front | left | back | right |
| `left` | left | back | right | front |
| `right` | right | front | left | back |

The rectangle is then placed on the **post-rotation physical side** of the footprint `(fx, fy, fw,
fh)`:

| physical side | Rectangle |
|---|---|
| `back` | `(fx, fy − depth, fw, depth)` |
| `front` | `(fx, fy + fh, fw, depth)` |
| `left` | `(fx − depth, fy, depth, fh)` |
| `right` | `(fx + fw, fy, depth, fh)` |

Zones carry their physical `side` (post-rotation) and `depth` so the renderer can print the number
and the validator can name them in messages.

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

`analyze()` runs three phases in this order and returns
`{ errors: string[], warns: string[], devErr: Map<id, count> }`.

### Phase 1 — per-device (iterates the active layout's `state.devices` composed-instance order)

| ID | Condition | Severity | Message |
|---|---|---|---|
| `E-HEIGHT-STACKED` | derived `z + h > drawer.h` and derived `z > 0` | Error | `"NAME" tops out at T mm — the drawer is H mm (it sits at Z mm, h mm tall, G mm gap)` |
| `E-HEIGHT-FLAT` | derived `z + h > drawer.h` and derived `z == 0` | Error | `"NAME" is h mm tall — drawer height is H mm` |
| `E-OUT` | footprint leaves the drawer floor | Error | `"NAME" sticks out of the drawer` |
| `E-CABLE-OUT` | a cable zone leaves the floor, `constrainInside === true` | Error | `Cable space of "NAME" (side) extends past the drawer edge` |
| `W-CABLE-OUT` | same, `constrainInside === false` | Warning | same text |

Height checks use the **derived** elevation from the geometry-derived support forest; no stored
elevation is read.

### Phase 2 — pairwise, only where vertical bands overlap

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

### Phase 3 — bookkeeping

- `devErr` counts errors per device id; the renderer draws those devices with a red outline.
- Warnings are de-duplicated by text; errors are not.
- The banner shows the first **7** errors, then `… and N more`.

There is deliberately no support-containment error phase: support exists only where containment
holds. A child that escapes its host simply stops having that host; if it now overlaps another
floor device, `E-OVERLAP` reports the real geometric conflict.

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
| Stacked | Number of active instances with a derived host (`parentOf(dev) !== null`) |
| Floor (mm²) | `drawer.w × drawer.d` |

The 4 mm sampling grid means the percentage is accurate to roughly ±1 % on small drawers and is
computed in one pass, so it is cheap enough to run during a drag.
