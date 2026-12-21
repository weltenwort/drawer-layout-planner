# 08 — Roadmap

Candidate work, in rough priority order. Nothing here is implemented; the shipped behaviour is
described in docs 01–07.

## Fit & analysis

- **Per-side cable geometry** — replace the full-edge strip with an optional `offset` + `length`
  so a single connector near a corner only reserves what it needs.
- **Per-link clearance** — override `gap` per parent/child pair, for devices with a heat
  requirement or a taller bracket.
- **Third cable slot** — or an arbitrary-length `cables` array, with same-side conflicts reported.
- **Minimum wall clearance** — a global "keep N mm of air around every device" setting applied to
  validation and packing.
- **Band-aware auto-arrange** — let the packer consider stacking as an option, not just the
  current layout's `stacks` map.
- **Explain-why** — highlight the offending rect on the plan when a banner message is hovered.
- **Free-space map** — a heatmap of the largest remaining contiguous rectangle, which is far more
  useful than a coverage percentage.

## Stacking

- **Bracket sketches** — draw the gap as a visible band between the layers, and optionally export
  a simple dimensioned profile for a printed clip.
- **Multi-child hosts** — allow several children per host with a small internal packer.
- **Bracket-aware overhang** — an option to permit a child larger than its host, declaring the
  bracket footprint separately.
- **Side-by-side support** — model a device spanning two hosts (lattice rather than tree).

## UX

- **Undo/redo** — snapshot stack with `Ctrl+Z` / `Ctrl+Shift+Z`.
- **Confirm destructive actions** — `Clear devices`, `Unstack all`.
- **Duplicate layout comparison** — show two layouts side by side to answer "does it fit in the
  600 or only the 800?".
- **Device presets** — a small built-in set of definitions (power strip, mini PC, USB hub…) with
  typical cable depths that can be added to the Device library in one click.
- **Drag-to-stack** — hold a modifier and drop an instance onto another to set its entry in the
  layout's `stacks` map, with automatic centring.
- **Multi-select** — move and rotate several devices as a group.
- **Plan zoom/pan** and a mm ruler along both edges.
- **Accessibility** — `aria-live` on the banner, focusable plan items, non-colour identity cue.

## Data

- **Auto-export reminder** — warn when the library has not been exported in a while.
- **Per-layout JSON** — export just the active layout.
- **Named scenario sets** — group layouts by project instead of one flat library.
- **Storage schema migrations** — an explicit versioned migration chain now that v3→v4 moves
  definitions into a shared catalog and stacking into layouts.
- **File System Access API** — save straight to a `.json` file instead of downloading.
