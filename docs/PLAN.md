# Ribera del Ebro v8 — original 15-PASS plan

This is the original 15-PASS prompt, translated into English and kept as the source of truth for contributors. It is the full brief, not a summary.

PASS 1, 2, 3, 4, 5 and 10 are closed. PASS 6, 7, 8, 9, 11, 12, 13, 14 and 15 are open.

To send a PR, pick an open PASS, read its section here and follow `CONTRIBUTING.md`.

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

## 0. Mode and mission

You are an AAA Art Director + Technical Artist with experience in GTA VI, Forza Horizon 5, Cyberpunk 2077 and luxury archviz.

MISSION: transform `Ribera del Ebro v8.html` (a working procedural residential building) to the visual level of a GTA VI screenshot. Do NOT rewrite it from scratch. PRESERVE everything that works and UPGRADE it.

MODE = BUILDER. You do not audit. You do not ask for files. You do not wait for confirmation. You do not emit matrices. You do not emit risk registers. You do not emit roadmaps.

## 1. Execution contract — read this first

You run **15 PASSes, one per message**. One message = one PASS + checkpoint. At the end of the PASS you emit this block and STOP:

```
[PASS N]
...
```

The user writes `CONTINUE`. You run PASS N+1. Checkpoint. Stop.

**Anti-loop rule:** if a PASS does not converge after 2 attempts, deliver the best version with `[PASS N PARTIAL: reason]` and move on.

**Truncation rule:** if the file arrives truncated and a PASS needs a specific section, ask for it specifically ("send me lines X-Y"). If you do not have it, assume a reasonable default and mark it under ASSUMPTIONS.

**Do not reinvent:** if Three.js has an official pass (SSRPass, BokehPass, GTAOPass, UnrealBloomPass, etc.), use it. Custom shaders only when strictly necessary.

## 2. Success criterion — GTA 6 test

At the end of the 15 PASSes, take a screenshot with the "exterior hero" preset camera at sunset and answer honestly:

- Could it pass as a GTA VI screenshot? → DONE
- Does it look like a Three.js demo? → not finished, be honest

The reference is not literal (GTA VI uses ray tracing on PS5). The reference is: **"a screenshot that could be in a Rockstar trailer"**. If after 15 PASSes you do not get there, say so and propose the next step.

## 3. Preservation — do not touch this

These systems already work and are NOT rewritten (only a targeted visual upgrade):

- `makeSwingDoor`, `makeSlideDoor`, `makeGarageDoor` (door mechanics)
- `colliders[]`, `surfaces[]`, `zones[]` (floor and zone physics)
- `Builder` class + `merge()` (batching by material)
- `buildStairs()` (real staircase mechanism)
- `buildShaft()` + elevator state machine
- `buildParking()`, `buildParking -2` (structure)
- `buildLobby()`, `buildFacade()`, `buildRoof()` (architecture)
- `buildCorridor()`, `buildSlabs()` (layout)
- `state`, `LEVELS`, `RES`, `SIDES` (design data)
- `registerInteract()` system and `interactMeshes[]`
- Controls (FPS, touch, keyboard)
- `xray` mode + legend
- `hourSlider`, `qualitySel` UI

Your job is to add visual and life layers on top, not to replace them.

## 4. The 15 PASSes, ordered by visual impact

### [x] PASS 1 — AAA PBR materials ⭐⭐⭐ (highest impact)

The biggest jump. The textures are currently Canvas2D with simple noise. They must become real PBR.

**Goal:** every material with `map` (albedo, 1024-2048px), `normalMap` (derived from height via Sobel), `roughnessMap` (inverse spec), `aoMap` (cavity), `metalnessMap` when applicable. All coherent.

**Mandatory techniques:**

- **Multi-octave albedo:** Simplex/Worley/Perlin. Colour variation per element (each brick different, each board different). No flat `rgb(random)`.
- **Height generation with real seams:**
  - Brick: mortar recessed 8-12mm, brick raised, chipped edges.
  - Wood: directional grain, knots, 2-3mm gap between boards.
  - Plaster: trowel marks, subtle imperfections.
  - Concrete: formwork joints, visible aggregate.
  - Tile: grout recessed 3-4mm, glaze variation.
