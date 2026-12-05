# KILNHEART — binding implementation art contract

## 1. Scope, precedence, and acceptance frame

Retheme the existing single fixed Neon Spire as **The Furnace**, the last fire holding back winter. Build a little roadside brazier into a cathedral of living fire. This document specifies presentation, never a balance pass.

- **Single-file three.js r170; all procedural geometry, runtime canvas textures, and shaders; no external art, fonts, audio, or other assets.** Retain the existing three.js imports. No generated bitmap deliverables are needed.
- **Readable at approximately 800×450 internal render, nearest-upscaled**, with pixel ratio 1 and antialiasing off. Keep the existing camera, path, tower position, and responsive framing.
- **60fps on integrated GPUs; ≤16 pooled local lights, instanced repeated geometry, bounded particle pools, shadow map throttled.** Target ≤16.7ms/frame in the late-game stress scene, not just idle.
- **Gameplay untouched:** same stats, waves, five upgrade tracks, enemy identifiers, targeting, damage, timing, rewards, prestige, save schema/key, `__ng` API, and DOM ids. Presentation labels may change; identifiers and behavior may not.
- **Zero `Math.random`: seeded/deterministic only.** Art must never consume gameplay `rng()`. Use a separate visual seed/hash and fixed event indices; animation uses elapsed visual time, not frame-count randomness.
- One targetable hero structure. Every mouth, chimney, bellows, and crown is attached decoration. No extra tower, economy upgrade track, support enemy, projectile damage type, or status effect.
- The owner's spectacular-upgrade direction supersedes the study's restrained effects and representative three-track/15-rank progression. Keep its material separation, growth envelope, instancing, bounded resources, and clear lane.

Reference application: use `cinderwatch-2.png` and `cinderwatch-3.png` for grounded masses, layered silhouettes, cool shadows, warm landmarks, and large brief explosions. Do not reproduce the near-black exposure of `cinderwatch-1.png`. Replace the luminous roof outlines, cyan billboard hero, pink portal, and glossy boulevard visible in `current-onetower.png` with solid iron/ash forms and localized fire.

### Source facts and resolution of the five-beam discrepancy

`index.html` is authoritative: `composeStats()` gives damage `12*1.3^dmg` before permanent multipliers, rate `min(4,1.2*1.15^rate)`, range `7*1.12^range`, projectiles `1+multi`, crit `.10+.07*crit`, multiplier 2. `upgradeMaxed()` stops FIRE RATE at **rank 9** (4/s); its metadata max is Infinity. DAMAGE remains unlimited; MULTI-SHOT and RANGE cap at 5; CRIT caps at 6.

Five MULTI-SHOT purchases therefore mean **five additional streams plus the original heart shot: six gameplay projectiles**. A five-total-projectile cap would change gameplay. Binding resolution: provide **at most five added firing mouths/beams**, one per MULTI-SHOT rank, around the original heart aperture. At rank 5 the five added beams are the visual centerpiece; the central heart still fires its original shot. Never suppress, merge damage, invent a target, or reroll a crit to force five total shots. HUD continues to show the real six-shot stat.

Each shot stays a moving bolt with a short beam-like trail, not hitscan or a persistent damage beam. Preserve `tickTower()` target assignment (including several shots sharing the last available target), its RNG calls, bolt lifetime .75s, pursuit interpolation, and hit threshold. Offset **render meshes only** from original simulated positions toward the mouths; taper that offset to zero near impact. Changing simulation origins would change impact timing.

## 2. Palette and materials

Hexes below are sRGB inputs. Emission values are linear multipliers after color conversion. Set color textures to sRGB; noise/masks remain linear. Flat surfaces must read with bloom disabled.

