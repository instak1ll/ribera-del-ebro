# Ribera del Ebro v8. Fixes of 15 December 2026

**The Creator's request, translated.** "very good but the Lada I passed you had doors, hood and trunk that opened, I could even sit in it and drive it. Another thing I noticed on the map is flicker. If I walk away from the main building, instead of hitting an invisible wall I fall under the textures. That needs fixing, and especially the roof. When I go up the stairs to the sixth floor I cannot explore the roof of the building because the door leads to a closed area. I cannot see everything on top of the building, like the solar panels, the antenna and so on, because I cannot get to it. Once you fix that, we can continue." Attached screenshot. "this may help, this is the last floor on the roof, you can see I cannot get to any part of the roof. I cannot see or explore the whole roof."

**Final file.** `C:\Users\Linux\Desktop\Ribera del Ebro v8.html`
**SHA-256.** `15f6c7f7a855e2730d5b0ec5ca5272defea6146c2cd0c732d436306c0dfcf85e`
**Bytes.** 2,071,731
**Backup before the fixes.** `C:\Users\Linux\Desktop\Ribera del Ebro v8.backup-pass10-fixes-pre.html` (SHA-256 `de727d1a9efed2e58403f4f09aa4aec9da476f3672c98b1dd466e2f187b99174`, the close of PASS 10)
**Final backup.** `C:\Users\Linux\Desktop\Ribera del Ebro v8.backup-fixes-final.html`
**Car reference.** `C:\Users\Linux\Desktop\lada.html`
**Date.** 2026-12-15

---

## 30-second card

**What was asked.** Four fixes before continuing with the PASSes. Lada with doors, hood, trunk, cabin and driving. Flicker on the map. An invisible wall when walking away from the building, instead of falling under the textures. Roof accessible from the sixth floor to see the solar panels, the antenna and the rest of the roof.

**What to look at.** The green Lada on the street: `E` to enter, `WASD` to drive, `Shift` to accelerate, `Space` to brake, `C` hood, `M` trunk, `P` doors, `L` lights, `H` horn, `E` to exit. The roof door: from the sixth-floor landing you step onto the roof and can walk around the stair core on the west side. The edge of the map: from now on you hit it. The far road: the asphalt no longer shares a plane with the grass.

**The test.** `C:\Users\Linux\Desktop\Ribera FIXES\verify_fixes.cjs` with 14 of 14 in `verify_fixes.json`. PASS 4 regression passed. Mechanical gate PASS. Zero console errors, zero pageerrors and zero GL errors. Measured FPS: 40.5 at 17:00 and 41.4 at 13:00 in 1440x900 with Chrome headless and RTX 5060 Ti.

**What is NOT done.** PASS 6 is still pending and has not been started. Only the special Lada uses the detailed studio model. The other 14 cars keep the simplified model so the FPS does not collapse. FPS drops from 58.8 and 57.7 to 40.5 and 41.4 because of the detailed car. It is logged as a finding and the optimisation is left for PASS 14. The interior steering wheel does not turn with the steering, although the front wheels do. The engine has a start sound, not a continuous sound loop. Car collision stops against walls, it does not slide. If any flicker other than the two corrected causes remains, the Creator needs to point out where.

---

## 1. Lada: doors, hood, trunk, cabin and driving

The detailed car from `C:\Users\Linux\Desktop\lada.html` was ported to the special green Lada on the street, replacing the summarised model that had been generated in PASS 10.

- Body, hood, trunk and the four doors are separate groups. They open and close with `C`, `M` and `P` when the player is next to the car or inside.
- The rear carries the licence plate and the trunk holds the spare wheel. The hood opens with a prop rod. The engine, spark plugs, air filter, battery and fan are modelled.
- The cabin has seats, dashboard, steering wheel, gear lever, handbrake, sun visors and interior mirror. The driving position is on the right, as in the reference.
- `E` next to the Lada opens the driver door and seats the player. The camera moves into the cabin. The car is driven with `W`, `A`, `S` and `D`. `Shift` accelerates, `Space` brakes and `E` gets out. The driver door opens on entry and the doors close on exit.
- The car collides with buildings, parked cars, trees, ramp railings and the map edge. The collision box and the interaction `hitbox` follow the car. The exhaust smoke also follows the car through `uLadaOffset` in the steam shader.
- The `L` lights turn on the four headlights, the position lights and the interior dashboard. The `H` horn uses two short tones.
- The Lada can be used again after parking it. The `hitbox` moves with it and offers "Enter Lada" again.
- The other 14 cars keep the simplified model, with 11 colours between them. The total number of cars in `CAR_META` remains 15.
- To reduce cost, the static part of the car was merged by material and each moving group was merged internally. Doors, hood, trunk, wheels, wipers and fan remain animated parts. The car's shadows are limited to paint and tyres.
- Shortcuts are visible in the start menu.

## 2. Map flicker

The main root cause was found. The asphalt strips of the far road and the grass had their top face at the same height, `y = -0.02`. That produces z-fighting at a distance.

