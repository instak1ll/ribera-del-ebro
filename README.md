# Ribera del Ebro v8

[![Play on GitHub Pages](https://img.shields.io/badge/play-online-2ea44f?style=for-the-badge)](https://instak1ll.github.io/ribera-del-ebro/)

A procedural residential building in a single HTML file built with Three.js 0.160.0. It has PBR, physical lighting, post-processing, decals, atmosphere, vegetation, a detailed Lada 2106 with moving parts and driving, and a roof accessible from the sixth floor.

**Play:** https://instak1ll.github.io/ribera-del-ebro/
**Repository:** https://github.com/instak1ll/ribera-del-ebro

## Lada 2106 with everything open

Doors, hood and trunk open, with the lights on.

![Lada 2106 with doors, hood and trunk open](docs/screenshots/FIX-04-lada-abierto.png)

## Status

- Snapshot of 15 December 2026.
- PASS 1, 2, 3, 4, 5 and 10 closed.
- Fixes for the Lada, the roof, the flicker and the fall closed.
- PASS 6 not started. The project is paused at this point.
- Verification `verify_fixes.cjs`: 14 of 14. Zero console errors, zero pageerrors and zero GL errors.
- PASS 4 regression passed. PASS 5 alive. Gate report PASS.
- FPS 40.5 at 17:00 and 41.4 at 13:00 in 1440x900, Chrome headless and RTX 5060 Ti. Before the detailed Lada it was 58.8 and 57.7.
- The game interface and the screenshots are in Spanish. They are the original closed game that the Creator asked to publish.

## How to play

Open the site and press **Play**. It needs internet to load Three.js from its CDN.

- **W A S D** — move.
- **Mouse** — look.
- **E** — interact.
- **Shift** — run.
- **Space** — jump.
- **X** — systems.
- **M** — mute.
- **C** — cinema mode.
- **Esc** — pause.

### Lada 2106

- **E** next to the Lada — enter. **E** inside — exit.
- **W A S D** — drive.
- **Shift** — boost.
- **Space** — brake.
- **C** — hood.
- **M** — trunk.
- **P** — doors.
- **L** — lights.
- **H** — horn.

The Lada shortcuts `C`, `M`, `P`, `L` and `H` only work next to the Lada or inside. Away from the car, `C` is still cinema mode and `M` is mute.

## 15-PASS checklist

- [x] **PASS 1** — AAA PBR materials.
- [x] **PASS 2** — Real physical lighting.
- [x] **PASS 3** — Cinematic post-processing.
- [x] **PASS 4** — Decals and wear.
- [x] **PASS 5** — Volumetrics and atmosphere.
- [ ] **PASS 6** — Reflections and water.
- [ ] **PASS 7** — Life and movement.
- [ ] **PASS 8** — Cinematic camera.
- [ ] **PASS 9** — AAA audio.
- [x] **PASS 10** — Real vegetation. Brought forward instead of PASS 6 by order of the Creator.
- [ ] **PASS 11** — Micro-details.
- [ ] **PASS 12** — Neighbourhood and context.
- [ ] **PASS 13** — AAA interiors.
- [ ] **PASS 14** — Optimisation without sacrificing quality.
- [ ] **PASS 15** — Final polish.

The complete original prompt, with every PASS's full requirements and the pending work, is in [`docs/PLAN.md`](docs/PLAN.md). That is the full brief, not a summary. Read it before sending a PR.

## Follow-up fixes already closed

- [x] Fifteen Lada 2106 cars with eleven different colours.
- [x] Detailed special Lada with doors, hood, trunk, cabin, engine, lights and driving.
- [x] Lada hitbox and exhaust smoke follow the car. The car can be used again after parking it.
- [x] Roof accessible from the sixth floor. The whole roof can be seen, with solar panels, antenna and tank.
- [x] Flicker fixed. The far road and the grass no longer share a plane. The LODs use their own hysteresis.
- [x] Fall fixed. Invisible walls at ±80, ramp railings with collision and a safety reset.
- [x] Published on GitHub Pages.

## Still to do

- [ ] **PASS 6** — Reflections and water.
- [ ] **PASS 7** — Life and movement.
- [ ] **PASS 8** — Cinematic camera.
- [ ] **PASS 9** — AAA audio.
- [ ] **PASS 11** — Micro-details.
- [ ] **PASS 12** — Neighbourhood and context.
- [ ] **PASS 13** — AAA interiors.
- [ ] **PASS 14** — Optimisation without sacrificing quality. Includes recovering FPS and optimising the Lada.
- [ ] **PASS 15** — Final polish.
- [ ] Apply the detailed Lada to the other 14 cars with LOD or instances.
- [ ] Interior steering wheel that turns with the steering.
- [ ] Continuous engine sound loop.
- [ ] Car collision that slides along walls instead of stopping.

## Known limitations

- Only the special Lada uses the detailed model. The other 14 cars keep the simplified model.
- FPS drops from 58.8 and 57.7 to 40.5 and 41.4 because of the detailed Lada. It is still above 30.
- The interior steering wheel does not turn with the steering. The front wheels do.
- The engine has a start sound, not a continuous loop.
- Car collision stops at obstacles, it does not slide.
- If another flicker appears, the exact location is needed.
- The game interface and the screenshots are in Spanish. This repository's text is in English.

## Verification

- `verify_fixes.cjs`: 14 of 14 checks.
- PASS 4 regression: 51 decals, 30 designs and 30 used.
- PASS 5: 1400 dust particles, 430 steam or smoke, 4 shafts, `FogExp2`, god rays and a sky with clouds.
- Mechanical gate: PASS.
- Zero console errors, zero pageerrors and zero GL errors.

The detail is in `docs/FIXES.md` and `docs/verify_fixes.json`.

## Structure

- `index.html` — the complete game.
- `README.md` — this file.
- `.nojekyll` — prevents Jekyll processing on GitHub Pages.
- `docs/PLAN.md` — the complete original 15-PASS prompt with checkboxes.
- `docs/FIXES.md` — report of the latest fixes.
- `docs/GATE.md` — gate report.
- `docs/verify_fixes.json` — verification result.
- `docs/screenshots/` — captures of the roof, the Lada and the ramp.
- `CONTRIBUTING.md` — how to pick a pending PASS and send a PR.

## Screenshots

![Roof accessible from the sixth floor](docs/screenshots/FIX-01-azotea-libre.png)
![Enter the Lada prompt](docs/screenshots/FIX-02-lada-prompt.png)

## Contributing

Other people can pick up the open PASSes. Read [`docs/PLAN.md`](docs/PLAN.md) and follow [`CONTRIBUTING.md`](CONTRIBUTING.md).

## Credits

Made by instak1ll. The reference Lada came from the Creator's `lada.html`. Three.js 0.160.0, loaded from a CDN.

The project is paused. The next pending work is PASS 6.
