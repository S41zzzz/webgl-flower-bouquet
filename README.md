# Lily, Tulip & Gladiolus Point-Lines

A procedural 3D botanical bouquet rendered in real-time using raw WebGL (`gl.POINTS` and `gl.LINES`) with zero external dependencies.

## Features

* **Procedural Botanical Geometry:** Generates parametric 3D surfaces for petals, leaves, stems, stamens, and buds using quadratic Bézier curves and custom surface functions.
* **Multi-Species Arrangement:**
  * **Lilies:** Three full blooms (with spotted petals, nectar throats, and stamens), one drooping wilted lily, and one unopened bud.
  * **Tulips:** Four cupped tulips in red, yellow, purple, and blue palettes.
  * **Gladioli:** Two tall arching spikes (salmon and white) featuring trumpet-shaped florets and upper buds.
* **Point-Cloud & Line Rendering:** Combines dense colored point clouds (`gl.POINTS`), delicate edge hairs, and subtle background structural filaments (`gl.LINES`).
* **Organic Shader Animation:** A custom GLSL vertex shader applies multi-layered trigonometric flow fields for gentle wind motion and breathing hair movement.
* **Interactive Camera:** Smoothly tilts and rotates in response to cursor movement.

## Controls

| Input | Action |
| :--- | :--- |
| **Mouse / Pointer Move** | Gently tilt and rotate the viewing angle |
| **Spacebar** | Pause or resume the animation |

## Running Locally

Because this project is a single self-contained HTML file with no build step or external libraries:

1. Download or clone the repository.
2. Open `lily_tulips_gladiolus.html` directly in any modern WebGL-enabled browser (Chrome, Firefox, Safari, Edge).

## Technical Overview

* **Rendering Context:** WebGL 1.0 (`antialias: true`, `preserveDrawingBuffer: true`)
* **Deterministic PRNG:** Uses a seeded linear congruential generator (`_s = 20261110`) so the flower arrangement is reproducible across loads.
* **Vertex Buffer Layout:** Interleaved 44-byte stride per vertex containing position (`vec3`), RGB color (`vec3`), displacement vector (`vec3`), and seed/tip flags (`vec2`).
