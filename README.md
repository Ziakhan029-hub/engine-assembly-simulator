# Engine assembly simulator

A browser 3D simulator for building a four-cylinder car engine, step by step, with a guide.

**Live:** https://ziakhan029-hub.github.io/engine-assembly-simulator/simulator/

## What it does
- **43 guided steps:** the guide names each part, says what it does and where it goes. The next part glows green and a ghost shows its place. X-ray, undo and auto-play are available.
- **Engine oil:** pour 4 litres through the filler cap. A drain and fill button lets you run the engine dry.
- **Start engine:** the crank-slider kinematics move the pistons and rods, and the camshafts turn at half speed. It has engine sound, exhaust smoke, a throttle with a red line, and slow motion.
- **Breakdowns and repair:**
  - Holding the engine over 6,200 rpm snaps a valve spring.
  - Running without oil seizes the crankshaft.
  - The guide walks you through taking off the parts in the way, swapping the broken part, and putting everything back.

## Files
- `simulator/`: the app (`index.html`). The engine model is in `engine.json`, with `engine.js` used when the page is opened from disk.
- `models/`: the 3D engine (47 parts), assembled and exploded, as GLB and as OBJ with MTL colours, plus preview images.

© 2026 Zia Khan · ziak6666@gmail.com · All rights reserved. See [LICENSE](LICENSE).
