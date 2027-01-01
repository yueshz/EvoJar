# Bottle Chronicle (瓶中纪): interactive demo of the V10 model

An interactive, self-contained demo of a minimal artificial-life model. Two-dimensional cells drift and rotate at random and can eat only through one fixed mouth on their outline. Under selection, the mouth evolves onto a protrusion.

**[Open the demo](index.html)** (or the GitHub Pages link once it is published).

## What is in this repository

- `index.html`: the whole demo in one file. It has no external dependencies, loads nothing from the network and works offline. Just open it in a browser, on a desktop or a phone.
- `screenshots/`: desktop and phone views, at the start and after running to lineage depth 10.
- `verify_engine.cjs`: checks in Node.js that the embedded engine reproduces the reference V10 engine exactly.

## Using the demo

- **Play / Pause**, and a **speed** selector from 1× to 64×. **Fast-forward** runs as many simulation steps as it can per frame without drawing every step.
- **Run to depth 10** fast-forwards until the mean lineage depth reaches 10, then pauses.
- **Selection / Neutral / Side by side**: under selection, the cell that eats becomes the parent. In the neutral control, the parent is a random cell. Side by side runs both from the same seed.
- **Seed**, **capture angle** (30° to 180°), **food particles** (100 to 1400) and **mutation probability**. Changing any of these starts a new run. The defaults are the ones used in the study: seed 4101, 48 cells, 700 food, 90°, mutation 0.5.
- **Capture cones** shows the frontal sector in which each mouth can capture food.
- **Live statistics and charts**: mean lineage depth, population, mean mouth ratio (mouth radius ÷ mean radius) and frontal accessibility (±90°), all plotted against simulated time.
- **Gallery**: the cells with the highest mouth ratio, drawn with the mouth pointing right and at a common scale.
- **Inspect**: tap or click a cell to see its shape, mouth ratio, accessibility, lineage depth and lineage.
- **EN / 中文** switches the interface language.

Settings can also be passed in the URL, for example `index.html?mode=both&depth=10&cones=1&lang=zh&angle=180&food=380&seed=4101`.

## The model in brief

- Each cell is a closed outline of 120 radii. Index 0 is the mouth, which stays fixed on the body. A child copies its parent's outline and, with the mutation probability, gets a smooth local bump, inward or outward, at a random position.
- Food is passive and bounces off bodies. It is eaten only when it reaches the mouth from the front, inside the capture angle.
- Every 10 captures trigger a birth, and the child replaces a random cell, so the population stays at 48. Lineage depth counts the parent-to-child steps between a living cell and a founder.
- The embedded simulation is the unmodified V10 engine, including its deterministic seeded random-number generator, so a given seed always produces the same history.

## Findings illustrated

1. Under selection, the mouth evolves onto a protrusion (29 of 30 selection populations ended above the neutral mean). Only the mouth region converges, while the rest of the body stays diverse.
2. The advantage comes from avoiding self-shielding: a mouth on a protrusion is less often blocked by the cell's own body.
3. A wider capture angle makes selection clear more space around the mouth. In a prespecified confirmatory experiment with 160 new populations, widening the angle from 60° to 180° increased the selection effect on ±90° accessibility by +0.173 (95% CI 0.109 to 0.237, permutation p < 0.0001).

A single run in the demo is only an illustration. These findings come from many independent populations.

## Publishing on GitHub Pages

1. Create a GitHub repository and add `index.html` (and this README) to its root.
2. Commit and push to the `main` branch.
3. In the repository, open **Settings → Pages**. Under **Build and deployment**, set **Source** to **Deploy from a branch**, choose branch **main** and folder **/ (root)**, then click **Save**.
4. After a minute or two, the demo is available at `https://<user>.github.io/<repository>/`.

Because the page is a single file with relative paths only, it also works from any other static host, or straight from disk.

## Verification

`node verify_engine.cjs 20000` runs the engine embedded in `index.html` and the reference engine side by side for 20,000 steps in seven configurations. These vary the seed, selection versus neutral, capture angle, food count and mutation probability. Every 1,000 steps it compares the full state: all cell positions, angles, contours, food positions and counters. All configurations matched exactly.

## Note on anonymity

This repository intentionally contains no author names or affiliations.
