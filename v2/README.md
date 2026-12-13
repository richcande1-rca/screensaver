# Ambient Aquarium v2 (3D)

A WebGL rebuild of the aquarium using Three.js. Each fish sprite is inflated
into a 3D body in the browser (thin fins, rounded body), bent along its spine
as it swims, and lit with moving water caustics.

- Open `v2/index.html` (or `/v2/` on GitHub Pages).
- All tuning lives in the tables at the top of the script: `SCENES`,
  `SPECIES` (counts, sizes, speeds, swim stroke), `LIGHTS`.
- To add a fish: drop a cropped, transparent `.webp` side view in `assets/`
  and add it to a `SPECIES` entry with the direction its head faces.
- TV remote: any key opens the controls, arrows move, Back hides them.
- Settings are remembered per device. Stats shows fps and render size.
- Every change bumps `APP_VERSION` in `index.html` (shown at the bottom of the
  control panel) and adds an entry to `CHANGELOG.md`, in the same commit.