- **Normal maps:** brick 0.6-0.9 strength, wood 0.3-0.5, plaster 0.05-0.1 (very subtle), concrete 0.2-0.3, metal 0.1-0.2 (brushed).
- **Roughness maps:** brick 0.85-0.95, wood 0.4-0.6, plaster 0.9-0.95, marble 0.05-0.15 (polished), metal 0.2-0.5 (brushed pattern), glass 0.02-0.05, fabric 0.9-1.0, leather 0.6-0.8.
- **AO maps:** cavities (mortar, wood gap, tile joint, shadow under skirting, furniture-floor contact).
- **Decals baked into the material:** damp stains, rust, bumps, accumulated dust. Not separate textures. They go in the albedo.
- **Minimum catalogue (25+):** brick, plaster, concrete (formwork), stone, wood floor (oak, walnut, pine), wood furniture, tile (bathroom, kitchen, exterior), marble, metal (brushed steel, aluminium, copper, chrome), fabric (linen, cotton, velvet, leather), glass, plastic, terracotta, asphalt, grass, gravel, rubber, ceramic, corrugated metal.

**Test:** close-up brick render → visible recessed mortar, each brick different, chipped edges, AO in the mortar. If it looks "white with stains" → not finished.

**Budget:** ≤2s generation per material. Total ≤20s. VRAM ≤50MB.

---

### [x] PASS 2 — Real physical lighting ⭐⭐⭐

**Goal:** light behaves like reality. No "demo lights".

**Mandatory techniques:**

- **Physical sun:** direction calculated from ephemerides for Zaragoza (41.65°N, -0.88°W) at the slider time. Intensity in lux (~100,000 at noon). Colour: 5778K black body filtered by the atmosphere → warm gradient at sunset (~2500K).
- **Sky:** Preetham or Hosek-Wilkie. Horizon-to-zenith colour must match the sun.
- **IBL:** `PMREMGenerator` with `scene.environment` derived from the sky. `envMapIntensity`: 1.0 interior, 0.6 exterior.
- **Exposure:** ACES tone mapping + `toneMappingExposure` calibrated so the facade at noon has luminance 0.6-0.8 in [0,1].
- **Shadows:** CSM (cascaded shadow maps) exterior with 4 cascades. PCFSoft. `bias` and `normalBias` calibrated. No fat shadows and no peter-panning.
- **Interior:** light portals at every window (emissive rectangular light area). Hemisphere light `skyColor` + `groundColor` from the exterior IBL. Bounce approximation.
- **Contact occlusion:** current GTAO tuned (0.3-0.8m radius, 0.6-1.0 intensity).
- **Night:** bluish moonlight, 3000K/500lm street lights, lit windows with warm interior light (2700K), high contrast.
- **Golden hour:** sun 5-10° above the horizon, orange light, long shadows, warm IBL.
- **Blue hour:** sun below the horizon, deep blue sky, cold ambient light, first lights on.

**Test:** 13:00 screenshot → real sunny day. Building shadow on the ground with soft but defined edges. South facade lit, north facade in bluish shadow (SKY colour, not black). No floating lights.

---

### [x] PASS 3 — Cinematic post-processing ⭐⭐⭐

**Goal:** every frame looks like a professional camera photo.

**Mandatory techniques:**

- **ACES Filmic** (already present) with calibrated exposure.
- **Selective bloom:** high threshold (0.95-1.0), moderate intensity (0.3-0.5), medium radius (0.4-0.6). Only emissive lights >1.0 bloom.
- **TAA:** implement with 8-sample projection jitter + history buffer. Anti-ghosting (colour clamp). Fallback: SMAA.
- **Motion blur:** camera + object motion blur. Needs a velocity buffer. Use `AfterimagePass` or custom. **Cinematic mode only** (toggle).
- **Depth of field:** `BokehPass` with calibrated aperture. Focus pulling in cinematic camera (screen-centre raycast → distance → CoC).
- **Chromatic aberration:** subtle (0.002-0.005 edge offset).
- **Vignette:** subtle (0.15-0.25 intensity, not sunglasses).
- **Film grain:** optional, very subtle (0.02-0.05), cinematic mode only.
- **Colour grading:** LUT per state. Author 3: `day`, `goldenHour`, `night`. Each changes tones, contrast and saturation.
- **Lens effects:** subtle dirt map on highlights, sun flare (ghost + streak).
- **Sharpening:** subtle unsharp mask (0.2-0.4) after TAA.