| Role | Color | Material / implementation |
|---|---|---|
| Ground/base charcoal | `#191D28` | Opaque roughness .95, metalness 0; canvas ash map, broad shader mottling ±8% value |
| Causeway walking surface | `#303541` | Opaque flat-shaded slabs; roughness .9; no emissive lane borders |
| Structural ash | `#747B87` | Flat-shaded stone/iron ribs; roughness .85, metalness .12; shaded recesses `#343A45` |
| Dark furnace iron | `#30343D` | Flat-shaded roughness .72, metalness .35; no chrome or full-outline rim glow |
| Hero fire / molten orange | `#FF892E` | Shader-driven opaque flame lobes and mouths; emission 2–5 idle/firing; localized peaks 8 |
| Hot center | `#FFF0C2` | Inner flame and crit cores; emission 4 idle, 10 for ≤.08s; never entire tower white |
| Frost enemy bodies | `#8FBED1` | Flat-shaded roughness .8, metalness 0; cold facets `#B9D4DD`, recesses `#465A68` |
| Warning vermilion | `#F34D3D` | Breach/end warnings, damaged core; emission ≤1 except .12s leak flash |
| Winter Bell violet | `#AE83DB` | Boss aperture, fracture seams; emission .8 idle / 2 opening; only boss owns violet |
| Smoke / lifted shadow | `#39414F` | Cutout smoke, hemisphere ground tint, grade shadow lift; never luminous |

Generate one 128² seeded ash/crack canvas atlas and one 64² seeded soot mask at startup; nearest-filter both. Marks occupy 4–16 texels, not single-pixel static. Use shared geometry/materials and per-instance attributes for tint, hit flash, phase, and cooling. No fresh material per projectile or kill.

## 3. The Furnace: geometry and growth

All dimensions below are world units. Hero root stays `(0.2,.14,.8)`. Local Y is up; +Z is the front of the aiming mouth assembly. Base dimensions describe visual geometry, never collision or range.

- Initial silhouette: 1.25 high, .95 wide. Eight-sided plinth radius .55, height .22; ash foot ring radius .62, height .10. Brazier bowl is an open 8-sided tapered cylinder, bottom radius .30, top .45, height .38; four box legs .12×.28×.12.
- Heart aperture: black recess .34×.30 at Y .75, framed by three .10-thick boxes (a heavy arch). Nested opaque 6-sided cones .18×.46 and .10×.32 make the flame. Preserve a black lip ≥2 internal pixels around the fire.
- Enclosed furnace: four tapered box walls with a front opening; no solid front face hiding the heart. Rear chimney is an open 8-sided tube radius .16. Large arches are two pillars plus three rotated lintel boxes, not detailed imported meshes.
- Cathedral: two rear stacks, three broad crown fins, and a suspended octahedral crucible inside an open arch. Stack gaps ≥.22; fins ≥.14 thick. At least 35% of the crown's projected rectangle is negative space.
- Maximum permanent footprint 2.2×1.8; maximum height 3.1, temporary flame height 3.8. Crown grows up/back from the lane. No solid decorative module may overlap the projected centerline of a nearby lane segment; if necessary compress its local depth toward the root, never move the path/camera.
- Idle breath: 2.4s sine period, flame height ±8%, heart emission ±12%, bellows depth ±4%. Flame vertex displacement uses two seeded sine fields, ≤.05 lateral displacement, stronger toward the tips. Six ember births/s maximum; furnace never becomes static while unpaused.

Let `D,F,M,R,C` be the five saved upgrade ranks and `T=D+F+M+R+C`. Permanent upgrades/reboots do not contribute to T. Load/rebuild derives all geometry from these values; loading must not replay purchase celebrations.

### Physical purchase map (additive across tracks)

