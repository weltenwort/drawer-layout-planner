# Under-Desk Drawer Planner — Specification Set

**Scope:** a single-file, dependency-free HTML tool for planning the contents of an under-desk
slide-out drawer: device bounding boxes, the cable clearance each device needs, and (optionally)
stacked devices held apart by 3D-printed brackets.

**Status:** v5 schema — matches the shipped `index.html` implementation.
**Audience:** whoever maintains, tests or extends the tool.

---

## Documents

| # | Document | What it covers |
|---|----------|----------------|
| 01 | [Overview & Domain](01-overview-and-domain.md) | Purpose, hardware context, glossary, coordinate system, units |
| 02 | [Data Model](02-data-model.md) | Drawer, Device definition, Instance, Cable, Layout, Library; invariants; normalisation |
| 03 | [Geometry & Validation](03-geometry-and-validation.md) | Footprints, cable zones, elevation, vertical bands, full rule catalogue |
| 04 | [Arrangement Algorithms](04-arrangement-algorithms.md) | Auto-arrange, auto-stack, free-spot search |
| 05 | [Persistence & File Format](05-persistence.md) | localStorage schema, layout library ops, JSON export/import, migration |
| 06 | [UI, Interaction & Rendering](06-ui-and-interaction.md) | Panels, controls, pointer/keyboard behaviour, visual encoding |
| 07 | [Assumptions & Limitations](07-assumptions-and-limitations.md) | Every modelling assumption, non-goal, data-loss risk, known rough edges |
| 08 | [Roadmap](08-roadmap.md) | Candidate future work |

---

## Quick reference

| Thing | Value |
|---|---|
| Units | millimetres everywhere; no unit conversion anywhere |
| Coordinates | origin = **back-left** of drawer floor; `x` → right (width); `y` → toward the user (depth) |
| Overlap tolerance (`EPS`) | `0.02 mm` |
| Default drawer | `600 × 300 × 69 mm`, default stack clearance `10 mm` |
| Drawer presets | depth ∈ {300, 400, 500} × width ∈ {390, 600, 800} — 8 combinations |
| Storage key | `drawer-planner-v5` (legacy: `-v4`, `-v3`, `-v2`, `-v1`, auto-migrated on first load) |
| Schema version in JSON | `5` |
| Stack core | Geometry-derived support forest (no persisted child→host map); `rank` breaks identical-footprint ties |
| Autosave debounce | `400 ms`, plus flush on `beforeunload` / tab hide |
| Snap grid | 1 / 5 (default) / 10 / 20 mm; `Alt` while dragging = free |
| Device colours | 10-colour palette, index `ci mod 10` |
| Cables per device | exactly 2 slots, each `{side, depth}`; `side = none` disables the slot |
| Stack clearance default | `10 mm` (bracket thickness + ventilation allowance) |

---

## One-paragraph summary of the model

The library has a shared catalog of physical device definitions, each with a bounding box
`(w, d, h)` and up to two cable clearance strips `(side, depth)`. A layout is a rectangular drawer
`(w, d, h)` plus a list of **instances**; each instance references one definition and adds its own
rotation (`0°`, `90°`, `180°`, or `270°`), integer position `(x, y)`, colour and a tie-break `rank`. Multiple
instances of the same definition may appear in one layout or across layouts, and editing a
definition's dimensions updates every instance of it. Stacking is **not stored**: a runtime support
forest is derived from instance geometry. Instance C sits on instance H when C's footprint is fully
contained in H's footprint (same `EPS` / edge-touching semantics as validation); the direct host is
the smallest enclosing footprint, with `rank` (then instance order/id) breaking identical-footprint
ties. Because the support forest is rebuilt from geometry on every change, dragging, nudging or
rotating a device out of its host immediately makes it floor-level or re-parents it to another
enclosing device. There is no stored elevation: a device's height above the drawer floor is derived
by walking the resolved host chain and summing `parent.h + gap` at each step. All collision checking
is therefore three-dimensional: two devices only conflict if their horizontal rectangles intersect
**and** their vertical bands `[z, z+h)` overlap. Partial floor overlap is not a stack relation — it is
a normal overlap error. Two independent helpers exist to arrange things automatically —
`auto-arrange` packs rigid derived stacks as composite rectangles, and `auto-stack` physically moves
small subtrees onto larger hosts when footprint and height budget allow (multiple non-overlapping
children per host are supported). The whole layout library lives in `localStorage` and round-trips
through a JSON file; v1–v4 data migrates on load/import, with old `stacks`/`below` links ignored so
valid geometric containment survives and stale or overhanging links disappear.