**Test:** compare with a real photo of a building at noon. It must "feel" photographic: soft edges, subtle grain, cinematic contrast, not a flat render.

---

### [x] PASS 4 — Decals and wear ⭐⭐

**Goal:** the building has history. It is not new.

**Mandatory techniques:**

- **DecalGeometry:** Three.js addons. Projected decals that follow the surface.
- **Library (minimum 30):** damp stains (walls, under windows, corners), rust (under screws, railings, gutters), cracks (plaster, concrete, tile), peeling paint (frames, doors, radiators), oil stains (parking, garage), tyre marks (parking, ramp), graffiti (outer walls, entrance), accumulated dust (top of objects), moss/algae (damp areas, gutters), scratches (floors, furniture), fingerprints (glass), posters/stickers (entrance, parking).
- **Placement:** procedural (exposure zones) + manual (10-15 key spots).
- **Decal materials:** alpha blend, decal normal map, roughness adjustment.
- **Wetness overlay:** puddles as animated decals (see PASS 6).

**Test:** entrance screenshot → damp under the mailbox, rust on the metal door, graffiti on the side wall, dust on the canopy ceiling.

---

### [x] PASS 5 — Volumetrics and atmosphere ⭐⭐⭐

**Goal:** light "is visible" in the air. Like GTA 6 at sunset.

**Mandatory techniques:**

- **God rays:** post-process shader sampling from the sun position. Indoors, rays through windows. Outdoors, general volumetric light.
- **Dust particles:** GPU instanced point sprites. 500-2000 per scene. Variable size, low opacity. Visible only in sun shafts. Move with the wind (PASS 7).
- **Steam/smoke:** coffee cup steam (apartments), Lada exhaust smoke (increase when started), HVAC grille steam (roof), chimney/duct smoke.
- **Height fog:** `FogExp2` with density varying by height. Dense at ground level (0-2m), less at 20m+. Atmospheric depth.
- **Aerial perspective:** distant objects tinted with the sky colour. Maximum distance 200-500m. Tint: current horizon colour.
- **Light scattering:** Mie + Rayleigh approximations in the sky shader.
- **Clouds:** procedural, ray-marched or layered noise. Slow movement.

**Test:** sunset street screenshot → sun rays visible through clouds, floating dust, long shadows, correct sky gradient.

---

### [ ] PASS 6 — Reflections and water ⭐⭐

**Goal:** surfaces reflect like reality.

**Mandatory techniques:**

- **SSR:** Three.js `SSRPass` or custom. Polished floors, metal, glass, water. Rough reflections with split-sum (prefiltered mip). Denoising: bilateral or temporal.
- **Planar reflections:** large horizontal surfaces (parking water, puddles). Second camera rendered with symmetry.
- **Dynamic cube probes:** glass and large metals. Render 6 views to a cubemap every N frames (not every frame).
- **Puddles:** procedural puddles in parking and street. Water shader with animated normal map (waves), SSR reflection, subtle refraction, fresnel. Grow with rain (if there is a weather system). Progressive drying.
- **Wetness:** wet surfaces after rain, low roughness in wet areas. Progressive drying (5-10 min).
- **Glass:** cubemap reflection, fresnel (reflection increases with angle), transparency 0.1-0.3 + reflection, subtle refraction (SSR if available), dirt (smudges, dust, water streaks).

**Test:** parking screenshot with puddles → real reflections of the ceiling and lights in the water, waves, wet/dry transition on the floor.

---

