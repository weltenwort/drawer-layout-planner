# 06 — UI, Interaction & Rendering

## 1. Shell

```
┌───────────────────────────┬─────────────────────────────────────────┐
│  sidebar (390 px)         │  #banner   verdict + problem list       │
│  Layout library           ├─────────────────────────────────────────┤
│  Drawer                   │  #stage → <svg id="plan">               │
│  Device library           │         plan view, viewBox in mm        │
│  Devices in this layout   ├─────────────────────────────────────────┤
│  Selected device          │  #status   usage bar + stat row         │
│  Actions                  │                                         │
└───────────────────────────┴─────────────────────────────────────────┘
```

Below 900 px viewport width the shell collapses to one column with the sidebar capped at 46 vh.

### Sidebar cards and controls

| Card | Element ids | Contents |
|---|---|---|
| **Layout library** | `layoutSel`, `layoutName`, `newBtn`, `copyBtn`, `delBtn`, `expBtn`, `impBtn`, `impFile`, `savedNote` | Active-layout dropdown, rename field, new / duplicate / delete, export / import, autosave status line |
| **Drawer** | `preset`, `dw`, `dd`, `dh`, `dgap`, `snapsel`, `cin` | Preset dropdown (`Tiefe × Breite`), width / depth / height / stack-clearance fields, snap grid, "cable space must stay inside drawer" |
| **Device library** | `catalog` (rebuilt) | Shared definitions: name, `w×d×h`, instance count across the library, `+ Place` (create another instance in the current layout), `×` (delete definition from all layouts, with confirmation if used) |
| **Devices in this layout** | `addBtn`, `list` | `+ Add` (new definition + instance) and the support-forest instance rows: colour dot, definition name, `w×d×h`, indented `↳` children, `↑Z` elevation prefix when stacked |
| **Selected device** | `editor` (rebuilt) | Shared-definition usage note, Name, `w` / `d` / `h`, “Sits on top of (move onto host)” dropdown, live elevation/host readout, two cable rows, Rotate / Duplicate / Delete, Send to back / Bring to top tie-break buttons, position readout |
| **Actions** | `autoBtn`, `stackBtn`, `sampleBtn`, `clearBtn`, `renumBtn`, `unstackBtn` | Auto-arrange, Auto-stack, Load example, Clear devices, Re-color, Unstack all (flatten elevated devices onto free floor spots), plus the geometry-stacking hint text |

### Banner (`#banner`)

- **Neutral** — no devices: `Add devices to start planning`.
- **OK** — zero errors: `✓ All N devices fit in W × D × H mm` plus `· K stacked` and
  `· N notes` when applicable.
- **Bad** — errors present: `✕ N problems — this layout does not fit yet`, followed by a bulleted
  list of the first 7 messages and `… and N more`.

### Status bar (`#status`)

A thin progress bar (floor usage %) followed by the stat row described in doc 03 §7:
`% of floor used`, `Devices`, `Cable space`, `Max height`, `Stacked`, `Floor`.

## 2. Editor field behaviour

| Control | Behaviour |
|---|---|
| Shared-definition note | Shows how many instances across all layouts use the selected instance's definition; physical edits apply to all of them |
| Name | Free text; edits the shared definition; empty coerces to `Device` |
| `w` / `d` / `h` | `min=1`, coerced `≥ 1`; edits the shared definition, so every instance of it in every layout updates immediately; changing `h` re-derives elevations |
| **Sits on top of** | Label “move onto host”. Lists every active instance that is not the selected one or a descendant **and whose footprint can contain the selected footprint in either orientation**, sorted by name, with size and height. `— drawer floor —` relocates the selected subtree to a free floor spot so it is no longer contained by a host; if no floor spot is found it keeps the current position and shows a notice. Choosing a host rotates the subtree 90° only if needed to fit, positions it inside the host (centring when free, otherwise an edge-contact spot avoiding existing children), and adjusts `rank` when identical footprints need the selected device placed directly above the host. If the chosen host has no free interior spot (or geometry would otherwise make a different device the direct host), the move is a **no-op** that restores the previous geometry/rank, shows a visible inline notice in the editor, and refreshes the dropdown back to the actual current host/floor |
| Elevation readout | `On the drawer floor · top at X mm of H mm` or `Elevation Z mm above the floor (level N) on HOST · top at T mm of H mm`. Recomputed live from the geometry-derived support forest |
| Cable side | `none` / `back` / `front` / `left` / `right`; edits the shared definition; selecting a side enables the depth field and seeds it with `30` if it was 0 |
| Cable depth | `min=0`, coerced `≥ 0`; disabled while `side === none`; edits the shared definition |
| Rotate | Rotates the **derived subtree** rigidly about the selected instance's footprint centre; updates only this instance and its descendants. After rotating, support re-derives from geometry (a child may peel off to the floor or re-parent) |
| Duplicate | Creates another **instance** of the same definition (no new definition), placed floor-level via `findFreeSpot` with the next `rank`, colour advances |
| Delete | Removes only the selected instance; deleting a host lets geometry re-parent contained children to the next enclosing device or the floor. The definition stays in the Device library |
| Send to back / Bring to top | Adjusts persisted `rank` to the lowest/highest value; matters for identical footprints (higher rank sits on top). Deterministic tie-break order |
| Position readout | `x · y` and `· rotated 90°` when rotated; updated live during a drag |

Editing the selected device never re-renders the whole editor (so focus and caret survive); it
calls `syncList()` + `drawCanvas()` + banner + stats instead.

## 3. Plan interaction

