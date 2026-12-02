# MAZE: The Dark Descent — Multi-Mode Maze Platform

A standalone, single-file **HTML5 + CSS3 + Vanilla JavaScript + Canvas + Web Audio** puzzle platform featuring **8 distinct game modes**, **8 genuine maze topologies**, **80+ curated challenges**, an **endless procedural mode**, and **deterministic daily challenges**.

Zero external libraries, zero separate asset files — runs directly by opening `index.html` in any browser and deploys cleanly to GitHub Pages.

---

## 8 Distinct Game Modes

1. **Classic Descent** — Traditional maze solving with 3 collectible crystals, hidden wall shortcuts, and 3-star par targets.
2. **Darkness Mode** — Shrinking lantern visibility in dense fog; collect Lumen Orbs to restore light and uncover hidden paths.
3. **Time Attack** — Strict countdown clocks, `+5s` Chrono Shards, and Gold/Silver/Bronze speed medals.
4. **Portal Dimension** — Disjoint maze islands isolated by void gaps; navigate paired quantum portals and crystal locks.
5. **Survival Labyrinth** — 3 Shield charges against patrolling Void Sentinels, timed laser barriers, and rotating sweeping hazards.
6. **Mind Bender** — Spatial logic puzzles featuring colored keys, locked doors, toggle switches, and move-timed pressure plates.
7. **Invisible Path** — Walls fade after a brief opening flash; map unseen corridors through exploration, memory fade, and Sonar Pulses (`Space`).
8. **Infinite Descent** — Endless procedural descent cycling through all 8 topologies with progressive modifiers, depth streaks, and high scores.

## 8 Genuine Maze Architectures

- **Rectangular Grid** (`4-way orthogonal`)
- **Circular & Radial** (`true polar rings & radial spokes`)
- **Hexagonal Hive** (`6-way axial movement + 6-direction Hex pad`)
- **Triangular Lattice** (`3-way alternating up/down triangle tessellation`)
- **Spiral Vortex** (`high-momentum spiral arm carving`)
- **Recursive Fractal** (`self-similar quadrant subdivision`)
- **Multi-Level Strata** (`stacked 3D floors linked by stairwells`)
- **3D Perspective** (`real-time 3D perspective depth-projected walls`)

Every maze is generated on a true topology-specific graph and verified solvable via a state-space BFS solver before play.

---

## Controls

- **Keyboard**: `WASD` or Arrow Keys (`Q/E/Z/C` extra diagonals on Hexagonal), `Space` for Sonar Pulse / Stairwell toggle, `H` for Path Hint, `R` to Restart, `M` to Mute, `Esc` / `P` to Pause.
- **Mouse / Touch**: Click or tap any adjacent cell (or quadrant in 3D Perspective) to move, use 360° swipe gestures on the canvas, or enable the adaptive 4-way / 6-way On-Screen Pad.

---

## How to Run Locally

1. Unzip `MAZE-THE-DARK-DESCENT.zip`.
2. Open the `MAZE-THE-DARK-DESCENT` folder.
3. Double-click `index.html` to play immediately in any modern browser.

*(Optional local server)*:

```bash
cd MAZE-THE-DARK-DESCENT
python3 -m http.server 8080
```

---

## How to Upload to GitHub & Enable GitHub Pages

1. Create a new **Public** repository on [GitHub](https://github.com).
2. Upload `index.html` and `README.md` from `MAZE-THE-DARK-DESCENT/` (via GitHub web upload or `git push` to `main`).
3. Open **Settings** → **Pages** in your repository.
4. Set **Source** to **Deploy from a branch**, select **`main`** and **`/ (root)`**, then click **Save**.
5. Once built, play live at `https://<your-username>.github.io/<repo-name>/`.
