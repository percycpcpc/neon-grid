# Neon Grid — Theme Options

An art-direction study for a single hero tower, endless sectors, and visible incremental growth. **Top pick: Kilnheart**, a last-fire-against-winter fantasy expressed through one growing furnace monument. **Lowest-disruption choice: Last Signal**, an evolution of the existing neon boulevard.

## What the references teach

The supplied Cinderwatch images build a believable miniature from layered cliffs, worn ground, clustered props, grounded shadows, and a restrained warm/cool split. In images 2 and 3, the distant fire establishes the brightest landmark; smaller battlefield flashes temporarily compete with it. Image 1 is considerably darker: use the brighter images as the readability target, not darkness itself as a definition of atmosphere.

The source supports that impression with concrete techniques in `.hermes/refs/cinderwatch.html`:

- Around lines 480–483, material colors distinguish stone, vegetation, leather, ice, and embers. The palette gives objects material identity before lighting does.
- Lines 497–501 define Bayer dithering. The atmosphere pass around 531–574 reconstructs position from depth, adds contact shading and height-dependent noisy mist, and illuminates mist with a fixed pool of 12 light positions/colors.
- Around 608–652, a brightness threshold feeds blurred bloom; the composite applies filmic mapping, saturation, vignette, cool shadow lift, and Bayer color quantization with a configured scale of 28. This is channel quantization, not a fixed 28-color palette.
- The upscale pass around 655–665 adds grain and uses a pixel-aware sampling adjustment. It is not simply a nearest-filter toggle; our required nearest upscale can retain the art direction without copying that pass.

The lesson is composition and material separation, then effects. Do not port the whole stack unquestioningly: its multi-sample depth of field and atmosphere are costs to evaluate, not prerequisites for polish. The supplied `neon-grid-current.png` shows mostly black space, sparse luminous marks, and indistinct pads. That is an observation about this older screenshot, not a diagnosis of the concurrently changing game.

## Shared art and performance contract

Every option below uses only geometry, runtime canvas textures, and shaders inside the single HTML file. No imported art, image files, font assets, or generated bitmap deliverables are required. These are proposed directions, not measured performance claims.

- Compose for approximately 800×450 before nearest upscaling. Give the hero a quiet backdrop and a fixed growth envelope; its final crown must not hide the lane. Favor features several internal pixels thick over filigree. Test enemies without color: outline, proportions, and motion must distinguish them.
- Keep one targetable hero structure. Wings, satellites, roots, and machinery are attached visual modules, not extra towers. Three upgrade tracks alter different parts: weapon/head, cadence/moving mechanism, and economy/base. The rank sequences below are a representative balanced progression; actual purchases reveal the corresponding modules so appearance reflects the build.
- Each of roughly 15 ranks earns a silhouette change. Ranks 5, 10, and 15 are architectural milestones; small ranks still add a visible piece. Permanent upgrades leave a compact foundation emblem after prestige, while temporary superstructure resets.
- Instance repeated buildings, enemies, and debris; share materials and reuse sector chunks. Use shader animation and bounded particle pools. Allocate at most about 16 pooled local lights, prioritizing the hero and nearby hits; decorative glows use emissive surfaces. Avoid per-projectile shadow lights, ray-marched volumes, and real-time reflections.
- Start with one lightweight grade/dither pass and reduced-resolution bloom. Use opaque geometry or cutout patterns for most effects. Cap overlapping mist, beams, and particles. Validate the late-rank tower, largest wave, and boss together on an integrated GPU against the 16.7 ms frame budget; quality fallback reduces atmosphere and bloom before changing silhouettes.
- Sector escalation changes enemy mixes, landmark arrangements, and environmental conditions, not indefinitely increasing prop or light counts. Each pitch supplies five ordinary enemy silhouettes plus a boss.

## 1. Kilnheart

**Fantasy:** Feed the last furnace until a little roadside brazier becomes a cathedral of living fire, holding back an endless winter.

