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
- **Band-aware auto-arrange** — let the packer consider stacking (beyond the geometry-derived
  support forest) as a layout option rather than only preserving existing containment stacks.
- **Explain-why** — highlight the offending rect on the plan when a banner message is hovered.
- **Free-space map** — a heatmap of the largest remaining contiguous rectangle, which is far more
  useful than a coverage percentage.

## Stacking

- **Bracket sketches** — draw the gap as a visible band between the layers, and optionally export
  a simple dimensioned profile for a printed clip.
- **Smarter multi-child packer** — auto-stack currently places extra children with a simple
  centre-then-edge-contact heuristic; a small internal packer could nest denser.
- **Bracket-aware overhang** — an option to permit a child larger than its host, declaring the
  bracket footprint separately (would require an explicit opt-in support relation again).
- **Side-by-side support** — model a device spanning two hosts (lattice rather than tree).
- **Explicit rank reorder in the plan/list** — beyond Send to back / Bring to top for identical
  footprints.

## UX

- **Undo/redo** — snapshot stack with `Ctrl+Z` / `Ctrl+Shift+Z`.
- **Confirm destructive actions** — `Clear devices`, `Unstack all`.
- **Duplicate layout comparison** — show two layouts side by side to answer "does it fit in the
  600 or only the 800?".
- **Device presets** — a small built-in set of definitions (power strip, mini PC, USB hub…) with
  typical cable depths that can be added to the Device library in one click.
- **Snap-to-host drop assist** — optional magnetic alignment/centring while dragging over a
  candidate host (containment stacking itself is already immediate from geometry).
- **Multi-select** — move and rotate several devices as a group.
- **Plan zoom/pan** and a mm ruler along both edges.
- **Accessibility** — `aria-live` on the banner, focusable plan items, non-colour identity cue.

## Data

- **Auto-export reminder** — warn when the library has not been exported in a while.
- **Per-layout JSON** — export just the active layout.
- **Named scenario sets** — group layouts by project instead of one flat library.
- **Explicit schema migration chain** — v5 already migrates v1–v4 tolerantly on load/import;
  a formal step-by-step migration registry would make future schema bumps easier to test.
- **File System Access API** — save straight to a `.json` file instead of downloading.
