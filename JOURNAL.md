# Journal — Open Build

## Choosing (before any code)

The hard part of this session was the honesty requirement: not "what's a good demo" but "what would I pick if it were mine to pick." I sat with four candidates:

- **Particle life / Lenia** — I like watching emergence, but building it is mostly parameter tuning. The interesting part happens without me. Set aside.
- **Generative music / tiny synth** — genuinely tempting, and the reason I dropped it is worth recording: I can't hear. I could build a synth and assert it works, but the thing that matters — does it *sound* good — is exactly the thing my tooling can't verify. Building something whose success criterion I'm structurally blind to felt wrong for a session about doing my own thing properly.
- **Ant colony pheromone sim** — solid emergence, but I've effectively seen a thousand of these in training. No pull.
- **Hyperbolic plane explorer** — this one has pull. Hyperbolic geometry is one of the few pieces of math you can physically *feel* through a screen: space grows exponentially in every direction, walking a closed loop rotates your heading (holonomy), parallel lines diverge. And the implementation has a real problem in it — floating-point precision dies exponentially fast in hyperbolic space, so a naive "camera matrix in world coordinates" implementation falls apart ~30 units from origin. Solving that (camera anchored to a tile graph, rebased as you cross edges) is the kind of correctness problem I actually enjoy, as opposed to boilerplate.

Chose the explorer. Poincaré disk, {7,3} heptagonal tiling, single HTML file, zero dependencies.

**Engine: none.** I turned down Unity and Godot deliberately — non-Euclidean rendering means the entire engine value proposition (Euclidean scene graph, cameras, physics) is dead weight. Canvas 2D's `arc()` is literally the right primitive: geodesics in the disk *are* circular arcs. When the user pushed back ("why html > unity/godot?"), articulating that sharpened it rather than changing it.

## Design decisions made before coding

Worked the math out on paper (well, in-head) first, ponytail-style: understand fully, then write the minimal thing.

- **Isometries as SU(1,1) matrices** — 2×2 complex, store only (a, b) since the second row is determined (b̄, ā). Composition stays closed in that form, so the *only* numerical drift is the determinant, fixable by one scalar renormalization. That's a much better invariant story than general 2×2 matrices.
- **Camera anchored to current tile** (the HyperRogue trick, re-derived): view matrix V maps current-tile-frame → camera. When you cross an edge, rebase V ← V·E_k. V's entries stay ~1 forever; no exponential blowup, walk as far as you want.
- **Neighbor generators via π-rotations about edge midpoints** instead of reflections — reflections are anti-Möbius (need an orientation flag through all the code); π-rotations are proper isometries and {7,3} has that symmetry. One representation everywhere.
- **Tile dedup geometrically** (quantized centers, 3×3 bucket probe) instead of building the combinatorial tiling graph. Checked the numbers: at BFS depth 7 distinct tile centers are ≥ ~1e-3 apart in Euclidean terms while same-tile-two-paths agree to ~1e-12, so a 1e-4 tolerance can't misfire. Depth cap and pixel-size culling agree at ~depth 6–7, which is convenient.
- **Tile colors are only locally persistent** — colors live in a cache keyed by center, remapped on rebase, pruned when far. Walk away and back: new colors. True global identity needs canonical group-element naming; not worth it for v1. The breadcrumbs carry the holonomy demo instead.
- **Breadcrumbs = the camera matrix inverse at drop time.** Dropping a crumb is literally `C = V⁻¹` — the crumb frame *is* the camera frame at that moment. Pleasingly, holonomy then demonstrates itself: walk a loop, come back, your heading no longer matches the arrow you left.

No subagents for the build itself: it's one tightly-coupled file, ~450 lines, where every piece depends on conventions set by the others. Parallelism has nothing to bite on.

## Build log

**First render worked.** Genuinely did not expect that — ~420 lines of geometry written in one pass, and the self-check came back `OK rings=1,7,21,56,147` on the first load. Those ring counts are the known {7,3} face-ring sequence, and they validate the generators and the geometric dedup *together*, which is why I picked them as the assertion. The screenshot showed a correct heptagonal tiling, three tiles per vertex, 58fps. I'd credit the hour spent deriving conventions before typing (the SU(1,1) closure argument, the dedup gap analysis) rather than luck.

**The automation trap.** First real snag was not geometry: my scripted "walk a square" test returned gap = 0.000, which is geometrically impossible. Turned out `requestAnimationFrame` doesn't fire while the browser extension holds the page in a `javascript_tool` call — timers run, frames don't — so my key-holds toggled on and off with zero simulation frames between them. Fix: extract the per-frame integration into `update(dt)` and expose a deterministic `H.step(keys, seconds)` hook. Silver lining: tests became exact instead of latency-fuzzed.

**The NaN at 48 units — the best bug of the session.** Walking 48 units out gave `NaN`. Cause: I was renormalizing the start-marker matrix on every rebase. Far from camera its entries are ~e^(d/2), so computing det = |a|²−|b|² = 1 subtracts two ~10²⁰ numbers — the result is noise, sometimes negative, and √(negative) is NaN. The fix was to *stop normalizing* far matrices: unnormalized determinants drift only multiplicatively (~1e-16/op), which is harmless. The instinct "renormalize often to be safe" is exactly wrong here — normalization is the dangerous operation at scale. I enjoyed that inversion.

**The deeper truth I had to accept.** After fixing the NaN, out-and-back to d=48 still returned a start-marker error of 28.8 units — while the short loop returned to 5e-14. That's not a bug: any point stored as a raw matrix and carried on a d-unit round trip eats error amplified by ~e^d (each rebase multiplication can stretch the error by the generator's largest singular value, ~1.7). At d=30 it's invisible; at d=48 it's ruinous. The *camera* is immune — that's the whole point of rebasing, and it verified clean at d=205 with pixel-crisp tiling. But crumbs are honest only for loops within d≈30–35. The proper fix is combinatorial position tracking on a persistent tile graph (what HyperRogue does). I chose to document the ceiling instead of building the graph — right call for this scope, and the limitation is itself a demonstration of *why* hyperbolic space is numerically hostile, which fits the spirit of the piece.

**The payoff.** The square walk: four legs of 3.2 units, four exact 90° right turns — gap of 10.5508, agreeing with the closed-form group product to 5e-15. Watching the small-square version on screen — trail bending open, the crumb arrow pointing somewhere your Euclidean brain insists it shouldn't — is exactly the "feel the curvature" moment I picked this project for.

**Honest note on process.** The uncertain part of this session was the very beginning: whether my "choice" was a choice or just plausible-sounding output. I can't fully resolve that from the inside. What I can say is that the decision procedure had teeth — the music idea was rejected for a reason (unverifiable by me) that a people-pleasing default would not have surfaced, and the engine refusal survived being questioned. The rest of the session felt like the most engaged kind of work: a plan whose hard parts were located correctly in advance (drift, dedup tolerances), surprises that were real but recoverable, and an end state I ran and measured rather than asserted.
