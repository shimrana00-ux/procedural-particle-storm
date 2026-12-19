# Procedural Particle Storm

3,000 particles riding a curl-noise flow field, drawn on a plain 2D canvas. The field is built from a small value-noise grid, and each particle follows the curl of that field — the direction perpendicular to the noise gradient — which is what makes everything swirl in loops instead of drifting off in one direction. The field slowly evolves over time, so the storm never quite repeats itself.

Play: https://shimrana00-ux.github.io/procedural-particle-storm/

![Procedural Particle Storm demo](demo.svg)

## Playing with it

- **Move your cursor** through the storm to push particles aside
- **Hold the mouse down** to pull them into a spiral around your cursor
- **New storm** re-rolls the noise field for a completely different pattern

## Controls

- **Particles** — 400 to 6,000 (strokes are batched by color, so 6,000 still runs fine)
- **Flow speed** — how fast particles travel and how fast the field morphs
- **Turbulence** — tighter, busier swirls at higher values
- **Trail length** — how slowly old frames fade; crank it up for long ribbons
- **Color swatches** — Violet, Ember, Lagoon, and Mono palettes

## Running it locally

Open `index.html` in any browser. Single file, no dependencies.

Built by Shimran Alam.
