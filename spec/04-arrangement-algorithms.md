# 04 — Arrangement Algorithms

All three helpers below are **heuristics**. None of them proves optimality, and none of them
replaces `analyze()` — the verdict banner is always the authority on whether the layout is valid.

---

## 1. Composite stack items

Auto-arrange must move stacks as units, so a root is first converted into a `StackItem`. Roots and
descendants come from the geometry-derived support forest (`stackRoots()` / `descendants()`); no
stored stack map is consulted.

| Field | Meaning |
|---|---|
| `root` | The root instance's active view object |
| `W0`, `H0` | Width/height of the union bounding box of all member footprints |
| `parts[]` | `{dev, x, y, w, h, rot}` — each member's **rotated** footprint, translated so the union bbox starts at `(0,0)` |
| `zs[]` | Each member's cable zones, translated by the same offset |

`itemAt(item, dx, dy, rot)` places the bbox at `(dx, dy)` and optionally rotates the whole thing
clockwise by `rot ∈ {0, 90, 180, 270}`:

```js
rot = 0   :  { x: r.x,               y: r.y,               w: r.w, h: r.h }
rot = 90  :  { x: H0 − (r.y + r.h),  y: r.x,               w: r.h, h: r.w }
rot = 180 :  { x: W0 − (r.x + r.w),  y: H0 − (r.y + r.h),  w: r.w, h: r.h }
rot = 270 :  { x: r.y,               y: W0 − (r.x + r.w),  w: r.h, h: r.w }
```

Part rotations advance by the same `rot` modulo 360° (`rot = (part.rot + rot) mod 360`) and zone
rectangles transform the same way, so the composite stays rigid and consistent. Members' `z`
values are untouched — auto-arrange moves things **horizontally only**.

---

## 2. `auto-arrange`

Bottom-left packer over rigid stack items.

1. Collect roots via `stackRoots()` and build a `StackItem` for each.
2. **Candidate coordinates.** For each item, all four rotations (`0`, `90`, `180`, `270`):
   - Start with `xs = {0}`, `ys = {0}`.
   - For every already-placed item, add `p.f.x`, `p.f.x + p.f.w`, `p.f.x − fw` to `xs` (and the
     equivalents for `y`), plus the four edges of every placed cable zone.
   - These are exactly the contact points of a bottom-left / "touch other things" packing style.
3. **Feasibility** (`fitsItemAt`), all of:
   - union bbox inside `w × d`;
   - every zone inside `w × d` when `constrainInside`;
   - union bbox ⇄ placed footprint: no overlap;
   - zone ⇄ placed footprint: no overlap (either direction);
   - in **strict** mode only: zone ⇄ zone: no overlap.
4. **Choice.** Among feasible candidates sort by `(y, x, rot)` and take the first — lowest,
   then leftmost, then least clockwise rotation (`0` before `90` before `180` before `270`).
5. **Failure.** An item with no feasible candidate is still recorded at `(0,0)` with `ok: false`.
6. **Multiple attempts.** Three orderings × two strictness modes are tried:

   | # | Ordering |
   |---|---|
   | 1 | footprint area descending |
   | 2 | longest side descending |
   | 3 | footprint area ascending |

   Scoring: `unplaced × 10⁹ + maxY × 10⁴ + maxX`, i.e. **unplaced items dominate**, then the
   depth extents, then width. Best score wins. The loop stops early as soon as a strict-mode pass
   places everything.
7. **Apply.** Each member's absolute position and rotation are written back from the winning
   `itemAt` result.

**Explicitly not considered:** drawer height, band overlaps. Auto-arrange never moves a root into
another root's footprint (packed item boxes do not overlap), and each composite item is moved rigidly,
so containment-based stack membership is preserved. If a stack was already too tall, it stays too
tall and `analyze()` will say so.

---

## 3. `auto-stack`

Greedy geometric nesting: small devices are physically moved onto larger ones when both footprint
and height allow. Because stacking is derived from geometry, auto-stack positions the subtree inside
the host's footprint; it never writes a stack map.

