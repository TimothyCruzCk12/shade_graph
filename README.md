# Shade Graph Interactive

**Live Site Link:** https://content-interactives.github.io/shade_graph/

A React interactive on a Cartesian grid: users draw **one line** through two integer lattice points. The line is extended to the **edges of the SVG viewport** with **arrowheads at both ends** (same visual language as `multi_shade_graph`). After the line is committed, **clicks toggle which side of the line is filled** (light blue half-plane), or clear the fill. A short **midpoint-out** animation runs when the segment is first completed.

This is the **single-line** counterpart to `multi_shade_graph` (two lines → four regions). Here there are only **two** half-planes; shading state is either “none” or “one closed side” identified by the sign of the 2D cross product relative to the directed segment.

## Tech stack

| Layer | Choice |
|--------|--------|
| UI | React 19 |
| Build | Vite 7 with `@vitejs/plugin-react` |
| Styling | Root layout inline; `src/glow.css` for segmented Undo / Redo / Reset |
| Deploy | `gh-pages` publishing `dist/` |

Production builds assume hosting under **`/shade_graph/`** (`vite.config.js` → `base`).

## Repository layout

```
src/
  main.jsx
  App.jsx
  index.css, App.css
  glow.css
  components/
    ShadeGraph.jsx   # Grid, line clip + animation, half-plane fill, history
```

## Coordinate system

- **Logical domain**: \([-10, 10]\) for placed endpoints; integer snap via `roundToTick` after `clamp`.
- **Canvas**: `500×500` SVG pixels; `PADDING = 40` inner plot.
- **Mapping**: `valueToX` / `valueToY` (y flipped); `xToValue` / `yToValue` for pointers.
- **Grid**: Pattern id `grid-shade-graph`, one model unit per `GRID_CELL` (= `scaleX`).

Axes use `EXTENDED_MIN` / `EXTENDED_MAX` so tick arrows sit one unit past the labeled range.

## Line drawing

1. Allowed only while **`historyIndex === 0`** (no completed line in play). Two clicks define `points[0]` and `points[1]` in value space.
2. **`hoverPreview`** shows the lattice cell under the cursor during placement; hidden while `points.length === 2` (animation) or after `historyIndex >= 1`.
3. With two points, **`lineProgress`** animates 0 → 1 over **`LINE_ANIMATION_DURATION_MS`** (1500 ms): the drawn segment grows from the **midpoint** toward both **clipped** endpoints (`clipLineToRect` on the full SVG rectangle), with arrows at the moving ends.
4. On completion, `{ p1, p2 }` is appended to **`history`** at the current `historyIndexRef`, **`historyIndex`** increments (capped by **`MAX_UNDO`** for the index math), **`points`** clears, and **`shadingHistory`** resets to **`[null]`** with **`shadingIndex`** 0.

 **`MAX_LINES = 1`**: `completedLines` is derived from `history.slice(0, historyIndex).slice(-MAX_LINES)` (and a temporary “show fewer while animating” branch shared with the two-line variant). In normal use only one segment is current.

## Half-plane shading

After **`historyIndex >= 1`** (and `history` non-empty), **plane clicks** do not add points. Instead:

1. Map click to SVG \((px, py)\).
2. Build the segment in SVG from `valueToX` / `valueToY` of `seg.p1`, `seg.p2`.
3. `cross = dx * (pt.y - y1) - dy * (pt.x - x1)`. If \(|cross| < 10^{-6}\), ignore (on the line).
4. `side = cross > 0 ? 1 : -1`.
5. Compare to **`shadingHistory[shadingIndex]`** (`null`, `1`, or `-1`). If the click side equals the current shade, the new value is **`null`** (clear); otherwise **`side`** (switch or first fill).
6. Push onto **`shadingHistory`** (trim to **`MAX_UNDO`** entries) and advance **`shadingIndex`**.

**Rendering**: `getHalfPlanePolygon(x1, y1, x2, y2, filledSide > 0)` intersects the chosen closed half-plane with the canvas rectangle (polygon clip walk). Fill `#a8d4f0` at 50% opacity.

Pure helpers **`clipLineToRect`**, **`orderEndpointsByPoints`**, **`arrowPoints`**, **`getHalfPlanePolygon`** live in `ShadeGraph.jsx`.

## State summary

| State | Role |
|--------|------|
| `history` | Completed segments `[{ p1, p2 }, ...]` |
| `historyIndex` | 0 = drawing phase; ≥1 = line committed, shading mode |
| `points` | In-flight segment (0–2) during first line |
| `lineProgress` | Animation 0…1 |
| `hoverPreview` | Lattice hover during drawing only |
| `shadingHistory` | Stack of `null \| 1 \| -1` |
| `shadingIndex` | Current shade step |
| `showHistoryGlow` | Orbit animation on controls (`hide-orbit` when false) |

## Undo / redo / reset

- **Undo**: If still placing first line (`historyIndex === 0` and `points.length > 0`), pop last point. Else if line exists and **`shadingIndex > 0`**, step shading back. Else if **`historyIndex > 0`**, restore **`points = [seg.p1]`**, decrement **`historyIndex`**, reset **`shadingIndex`** to 0 (line undone but first point kept for redraw).
- **Redo**: If **`historyIndex === 0`** and **`history.length > 0`**, increment index (restore committed line). If line exists and more shading steps exist, **`shadingIndex++`**.
- **Reset**: Clear history, indices, points, animation, shading stack.

Buttons **`stopPropagation()`** so they do not count as plane clicks.

## Accessibility and input

Root uses **`role="button"`** and **`tabIndex={0}`**. Cursor **`crosshair`** while drawing, **`pointer`** after the line exists. SVG **`pointerEvents: 'none'`**; hits target the wrapper `div`.

## Scripts

| Command | Purpose |
|---------|---------|
| `npm run dev` | Vite dev server |
| `npm run build` | Output to `dist/` |
| `npm run preview` | Serve `dist/` locally |
| `npm run deploy` | Build then `gh-pages -d dist` |

GitHub Pages URL pattern: `https://<user>.github.io/shade_graph/` to match `base`.

## Tunables

Top of `src/components/ShadeGraph.jsx`:

- `MIN` / `MAX`, `WIDTH` / `HEIGHT` / `PADDING`
- `MAX_LINES` (1), `MAX_UNDO` (9)
- `LINE_ANIMATION_DURATION_MS`, `LINE_ARROW_SIZE`, `POINT_RADIUS`

## Relation to `multi_shade_graph`

| | `shade_graph` | `multi_shade_graph` |
|---|----------------|---------------------|
| Lines | 1 | 2 |
| Regions | 2 half-planes | 4 (pair of half-planes) |
| Shading state | `null \| ±1` | `string[]` of `"side1,side2"` keys |
| Geometry | `getHalfPlanePolygon` only | Half-plane + `clipPolygonToHalfPlane` + `getRegionPolygon` |