**Palette:** Base charcoal `#191D28`; structural ash `#747B87`; accent 1 molten orange `#FF892E`; accent 2 frost blue `#8FBED1`; warning vermilion `#F34D3D`; boss violet `#AE83DB`. Orange belongs to the hero; icy bodies remain readable against charcoal ground.

**Signature screenshot:** A warm furnace reflected in shallow channels of slag; a blue-white procession crossing an ash causeway; enormous cold chimneys behind drifting cinders; a crown of bellows and exhaust stacks framing the hero's open heart.

**The tower:** A furnace shrine built from cylinders, tapered boxes, thick arches, and a shader flame. Ranks 1–5: (1) iron brazier, (2) stone plinth, (3) front firing mouth, (4) paired bellows, (5) enclosed furnace body. Ranks 6–10: (6) chimney, (7) side heat reservoir, (8) ribbed armor jacket, (9) second reservoir and connecting pipe, (10) vaulted heat chamber. Ranks 11–15: (11) tall exhaust pair, (12) rotating vent collar, (13) suspended crucible, (14) three broad crown fins, (15) cathedral crown opening around a contained sun. Damage enlarges the firing mouth, cadence drives bellows and vent motion, economy fills visible crucibles. The final object is roughly twice the initial height, not fifteen times larger.

**Enemies:** Grunt—hunched coal husk with a square head; fast—low ice hound with a long triangular back; tank—broad, slab-fronted glacier porter; stealth—thin ash wraith with a broken hem and persistent pale ground mark; support—forked frost standard that visibly pulses toward its escorts. Boss—the Winter Bell, a huge inverted bell on four blocky legs, opening to reveal a violet core. Later sectors move from abandoned foundries to frozen aqueducts and monumental cooling towers; silhouettes remain stable as armor plates and formations escalate.

**Juice:** Kills break into a few dark chunks whose hot edges cool. Crits briefly expose a white-hot fracture across the victim, followed by a short cone of sparks. Sector clears send an orange heat front through existing ground channels. Reboot closes every vent, compresses the fire into one ember, and relights the small brazier on a permanently engraved plinth.

**Incremental hook:** You are feeding and sheltering something that visibly becomes more capable. Boss cores become heat hearts; permanent upgrades are forge seals; offline earnings are banked embers shown in a bounded crucible fill. Prestige feels like forging a stronger heart, giving the loss of height a purposeful ritual.

**Build risk:** Fire can become a flat orange blob and architecture can obscure the action. Use a few nested opaque flame shapes with shader displacement, one bounded glow, and large negative spaces between stacks. Keep slag reflections as painted shader streaks rather than mirror rendering. Medium effort; strongest growth fantasy with forgiving primitive geometry.

## 2. Last Signal

**Fantasy:** Upgrade a lonely pirate transmitter into the impossible broadcast tower that wakes a city owned by machines.

**Palette:** Base midnight `#101827`; structural blue slate `#394861`; accent 1 signal cyan `#57E9E5`; accent 2 electric rose `#F361B3`; warning amber `#FFC15A`; boss acid green `#C8F56A`. Cyan identifies your network, rose identifies hostile infrastructure, and amber carries immediate danger.

**Signature screenshot:** One oversized transmitter against a dark gap between buildings; broad wet-road reflection bands; illuminated windows waking in a wave; a giant rectangular censorship carrier approaching beneath suspended signal gantries. This keeps the neon/city DNA while adding a specific story.

**The tower:** A boxy broadcast cabinet grows into a kinetic antenna monument. Ranks 1–5: (1) radio cabinet, (2) tripod mast, (3) broad antenna crossbar, (4) side amplifier, (5) stacked relay deck. Ranks 6–10: (6) second crossbar, (7) heavy cable loop, (8) dish, (9) rotating scanner bar, (10) elevated transmission crown. Ranks 11–15: (11) opposing dish, (12) capacitor shoulders, (13) suspended tuning ring, (14) segmented vertical beacon, (15) opening petal array around a bright signal core. Weapon upgrades change dishes, cadence changes scanner machinery, and income adds receiver decks. Avoid subpixel antenna wire; every important element is a broad bar or plate.

