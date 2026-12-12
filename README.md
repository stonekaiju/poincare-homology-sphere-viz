# Poincaré Homology Sphere – Interactive First-Person Visualization

A starting web-based visualization of the Poincaré homology sphere (Poincaré dodecahedral space).

## Concept

- Observer fixed at the center of a regular dodecahedron.
- Each of the 12 faces is treated as a portal that re-enters through the opposite face after a 36° twist.
- Looking at any face shows a rotated view of the interior (and of the central “self” marker), producing the characteristic twelve rotated self-views of the identification space.
- Built with Three.js / WebGL using render-to-texture portals (non-recursive for the first version).

This matches the classic construction: opposite faces of a dodecahedron are identified with a one-tenth turn. The resulting closed 3-manifold has the homology of the 3-sphere but fundamental group the binary icosahedral group of order 120.

## How to run

1. Open `index.html` in a modern browser (or serve the folder with any static server).
2. Click the canvas to lock the mouse and look around.
3. Press `R` to reset orientation, `Esc` to release the mouse.

No build step required — Three.js is loaded from a CDN.

## Next iterations (suggested)

- Full recursive portal rendering (or stencil-based) so looking through one portal correctly shows further portals.
- Proper spherical geometry (the real space lives on S³; the Euclidean dodecahedron is only the fundamental domain).
- Free movement with automatic wrapping when crossing a face (teleport + twist, as in the MathAtlas “Fly inside” demo).
- Optional avatar / hands that are visible in the portals.
- Labels on face pairs, twist arrows, or a mode that shows the gluing animation.
- Performance tuning (lower-res render targets, occlusion culling, etc.).

## References

- Poincaré’s 1904 construction of the homology sphere.
- MathAtlas interactive lesson: https://mathatlas.app/poincare-conjecture/poincares-homology-sphere
- Visualizations of the 120-cell tiling of S³ and ray-traced interior views (e.g. work by Tiago Novello et al.).

Feel free to iterate, share, and credit as desired. This is exploratory deep-math visualization — no pressure, just wonder.