- The far road is raised to `y = -0.008`. The grass is lowered to `y = -0.035`. The main asphalt stays at `y = -0.01`. The verification measures the top face of the far asphalt at -0.008 and the grass at -0.035.
- Three.js automatic `LOD` was replaced by custom hysteresis. The rise thresholds are 34 and 97, the fall thresholds 30 and 90. The `LOD` has `autoUpdate = false` and the grass no longer changes level at the exact distance edge.
- The instanced leaves stop casting shadows. The canopy billboard becomes opaque with `alphaTest = 0.32` and `depthWrite = true`.
- The verification checks the hysteresis, the leaf shadow and the billboard.

## 3. Fall into the void and invisible wall

- Four invisible collision walls at `x = ±80` and `z = ±80`. The player stops at 79.7 when walking east.
- The garage ramp trench had open sides. Dark metal railings with collision were added on both side edges, at `z = 3.775` and `z = 7.825`, and on the building side, at `x = -14.88`. The player stops at `z = 3.35` and `z = 8.25` and does not fall.
- Safety rescue. If the player drops below `y = -9`, or below `y = -0.8` while outside the building and outside the ramp area, they return to the starting point.
- The railing and the invisible wall are in the collider list used by the player and the car.

## 4. Roof

- The root cause was a wall on the west side of the stair core that was also generated on the roof. It ran from `z = 1.45` to `z = 8.7` and had a collider. It blocked the whole west strip of the roof.
- That wall now ends at `z = 5.6`, where the stair core is. The roof is open on the west side and the stair core can be walked around.
- Real test. The roof door opens. The player enters the roof and walks to `x = 6.4`, `z = 6.4`. The solar panels, the antenna, the tank and the air-conditioning equipment are in view.
- Capture `FIX-01-azotea-libre.png`.

## 5. Screenshots

- `C:\Users\Linux\Desktop\Ribera FIXES\FIX-01-azotea-libre.png` — the open roof, with panels, antenna and tank.
- `C:\Users\Linux\Desktop\Ribera FIXES\FIX-02-lada-prompt.png` — the "Enter Lada" prompt and the HUD.
- `C:\Users\Linux\Desktop\Ribera FIXES\FIX-03-lada-interior.png` — the interior cabin camera.
- `C:\Users\Linux\Desktop\Ribera FIXES\FIX-04-lada-abierto.png` — doors, hood and trunk open, with the engine and the lights.
- `C:\Users\Linux\Desktop\Ribera FIXES\FIX-05-lada-conduciendo.png` — the Lada driving, seen from inside.
- `C:\Users\Linux\Desktop\Ribera FIXES\FIX-06-barandillas-rampa.png` — the ramp railing that stops the fall.
- `C:\Users\Linux\Desktop\Ribera FIXES\FIX-07-carretera-lejana.png` — the far road and the grass separated.

## 6. Tests run

- `node C:\Users\Linux\Documents\deepseek-harness\proyecto 3\verify_fixes.cjs` — 14 of 14. Result in `C:\Users\Linux\Desktop\Ribera FIXES\verify_fixes.json`.
- `node C:\Users\Linux\Documents\deepseek-harness\proyecto 3\verify_pass4_regression.cjs` — 51 decals, 30 designs, 30 used, door following the decal and X-ray restored. Zero errors.
- `node C:\Users\Linux\Documents\deepseek-harness\proyecto 3\check_pass5.cjs` — syntax correct.
- PASS 5 alive. 1400 dust, 430 steam, 4 shafts, `FogExp2`, god rays active, sky with fBm clouds.
- `node D:\Agentes\tools\portero.mjs "C:\Users\Linux\Desktop\Ribera del Ebro v8.html"` — PASS. Report at `C:\Users\Linux\Desktop\Ribera FIXES\PORTERO.md`.
- Zero console errors, zero pageerrors and zero GL errors.
- FPS measured with the fixed PASS 10 camera. 40.5 at 17:00 and 41.4 at 13:00. Before, 58.8 and 57.7. The difference is the cost of the detailed Lada and it is logged as a finding.

## 7. What is NOT done

- PASS 6 has not been started. It stays pending until the Creator says to continue.
- Only the special Lada uses the detailed studio model. The other 14 cars keep the simplified model. Applying the detailed model to all of them would lower the FPS and needs LOD or instances.
- The interior steering wheel does not turn with the steering. The front wheels do.
- The engine has no sound loop. It has the reference start and a short tone.
- Car collision stops at obstacles, it does not slide along the wall.
- Fine FPS optimisation is left for PASS 14. The car detail was merged by material and the shadows were limited so it does not drop more than necessary.
- If another flicker appears, point out the exact location. Both measured causes are corrected.

## 8. Decision, cost and sunset

- Decision. The special Lada uses the detailed model from `lada.html` with moving parts and driving. The other 14 cars stay simplified until there is a LOD optimisation.
- Cost. FPS drops from 58.8 and 57.7 to 40.5 and 41.4. The static part was merged and the shadows were limited to reduce the impact. It is still above 30. It is logged as a finding.
- Sunset. The detailed Lada decision and the FPS cost are reviewed on 22 December 2026. Car optimisation goes to PASS 14.

## 9. Next

The Creator said that once this is fixed, we can continue. The next pending work is PASS 6. It has not been touched.
