# 07 — Assumptions & Limitations

Everything below is true of the current implementation. Each entry states the assumption, what
follows from it, and where it would have to change if you want something different.

---

## 1. Geometric assumptions

### A1 — Devices are axis-aligned boxes
Only axis-aligned quarter-turn rotations (0°, 90°, 180°, 270°) about the vertical axis. A 180°
turn keeps the 0° footprint extents and a 270° turn keeps the 90° extents, but their cable zones
differ because the declared sides rotate with the device. No tilted, round, L-shaped or
overhanging devices. A device with a non-rectangular outline must be entered as its bounding box,
which is conservative.

### A2 — The drawer is an open rectangular box
Flat floor, vertical walls, uniform usable height. No wall thickness, no internal rails, no front
lip or stop, no sloped or clipped corners. The only thing that can block space is another device
or the drawer edge.

### A3 — "Inside the drawer" is checked against the floor rectangle
A device or cable zone is valid if it lies within `[0, w] × [0, d]`. Height is checked separately
against `h`. There is no separate check for, say, a device tall enough to hit the desktop while
narrow enough to fit the footprint — that is covered by the height rule.

### A4 — Usable height is a single number
The default `69 mm` comes from the manufacturer's installation diagram and is **not** verified
against a physical unit. The same `h` applies everywhere across the drawer: no local ceilings, no
per-zone height budget.

### A5 — Flush contact is legal
`EPS = 0.02 mm`, so devices that touch exactly are not "overlapping". A packer may (and does) butt
devices edge to edge. There is no global "minimum wall clearance" setting — if you want 2 mm of
air, you must add it to the device dimensions.

---

## 2. Cable model assumptions

### A6 — A cable is a full-edge strip, not a point
Declaring a `back` cable on a 320 mm wide device reserves `320 × depth`, regardless of where the
plug physically is. This is intentionally conservative and easy to reason about, but it can
reject layouts that would work with a single small connector near a corner.

### A7 — Cables leave perpendicular to the edge and stay in the device's height band
The zone is assumed to occupy the same vertical band as its device. There is no separate vertical
extent for a cable, no cable stacking, and no notion of a cable going up or down.

### A8 — No bend radius, no path
`depth` is a single number you supply. The tool cannot know that a stiff IEC cable needs more room
than a thin USB cable, and it cannot check that the declared depth is actually enough to bend.

### A9 — Consequence of A7: elevated cables over short devices are not flagged
A device at `z = 40` with a front cable passing over a 25 mm tall floor device is accepted because
the bands `[0,25)` and `[40,55)` do not overlap. Under A7 that is correct — the cable runs at
40 mm, above the 25 mm device.

### A10 — Cable zones may overlap the floor freely
Only devices block cables. Two cable zones sharing floor area produce a **warning**, not an error,
on the assumption that flexible cables can be dressed around each other.

### A11 — Same-device cable conflicts are not checked
Two slots set to the same side produce two identical zones. The pairwise loop only compares
*different* devices, so this is never reported. It also means the "Cable space" statistic
double-counts that zone.

### A12 — Maximum of two cables per device
`cables` is exactly two slots after normalisation. Three-sided cabling needs a second device
record or an explicit workaround (e.g. widen the device until two sides cover it).

---

## 3. Stacking assumptions

### A13 — Stack clearance is one global number
`drawer.gap` applies to every parent/child link. It stands for bracket thickness **plus**
ventilation. There is no per-bracket thickness, no per-device airflow requirement, no way to say
"this runs hot, give it 25 mm".

### A14 — Brackets live inside the declared gap and inside the host footprint
The model has no bracket geometry. The consequences are policy decisions, not measurements:
- A bracket that stands proud of the host's outline is not representable.
- A bracket that needs clearance beyond the child's footprint (e.g. side clips) is not
  representable — widen the host or the child.
- Strength is assumed sufficient for whatever you place on top.

### A15 — Elevation is derived from geometry, `rank`, `h` and `gap`
You cannot say "this device floats at 20 mm with no support". Every non-root instance sits at
exactly `parent.z + parent.h + gap`, where the parent is the smallest enclosing footprint in the
runtime support forest. There is no persisted stack map; moving, resizing or rotating changes
support immediately. The same definition can be on the floor in one layout and elevated in another.

### A16 — Supports are forests, not lattices; multiple children are allowed
Each instance has at most one direct host — the smallest footprint that fully contains it
(edge-touching allowed with `EPS`). Equal footprints are resolved deterministically by persisted
`rank` (lower rank below, higher rank on top), then id/order, and the whole forest is computed in a
bottom-first total order so it is always acyclic. An instance cannot bridge two hosts. A host may
have several non-overlapping children; overlapping children share the same band and produce the
normal overlap error. A definition may have several instances, in one layout or across layouts.