```
order = active instances sorted by footprint area, descending
for dev of order:
    if parentOf(dev) exists: skip                 // already hosted
    for host of order:
        if host == dev: continue
        if area(host) <= area(dev): continue
        if host is a descendant of dev: continue           // cycle guard
        if zOf(host) + host.h + gap + stackHeight(dev) > drawer.h: continue
        for rot in rotations ordered from current: [current, +90°, +180°, +270°]:
            if footprint(dev, rot) fits inside footprint(host):
                spot = findChildSpotInHost(dev, host, fw, fh)
                if spot: accept host, target=(spot, rot); break
        if accepted host: break
    if host accepted:
        rotate dev subtree by the exact delta to target rot
        translate dev subtree to target (keeping descendants rigidly attached)
```

`findChildSpotInHost` keeps all direct children of a host non-overlapping: it tries the centred
position first when free, then candidate edge-contact positions derived from the host and existing
children's footprints. Touching siblings are allowed (same `EPS` semantics as everywhere else).

Then `auto-arrange` runs so the newly nested stacks are repacked on the floor.

Properties and limits:

- **Multiple children per host.** Unlike the old one-child-per-host heuristic, the packer places as
  many non-overlapping direct children inside a host as fit using edge-contact candidates; if no
  non-overlapping position exists, the next candidate host is tried.
- **Area is the only ordering criterion.** Wiring, access and weight are ignored.
- **Cable zones are ignored.** Auto-stack only tests footprint containment, sibling footprint
  non-overlap and the height budget. Run it, then read the banner.
- **Height check is exact:** `z(host) + host.h + gap + stackHeight(dev) ≤ drawer.h`, so a device
  that already carries its own derived stack moves as a unit.
- **Geometry is the source of truth:** after moving, the support forest is re-derived. Because the
  subtree is rotated/translated rigidly and placed inside the host, the host becomes its direct
  host (unless another smaller containing device already occupies that exact placement).
- Instances that already have a derived host are skipped, so re-running auto-stack is largely
  idempotent: it only tries to host remaining floor instances. Anything needing a different host
  can be positioned manually or via the editor's “Sits on top of” flow.

---

## 4. `findFreeSpot`

Used when a device is added, placed from the catalog or duplicated, and as a helper for floor
relocation/unstacking. A brute-force scan (`scanSpot`) on a **10 mm grid**:

```
for y = 0 … drawer.d step 10
  for x = 0 … drawer.w step 10
    for rot in (0, 90, 180, 270)
      reject if footprint leaves the floor
      reject if any zone leaves the floor when constrainInside
      reject if footprint or any zone overlaps an existing device's footprint or zone
      reject if mustBeFloor and another device footprint contains this footprint
      otherwise: return {x, y, rot}
fallback: {0, 0, 0}
```

For add/place/duplicate it considers the floor plane only, so the successful result does not overlap
or sit inside any existing footprint — new instances are floor-level. Optional `excludeIds`, `rots`,
`ignoreCables`, `allowOverlap` and finer steps are used by editor floor relocation and
`Unstack all` to move subtrees or flatten stacks when tight layouts need a best-effort floor spot.

---

## 5. Interaction between the helpers

| Action | Effect |
|---|---|
| `Auto-arrange` button / `autoArrange()` | Repacks derived stack roots as rigid items; containment-derived membership unchanged |
| `Auto-stack` button | Physically moves floor subtrees into larger hosts (geometry-derived stacks), then repacks |
| `Unstack all` | Flattens the derived forest: repeatedly moves elevated leaf instances onto free floor spots until none remain elevated (best effort if no floor space) |
| `+ New` (Device library) | Creates a new shared definition only and opens it in the Definition editor; places no instance |
| `+ Place` / `+ Place in layout` | Places an instance of an existing definition via `findFreeSpot`, floor-level, and selects it |
| `Duplicate` | Places another instance of the same definition via `findFreeSpot`, floor-level |
| `↻ Rotate` | Rotates the selected derived subtree rigidly 90° clockwise (cycling `0° → 90° → 180° → 270° → 0°`); re-derives support and cable zones afterwards |
| Editor `Sits on top of` | Host choice positions the subtree onto the host (avoiding existing children when possible); if no free interior spot exists or the chosen device would not become direct host, it is a no-op with an inline notice and the dropdown refreshes to the real host. Floor choice relocates it to a free floor spot, or no-ops with a notice if none exists |
| `Send to back` / `Bring to top` | Adjusts persisted `rank`, changing tie-break order among identical footprints |

None of these run validation on their own; they all finish with `refreshAll()`, which redraws and
re-runs `analyze()`.
