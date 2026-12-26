# Turbo Arena v1.2 — Expanded pitch

The playable field is now 59 × 108 world units, up from 47 × 82 (+26% width, +32% length).

The matching stadium layout and gameplay limits were expanded together:
- Turf, field lines, side rails and foundations.
- Goals, goal nets and end-line structure.
- Stands, roof trusses, LED ribbons and floodlight placement.
- Boost pad positions.
- Car and ball collision bounds, bot navigation and goal detection.
- Follow-camera distance and framing.

The source patch is included in this repository as `ARENA_V1.2.patch`. Apply it to the v1.1 source project's `src/game.js`.

The newly supplied CC0 GLB pack was inspected but intentionally not bundled: this game's custom WebGL renderer does not load glTF/GLB scenes or their material/rig hierarchy. Adding those model files alone would not display them in-game.