### A17 — Partial overlap is not support; there is no overhang state
Because support requires full containment, a device that extends outside another device's footprint
simply does not sit on it. If both are then floor-level and overlap, `E-OVERLAP` reports the normal
error. The old `E-OVERHANG` error is gone: overhanging supported children cannot exist. Brackets are
still assumed to clip inside the host's footprint (A14), which is now enforced by definition rather
than validated afterwards.

### A18 — Deleting a host re-parents children by geometry
When an instance is removed (or a definition deletion removes its instances), the support forest is
re-derived. Children contained by a surviving enclosing device re-parent to the new smallest
enclosing host (possibly skipping a deleted middle layer), otherwise they fall to `z = 0` at their
current `(x, y)` and may surface as overlapping floor devices. Definitions are not deleted when an
instance is deleted; deleting a definition from the Device library removes all its instances across
all layouts after confirmation.

---

## 4. Algorithmic limitations

### A19 — Auto-arrange is a bottom-left heuristic
It places composite stack items in descending size order using edge-contact candidate coordinates.
It does not search the space exhaustively and can be beaten by hand. It never creates or removes
geometric stack membership (items move rigidly and root boxes do not overlap), and it **cannot
repair a layout that is too tall** — height is not part of its objective function.

### A20 — Auto-stack is greedy and blind to cables
First-fit by footprint area, moving floor subtrees into larger hosts when footprint and height allow.
It can place multiple non-overlapping direct children per host and ignores cable zones, access and
weight. Treat its output as a starting point and read the verdict banner.

### A21 — No undo/redo
Every action is immediate and final. `Clear devices`, `Unstack all` and `Delete` are irreversible
except by re-importing an export. There is no confirmation on `Clear devices` or `Unstack all`.
`Unstack all` relocates elevated instances one by one to free floor spots; in a fully packed drawer
its last-resort pass may have to allow overlaps, which `analyze()` then reports.

### A22 — The floor-usage percentage is sampled
A 4 mm grid is used for the union of all footprints and cable zones. Expect roughly ±1 %
quantisation, and note that the number is a coverage metric, not "free space" — a drawer can show
60 % used and still be unusable if the remaining 40 % is fragmented.

### A23 — Statistics double-count overlapping zones
`Devices` and `Cable space` are naive sums. Only the "% of floor used" figure is union-based.

---

## 5. Persistence assumptions

### A24 — `localStorage` is the only automatic store
Per browser profile, per origin. Nothing syncs; nothing is backed up. Clearing site data wipes the
library. Use **Export JSON**.

### A25 — One library, shared across all layouts
All layouts live in one key and one file. There is no per-project separation.

### A26 — Single-writer
Two tabs open on the same origin will overwrite each other; there is no locking, no merge, no
conflict detection.

### A27 — Debounced writes can lose the last edit on a hard crash
400 ms debounce, flushed on `beforeunload` and on tab hide. A tab killed mid-debounce loses those
last keystrokes, not the whole layout.

### A28 — Layout names are unique keys
Renaming onto an existing name renames the new one instead of merging. Only import can overwrite,
and only after an explicit confirmation.

### A29 — Import trusts the file
Values are coerced, cycles are broken, unknown keys dropped — but numbers are not range-checked
beyond the minimums, so a malicious or corrupt file can produce an absurdly large drawer or a
device 100 m wide. There is no file size limit.

---

## 6. Explicit non-goals

- 3D preview, 3D bracket export, STL/OpenSCAD generation.
- Weight, centre of gravity, deflection, drawer load rating.
- Thermal simulation, airflow modelling; ventilation is expressed only as `gap`.
- Cable routing, bend-radius physics, connector databases.
- Price, availability, purchase lists, BOM export.
- Multi-user collaboration, cloud storage, revision history.
- Undo history, per-field validation messages, i18n.
- Mobile-native gestures beyond pointer events.

---

## 7. Known rough edges

