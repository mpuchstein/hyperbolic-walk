# Hyperbolic Plane Explorer — Technical Report

## What it is

An interactive walk through the hyperbolic plane: Poincaré disk model, live {7,3} heptagonal tiling, WASD/QE movement, breadcrumb markers that demonstrate holonomy. One self-contained file — `index.html` — no dependencies, no build step, canvas 2D.

Run it: open `index.html` in any browser — nothing is fetched.

## Why this and not something else

Chosen in an open-ended session (see `JOURNAL.md` for the full deliberation). Short version: hyperbolic geometry is math you can feel — exponential space, non-closing "squares", heading rotation around loops — and the implementation contains a genuine correctness problem (floating-point death at distance) rather than boilerplate. Engines were declined deliberately: Unity/Godot's value is a Euclidean scene graph, which is precisely what hyperbolic space doesn't have; canvas 2D's `arc()` is natively the right primitive since disk geodesics are circular arcs.

## Architecture

All in one file, ~480 lines. Four layers:

1. **Isometry algebra.** Disk isometries as SU(1,1) matrices `[[a,b],[b̄,ā]]`, storing only `(a,b)` as four doubles. The form is closed under multiplication, so the only representational drift is the determinant — fixable by one scalar rescale (`normalize`). Composition, inverse, Möbius application, and `d = 2·asinh|b|` for distance are ~40 lines total.

2. **{7,3} tiling.** Constants derived from the (π/7, π/2, π/3) right triangle (circumradius, apothem). Neighbor generators `E_k` are **π-rotations about the seven edge midpoints** — proper isometries, chosen over edge reflections to avoid carrying an orientation flag. Tiles are enumerated by BFS over generator products with **geometric dedup**: quantized center positions in a bucket grid (1e-4 cells, 3×3 probe, 3e-5 tolerance). The tolerance is safe by construction: distinct tile centers stay ≥ ~1.2e-4 apart (Euclidean) out to BFS depth 9, while duplicate-path centers agree to ~1e-12. This avoids building the combinatorial tiling graph entirely.

3. **Tile-anchored camera (the load-bearing decision).** The view matrix V maps *current-tile frame* → camera. When the camera crosses into a neighboring tile, everything is rebased: `V ← V·E_k`, markers `← E_k⁻¹·(marker)`, and the BFS rerun in the new frame. V's entries therefore stay ~1 forever. A world-anchored camera dies at d≈36 (condition number e^d exceeds double precision); this one was verified pixel-crisp at **d = 205** and has no distance limit. The BFS (≈11k tiles) reruns only on rebase, not per frame; per frame each tile costs one 12-multiply composition plus culling.

4. **Rendering.** Geodesic edges as arcs of circles orthogonal to the unit circle (two linear equations for the center; near-diameter degenerates to a line). Tiles below Euclidean size 0.03 use straight edges (indistinguishable, cheaper); below ~1px they're culled. Fog = alpha proportional to (1−|z|²). Colors persist across rebases via a carried center-keyed cache — only *locally*: walk away and back and tiles get new colors (documented limitation, below).

## Key numerical findings (both discovered by running it, not by reasoning alone)

1. **Normalization is the dangerous operation at scale.** Renormalizing a far-away marker matrix computes det = |a|²−|b|² = 1 as a difference of ~e^d-sized terms; past d≈36 the result is noise (occasionally negative → NaN). Fix: never normalize matrices that aren't near identity scale. Unnormalized determinant drift is multiplicative and harmless (~1e-16/op).

2. **Far markers are ill-conditioned, period.** Even without normalization, a marker carried on a d-unit round trip accumulates error amplified ~e^d (each rebase multiplication stretches error by the generator's largest singular value ≈ e^(d₀/2) ≈ 1.7). Measured: return error 5e-14 after a d≈3 loop, 28.8 after a d=48 round trip. Markers and the d(start) readout are therefore trustworthy for excursions within d≈30–35 and decorative beyond. The camera and tiling are unaffected — they never involve large matrices.

## Verification (all executed, Chrome driven over MCP)

| Check | Result |
|---|---|
| Self-check on load | OK — face rings 1, 7, 21, 56, 147 (known {7,3} sequence), Eₖ involution, neighbor distance = d₀ |
| Initial render | Correct tiling, 3 heptagons/vertex, ~3000 tiles drawn of 11173 in BFS, 58 fps |
| Live key walk, d = 33.7 | Crisp tiling, 60 fps sustained through ~30 rebases |
| Short out-and-back (d≈3) | Returns to start within 4.8e-14 |
| Long out-and-back (d=48 each way) | Outbound distance reads exactly 48.000; return marker error 28.8 (expected conditioning ceiling, documented above) |
| Extreme walk, d = 205 | Tiling pixel-crisp, self-check still true, 57 fps |
| Square walk (4 × leg 3.2, exact 90° turns) | Gap 10.550819835243514 vs closed-form group product 10.55081983524352 — agreement 5.3e-15 |
| Holonomy demo (legs 1.2) | Gap 1.566, crumb arrow visibly rotated vs camera heading (see `shot-holonomy.png`) |

The deterministic test hook `window.H.step(keys, seconds)` drives the exact same `update(dt)` as real input with fixed substeps, and `window.H.render()` repaints on demand (needed because rAF pauses while browser automation holds the page — timed key-holds cannot be scripted).

## What I'd change / where it would go next

- **Persistent combinatorial tile graph** (canonical tile identities): fixes both real limitations at once — marker precision at any distance, and globally stable tile colors. It's the HyperRogue approach; roughly +150 lines of careful {7,3} adjacency bookkeeping.
- **Rebase hitch**: the ~11k-tile BFS rebuild on each tile crossing costs ~10ms. Not visible at current scale (57–60 fps throughout) but incremental frontier updates would be the fix if the draw distance grew.
- **Toys worth adding**: Beltrami–Klein toggle (one projection function), a "geodesic ruler" between two dropped points, touch input.
- Crumb count is uncapped (user-driven, space bar); the trail is FIFO-capped at 4000 points.

## Current state

Working, verified as above.

## Provenance / license

All code written in one session by Claude (Fable 5), from the math up — no external assets, libraries, or copied code. The tile-anchored-camera idea is standard in the hyperbolic-rendering community (HyperRogue et al.); the implementation here is independent. MIT (see `LICENSE`).
