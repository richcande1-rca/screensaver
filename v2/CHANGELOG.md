# Ambient Aquarium v2 — Changelog

The version shown in the control panel matches the top entry here.
Every change bumps the version (`APP_VERSION` in `index.html`) and adds an entry, in the same commit.

## 2.2.0 — 2026-12-13

- **Floor maps per scene.** Each painting (Classic, Rocky, Sandy and the tall versions) now records where its open floor is: the walk line and the left and right limits of the open gravel, path or sand (`floor` / `floorTall` in `SCENES`). On every resize and scene change the 3D floor is placed wherever that line lands on screen for the current crop, so fullscreen and the framed tank both line up.
- **The crab only walks on the open floor** (including when it flees), so it no longer crosses painted rocks and plants. Tested in all three scenes, framed and fullscreen: it stayed inside the open floor every time.
- **The diver stands on the same painted floor**, and is kept inside the open floor if his chosen spot falls outside it on some screen shape. Solid zones, contact shadows and sand puffs follow the floor.

## 2.1.10 — 2026-12-13

- **Diver stands at 62% across in fullscreen** (was 69%), so he no longer looks perched on the pink plant's top leaves. The framed tank keeps him at 69%. Option (a) of three, applied as the recommended one when approval named no option.

## 2.1.9 — 2026-12-13

- **Radio panel: "Hide" button replaces the ×.** Same place and behaviour: hides the panel, the music keeps playing.

## 2.1.8 — 2026-12-13

