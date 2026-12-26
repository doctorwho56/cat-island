# Cat Island — a tiny open world

A single-file, offline-playable browser game. No build step, no dependencies,
no network calls: open `index.html` in any modern browser and wander.

## Play
- **WASD / arrow keys** — walk · **Shift** — dash · **E** — talk · drag to walk on touch screens
- Explore a 3400×3400 island with five biomes: meadow, forest, snowfield, desert and beach
- **Quest:** collect 10 fish, meet the 5 island cats, and find 14 golden bells
- Day–night cycle with a live clock, minimap, collision, and procedurally placed
  trees, rocks and flowers (deterministic seed, same island every visit)

## Tech
Vanilla HTML/CSS/JavaScript on a `<canvas>`. All art is drawn in code
(vector cats, trees and terrain) — there are no image or audio assets.

## AI session record
Built on 2026-12-26 with AI assistance (Muse): game design, code and
screenshots were produced in an AI-assisted session and reviewed by a human
before submission. AI use is disclosed per the contest rules.

## License
MIT — see `LICENSE`.

## Update (2026-12-26, Live2D-style rig)
NPC cats and the player cat now use a layered canvas rig inspired by
Live2D workflows: segmented swaying tail, ear twitches, blinking,
breathing, head tilt, whiskers/blush, and a talking mouth. Talking to an
NPC shows a large animated portrait (blink, gaze drift, ear twitch,
lip-sync mouth). Implemented in vanilla canvas — no Live2D Cubism runtime
or external assets, so the single-file offline build is unchanged.
