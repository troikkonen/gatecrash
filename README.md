# Gatecrash: Hold the Lane

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

Netlify-ready. Drop the folder on a site or push it to a repo Netlify watches. Open `index.html` over http(s) — the models load from `models/`, so it will not run from a `file://` URL.

Step 1 build: world, camera, rigged squad, drag control, auto-fire, enemy waves.

Models: `vanguard.glb` (Mixamo Vanguard, downloaded by Troy) + rifle clips in `models/anims/` (Mixamo Basic Shooter Pack); `Xbot.glb` (Mixamo, via three.js examples), `RobotExpressive.glb` (Tomás Laulhé, CC0). three.js: MIT, from CDN.

## License

MIT — see [LICENSE](LICENSE).

The MIT license covers the game's code and its own art. These files are not covered by it:

- **Mixamo characters and animations:** the character models in `models/` (`vanguard.glb`, `zombie.glb`, `mutant.glb`, `warrok.glb`) and every animation clip in `models/anims/` come from [Adobe Mixamo](https://www.mixamo.com) and stay under Adobe's Mixamo terms. So do the pictures rendered from those models (`assets/soldier3d.png` and the `assets/boss_*.png` portraits). To use these characters in your own project, download your own copies from Mixamo.

The road texture (`assets/road.jpg` and `assets/road_normal.jpg`) was made by Troy with ChatGPT and is covered by the MIT license like the rest of his work.

`models/RobotExpressive.glb` is by [Tomás Laulhé](https://www.patreon.com/quaternius), with changes by Don McCurdy, under CC0 1.0. three.js loads from a CDN under its own MIT license.
