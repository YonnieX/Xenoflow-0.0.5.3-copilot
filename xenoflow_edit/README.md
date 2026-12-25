# XENOFLOW 0.0.5.3

A focused maintenance and visual-background update based on the 0.0.5.2 source project.

## Changes in 0.0.5.3
- Adds a lightweight animated **Psychedelic flow** background mode using layered, palette-driven color fields.
- Adds psychedelic intensity control and uses the existing background color, scale, speed, and animation controls.
- Fixes background base-color picker wiring so it updates the actual background state rather than only the canvas.
- Connects global trail persistence and opacity sliders; removes the conflicting duplicate fade-speed control.
- Makes trail clearing preserve canvas transparency so the background remains visible.
- Keeps the existing particle groups, node controls, Dynamics, and app structure rather than rewriting them.

## Known limitations
- Psychedelic flow is a lightweight CSS procedural-style animation, not a true Mandelbrot/fractal renderer. This is intentional for mobile performance in this maintenance release.
- Particle groups share the renderer's trail buffer. Per-group Trail intensity affects particle contribution/brightness, not independent trail persistence.
- Some Effects and Autonomous controls remain staged/placeholders in this source and are not represented as fully implemented.
- Device rendering, touch behavior, and sustained performance still require testing on the target Android device.

## Validation
- JavaScript syntax checked with Node.js.
- Android build and on-device runtime validation were not available in this environment.