**Enemies:** Grunt—square patrol drone; fast—low needle bike; tank—wide armored road roller; stealth—tall split-prong jammer with a striped cutout body and solid foot marker; support—three-disc relay drone. Boss—the Blackout Carrier, a horizontal hovering slab with a deep central aperture. Sector progression moves through shopping strips, freight corridors, financial canyons, and antenna districts, using reusable facades and changing skyline profiles.

**Juice:** Kills collapse into rectangular scan fragments. Crits create a short stepped interference cross anchored to the target. Sector clears switch on a controlled wave of facade windows. Reboot drains the city block by block, leaves one persistent station insignia, and launches a clean cyan startup sweep from the cabinet.

**Incremental hook:** Every upgrade increases both the tower's authority and the apparent reach of your network. Boss cores are recovered bandwidth; permanent upgrades are broadcast protocols; offline earnings are cached transmissions. The city becoming responsive is a second reward alongside tower growth.

**Build risk:** It can still read as generic neon geometry, especially if everything glows. Put recognizable doors, plinths, ducts, and deep window recesses in large shapes. Fake road reflections with stretched procedural masks. Low-to-medium effort because the boulevard and palette logic can be retained; strong practical fallback.

## 3. Rootwake

**Fantasy:** Grow the last seed into an ancient guardian that turns a sterile wasteland back into a living garden.

**Palette:** Base soil `#252B27`; structural bark `#75664D`; accent 1 leaf lime `#BDDA76`; accent 2 water teal `#63B6A8`; warning rust `#DD654C`; boss blight plum `#995A91`.

**Signature screenshot:** A monumental tree rising from a round stone well; broad leaves silhouetted over a pale path; concentric patches of reclaimed greenery; angular industrial pests passing between dead root arches. The lane stays clear while the margins become lush.

**The tower:** A stylized tree whose large attached pods fire seeds. Ranks 1–5: (1) sprout, (2) thick stem, (3) first broad leaf pair, (4) firing bud, (5) forked sapling. Ranks 6–10: (6) exposed root feet, (7) second branch arm, (8) hanging seed pod, (9) bark collar, (10) umbrella canopy. Ranks 11–15: (11) wide root buttresses, (12) two large fruit clusters, (13) upper trunk fork, (14) halo of thick petals, (15) an open crown revealing a luminous heartwood chamber. Damage grows pods, cadence adds opening flowers, economy adds fruit; all remain visibly attached to the same tree.

**Enemies:** Grunt—upright nail beetle; fast—long shears-shaped crawler; tank—domed rolling seed crusher; stealth—flat ribbon leech with an unmistakable wavy outline; support—tall three-legged fumigator. Boss—the Harvester, a broad shovel jaw beneath a rotating toothed wheel. Endless sectors traverse cracked farmland, salt flats, abandoned irrigation works, and petrified forests; rising blight changes obstacle silhouettes and enemy shells without erasing the readable path.

**Juice:** Kills shed iron shells and leave a tiny, short-lived shoot. Crits bloom into a large five-petal impact shape. Sector clears spread a low-cost growth mask across the verges. Reboot releases the canopy as a sparse spiral of leaf instances, returns the tower to a seed, and preserves one stone growth ring around the well.

**Incremental hook:** The emotional reward is tending and renewal. Boss cores become reclaimed seeds, permanent upgrades become inherited traits, and offline earnings become stored fruit. Long absences return a visibly full harvest container rather than thousands of extra objects.