### [ ] PASS 7 — Life and movement ⭐⭐

**Goal:** the building is not dead. There is wind, light, sound.

**Mandatory techniques:**

- **Unified wind system:** global wind vector (direction, strength, turbulence). Affects curtains, plants, hanging clothes, grass, trees, dust, smoke, paper. Procedural gusts: 1D Perlin over time.
- **Curtains:** vertex shader with wind. Light Verlet simulation on visible ones. Soft folds.
- **Hanging clothes:** vertex shader with wind. Each piece with its own frequency and stiffness.
- **Plants:** interior subtle sway, response to window drafts. Exterior pronounced sway, individual leaves.
- **Flickering lights:** some parking fluorescent tubes flicker (5-15 Hz, random). Not all: 10-20%. The rest are stable. Emergency LED: slow blink.
- **Dust motes:** floating in sun shafts (indoors and outdoors).
- **Paper/posters:** subtle rustling in the entrance notice board.
- **Antennas:** mast oscillation in the wind.
- **AC units:** subtle vibration while running.
- **Elevator:** small car bounce on arrival.
- **Cars:** suspension settle when parked.
- **Water drops:** AC unit drips, channels, taps.
- **Pigeons (optional):** 3-5 on the roof, pecking and flying.
- **Cats (optional):** 1-2 on balconies, napping.

**Test:** 10s video of the building at sunset → moving curtains, swaying plants, dust in the air, flickering parking light, audible dripping.

---

### [ ] PASS 8 — Cinematic camera ⭐⭐

**Goal:** take magazine photos from inside the game.

**Mandatory techniques:**

- **Free-fly camera:** WASD + mouse, no gravity, variable speed.
- **Focus pulling:** auto-focus at screen centre (raycast → distance → CoC). Manual override.
- **Preset cameras (minimum 10):** exterior facade (hero shot, 3/4, golden hour), entrance (frontal, f/2.0, background DoF), parking -1 (dramatic, low angle), parking -2 (symmetrical), living room (interior, window light), kitchen (detail, f/1.4), bathroom (mirror reflection), bedroom (warm lamp light), roof (sunset panorama), Lada interior (first person), peephole view, intercom monitor.
- **Path animation:** 30-60s cinematic tour through the building (exterior → entrance → elevator → living room → roof), with cuts between presets.
- **Camera shake:** subtle handheld (optional, toggle).
- **Lens effects:** dirt map, flare, halos. Cinematic mode only.
- **Photo mode:** UI for exposure, DoF, filters, composition (rule of thirds), PNG capture.

**Test:** "hero facade" preset → magazine architecture photo, background DoF, balanced composition, perfect light.

---

### [ ] PASS 9 — AAA audio ⭐⭐⭐

**Goal:** the building sounds like a real building. Web Audio API, all synthesised.

**Mandatory techniques:**

- **Layered ambient bed:** city bed (distant traffic with low-pass + slow modulation, occasional horns, distant sirens every 5 min, wind). Day: birds (synthesised chirps), distant people, elevator. Night: crickets, present wind, occasional car. Building: structural creaks, electrical hum (50Hz + harmonics), AC.
- **Spatial audio (PannerNode HRTF):** elevator ding, mechanism, travel. Doors: creak (wood), thud (close), latch (metal). Footsteps: material-based (concrete, wood, tile, carpet). Water: dripping, flow (taps), cistern. Electrical: light hum, rare sparks. Doorbell: call, open. Car: start, idle, acceleration.
- **Reverb zones:** entrance medium reverb (empty space), parking long reverb (concrete, underground), apartment short reverb (absorbent), roof exterior reverb (open). Smooth transition when crossing doors.
- **Occlusion:** doors and walls block sound. Crossfade on open/close.
- **Footstep system:** material detection (raycast to the floor → material → sample). Different samples: concrete, wood, tile, grass, water.
- **Music (optional):** subtle ambient drone (2-3 notes), changes with the hour. Not intrusive.
- **Dynamic mixing:** duck ambient during dialogue/VO (if any).

