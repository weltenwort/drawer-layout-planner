# 07 — Assumptions & Limitations

Everything below is true of the current implementation. Each entry states the assumption, what
follows from it, and where it would have to change if you want something different.

---

## 1. Geometric assumptions

### A1 — Devices are axis-aligned boxes
No rotation other than 0° and 90°. No tilted, round, L-shaped or overhanging devices. A device
with a non-rectangular outline must be entered as its bounding box, which is conservative.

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

### A15 — Elevation is derived only from the layout's `stacks` map, `h` and `gap`
You cannot say "this device floats at 20 mm with no support". Every non-root instance is at exactly
`parent.z + parent.h + gap`. Because stacking lives in the layout, the same definition can be on the
floor in one layout and elevated in another.

### A16 — Supports are trees, not lattices
Each instance has at most one host entry in the layout's `stacks` map. An instance cannot bridge two
hosts. A host may have several children (nothing in the model forbids it), but **auto-stack only
ever creates one**. A definition may have several instances, in one layout or across layouts.

### A17 — Overhang is always an error
A child whose footprint escapes its host's footprint is rejected outright, even by a millimetre.
This encodes the assumption that brackets clip onto the host's own outline.

### A18 — Deleting a host instance re-parents its children
Children move to the deleted instance's host (or the floor) within the layout's `stacks` map and
keep their `(x, y)`. Their elevation therefore drops, and they may end up overlapping something —
`analyze()` will report it. Definitions are not deleted when an instance is deleted; deleting a
definition from the Device library removes all its instances across all layouts after confirmation.

---

## 4. Algorithmic limitations

### A19 — Auto-arrange is a bottom-left heuristic
It places items in descending size order using edge-contact candidate coordinates. It does not
search the space exhaustively and can be beaten by hand. It never changes the layout's `stacks`
map, and it **cannot repair a layout that is too tall** — height is not part of its objective
function.

### A20 — Auto-stack is greedy and blind to cables
First-fit by area, one child per host, no cable-zone check, no notion of access or weight. Treat
its output as a starting point and read the verdict banner.

### A21 — No undo/redo
Every action is immediate and final. `Clear devices`, `Unstack all` and `Delete` are irreversible
except by re-importing an export. There is no confirmation on `Clear devices` or `Unstack all`.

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
| 3 | Auto-stack gives each host only one child | Two small devices cannot both sit on the same host | Set "sits on top of" manually |
| 3a | Editing a shared definition changes every instance in every layout | A layout cannot have a one-off size override for the same definition | Use two definitions if dimensions must diverge |
| 3b | Deleting a definition removes all its instances | Layouts referencing it lose those placements | Remove only unwanted instances, or export first |
| 4 | Auto-arrange ignores height | A too-tall stack is still packed | Read the banner; reduce `h` or `gap` |
| 5 | `Clear devices` and `Unstack all` have no confirmation | Instant, irreversible | Export first |
| 6 | Very small devices show no name | Pure colour on the plan | Zoom the window, or read the list |
| 7 | No `aria-live` on the banner | Screen readers do not announce the verdict | Re-read the region |
| 8 | Legacy `v1` single-layout data is always named `My layout` | Migrated layout has a generic name | Rename it |
| 9 | `drawer.h` and `gap` share one input row | A typo in `gap` (e.g. 10 → 100) silently kills every stack | Watch the max-height stat |
| 10 | Instance list order determines draw order among equal elevations | Two overlapping floor instances draw in list order | Select and cycle through the stack |

---

## 8. Acceptance scenarios

Useful as a regression checklist when changing the model:

| # | Setup | Expected |
|---|---|---|
| T1 | 600×300×69 drawer, one 130×125×50 device, no cables | OK, 0 errors |
| T2 | Same, device `h = 70` | `E-HEIGHT-FLAT` |
| T3 | Two floor devices, footprints overlapping | `E-OVERLAP` on both |
| T4 | Two floor devices, footprints touching | OK |
| T5 | 30 mm host, 15 mm child instance, `gap = 10` → top 55 mm in a 69 mm drawer | OK, child drawn hatched with `↑40`; `stacks` entry exists only in that layout |
| T6 | 50 mm host, 15 mm child, `gap = 10` → top 75 mm | `E-HEIGHT-STACKED` quoting 75 / 69 |
| T7 | Child wider than host, same depth | `E-OVERHANG` |
| T8 | `gap` raised from 10 to 30 with a two-high stack | Height error appears; elevation readout updates live |
| T9 | Floor device 25 mm tall under a device at `z = 40` whose cable crosses it | OK (bands disjoint) |
| T10 | Two floor devices with overlapping cable zones | Warning only |
| T11 | Cable zone extending past the drawer edge, `constrainInside = true` | `E-CABLE-OUT`; set to false → becomes a warning |
| T12 | Hosting an instance on its own descendant via the dropdown | Impossible — those options are filtered out |
| T13 | Import a v2 export | Loads and migrates; definitions hoisted, `gap` defaults to 10, instances on floor |
| T14 | Import a library with a clashing name, choose Cancel | Both kept; newcomer renamed `… 2` |
| T15 | Delete the only layout | Refused with an alert |
| T16 | Rotate a two-high stack | Whole stack turns rigidly, elevation unchanged |
| T17 | Place two instances of one definition, edit its height on one instance | Both instances in all layouts show the new height |
| T18 | Duplicate a layout, unstack one copy | The other layout's `stacks` map is unchanged |