| # | Edge | Effect | Workaround |
|---|---|---|---|
| 1 | Two cable slots on the same side | Duplicate zone, never reported, double-counted in stats | Use different sides, or delete one slot |
| 2 | Stacking dropdown lists hosts by name only | Two identically named instances are indistinguishable | Rename the definition or use layout placement to tell them apart |
| 3 | Identical footprints stack automatically by `rank` | Two devices at exactly the same footprint always stack; there is no “ignore” flag. Auto-stack skips equal-area hosts, so identical-footprint stacking is manual | Use Send to back / Bring to top to control direction, or move one device |
| 3a | Editing a shared definition changes every instance in every layout | A layout cannot have a one-off size override for the same definition; resizing can change derived stacking | Use two definitions if dimensions must diverge |
| 3b | Deleting a definition removes all its instances | Layouts referencing it lose those placements and geometric children re-parent/fall | Remove only unwanted instances, or export first |
| 4 | Auto-arrange ignores height | A too-tall stack is still packed | Read the banner; reduce `h` or `gap` |
| 5 | `Clear devices` and `Unstack all` have no confirmation | Instant, irreversible; Unstack all may pack floor overlaps if the drawer is full | Export first |
| 6 | Very small devices show no name | Pure colour on the plan | Zoom the window, or read the list |
| 7 | No `aria-live` on the banner | Screen readers do not announce the verdict | Re-read the region |
| 8 | Legacy v1–v3 data has old `below` links ignored and v4 `stacks` ignored | A legacy layout that relied on an overhanging/non-contained link becomes floor-level and may show floor overlap errors | Move the child inside the intended host or leave it on the floor |
| 9 | `drawer.h` and `gap` share one input row | A typo in `gap` (e.g. 10 → 100) silently kills every stack | Watch the max-height stat |
| 10 | Instance list order determines draw order among equal elevations | Two overlapping floor instances draw in list order; list rows follow support-forest hierarchy with layout order as tie-break | Select and cycle through the stack; use Send to back / Bring to top for identical footprints |

---

## 8. Acceptance scenarios

Useful as a regression checklist when changing the model:

| # | Setup | Expected |
|---|---|---|
| T1 | 600×300×69 drawer, one 130×125×50 device, no cables | OK, 0 errors |
| T2 | Same, device `h = 70` | `E-HEIGHT-FLAT` |
| T3 | Two floor devices, footprints overlapping | `E-OVERLAP` on both |
| T4 | Two floor devices, footprints touching | OK |
| T5 | 30 mm host, 15 mm child instance positioned fully inside it, `gap = 10` → top 55 mm in a 69 mm drawer | OK, child derived-stacked, drawn hatched with `↑40`; no stored map needed |
| T6 | 50 mm host, 15 mm child inside it, `gap = 10` → top 75 mm | `E-HEIGHT-STACKED` quoting 75 / 69 |
| T7 | Child wider than host, positioned partially overlapping it | No host relation; both floor, `E-OVERLAP` (no `E-OVERHANG`) |
| T8 | `gap` raised from 10 to 30 with a two-high stack | Height error appears; elevation readout updates live |
| T9 | Floor device 25 mm tall under a device at `z = 40` whose cable crosses it | OK (bands disjoint) |
| T10 | Two floor devices with overlapping cable zones | Warning only |
| T11 | Cable zone extending past the drawer edge, `constrainInside = true` | `E-CABLE-OUT`; set to false → becomes a warning |
| T12 | Hosting an instance on its own descendant via the dropdown | Impossible — options are filtered and geometry cannot create a cycle |
| T13 | Import a v2/v3 export or v4 fixture with stale stack links | Loads/migrates; definitions hoisted/shared, geometry re-derives support, valid contained stacks survive, stale/overhanging links vanish |
| T14 | Import a library with a clashing name, choose Cancel | Both kept; newcomer renamed `… 2` |
| T15 | Delete the only layout | Refused with an alert |
| T16 | Rotate a stacked host's subtree | Whole subtree turns rigidly through all four orientations (`0 → 90 → 180 → 270 → 0`); cable zones rotate with each member. Elevation unchanged while containment holds. Rotating a child out of its host makes it floor-level |
| T17 | Place two instances of one definition, edit its height on one instance | Both instances in all layouts show the new height; support/elevation re-derived |
| T18 | Duplicate a layout, unstack one copy | Other layout's placements/ranks unchanged; geometry-derived stacks are independent |
| T19 | Drag a stacked child fully off its host | Immediately floor-level (`z = 0`), no hatch/badge; dragging it back fully inside restores derived stacking |
| T20 | Two identical footprints with ranks 0 and 1 | Higher rank sits on top; Bring to top / Send to back swaps which device is elevated |
| T21 | One host with two non-overlapping contained children | Both derived children at `z = host.h + gap`, both hatched; `Stacked 2` in stats/banner |
| T22 | Drag a floor device fully inside a host | Becomes derived child; partial overlap instead shows `E-OVERLAP` |
| T23 | Nudge or drag a child from a mid host to another larger enclosing device | Re-parents to the new smallest enclosing host; elevation drops to that host's top + gap |
| T24 | Add / Place / Duplicate on a layout with a large host | New instance is placed by `findFreeSpot` on the floor, not accidentally stacked |
| T25 | `Auto-stack` on non-overlapping floor devices | Physically nests small subtrees into larger hosts (multiple children where fit) and packs; `Auto-arrange` keeps derived stacks |
| T26 | `Unstack all` on a stacked layout with room | Elevated instances move onto free floor spots; `Stacked 0`, elevations 0 |
| T27 | Export/import and auto-save reload | Schema v5 contains `rank` and no `stacks`; reload/import derive the same support forest from geometry |