| Track | Exact purchase/module assignment | Persistent firepower change and purchase beat |
|---|---|---|
| DAMAGE | D1: .12-thick mouth surround; D2: left .18×.48 heart rib; D3: right rib; D4: lower jaw shelf .65×.12×.22. D5–12: activate one of eight .12-thick jacket ribs per purchase, clockwise. Beyond D12 use the bounded forging rule below. | Each purchase opens jaw .16 for .22s, ejects 20 sparks and a .35s ember shower. Mouth width `.34+.30*D/(D+8)`; heart size multiplier `1+.65*D/(D+10)`. Bolts and impacts grow by the formulas below. |
| FIRE RATE | F1: left bellows; F2: right bellows; F3: left intake pipe; F4: right pipe; F5: rear vent collar; F6/F7: left/right exhaust cap; F8: collar shutters; F9: paired jet nozzles. Bellows .32×.42×.28 with three instanced accordion folds. | Bellows run one compression cycle per actual volley; depth stroke .08→.16 across F0–9. Purchase demonstrates two full .18s strokes and two .45-high jets, even without a target. Collar rotates at `.12+.035*F` radians/s. |
| MULTI-SHOT | M1–5 each installs one .26-wide, .22-high, .32-deep iron mouth on an attached bracket. Fixed local `(x,y)` slots: `(-.48,1.00),(.48,1.00),(-.70,1.45),(.70,1.45),(0,1.95)`; heart remains at center. Slots never orbit/reorder. | New mouth slams outward .18 over .14s, then fires a .18s cosmetic ignition jet. During combat each added mouth has its own simultaneous bolt stream, star muzzle flash, trail, and recoil .08 over .10s. Five additions must read as a fortress volley. |
| RANGE | R1–5 adds one physical .10-thick segmented collar at Y `.26+.13*R`; radius `.55+.055*R`, 12 segments each, pooled instances. | Purchase launches a .65s annular heat pulse out to the new actual range, never a filled disk. Longer trails and wider idle shimmer footprint follow R. Preview ring always matches `derived.tower.range`. |
| CRIT | C1–6 reveals one broad fractured iron plate on the heart surround, alternating left/right upward. Each plate .18×.40 with a zigzag vein ≥.075 wide, sampled from seeded canvas mask. | Purchase lights all owned veins white for .14s, then orange at .35 emission. On crit, veins flare with the shot; impact produces the white-hot event specified below. Never change crit chance/multiplier. |

Every accepted purchase must remain obvious even after geometric growth saturates: .12s bright module rim, .25s expansion/recoil, then .25s cooling; show the new rank in its existing UI card. These are visual timers only. Failed purchases trigger no celebration. Coalesce rapid purchases into one .65s envelope using the latest rank, with each changed module lit; never queue seconds of obscuring fireworks.

### Whole-tower milestones and unlimited evolution

Milestones add architecture independently of the build mix. Track modules always survive and remain visible; reserved mounting rails exist at rank zero so an early M5 does not require T15.

| Total ranks | Architecture (cumulative) | Height target |
|---|---|---|
| 0–4 | Brazier, plinth, track modules only | 1.25 body; mouth rail can reach 2.1 |
| 5 | Four furnace walls, heavy front arch, enclosed glowing heart | 1.65 body |
| 10 | Rear chimney, ribbed vaulted chamber, two side reservoirs radius .18×.55 | 2.10 |
| 15 | Paired exhaust stacks, three crown fins, suspended crucible | 2.55 |
| 20 | Open cathedral crown: six buttress tips around the crucible, hinged outward 12° | 2.80 |
| Every 5 beyond 20 | Reforge existing crown; no extra mesh count. Set epoch `E=floor((T-20)/5)` and alter six fin heights by `.12*sin((i+E)*2π/6)`; rotate collar by `(E%12)*π/6`; alternate fin tilt 12°/22° by epoch parity. | Envelope ≤3.10 |

For every D>12 purchase, select jacket rib `(D-13)%8`; extend that rib .08 during forging and settle it to `.03+.07*(.5+.5*sin(D*2.39996+i))` relief. Shape changes remain visible rather than approaching imperceptible increments forever. After T20 scale crown height by `1+.08*(1-exp(-(T-20)/30))`, within the 3.1 clamp; epoch profile changes provide continuing silhouette evolution even once scale saturates. Never scale the whole tower without bounds.