**Build risk:** Convincing organic form and canopy occlusion are the main challenges. Use a small library of thick tapered branches and opaque faceted leaves, not dense alpha foliage or simulated vines. Keep the crown behind the firing point in the camera view. Medium-to-high effort, but a radical tonal departure with a clear nurturing hook.

## 4. The Folded Bastion

**Fantasy:** Fold a single scrap of paper into a magnificent mechanical fortress that defends a living atlas from spilled ink.

**Palette:** Base parchment `#D9CEAF`; structural crease `#776E66`; accent 1 indigo `#385B83`; accent 2 jade `#609181`; warning lacquer red `#D35342`; boss ink `#29263C`. Dark enemies on a pale field make this the clearest departure from the current luminous darkness.

**Signature screenshot:** An indigo paper citadel on a cream map; folded mountain ridges framing an uncluttered road; broad ink shadows creeping from the page edge; triangular flags and hinged shutters opening in rhythmic volleys.

**The tower:** An origami fortress animated by rigid hinge rotations. Ranks 1–5: (1) folded dart on a stand, (2) square foundation, (3) front shield flap, (4) firing beak, (5) square keep. Ranks 6–10: (6) pleated side wing, (7) opposite wing, (8) accordion magazine, (9) raised roof fold, (10) tiered pagoda crown. Ranks 11–15: (11) wide corner buttresses, (12) rotating fan collar, (13) tall pennant, (14) nested roof petals, (15) an unfolding star keep. Weapon folds extend the beak, cadence expands the accordion, economy fills a folded treasury tray. Geometry opens outward within the reserved envelope; no soft-body simulation.

**Enemies:** Grunt—squat ink stamp with two feet; fast—long folded arrowfish; tank—thick square envelope crab; stealth—narrow ribbon with a tall loop; support—open triangular inkwell walker. Boss—the Redaction Engine, a black segmented roller with a jagged paper crown. Sectors turn through maps of deserts, seas, cities, and astronomical charts; swap sparse geometric landmarks and procedural page markings rather than load illustrations.

**Juice:** Kills split into three or four stiff paper scraps. Crits punch a dark starburst hole that quickly closes. Sector clears draw one clean indigo border around the active page. Reboot folds the fortress inward into its original dart while a permanent embossed seal remains beneath it.

**Incremental hook:** Every purchase performs a small, understandable transformation. Boss cores are seals; permanent upgrades are fold patterns; offline earnings are stacked paper sheets. Prestige becomes learning a better pattern, making reconstruction feel deliberate.

**Build risk:** Flat materials can look unfinished; intricate crease lines disappear at low resolution. Prioritize bevel-free planar lighting, broad painted crease bands, and grounded contact shadows. Use procedural masks for ink, not fluid simulation. Medium effort; highly distinctive, with less dependence on bloom than the other options.

## 5. Lowtide Beacon

**Fantasy:** Raise a storm-battered harbor lamp into a colossal lighthouse that keeps the abyss from reclaiming the coast.

**Palette:** Base ocean `#152C39`; structural stone `#657E86`; accent 1 lantern gold `#FFD180`; accent 2 sea glass `#7DCEBA`; warning coral `#EF7865`; boss abyss lilac `#AC94D4`.

**Signature screenshot:** A warm lighthouse beside a pale stone causeway; broad diagonal rain bands beyond the combat lane; distant black breakwaters; a pale giant shell emerging from a flat dark sea. Water is scenery, with enemies confined to the readable causeway.

**The tower:** A stout harbor light grows into an inhabited beacon. Ranks 1–5: (1) cage lamp, (2) round pedestal, (3) lens hood, (4) service deck, (5) stone shaft. Ranks 6–10: (6) wide buttresses, (7) rotating lens drum, (8) side accumulator, (9) observation balcony, (10) second lens chamber. Ranks 11–15: (11) storm shutters, (12) copper roof fins, (13) large prism housing, (14) crown reflector, (15) a split lantern crown enclosing a miniature dawn. Damage expands the lens, cadence adds rotating shutters, economy adds attached accumulator tanks.

