# 04 — Arrangement Algorithms

All three helpers below are **heuristics**. None of them proves optimality, and none of them
replaces `analyze()` — the verdict banner is always the authority on whether the layout is valid.

---

## 1. Composite stack items

Auto-arrange must move stacks as units, so a root is first converted into a `StackItem`:

| Field | Meaning |
|---|---|
| `root` | The root instance's active view object |
| `W0`, `H0` | Width/height of the union bounding box of all member footprints |
| `parts[]` | `{dev, x, y, w, h, rot}` — each member's **rotated** footprint, translated so the union bbox starts at `(0,0)` |
| `zs[]` | Each member's cable zones, translated by the same offset |

`itemAt(item, dx, dy, rot)` places the bbox at `(dx, dy)` and optionally rotates the whole thing:

```js
rot = 90 :  { x: H0 − (r.y + r.h),  y: r.x,  w: r.h,  h: r.w }   // clockwise about the bbox
```

Part rotations toggle (`0 ↔ 90`) and zone rectangles transform the same way, so the composite stays
rigid and consistent. Members' `z` values are untouched — auto-arrange moves things **horizontally
only**.

---

## 2. `auto-arrange`

Bottom-left packer over rigid stack items.

1. Collect roots via `stackRoots()` and build a `StackItem` for each.
2. **Candidate coordinates.** For each item, both rotations:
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
   then leftmost, then unrotated.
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

**Explicitly not considered:** drawer height, band overlaps, host overhang. Auto-arrange never
creates or removes an entry in the layout's `stacks` map — if the incoming stacks were too tall,
they stay too tall and `analyze()` will say so.

---

## 3. `auto-stack`

Greedy nesting: small devices get pushed onto larger ones when both footprint and height allow.

```
order       = active instances sorted by footprint area, descending
hasChild    = {}                       // one child per host, maximum
for dev of order:
    if stacks[dev.id] exists: skip    // already hosted
    for host of order:
        if host == dev or hasChild[host]: continue
        if area(host) <= area(dev): continue
        if host is a descendant of dev: continue               // would create a cycle
        if zOf(host) + host.h + gap + stackHeight(dev) > drawer.h: continue
        for rot in (0, 90):
            if footprint(dev, rot) fits inside footprint(host): accept
        accepted host:
            rotate dev's subtree if its rotation parity differs from the required rot
            stacks[dev.id] = host.id
            centerOnParent(dev)
            hasChild[host] = true
```

Then `auto-arrange` runs so the newly nested stacks are repacked on the floor.

Properties and limits:

- **One child per host.** A second device cannot be stacked on the same host even if there is room
  beside the first. Chains (A→B→C) are allowed; trees are not.
- **Area is the only ordering criterion.** Wiring, access and weight are ignored.
- **Cable zones are ignored.** Auto-stack only tests footprint containment and the height budget.
  Run it, then read the banner.
- **Height check is exact:** `z(host) + host.h + gap + stackHeight(dev) ≤ drawer.h`, so a device
  that already carries its own stack moves as a unit.
- **Overhang is impossible by construction:** the child's footprint is containment-tested against
  the host's footprint in both rotations.
- Instances that already have a host (their id is a key in the layout's `stacks` map) are skipped
  as candidates, so re-running auto-stack is largely idempotent: it only fills in hosts for
  instances that are still on the floor. Anything that needs a *different* host must be
  re-parented by hand in the editor.

---

## 4. `findFreeSpot`

Used when a device is added or duplicated. A brute-force scan on a **10 mm grid**:

```
for y = 0 … drawer.d step 10
  for x = 0 … drawer.w step 10
    for rot in (0, 90)
      reject if footprint leaves the floor
      reject if any zone leaves the floor when constrainInside
      reject if footprint or any zone overlaps an existing device's footprint or zone
      otherwise: return {x, y, rot}
fallback: {0, 0, 0}
```

It considers the floor plane only — height and stacking are irrelevant, and a new instance or
placed definition is always created unstacked.

---

## 5. Interaction between the helpers

| Action | Effect |
|---|---|
| `Auto-arrange` button / `autoArrange()` | Repacks stacks; stack membership unchanged |
| `Auto-stack` button | Creates layout-level `stacks` links, then repacks |
| `Unstack all` | Clears the layout's `stacks` map — all instances fall to the floor at their current `(x, y)` |
| `+ Add` | Creates a new definition plus an instance via `findFreeSpot`, unstacked |
| `+ Place` | Places another instance of an existing definition via `findFreeSpot`, unstacked |
| `Duplicate` | Places another instance of the same definition via `findFreeSpot`, unstacked |
| `↻ Rotate` | Rotates the selected subtree in place, no repack |

None of these run validation on their own; they all finish with `refreshAll()`, which redraws and
re-runs `analyze()`.