At T5/10/15/20 and every later multiple of 5: a **one-second eruption**. 0–.15s shutters close and heart becomes white; .15–.40s four .9-high flame geysers erupt on the plinth corners; .40–.65s crown ignites; .65–1.0s everything cools. Allocate 64 embers, 16 chunks, four flame lobes, and at most four temporary lights. Geometric architecture persists; the eruption does not. If thresholds are skipped on load, construct only the correct final state without animation.

## 4. Firepower and effects specification

### Bolts, streams, and purchase spectacle

- Bolt core radius `b=.045+.085*D/(D+12)`; orange sheath radius `1.8*b`; emission `3+3*D/(D+12)`. Radius/brightness increase each rank with bounded asymptotes; the forging/purchase event keeps late ranks perceptible.
- Each moving trail is one tapered opaque emissive core plus one additive ribbon. Length `min(distanceAlreadyTravelled,.65+.18*R+.20*D/(D+8))`; trail never extends in front of the projectile or beyond its recorded route. RANGE increases reach through existing stats; do not extend bolt lifetime to fake it.
- Keep neighboring mouth centers ≥6 internal pixels apart at the fixed camera. Use divergent render-only paths for the first 35% of flight, then converge to the assigned targets. Five additional streams must be countable at launch even against one enemy.
- Muzzle stars are two crossed tapered quads, radius .22→.38 with D, life .075s; one per firing mouth. Six flashes may share two muzzle lights; light count never scales with shots. No permanent beam sheets across the lane.
- Ordinary hit: 8–20 embers (`8+floor(12*D/(D+10))`), radius `.28+.65*D/(D+12)`, life .12–.32s. D≥8 adds one .18s ground shock ring; D≥15 adds six .4s falling embers. This is visual only, not splash damage.
- Between volleys, F≥3 emits two .09s vent jets at the midpoint of the cooldown; height `.25+.035*F`. Heat distortion strength grows from .25 to .8 internal pixels over F0–9, hard cap 1 pixel in bursts. Use one masked scene-color UV offset in the grade pass, no extra scene render.
- RANGE purchase pulse: radius interpolates `.6→derived.tower.range`, width .12, opacity .65→0 over .65s, with .8-pixel distortion inside its narrow annulus. Idle shimmer radius `.55+.09*R`, never the whole attack range. Existing hover/press range preview uses a .10-wide orange dashed boundary at .35 opacity.

### Crits and deaths

Crit status must be carried as visual metadata from the existing crit roll to the actual hit; never infer it from a color or add an RNG call. Do not flash for a shot that expires or loses its target before impact.

- Crit impact: .07s white-hot fracture overlay on victim, expanding core radius .65, 24 embers and 10 chunky fragments over .35s, one .22s shock ring radius 1.35. Same-frame death combines bursts using the larger particle count per category, not duplicate emitters.
- Screen accent: localized radial white/amber accent centered on projected impact, radius 70 internal pixels, opacity .16, life .07s. Global contribution capped .06; concurrent crits take max, not sum; screen accent retrigger interval ≥.25s. Enemy health bars and UI remain unaffected.
- Sound-visual sync: at the crit hit event start one synthesized 80→40Hz thump (.12s) plus a 900→180Hz triangle crack (.07s); respect existing audio unlock/mute/gain. Limit to one crit voice pair per .10s; never delay combat or introduce hit-stop.
- Every enemy death produces dark chunks, cooling hot edges, and a smoke puff. Chunk edges fade `#FFF0C2→#FF892E→#39414F` in .25s; bodies stay dark. Gravity 5.2 units/s², one bounce, then recycle within .65s. No persistent rubble accumulation.
- Smoke uses three expanding cutout lobes per puff group, radius .18→.5, opacity ≤.22, lifetime .35s; depth-test on, depth-write off. Keep smoke below the victim's head and health bar. Delete smoke before essential muzzle/kill cues on budget pressure.

## 5. Enemy reskin table

