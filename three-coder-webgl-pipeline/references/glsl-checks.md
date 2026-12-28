# GLSL Static Sanity Checklist

1. Declare explicit `precision highp float;` in fragment shaders.
2. Assign `gl_Position` in every vertex shader and `gl_FragColor` (GLSL 100) or `out vec4` (GLSL 300 es) in every fragment shader.
3. In `#version 300 es`, use `in`/`out` and `texture(...)` — never `attribute`, `varying`, `texture2D`, or `gl_FragColor`.
4. Ensure every `varying` read in the fragment shader is declared and written in the paired vertex shader, and guard denominators with `max(denom, 1e-6)`.
