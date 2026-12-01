# Molly's Unicorn Land 🦄🌈✨

**Play now:** https://automata-intelligentsia.github.io/unicorn-land/

A 3D Candyland-style board game for 2–4 players (ages ~4–7). Pass-and-play on one phone, tablet or computer.

**To play:** open `index.html` in any modern browser (Chrome, Safari, Edge, Firefox). It is ONE self-contained
file (Three.js is bundled inside, ~910 KB), works offline, and needs no install or APK.
If a device can't do WebGL, it automatically switches to `classic-2d.html` (the flat 2D version of the board).

Tip: on a phone/tablet, use "Add to Home Screen" for a full-screen app icon.

## Features
- 2–4 players, 8 characters (Sparkle has a signature rainbow on her back)
- Candyland-style color cards plus rainbow bridges, stars, surprise boxes, marshmallow swamp and crystal-ball choices
- Dress-up: find hats, masks, capes, wings and outfits on landmarks and in surprise boxes, then change them with 👗 Dress Up
- Mouse friends beside the track wave, jump, clap and toss hearts when ponies pass
- Sparkles everywhere: twinkling sky glitter, shimmering path tiles, horn glints and rainbow sparkle trails
- Gentle music-box music (🎵 toggle) and sound effects (🔊 toggle), both remembered; no voice narration

## Developing
- Sources (not in this repo): `src/` (`data.js` rules/board data, `chars.js` 3D characters, `world.js` 3D scene, `main.js` game + UI, `template.html` markup/CSS)
- Rebuild the single file: `node tools/make.mjs` (needs `three` + `esbuild` from /workspace/unicorn-land-test/node_modules)
- URL flags: `?fast` (fast animations, for testing), `?hq` (never auto-lower quality), `?nobloom`

Three.js © 2010-present three.js authors, MIT License.
