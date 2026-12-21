# Under-Desk Drawer Planner — Specification Set

**Scope:** a single-file, dependency-free HTML tool for planning the contents of an under-desk
slide-out drawer: device bounding boxes, the cable clearance each device needs, and (optionally)
stacked devices held apart by 3D-printed brackets.

**Status:** v3 schema — matches the shipped `drawer-planner.html` implementation.
**Audience:** whoever maintains, tests or extends the tool.

---

## Documents

| # | Document | What it covers |
|---|----------|----------------|
| 01 | [Overview & Domain](01-overview-and-domain.md) | Purpose, hardware context, glossary, coordinate system, units |
| 02 | [Data Model](02-data-model.md) | Drawer, Device, Cable, Layout, Library; invariants; normalisation |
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
| Storage key | `drawer-planner-v3` (legacy: `-v2`, `-v1`, auto-migrated on first load) |
| Schema version in JSON | `3` |
| Autosave debounce | `400 ms`, plus flush on `beforeunload` / tab hide |
| Snap grid | 1 / 5 (default) / 10 / 20 mm; `Alt` while dragging = free |
| Device colours | 10-colour palette, index `ci mod 10` |
| Cables per device | exactly 2 slots, each `{side, depth}`; `side = none` disables the slot |
| Stack clearance default | `10 mm` (bracket thickness + ventilation allowance) |

---

## One-paragraph summary of the model

A layout is a rectangular drawer `(w, d, h)` plus a list of devices. Each device has a bounding box
`(w, d, h)`, an in-plane rotation of `0°` or `90°`, an integer position `(x, y)`, up to two cable
clearance strips `(side, depth)`, and an optional `below` pointer naming the device it sits on.
There is no stored elevation: a device's height above the drawer floor is derived by walking the
`below` chain and summing `parent.h + gap` at each step. All collision checking is therefore
three-dimensional: two devices only conflict if their horizontal rectangles intersect **and** their
vertical bands `[z, z+h)` overlap. Two independent helpers exist to arrange things automatically —
`auto-arrange` packs rigid stacks as composite rectangles, and `auto-stack` greedily nests small
devices on top of larger ones when the footprint and the height budget both allow it. The whole
layout library lives in `localStorage` and round-trips through a JSON file.