Keep the existing enemy roots, `ENEMY` keys, path rotations, speed, HP, targetability phases, and health-bar behavior. Dimensions are final approximate width×height×length in world units, **not extra multipliers on the old mesh scale**. Do not add the study's frost-standard support unit.

| Key → display name | Primitive recipe / silhouette / emission | Death budget: chunks + embers + smoke groups; radius |
|---|---|---|
| scooter → Hunched Coal Husk | .42×.65×.65. Lean box torso 25° forward, square .22 head, two short angular legs, long dragging forearms. Charcoal body with ash shoulders and two frost-blue eye slits, emission .5. Keep its existing fast speed despite the name. | 5+12+1; .65; forward tumble of dark cubes |
| sedan → Ice Hound | .65×.46×1.0. Four wedge legs, stretched triangular-prism spine, low wedge muzzle, single .15-high dorsal ice ridge. Frost body, dark belly, .4 emission along ridge. Long low silhouette contrasts with husk. | 7+16+1; .85; lateral ice wedges with briefly hot fracture edges |
| truck → Glacier Porter | .78×1.0×1.2. Broad slab chest .72×.55×.35, two pillar legs, backpack glacier made of three staggered boxes; head sunk between shoulders. Pale front, blue side facets, two .08-wide seams at emission .35. | 12+24+2; 1.20; heavy slabs arc lower than embers |
| glitch → Ash Wraith | .48×.95×.65. Narrow tapered open robe, three jagged triangular hem pieces, recessed diamond head, separated shoulder shards. Ash/frost mix; pale ground mark radius .30 remains readable through existing phase states. No additional invisibility mechanic. | 6+18+1; .90; split shards spiral once with seeded tangential velocity |
| boss → The Winter Bell | 1.25×1.8×1.7. Inverted open 12-sided bell shell radius .62, flared skirt radius .76, four .22-thick block legs, violet octahedron .25 suspended inside; broad hanging clapper. Animate skirt plates opening 8° over a 2s breath. | 28+72+3; 2.4; set-piece below |

Winter Bell death: reward/release occurs immediately as before; use a pooled visual proxy for the shell. 0–.10s violet seams turn white; .10–.25s four plates blast outward and a radius-2.4 ground ring expands; .25–.55s crown collapses into chunky debris; .55–.9s embers cool and proxy disappears. Maximum four impact lights, a single ≤2-internal-pixel camera kick decaying in .25s. No full-screen opaque flash or time slowdown. Plate fragments count within the 28 chunks, not extra allocations.

## 6. Ash causeway and sector direction

- Preserve road/path geometry and all spawn/exit positions. Dress its surface as irregular broad slab joints every 1.2–1.8 units, shader-only ash deposits, .12-high curb stones, and .35-high broken retaining walls outside the lane.
- Slag channels occupy two .16–.24-wide strips beside the path. Opaque shader color streaks, not mirrors: two sine bands along channel UV, speed .12 units/s, base `#34313A`, orange peaks emission .45. At most 20% of a channel glows at rest; no environment map, SSR, reflection camera, or animated water.
- Replace portal with a cracked frost arch at the same spawn point; replace exit/core monument with a squat iron gate at its existing location. Neither may become a competing warm hero. Gate warning goes vermilion on leaks; preserve existing feedback triggers.
- Use exactly 24 background landmark slots: 12 chimney shafts, 8 foundry masses, 4 aqueduct/cooling-tower silhouettes. Chimneys are 6/8-sided cylinders radius .35–.7, height 3–6; buildings are stacked boxes with recessed dark openings. Place all beyond lane margins; no luminous roof outlines or window grids.
- Reserve a quiet projected gap behind the Furnace: no skyline edge or glowing opening within 14 internal pixels of its crown. Three depth bands use near `#505865`, middle `#353D4C`, far `#252D3D`; background contrast stays below enemy contrast.
- Sector arrangement index `(sector-1)%3`: foundry (staggered chimneys), aqueduct (paired piers with box lintels), cooling works (wide tapered tower sleeves). Hash sector+slot for transforms within their existing safe placement regions. Reuse the same 24 slots and primitive budget; do not grow counts with sectors.
- Fixed ambience pool: 64 snowfall flakes outside the lane, 32 cinders concentrated around the tower. Flakes .04–.07, drift .15 units/s sideways and .35 down; cinders .03–.07 rise .4–.8. Recycle by seed/index; no per-frame births beyond capacity. No full-screen snow veil.
- Fog `#252D3D`, exponential density .014; keep lane-adjacent enemy bodies distinguishable at all distances. No ray-marched fog, depth of field, or stacked transparent mist planes. Optional two low cutout mist strips beyond the battlefield, opacity ≤.08, first to disable under load.
- Every 20-wave sector clear sends one .8s orange heat front through existing channel UVs, width .6 units, peak emission 2.5. Prop transforms switch after the pulse under a .25s fog-color blend; no gameplay pause or additional enemies.

