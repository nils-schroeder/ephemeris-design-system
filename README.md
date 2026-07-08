# Ephemeris — Design System

A UI design system for a **space trading & logistics simulation**. Direction:
**Sodium Terminal** — a warm sodium-amber *signal* on a cold graphite *void*. It
is built to behave like an instrument: hairline-precise, minimal, and calm, so
dense manifests, live market analytics, and framed 3D render viewports read
clearly instead of turning to noise.

Open **`index.html`** in a browser for the living reference — every token and
component is documented and interactive there.

```
design-system-space-sim/
├─ index.html          live showcase + documentation
├─ styles/
│  ├─ tokens.css       design tokens — the single source of truth
│  ├─ base.css         reset, element base, keyframes, utilities
│  ├─ components.css   the reusable component library
│  └─ showcase.css     doc-page layout only (NOT part of the system)
└─ README.md
```

## Use it

Link the three system files, in order. `showcase.css` is only for this doc page
— don't ship it.

```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=IBM+Plex+Mono:wght@400;500;600&family=IBM+Plex+Sans:wght@400;500;600;700&family=Saira:wght@300;400;500;600;700&display=swap" rel="stylesheet">
<link rel="stylesheet" href="styles/tokens.css">
<link rel="stylesheet" href="styles/base.css">
<link rel="stylesheet" href="styles/components.css">
```

Everything is framework-agnostic CSS + custom properties, so it drops into
Electron / Tauri / React / Vue / plain web without a build step. To re-theme,
change values in `tokens.css` once — the whole system re-calibrates.

## The five rules

1. **Signal means interactive or valuable — never a status.** Amber
   (`--signal`) is for buttons, focus, selection, and value. State of the world
   uses the separate telemetry hues. Keeping these apart is what lets a dense
   screen stay legible.
2. **Every number is mono.** `--font-mono` with tabular figures, so columns of
   data always align. `Saira` is signage (uppercase, tracked labels);
   `IBM Plex Sans` is prose and controls.
3. **Structure is hairlines.** Depth comes from 1px rules and layered surfaces
   (`void → hull → deck`), not heavy shadows or glow. Radius stays small (3px) —
   machined hardware, not a toy.
4. **Motion is snappy, never floaty.** 80–180ms, ease-out. A press depresses
   1px; focus is a precise ring. Feel = instant and precise.
5. **Spend boldness once.** The signature is the framed viewport + corner
   registration marks. Everything around it stays quiet.

## Token map (`tokens.css`)

| Group | Examples | Meaning |
|---|---|---|
| Structure | `--void` `--hull` `--hull-raised` `--deck` | Surface layers, back to front |
| Rules | `--rule` `--rule-strong` `--rule-faint` | Hairline dividers |
| Text | `--text` `--text-dim` `--text-faint` `--text-ghost` | Cool-white ramp |
| Signal | `--signal` `--signal-bright` `--signal-tint` `--signal-line` | Brand accent (interactive/value) |
| Telemetry | `--nominal` `--info` `--caution` `--critical` (+ `-tint`/`-line`) | Status only |
| Data-viz | `--viz-1 … --viz-8`, `--viz-grid`, `--viz-axis` | Categorical charts |
| Type | `--font-display/sans/mono`, `--fs-micro … --fs-4xl`, `--track-*` | Type scale |
| Space | `--sp-1 … --sp-12` | 4px base |
| Form | `--r-*`, `--bw`, `--control-h*`, `--panel-header-h`, `--seam` | Sizing |
| Motion | `--ease`, `--dur-press/hover/move/panel` | Timing |

## Component quick reference (`components.css`)

- **Panel** — `.panel` + `.panel__header/__title/__meta/__tools/__body/__footer`.
  Add `.ticked` with four `.tick.tick-tl…` children for corner registration
  marks. `.is-booting` on a parent staggers a mount reveal.
- **Buttons** — `.btn` + `--primary` `--signal` `--ghost` `--danger`, sizes
  `--sm/--lg`, `--icon`, `--block`. Group with `.btn-group` (segmented control).
- **Forms** — `.input` `.select` `.textarea` (`.input-group` for icon/unit
  addons), `.check` (checkbox/radio), `.switch`, `.range`, wrapped in `.field`.
- **Status** — `.badge` (`--nominal/--info/--caution/--critical/--signal`),
  `.chip`, `.live-dot`, `kbd`.
- **Navigation** — `.tabs`/`.tab`, `.navlist`/`.navlist__item`, `.rail`/`.rail__btn`.
- **Data** — `.table` (`--zebra` `--compact`), `.num` cells right-align mono,
  `.delta-up/.delta-down`, inline `.spark` sparklines.
- **Readouts** — `.stat` (label + big mono value + delta), `.gauge` (segmented
  bar), `.dial` (radial arc; set `--val` 0–1 and `--dial-color` inline).
- **Feedback** — `.alert` (`--nominal/…`), `.toast`, `.tip` (tooltip),
  `.progress` (`--indeterminate`), `.skeleton`, `.log` event feed.
- **Charts** — `.chart` primitives + the `--viz-*` palette for SVG line/area,
  bars, and donut allocation.

## The 3D Viewport

The brief's headline requirement. `.viewport` is a framed render window with a
star field, a reticle grid, corner brackets, a drifting scan line, pinned mono
HUD readouts (`.viewport__hud--tl/tr/bl`), and a control cluster
(`.viewport__controls`).

In production, **drop your render surface into `.viewport__stage`** — a
`<canvas>`, a WebGL context, or a three.js renderer — and the instrument chrome
stays wrapped around it:

```html
<div class="viewport">
  <div class="viewport__stars"></div>
  <div class="viewport__stage">
    <canvas id="ship-render"></canvas>   <!-- your WebGL / three.js output -->
  </div>
  <div class="viewport__scan"></div>
  <div class="viewport__frame">
    <span class="viewport__bracket tl"></span><span class="viewport__bracket tr"></span>
    <span class="viewport__bracket bl"></span><span class="viewport__bracket br"></span>
  </div>
  <div class="viewport__hud viewport__hud--tl"><span class="label">Class</span>Kestrel — Hauler</div>
</div>
```

The planet and wireframe ship in the showcase are CSS/SVG stand-ins to
demonstrate the frame — the reusable part is the chrome, not the body.

## Accessibility & feel

- Keyboard focus is always visible (`:focus-visible` → precise amber ring).
- `prefers-reduced-motion` is respected — all animation collapses to instant.
- Responsive down to mobile; the console reflows and the TOC collapses.
- Interactive states (hover / active / disabled / selected) are defined for
  every control, because feel lives in the transitions.

## Notes

- Fonts load from Google Fonts; offline they fall back to `system-ui` /
  monospace and layout is preserved.
- This is a dark-first identity. To add a light "Console Daylight" theme later,
  introduce a `:root[data-theme="light"]` block overriding the structure/text
  tokens in `tokens.css`; components need no changes.