**Enemies:** Grunt—round barnacle walker; fast—needle eel with a simple oscillating spine; tank—wide shell crab; stealth—thin upright sail of kelp with a visible base; support—tall ring-headed buoy revenant. Boss—the Drowned Crown, a massive segmented nautilus shell with a raised lilac aperture. Escalation visits tidal flats, wreck fields, basalt channels, and frozen harbors using the same causeway logic.

**Juice:** Kills crumble into chalky shell chips and a short spray fan. Crits produce a hard-edged golden lens flare localized to the target. Sector clears send a broad beam sweep over the breakwater and briefly calm the rain. Reboot extinguishes the lens chambers from top to bottom, lowers the tide through a shader offset, and relights the original lamp above a persistent tide-mark band.

**Incremental hook:** Maintaining a reliable light in a hostile world suits unattended play. Boss cores become abyssal pearls, permanent upgrades become keeper's instruments, and offline earnings become salvaged cargo represented by a bounded dockside stack.

**Build risk:** Transparent water, volumetric beams, and full-screen rain can consume fill rate and obscure enemies. Use an opaque water plane with broad animated normals/color bands, a flat cone mesh for the sweep, and sparse rain beyond the lane. Medium effort; exceptionally strong mood, though tower growth is less surprising than Kilnheart's.

## 6. Clockwork Orchard

**Fantasy:** Turn a hand-cranked brass seed machine into a grand astronomical engine that harvests stolen time.

**Palette:** Base velvet `#25283B`; structural aged brass `#A88758`; accent 1 honey `#F3CE76`; accent 2 enamel blue `#84B9D4`; warning red `#EB705E`; boss mint `#B1E3C3`.

**Signature screenshot:** One enormous clock engine above a tessellated causeway; slow rings orbiting its head; distant pendulum arches; geometric clockwork pests approaching beneath a suspended eclipsed dial. Keep the world mechanical, avoiding a generic galaxy backdrop.

**The tower:** A winding mechanism assembled from thick gears, cylinders, and broad segmented rings. Ranks 1–5: (1) winding key and spindle, (2) brass base, (3) firing escapement, (4) large side gear, (5) clock case. Ranks 6–10: (6) visible pendulum, (7) counterweight pair, (8) enamel dial, (9) flywheel, (10) split upper housing. Ranks 11–15: (11) first orbital arc, (12) opposing arc, (13) central miniature sun, (14) wide equatorial ring, (15) open astronomical crown. Damage changes the escapement, cadence changes the flywheel, economy enlarges attached time reservoirs. Orbital parts never detach into independent attackers.

**Enemies:** Grunt—short wind-up pawn; fast—single wheel with a forward spike; tank—broad rectangular safe on treads; stealth—tall empty hourglass frame; support—forked tuning mechanism. Boss—the Minute Eater, a giant crescent jaw around a broken clock face. Sector escalation moves through workshops, clock galleries, calendrical halls, and eclipse observatories; landmark scale changes while nearby geometry budgets stay fixed.

**Juice:** Kills unwind into short curved strips. Crits briefly pause only the target's animation, then snap its pieces outward without stopping combat simulation. Sector clears align the backdrop's clock hands for one satisfying beat. Reboot winds the hero's gears backward and collapses the rings into the original spindle, leaving a permanent engraved numeral.

**Incremental hook:** Time as a resource makes offline income unusually intuitive. Boss cores are stolen hours; permanent upgrades are escapement designs; reservoirs show stored ticks. The accelerating mechanism is a visible expression of production rate, with animation speed capped before it becomes visual noise.

**Build risk:** Too many gears become unreadable glitter and too many individual meshes become draw-call overhead. Use a few large toothed silhouettes, shared geometry, and shader-driven rotation for repeated parts. Medium-to-high effort; excellent thematic fit for idle systems, but requires disciplined motion hierarchy.