## 7. Lighting, post, and explicit resource ceilings

Replace pink/cyan city lighting with one cool hemisphere fill (sky `#8FBED1`, ground `#39414F`, intensity 1.0) and one directional key (`#D6DCE4`, intensity 1.6). Start exposure at 1.05. Use flat ash surfaces to establish readability before increasing lights.

Local pool allocation: **16 total** unshadowed point lights. Reserve 2 for heart/crown; up to 2 shared muzzle lights; 8 impact/kill/crit slots; 4 eruption/boss slots. Unused slots are dark, not reassigned to streetlamps. Priority: heart 1000, actual crit/boss impact 900, live muzzles 800, kills 700, purchase/milestone 600. Boss/milestone overflow competes within the same pool, never adds lights. Equal priority resolves by event index; use squared decay and nearest-to-camera relevance.

Heart intensity 16, distance 5; crown 7, distance 3; muzzle 18, distance 3, .10s; ordinary impact 22, distance 3.5, .18s; crit/boss 36, distance 5, .22s. All distance falloffs decay 2. Decorative slag/frost/windows are emissive-only.

- One 1024² directional shadow map, tight bounds covering lane+hero, autoUpdate false, refresh every second rendered frame; freeze during pause. Only hero structural masses and enemy bodies cast; particles, mouths' glow shells, and background trim do not. Fallback 512²/every fourth frame.
- Bloom: threshold 1.15, strength .65, radius .32, input at half internal resolution (400×225 at target size). Decorations stay below threshold; fire core and short impacts cross it. Clamp aggregate HDR effects at 12 before bloom to prevent overlapping crits washing the lane out.
- Grade: cool shadow lift `vec3(.018,.025,.038)*(1-luma)^2`, saturation .92, vignette ≤8% at corners. Remove synthwave scanlines and chromatic aberration. Preserve exactly one output color conversion/tone-map path.
- Optional stable 4×4 Bayer quantization: 32 channel levels, dither amplitude ≤.5/32 in display-referred color, internal-pixel anchored; disable by default if frost contours sparkle. No temporal noise or random grain.
- Distortion is one analytic hero/range mask in the existing final grade, at most one extra scene-color sample. Clamp offset to 1 internal pixel; exclude UI and keep background silhouette displacement below one pixel.

| Resource | Hard visual capacity / implementation |
|---|---|
| Ember/spark particles | 384 instanced quads; reserve 96 for tower purchases/milestones |
| Dark fragments | 96 instanced primitive chunks; reserve 28 for boss death |
| Smoke | 24 lobe instances = 8 puff groups |
| Muzzle / flame events | 24 pooled events, at most 6 muzzle stars + 4 geysers visible simultaneously |
| Shock/range rings | 12 pooled mesh instances; one dedicated true-range preview outside transient pool |
| Projectile render records | 64 preallocated; render overflow as instanced core-only markers; never drop simulation shots or hits |
| Ambient particles | 96 total, separate from combat particles |
| Local lights / shadow lights | 16 pooled local, no local shadows; one directional shadow light |
| Tower / background geometry | ≤12k hero triangles; ≤30k background triangles; repeated ribs, fins, slabs, enemies instanced by primitive/material |
| Whole scene submission target | ≤180 draw calls including shadow/post; profile `renderer.info`, share materials and merge static batches |