| Gesture | Result |
|---|---|
| Click empty drawer | Deselect |
| Click a device | Selects the topmost instance at that point (highest `z`, then latest in the list); clicking the same spot again cycles through devices stacked there from top to bottom and wraps |
| Drag a device | Moves it **and everything derived as stacked on it**; offsets are captured at pointerdown so the subtree stays rigid. Each pointer move re-derives support from the new geometry, so the subtree immediately becomes floor-level, re-parents, or stacks onto whatever now fully contains its footprint |
| Drag with `Alt` | Free positioning, snap ignored |
| Drop fully inside another footprint | Natural drop-to-stack: the dragged root derives that device as host (provided it is the smallest enclosing footprint) |
| Drag/peel out of host | Natural peel-off: support link disappears immediately; the device goes to the floor or re-parents to another enclosing device. Partial overlap is not support — it becomes a normal overlap error |
| Live drag feedback | The current host gets an accent dashed outline; a status pill near the dragged footprint reads `On HOST · ↑Z` or `Floor · z 0`; hatch and `↑Z` badges update live with derived elevation |
| Hover | `grab` cursor over a device, `default` elsewhere |

Pointer handling uses `PointerEvent` + `setPointerCapture`, so a drag continues outside the SVG.
Coordinates are converted with `svg.getScreenCTM().inverse()`, which keeps dragging exact at any
zoom or window size. Positions are rounded to integers; snapping to the chosen grid applies unless
`Alt` is held.

## 4. Keyboard

Active only when focus is not in an `input`, `select` or `textarea`:

| Key | Action |
|---|---|
| `←` `→` `↑` `↓` | Nudge the selected derived subtree by one snap step (support re-derives immediately) |
| `Shift` + arrows | Nudge by ten snap steps |
| `R` | Rotate the selected derived subtree 90° (support re-derives afterwards) |
| `Delete` / `Backspace` | Delete the selected device |

There is no undo/redo. `Ctrl`/`Cmd` combinations are not bound.

## 5. Rendering

### Viewbox

`S = max(drawer.w, drawer.d)`, `pad = 0.08 · S`, and the viewBox is
`(-pad, -pad, W + 2·pad, D + 2·pad)`. Everything — drawer outline, grid, devices, badges — is drawn
in millimetres, so the scaling stays uniform and the drawing stays centred at any aspect ratio.

Derived sizes:

| Quantity | Value |
|---|---|
| Device label font | `fs = S / 52` |
| Small text / badge font | `fs2 = S / 78` |
| Stroke width | `sw = max(S / 950, 0.35)` |
| Grid step | `S < 460 ? 25 : 50` mm |
| Corner radius | device `S / 260`, selection ring `S / 200`, drawer `S / 170` |

### Layers, back to front

1. Drawer rectangle (`#ffffff`, `#c3cddb` outline).
2. Grid lines — every other line slightly darker, so 100 mm is readable at a glance.
3. `▲ BACK` above the drawer, `▼ FRONT` below it.
4. Devices, sorted **bottom-up** by elevation (ties broken by list order), so higher layers paint
   over lower ones.
5. Within a device: cable zones first, then the body, then the hatch, then the selection ring,
   then labels and the elevation badge.

### Visual encoding

| State | Encoding |
|---|---|
| Device body | Filled with its palette colour; `fill-opacity` 0.93 on the floor, 0.78 when elevated |
| Elevated device | 45° white hatch pattern (`url(#hatch)`), `pointer-events: none` |
| Elevation badge | Dark pill in the top-left corner reading `↑Z` (rounded mm above floor), drawn when the footprint is wider than `2.2 · fs2` |
| Cable zone | Same colour, `fill-opacity` 0.13 / 0.09 when elevated, dashed outline, and the depth printed in the middle when the strip is big enough |
| Cable zone outside the drawer | Outline faded to 35 % opacity |
| Selected | Dashed dark ring, offset `3 · sw` outside the footprint |
| Invalid device | Red (`#d93b2f`) 2.6× stroke instead of the normal 1.4× hairline |
| Name / dimensions | Drawn only when the footprint is large enough (`h > 1.7·fs && w > 2.6·fs` for the name, `h > 3.4·fs && w > 3.2·fs` for the dimensions line); long names are truncated with `…` to fit |
| Dragging | Current host footprint outlined with accent-blue dashed stroke; dark/blue pill above (or below near the edge) the dragged footprint reads `On HOST · ↑Z`, or green pill reads `Floor · z 0`; live hatch/elevation badge follows derived support |

### Sidebar stack hierarchy

The device list is rendered in derived support-forest order: roots at normal indent, children
indented (`↳ Name`) and suffixed with `↑Z` when elevated; row tooltip names the current host.
Editing a shared definition's dimensions immediately re-renders this hierarchy because support is
geometry-derived. The plan still uses list/state order only as a deterministic tie when painting
equal-elevation devices.

### Palette

`#3b82f6 #f97316 #10b981 #8b5cf6 #ec4899 #eab308 #06b6d4 #64748b #ef4444 #84cc16`
indexed by `ci mod 10`. Colour is stored per instance: new instances take the next index;
**Re-color** reassigns all active instances sequentially.

## 6. Accessibility notes

- Controls are native `button`, `input`, `select` elements with labels, so focus, tabbing and
  screen-reader names work as the browser provides them.
- Instances on the plan are `<text>` + `<rect>` inside a `<g>` with `data-id`; they are not focusable
  and carry no ARIA role or label. Keyboard interaction happens through the sidebar; Device library
  actions are native buttons.
- Device identity is conveyed by colour **plus** the printed name, so colour alone is not the only
  cue — but a very small device may show no name at all.
- State changes (verdict banner, autosave note, stat row) are not announced via `aria-live`.