## Ranked recommendation

Hook and distinctiveness are editorial scores out of 5, not market research. Effort is relative art/rendering work under the shared constraints; retaining the current boulevard favors Last Signal.

| Rank | Theme | Hook strength | Build effort | Distinctiveness |
|---|---|---|---|---|
| **1** | **Kilnheart — top pick** | **5/5: feed a monument into existence** | Medium | 4/5 |
| 2 | Last Signal | 4/5: wake the city through your broadcast | Low–medium | 3/5 |
| 3 | The Folded Bastion | 4/5: each upgrade is an unfolding trick | Medium | 5/5 |
| 4 | Clockwork Orchard | 5/5: visibly manufacture and bank time | Medium–high | 4/5 |
| 5 | Rootwake | 5/5: nurture a guardian and restore life | Medium–high | 4/5 |
| 6 | Lowtide Beacon | 4/5: keep a small light alive against the sea | Medium | 4/5 |

**Choose Kilnheart.** Its defining object can communicate rank through solid architecture even with effects disabled. Bellows, reservoirs, firing mouth, and crown give separate upgrade tracks separate visual identities. Fire provides short, legible reward beats; winter provides contrasting enemy masses. The little-brazier-to-cathedral transformation is the strongest screenshot pair in this study, and ember-to-ember prestige naturally explains rebuilding.

It also translates the useful parts of Cinderwatch's mood—cool material shadows, warm localized energy, grounded scenery—without requiring its landscape density. It can reuse the endless boulevard's lane structure as a causeway. Its principal artistic dependency is a convincing furnace opening, a smaller challenge than an entire organic canopy or many interlocking mechanisms.

Last Signal ranks second because integration effort matters in a concurrently built single-file game. Choose it if theme change must preserve most existing environment work. The Folded Bastion is the best radical alternative when distinctiveness and daylight readability matter more than retaining the current effects vocabulary. Rootwake's lower placement reflects procedural art risk, not a weaker emotional proposition.

Before committing to full art production, compare ranks 1, 5, 10, and 15 in the same fixed camera with all six enemy silhouettes present. The decisive check is whether the tower's changing role and enemy classes remain obvious at native 800×450 with bloom disabled. These are proposed review gates; no prototypes or performance tests were performed for this read-only study.

## If we stay synthwave

1. **Make the boulevard a readable place with a controlled value hierarchy.** Raise asphalt and sidewalks out of near-black into different blue-gray values; add broad curb edges, recessed facade windows, and three depth bands of buildings. Leave a quiet gap behind the hero and reserve the brightest cyan for its firing assembly. Add stretched emissive reflection masks under a few signs, avoiding real-time reflections. Success: in a grayscale native-resolution capture, the lane, enemies, and tower are immediately separable before bloom is enabled.

2. **Give the one tower an authored transformation from street hardware to skyline landmark.** Replace an ambiguous glowing pad with a solid utility cabinet and readable base. Across 15 ranks, add amplifier shoulders, a raised mast, a scanner deck, and an opening crown; make ranks 5/10/15 unmistakably different silhouettes. Assign each upgrade track a different physical region and briefly illuminate the newly installed piece on purchase. On reboot, fold the structure back into the cabinet while retaining one permanent lit insignia. Success: players can order rank 1/5/10/15 screenshots without seeing numbers.

3. **Replace uniform glow with a deliberate lighting and effects sequence.** Keep decorative signs below the bloom threshold, bloom the active core and impacts selectively, lift cool shadows, and apply subtle Bayer quantization at internal resolution before nearest upscaling. Keep scanlines faint enough that they do not cut thin silhouettes apart. Spend pooled lights on nearby impacts rather than every window. Give kills a compact fragment burst, crits one stepped interference shape, and sector clears a single wave of window activation. Success: the quiet scene still looks finished, and the busiest wave retains distinct target outlines instead of becoming cyan/magenta haze.