Pool exhaustion: evict oldest low-priority ambient effect first, then smoke, then extra impact embers. Keep one expanding flash and at least two chunks per death; evict older low-priority deaths if necessary. Keep all active mouth streams and each purchase's module change. Rings replace the oldest non-preview ring. Never allocate more particles or enqueue missed effects for later. All effect durations above are wall-clock visual seconds, independent of 1×/2× simulation speed; pause freezes visual playback.

## 8. Reboot and interface

Reboot ritual starts only after the existing confirmation succeeds. Existing reset/save/reward actions happen on their current schedule. Animate an expendable visual copy: 0–.22s vents close, .22–.50s fire compresses into a .10-radius ember, .50–.75s superstructure sinks/folds within the plinth, .75–1.0s small brazier relights. Hide the old copy immediately if combat resumes; never gate CALL or delay reset. Preserve an engraved foundation seal derived solely from `meta.perm` and `meta.reboots`: six fixed wedges represent permanent branches, 12 tick marks encode reboot count modulo 12, center canvas numeral displays full count. No new persistence fields. On reload construct the seal directly.

CSS reskin keeps every existing DOM id, data attribute, handler, layout breakpoint, button state, and keyboard interaction. System monospace fonts only; CSS gradients and borders supply iron texture.

- Panel `rgba(25,29,40,.96)`, raised surface `#30343D`, border `#59616D`, upper edge `#747B87`; text `#E7E4DC`, muted `#B1B8C1`. Remove cyan/magenta shadows, scanline effects, and neon gradients.
- Primary action/affordable upgrade accent `#FF892E`; hover 2px orange inset edge, owned state dark bronze `#493A30`; maxed border `#FFF0C2`; disabled retain readable text and show MAX or existing affordability state. Focus-visible outline 2px frost blue with 2px offset.
- HUD: brand KILNHEART; gold label EMBERS; cores HEAT HEARTS; lives HEARTH; waves/sectors retain numeric values. Keep the five upgrade names DAMAGE / FIRE RATE / MULTI-SHOT / RANGE / CRIT verbatim and show true ranks/stats.
- Upgrade bar heading THE FURNACE // LIVE FORGING. Add .25s orange sweep to the purchased card only. All five remain accessible at narrow widths using existing horizontal scrolling.
- TECH stays TECH in navigation; panel title FORGE SEALS. Preserve the actual six permanent nodes, costs, caps, and descriptions' numerical meaning. No invented third economy track. Reboot button RELIGHT / REBOOT; destructive NEW GAME / WIPE SAVE remains explicit vermilion.
- Replace UPLINK RECHARGING with FURNACE BREATHING, Hold the boulevard with Hold the ash causeway, CORE BREACHED with HEARTH BREACHED. Rewrite confirmation/away copy consistently without changing calculated rewards, reset warnings, or timing.
- Any offline-earnings crucible is a visual fill only: `min(1,awardedEmbers/1000)` in one fixed vessel; no piles of spawned coins and no altered earnings.

## 9. Builder sequence and gates

1. **Record invariants and separate visual state.** Capture starting save, `__ng` shape, DOM ids, all formulas/caps, target order, crit RNG sequence, and wave progression. Introduce visual-only events without extra gameplay RNG calls.
   **Done looks like:** identical scripted purchases/combat produce identical stats, targets, damage, rewards, saves, and RNG state before/after; M5 still reports six projectiles and F9 reports 4/s.
2. **Establish palette, ground, and exposure.** Replace neon materials, road dressing, portal/core skins, and skyline; keep bloom off. Build seeded textures and fixed sector slots.
   **Done looks like:** native 800×450 grayscale view clearly separates path, hero, all five enemies' locations, and background; no neon roof grid survives.