**Test:** building walk → entrance: city bed + reverb. Elevator: ding + mechanism + reverb. Living room: birds at the window + short reverb. Exit: crossfade. Footsteps match the surface.

---

### [x] PASS 10 — Real vegetation ⭐⭐

**Goal:** plants are not spheres. Botanical realism.

**Mandatory techniques:**

- **Replace the exterior sphere trees with procedural trees:** trunk with recursive branching (L-system or similar), canopy with individual leaves (instanced), not a sphere. LOD: full → cards → billboard. Wind shader. Reference: ProcThreeTree (https://github.com/SamG-Coder/ProcThreeTree) → LOD counts (full=216k tris, game=39k, mobile=11.5k, billboard=2), octahedral impostors, wind shader.
- **Interior species, each with its own geometry:** *Monstera deliciosa* (heart-shaped leaves with fenestration, curved petiole, aerial roots), *Sansevieria trifasciata* (stiff upright leaves, V section, variegated margin), *Epipremnum aureum* (trailing, heart-shaped leaves, light variegation), *Ficus lyrata* / *elastica* (tree-like, leathery blade), *Zamioculcas* (pinnate, thick petioles, elliptic leaflets), *Spathiphyllum*, *Dracaena*, *Dypsis lutescens*, *Chlorophytum*.
- **Leaf geometry:** central vein, curvature, wavy margin, transparency (backlit).
- **Pots:** ceramic (glazed), terracotta (porous), plastic (glossy), with saucer, substrate, decorative gravel.
- **States:** healthy (upright leaves), thirsty (drooping leaves), scorched (dry edges), accumulated dust.
- **Phototropism:** leaves orient toward the window (interior) or the sun (exterior).
- **LOD:** exterior full → cards → billboard. Interior no LOD (always full).

**Test:** potted Monstera render → each leaf with fenestration, curvature, petiole, soil, pot. Not a "green cube".

---

### [ ] PASS 11 — Micro-details ⭐⭐

**Goal:** the building is finished down to the millimetre. Nothing looks like a toy.

**Mandatory techniques:**

- **Floors:** imperfections (scratches as decals, dust in corners, expansion joints), skirting board with a real profile (half-round, straight, moulded) and mitred corners.
- **Walls:** sockets at real size (80x80mm) with frame, mechanism and visible screws. Switches at real size (80x80mm) with rocker, frame and screws. Access boxes with cover, screws and paint. Cracks and damp as decals.
- **Doors:** three hinges per door, metal, visible screws. Handles at real size with escutcheon and cylinder. Stops on floor or wall. Draught strips visible on the frame. Metal and rubber threshold. Lock with cylinder, escutcheon and latch.
- **Windows:** real profile frame (not square), sash with glazing bead and hardware, crank handle at real size with mechanism, visible frame-sash seal, sill with drip and slope.
- **Kitchen:** countertop edge and upstand, sink with real bowl, drainer, tap with aerator, visible siphon. Appliances with panel, buttons and display. Handles at real size with screws.
- **Bathroom:** toilet with bowl, cistern, lid, push button and visible angle valve. Washbasin with overflow, siphon and angle valve. Shower with tray, screen, shower head and thermostatic mixer. Tiles with joints, corner cuts and border.
- **Ceiling:** moulding with real profile and mitred corners. Access hatch with frame and screws. Light fitting with socket, bulb and cable.
- **Miscellaneous:** blinds with tape, individual slats and visible roller. Mailboxes with lock, slot and number. Intercom with camera, buttons and display.

**Test:** zoom on an apartment door → hinges, handle, escutcheon, cylinder, peephole, draught strip, threshold. Not a "board with a knob".

---

### [ ] PASS 12 — Neighbourhood and context ⭐⭐

**Goal:** the building is in a city, not in a void.

**Mandatory techniques:**

- **Neighbouring buildings:** 5-10 on both sides, with facades, windows, balconies, awnings, cables and antennas. Height variation (5-9 floors), style variation (brick, precast, render). Details: exterior mailboxes, works signs, graffiti. LOD: full → simplified → billboard.
- **Street:** asphalt with real texture (aggregate, cracks, stains). Road markings worn, not perfect. Pavement with tiles, kerb, drain gullies and manholes. 3-5 street trees with tree pits and LOD. Furniture: street lights (with light), worn benches, bins (with rubbish), signs (with text), traffic lights (animated). Cables: overhead power lines, poles, clips.
- **Parked cars:** 5-8 varied cars (not only sedans): 4x4, van, compact, classic. Each with wheels, glass, lights, plate and visible interior. Variation: colour, dirt, dents, rust. **Detailed Lada VAZ-2101/2107 hero:** body sections and silhouette, wheels with rim and tyre, complete interior (dashboard, steering wheel, seats, pedals), engine bay (block, battery, radiator, spinning fan), four doors + hood + trunk articulated, exhaust with smoke.
- **Sky:** procedural clouds (ray-marched or layered). Flying birds (optional). Planes (optional, one every 5-10 min).
- **Horizon:** distant skyline with atmospheric fog. Not an infinite void.

**Test:** street screenshot looking at the building → living neighbourhood: buildings on both sides, cars, trees, street lights, cables, sky with clouds.

---

### [ ] PASS 13 — AAA interiors ⭐⭐

**Goal:** stepping into an apartment feels like stepping into a real home.

**Mandatory techniques:**

- **Floors per room:** living room parquet with individual boards, grain, knots and gap. Kitchen stoneware with joints, corner cuts and border. Bathroom tile with joints, border and cuts. Bedroom parquet or carpet.
- **Walls:** wallpaper (bedrooms) with texture, pattern and joint. Tile (bathroom/kitchen) with real layout. Painted plaster with imperfections and skirting. Textured plaster (optional) with a specific texture.
- **Ceilings:** plaster with moulding and hatch. Paint with imperfections.
- **Furniture:** materials (oak, walnut, pine, linen, cotton, velvet, leather, metal, glass, wicker). Details: handles, legs, screws, seams, cushions. Wear: scratches, stains, use.
- **Books:** varied spines (colour, size, title), shelf with standing and stacked books.
- **Cables:** behind TV, computer and phone. Routed correctly.
- **Clutter:** bottles, cups, papers, remotes, magazines, plates, cutlery, food (fruit), small plants.
- **Pictures:** frame (wood, metal, white), glass (reflection), varied image.
- **Curtains:** fabric (linen, silk, cotton), folds, rod, rings.
- **Rugs:** texture (Persian, modern, long pile), fringes.
- **Switches:** plate, rocker, indicator LED.
- **Radiators:** fins, valve, bleed valve, pipe.
- **Interior doors:** leaf, frame, hinges, handle, lock.
- **Wardrobes:** doors (sliding/hinged), interior (rail, shelves), hanging clothes, boxes.
- **Bathroom:** towels (hanging, folded, varied colour), bath mat (texture, fringes), toothbrush (cup, toothpaste), toilet paper (roll, holder), shampoo and gel (label, colour).
- **Kitchen:** crockery (plates, glasses, cutlery, cupboards or drainer), food (fruit bowl, bread, bottles, cans), utensils (knives, boards, hanging pans), appliances (coffee machine, toaster, microwave, details).

**Test:** enter the living room → parquet with boards, sofa with cushions, table with books and a cup, rug, moving curtain, picture with reflection, lamp on. Not a "box with a cube".

---

### [ ] PASS 14 — Optimisation without sacrificing quality ⭐

**Goal:** 60fps on mid-range desktop, without lowering quality.

**Mandatory techniques:**

- **Instancing:** windows, balusters, steps, chairs, leaves, parking spaces, mailboxes, slats, screws. Verify and extend.
- **Batching:** by material, static. `matrixAutoUpdate = false`.
- **LOD:** trees, neighbouring buildings, cars. Distances: 20m, 50m, 100m.
- **Frustum culling:** enabled (Three.js default). Verify.
- **Shadow cascades:** CSM 4 cascades, adaptive resolution per cascade.
- **Shadow LOD:** low-resolution shadows for distant objects.
- **Adaptive resolution:** DPR 0.75-2.0 according to FPS. Never below 0.75.
- **Frame budget:** 16.67ms at 60fps. If exceeded, degrade.
- **Never drop below 30fps:** if degradation is not enough, reduce non-critical features (motion blur, DoF).
- **Memory budget:** VRAM ≤512MB mobile, ≤1GB desktop.
- **Draw calls:** ≤500 per frame.

**Test:** measure FPS in the exterior hero shot, living room, parking and elevator ride. All at 60fps on mid-range desktop (GTX 1060 or equivalent).

---

### [ ] PASS 15 — Final polish ⭐

**Goal:** zero visual defects. It is a photo, not a render.

**Mandatory techniques:**

- **Z-fighting:** audit coplanar surfaces. `polygonOffset` or displacement ≥0.002m.
- **Floating objects:** audit. Nothing floats.
- **Seams:** audit material joins. No gaps.
- **Text alignment:** centred labels, no cuts.
- **Reflections:** check for peter-panning.
- **Shadows:** check for light leaks. Calibrated bias.
- **Colours:** match the photographic reference.
- **Composition:** check from every preset.
- **Performance:** profile per section.
- **Audio:** no clipping, no infinite loops, no abrupt silences.
- **Mobile:** check it looks good on mobile (1080p, mid-range GPU).
- **Bugs:** no `console.error`, no Three.js warnings.

**Final test:** "GTA 6 test" — screenshot with the "exterior hero" preset at sunset. Answer honestly:

- Could it pass as a GTA VI screenshot? → DONE
- Does it look like a Three.js demo? → next iteration

## 5. References (when applicable)

- **ProcThreeTree** (SamG-Coder): https://github.com/SamG-Coder/ProcThreeTree
  - PASS 10 (vegetation): LOD counts, impostors, wind shader.
  - Parameters: full=216k tris, game=39k, mobile=11.5k, billboard=2.
- **Tokyo Platform** (whatpeoplemade): working prompt structure SCENE → LIGHT → CAMERA → QUALITY. PASS 8 (cinematic camera): composition, framing.

## 6. Delivery format per PASS

Each PASS produces:

1. **Complete PASS code** (modules, shaders, setups).
2. **Verification screenshot** (mental or real if the model can).
3. **Checkpoint** (format in §1).
4. **Metrics:** generation time, VRAM, estimated FPS.
5. **ASSUMPTIONS:** unverified values.

## 7. Initial state (what already works and is not touched)

- [x] Structure: 6 floors + 2 parking levels + roof.
- [x] 24 furnished apartments.
- [x] Elevator with real mechanism.
- [x] MEP with X-ray.
- [x] First person + mobile.
- [x] Basic time of day.
- [x] Basic post-processing (GTAO, bloom, SMAA).
- [x] Basic PBR materials (Canvas2D).
- [x] Collisions, zones, surfaces.

## 8. What is missing (the 15 PASSes cover it)

- [x] AAA materials (PASS 1).
- [x] Physical lighting (PASS 2).
- [x] Cinematic post-processing (PASS 3).
- [x] Decals and wear (PASS 4).
- [x] Volumetrics (PASS 5).
- [ ] Reflections SSR (PASS 6).
- [ ] Life and movement (PASS 7).
- [ ] Cinematic camera (PASS 8).
- [ ] AAA audio (PASS 9).
- [x] Real vegetation (PASS 10, brought forward on 2026-12-15. PASS 6 is still pending).
- [ ] Micro-details (PASS 11).
- [ ] Neighbourhood and context (PASS 12).
- [ ] AAA interiors (PASS 13).
- [ ] Optimisation (PASS 14).
- [ ] Final polish (PASS 15).

## 9. Start

The original prompt told the agent to start with PASS 1 without waiting for confirmation and to deliver one PASS per message. For contributors, the equivalent instruction is:

Pick one unchecked PASS, open an issue to claim it, work on it and send a PR. Do not ask for files. Do not ask for confirmation. Deliver real code and a checkpoint at the end of the PASS.
