# dune-weaver-draw

Standalone touch-drawing page for Dune Weaver. Sketch on a circular canvas, then send the drawing to the table as a `.thr` pattern in one tap.

Zero dependencies — a single self-contained HTML file with inline CSS and JS. Works on phones, tablets, and desktops through the same backend routes the main app uses.

## Access

Served by the frontend at `/static/draw.html` — open it directly in the browser at:

```
http://<table-host>/static/draw.html
```

(In dev, that's `http://localhost:5173/static/draw.html`.) The file is standalone HTML — it doesn't go through the React app or any route in `App.tsx`.

## UI

- **Circular canvas** — the drawable area (clipped to the table's reachable disk). Ring guides at ρ = 0.25 / 0.5 / 0.75 plus crosshairs at θ = 0 / π/2 for reference.
- **Status badge** — `Ready`, `Saving…`, `Playing…`, or `Error`.
- **Clear** — wipes all strokes.
- **Draw** — stitches strokes, converts to polar, uploads, and starts playback. Disabled until at least one stroke exists.

## Pipeline

1. **Capture** — pointer events (`pointerdown/move/up/cancel`) collect strokes in normalized Cartesian coordinates (`x, y ∈ [-1, 1]`), clamped to the unit disk.
2. **Stitch** (`stitchStrokes`) — orders strokes greedily by nearest endpoint, reversing when it shortens the connection, and interpolates linear connector segments between disjoint strokes (step 0.02).
3. **Cartesianto polar** (`cartesianToPolar`) — converts each point to `(θ, ρ)` with **unwrapped θ** (accumulates deltas across the ±π boundary so the table doesn't unwind). Points are rotated 180° to match table orientation. ρ is clamped to `[0.01, 1.0]`.
4. **Serialize** (`generateThr`) — emits standard `.thr` format: one `theta rho` pair per line, 3-decimal precision.
5. **Upload + play** — `POST /upload_theta_rho` (multipart), then `POST /run_theta_rho` with `file_name: custom_patterns/draw-<timestamp>.thr` and `pre_execution: 'none'`.

## Backend endpoints used

The page itself is static, but the two POSTs it makes hit the FastAPI backend:

- `POST /upload_theta_rho` — accepts the `.thr` blob as multipart form field `file`. Saves to `patterns/custom_patterns/`.
- `POST /run_theta_rho` — JSON body `{ file_name, pre_execution }`. Starts execution via `pattern_manager`.

Both are the same routes the React frontend uses, so the drawing joins the normal execution / progress / WebSocket flow.

## Coordinate conventions

- **Canvas pixels** → normalized `(x, y)` via `pixelToNorm` (y-axis flipped so up is +y).
- **Rotation** — polar conversion negates `x, y` (180° rotation) to align on-screen up with the table's physical orientation.
- **θ unwrapping** — critical for multi-loop drawings; accumulates the shortest angular delta between consecutive samples instead of the raw `atan2` value.

## Filenames

Each drawing saves as `draw-YYYY-MM-DDTHH-MM-SS.thr` in `patterns/custom_patterns/`. No dedup or overwrite handling — every tap of **Draw** creates a new file.

## Related files

- `static/maze.html`, `static/spirograph.html` — sibling standalone pattern generators.
- `frontend/src/pages/DrawPage.tsx` — the React equivalent inside the main PWA.
- `modules/core/pattern_manager.py` — parses and executes the uploaded `.thr`.