3. **Build hero architecture and track modules.** Implement deterministic geometry reconstruction plus bounded T milestones and D forging. Reuse/dispose resources correctly during repeated purchases.
   **Done looks like:** T0/5/10/15/20/25/40 and D100 renders have distinct silhouettes, no lane occlusion, no unbounded mesh growth; isolated purchases of every track change its intended physical region.
4. **Reskin all five enemy types.** Instance shared primitives and use per-instance phase/hit attributes; retain health bars and glitch phase logic.
   **Done looks like:** all five can be identified without hue; sizes, roots, movement, targetability, and bars remain consistent with the original game.
5. **Implement stream presentation and purchase demonstrations.** Preserve simulated trajectories; attach render-only mouth offsets/trails and bellows cadence, range pulses, fracture plates.
   **Done looks like:** M0→M5 adds one distinct stream each time; five added mouths flash simultaneously at M5 plus the heart shot; one-target and many-target volleys deal unchanged damage; purchases look satisfying without enemies present.
6. **Implement bounded juice.** Preallocate combat/ambient pools, crit metadata, death proxies, milestone eruption, sector heat front, and relight ritual.
   **Done looks like:** each kill explodes, crits are unmistakable, boss death has its timed set-piece, every fifth rank erupts for one second; pause/2×/reboot never changes reward or combat timing; overflow stays bounded.
7. **Apply lighting/post and UI.** Implement pooled priorities, throttled shadow, reduced-resolution bloom, restrained grade, and iron/ember CSS/copy.
   **Done looks like:** fire pops without hiding cold silhouettes; panel text stays crisp; all DOM ids, `__ng` calls, save/load, controls, TECH, and destructive confirmations still work.
8. **Stress and tune on an integrated GPU.** Run 60s after warmup at 800×450 internal, maximum available live wave density, boss present, D100/F9/M5/R5/C6, repeated kills/crit overlaps, then at 2×. Record CPU/GPU timings where available, frame-time distribution, draw calls, active pool counts, and memory across ten reboot cycles.
   **Done looks like:** sustained 60fps with 95th-percentile frame time ≤16.7ms, bounded memory/counts, ≤16 local lights, six preserved gameplay shots, no obscured lane/health bars. If unavailable, report hardware validation as unverified rather than claiming the target passed.

### Performance fallback ladder (in order; no gameplay changes)

Apply the next rung if frame budget fails for ≥3 seconds; reassess over 10 seconds. Never automatically raise quality during a wave.

1. Disable mist strips, Bayer/grain, heat UV distortion; halve ambient particles to 48. Preserve range boundary/purchase ring.
2. Reduce bloom input to 200×113, then strength .5; remove smoke groups from ordinary hits/deaths, retaining chunks and core flashes.
3. Reduce ordinary ember counts by 50%, ambient to 24; keep all mouth flashes/trails, death chunks, and the first .15s of each spectacle. Milestones use 32 embers/8 chunks; boss 36/14.
4. Reduce local-light pool 16→12→8: retain two hero lights, two shared muzzle lights, four priority impacts. Emissive projectile geometry and every mouth still render.
5. Shadow 1024²/every 2 frames →512²/every 4 frames; remove background shadow casters, then enemy shadows, retaining hero shadow and cheap contact disks.
6. Simplify background to 12 active slots and one merged batch per material; reduce cylinder segments 12→8. Preserve enemy outlines, crown shape, five added streams, and UI. Do not lower simulation frequency, shot count, enemy count, or render resolution below the readability target to claim success.

Final review uses paired native-resolution captures with bloom on/off: fresh brazier, five added mouths firing at one target, T20 cathedral, T40 reforge, critical truck kill, Winter Bell death, and relit engraved plinth. A contract implementation is complete only when spectacle and the unchanged game both pass these gates.