- **New bubble sound, fully original** (listening-test option "D"). Synthesized from bubble physics: Minnaert bubbles (each a short ringing tone whose pitch is set by its size and rises as it rises) over a steady rushing-water bed (noise shaped by a simple tone curve, no recorded material), random only in when and how big each bubble is. Brief: "slow, constant and random, yet relentless"; heard as a tank from across the room rather than a microphone at the airstone. 20-second seamless loop, so the edge trimming the old clip needed is removed.
- Replaces the previous clip, which was recorded from a YouTube video (used with its creator's permission). That file stays in the repo history.

## 2.1.7 — 2026-12-13

- **New default radio station:** `https://www.youtube.com/watch?v=cIwDLN2X6Rs&list=RDJEbbDOYC4xY&index=14` (starts on that video and continues through its YouTube mix). Used by the Default button and for first-time visitors. Devices that had the old default saved move to the new one; a station someone pasted themselves is kept.
- Not verified here: YouTube's auto-generated mixes (`RD…`) sometimes play only the first video when embedded.

## 2.1.6 — 2026-12-13

- **Far-left plant (plant1) sits lower in fullscreen**: its base sinks 14% of the screen height below the edge (was 7.8%), hiding the root clump that showed there. Framed tank and the other plants unchanged.

## 2.1.5 — 2026-12-13

- **New: a right-hand bubble column**, mirroring the left one (95.5–98.5% across, 72 bubbles, same sizes and look, follows the Bubbles slider; fish steer around it), so the two columns frame the tank like stage curtains. This is new, not restored: no version in the repo's history had a right-side column.

## 2.1.4 — 2026-12-13

- **Pink foreground plant (plant4) moved right**, from 68.5% to 77.5% across, so it no longer hides the resized diver's legs. Chosen at Claude's discretion on request (option a: keep the diver where he is, move the plant).

## 2.1.3 — 2026-12-13

- **Diver resized** (option b): the original page's size in the framed tank (12.4% of the tank, capped at 70px), scaling up to about 5% of the width on big screens. Measured: 70px in the framed tank, 88px fullscreen on a 1758px-wide screen (was about 210px).
- **Diver position fixed at 69% across** the tank, so he stays in the same spot on every screen shape. His solid zone, bubble column and contact shadow follow his size and position.

## 2.1.2 — 2026-12-13

- **Diver and crab are solid.** Fish steer around them, and a backstop stops any fish overlapping them even when cornered (tested at double speed: closest approach 0.03 units, never inside). The crab's solid zone moves with it.
- **Fish swim around both bubble columns**, as on the original page.
- **Foreground plants are solid** (full opacity) instead of see-through. Sway and shading unchanged.
- **Bubbles restored to the original page's settings:** 72 in the airstone column (6.5–18 px, mixed sizes) placed 1.5–4.5% in from the left edge, and 40 from the diver's helmet (5–13 px), both scaled by the Bubbles slider. Original look: white rim, highlight, soft glow, 70% opacity, no water haze; they dim with the darker light modes.
- Not changed: the diver's size. Waiting on the choice between the original 70px cap and a size that scales with the screen.

## 2.1.1 — 2026-12-13

- **Cycle light mode removed.** The Light button now goes Day → Moon → UV → Dusk → Emerald → Rose → Wheel. A device with Cycle saved starts on Day.
- **Diver is sharp again.** It no longer gets the distance softening meant for fish (it was getting about 1.2 levels, more than a mid-tank angelfish). The water haze stays.
- **Reverted two changes made in 2.1.0 without approval:** the foreground plants' sway and shading are back to their pre-2.1.0 values (plant2, new in 2.1.0, uses 0.6 shading like its neighbours). The 2.1.0 tint of fish and light shafts in Wheel mode was reviewed and kept.

## 2.1.0 — 2026-12-13

- **Radio button** is now a real on/off switch: off plays the last station and opens the dial; on stops it and closes the dial. It is lit only while music is playing. The dial's × hides the dial without stopping the music.
- **Fourth foreground plant** (`plant2`) restored at its original position.
- **Foreground plants** placed, sized and faded as on the original page (centre and width as a share of the tank, bases sunk below the edge, original opacities: 50%, 60%, solid pink plant, 48%).
- **Water surface**: a faint rippling sheet across the top of the tank, seen from below.
- **Wheel light mode** restored: a slowly turning rainbow behind the tank plus a sweeping band, fading toward the bottom, with the fish and light shafts tinted through the colours. Redrawn in the backdrop shader with no blur pass; the original's 46px blur is what made it too costly before.
- **Calmer swimming**: the tetra school now follows a gliding target instead of one that jumps across the tank; catch-up speed capped at 1.15× (was 1.5×); tetras cruise at 0.55 (was 0.70) with a slower tail beat (2.4/s, was 3.0); barbs cruise at 0.50 (was 0.60); a startled fish bolts at 1.7× for 1 s (was 2.4× for 1.4 s).
- **Version label** in the control panel, this changelog, and a v2 section in the repo README.

## 2.0.6 — 2026-12-12 · `6d01ecb`

- Framed glass tank in a dark room by default, using the original page's sizes, sheen and glow. Fullscreen fills the screen; if a browser refuses real fullscreen, the tank still fills the window.
- Fish shrink a little in the narrow framed view.

## 2.0.5 — 2026-12-12 · `be3ffac`

- Fish soften as they swim away (each body samples a softer mipmap level with distance; `DEPTH_BLUR` table).

## 2.0.4 — 2026-12-12 · `97ff490`

- Water light computed once per frame into a 256×256 tiling texture instead of per pixel.
- Auto quality never renders narrower than ~1100px and only steps down below ~38 fps.
- Quality button: Auto or Sharp.

## 2.0.3 — 2026-12-12 · `31fbfaf`

- The original glowing, centred "Ambient Aquarium" title button restored.

## 2.0.2 — 2026-12-12 · `f7fe1a5`

- Fish about 22% smaller; backdrop less zoomed; camera no longer follows the mouse; foreground plants lowered.

## 2.0.1 — 2026-12-12 · `186179f`

- Animated crab: stepping legs, swinging claws, twitching eye stalks; scuttles in bursts, feeds, rears up when a big fish or the cursor comes close, kicks up sand.

## 2.0.0 — 2026-12-12 · `0e2ab98`

- WebGL (Three.js) rebuild in `v2/`, alongside the original page at the repo root.
- Each fish sprite is inflated into a 3D body in the browser, bends along its spine as it swims, and turns in real 3D.
- Moving water light, light shafts, drifting particles, airstone and diver-helmet bubbles, swaying plants, slow camera drift.
- All 17 fish, walking crab, diver; light modes, scenes, bubble sound, sliders, YouTube radio, TV-remote navigation, auto-hiding controls, wake lock, remembered settings.
- Assets resized to WebP: about 3 MB in total, down from about 55 MB.
