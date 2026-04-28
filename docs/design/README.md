# Design — ship, creatures, music, world

> Living art / audio direction document. Governed by [ADR 0001](../adr/0001-homage-from-observation.md) (homage-from-observation, Namco-moderate-distinctiveness) and [ADR 0002](../adr/0002-original-ship-creatures-music.md) (original ship + creatures + music + assets + narrative framing). Populated as M4 lands; placeholder notes live here during M1–M3.

## Ship design direction

### The player ship

- **NOT** Galaga's stubby-triangle-with-engine-nacelles silhouette. Original shape.
- Readable at small sprite size — outline recognizable even when depth-tinted or mid-explosion.
- 2.5D treatment: subtle tilt on left/right movement, thruster flare on the rear, depth-tinted when caught in tractor beam.
- Palette: distinct from the enemy formations. Suggest cool-register primary (ice-blue, chrome-silver, or deep-indigo) against warm/hostile enemy palettes.
- Dual-ship (post-rescue) state: the two ships render side-by-side with a subtle visual link (energy-thread? formation-lock glow?) so the "combined firepower" state reads as a *merged unit* not just two sprites.

### Narrative-register ship hook

Per ADR 0002, lightweight framing: last fighter of a sovereign fleet defending a planetary sanctuary. The ship should read as *the last one* — a bit worn, signifiers of having fought before. Not pristine factory-fresh.

## Enemy creature design direction

### Three-tier hierarchy

Per ADR 0002 — original creatures, NOT Namco's bees / butterflies / bosses.

**Tier 1 — Swarmer** (most numerous)
- Fast, small, cheap — the formation baseline.
- Suggest: insectoid-adjacent but *alien-original* silhouette. Not literal bees. Shard-shape? Crystalline? Bio-mechanical-spore?
- Palette: cold/hostile — suggest desaturated-green or ashen-violet that reads against the player's cool-register ship.

**Tier 2 — Formation-leader**
- Larger, more durable, leads the formation-attack waves.
- Visually *related to* Tier 1 (same family, larger variant) — shared silhouette language, scaled up, with distinguishing markings (wing-plates? crest-ridges? a carried beacon/beacon-pair?).
- Palette: saturated variant of Tier 1 — the "mature adult" of the same species register.

**Tier 3 — Capture-beam boss** (introduced M2)
- Largest, rare, the one that projects the tractor beam.
- Visually *distinct* from Tier 1/2 family — different species register. Suggest: predatory silhouette, asymmetric, with a clearly-visible "beam organ" on the underside that telegraphs the attack.
- Palette: crowned / dominant — gold, bronze, or blood-red accents. The boss should read as the threat on sight.

### Formation readability

The fly-in → form → break → attack pattern is the genre's core visual pleasure. The enemy sprites must read distinctly at the various moments:
- **Fly-in** (motion-blur traces, curved paths) — silhouette-forward
- **Formed** (grid-locked, subtle idle animation) — palette-forward
- **Break** (individual dive attacks) — gesture-forward (pitch/roll readable)
- **Attack** (firing projectiles, diving toward player) — intent-forward (weapon tell + trajectory)

## Tractor-beam visual showcase

Per ADR 0002 + per M2 acceptance — the tractor-beam capture/rescue mechanic is the signature moment and deserves proportional visual weight.

- Beam projection: volumetric / depth-tinted, not a flat 2D strip. The 2.5D register should sell the Z-axis.
- Capture moment: the ship visibly stutters, tilts into the beam, and is drawn upward. Give it 1–2 seconds of *held* frame — this is a narrative beat, not just a state change.
- Capture-state lingering: the captured ship visibly rides with the boss. Player can *see* their lost ship up in the formation.
- Rescue moment: when the boss is destroyed, the captured ship breaks free and joins the player. Give this equal visual weight to capture. Brief celebratory flourish (particle burst, formation-lock flash) — this is a reward.
- Dual-ship firing: both ships fire in sync; the combined-fire should read as *meaningfully stronger*, not just visually louder.

## Starfield + parallax

- Background: deep-space parallax with multiple Z-depth layers (distant-stars slowest, mid-stars, near-dust fastest).
- Subtle color-shift across stages or stage-chunks — not enough to be jarring, enough to signal progression.
- Bonus-stage register (M3): warmer/festive starfield tint — register-shift cue.

## Palette summary

| Element | Primary palette | Distinct-from |
|---------|-----------------|---------------|
| Player ship | Ice-blue / chrome-silver / deep-indigo | Galaga white-and-red triangle |
| Tier 1 swarmer | Desaturated-green / ashen-violet | Galaga yellow-black bees |
| Tier 2 leader | Saturated Tier 1 variant | Galaga red-and-white butterflies |
| Tier 3 capture-boss | Gold / bronze / blood-red accents | Galaga green-yellow-red bosses |
| Starfield | Deep-space black + cold-star-white, warm-tint for bonus stages | — |
| Tractor beam | Volumetric-cyan or violet with depth-tint | Galaga's solid blue cone |

## Sound direction

- **Music**: new original compositions per ADR 0002. Register: *arcade-chiptune-era-inspired synth* — the family Galaga's music sits in, without recalling Galaga's specific melody. Distinct themes for:
  - **Main stage** — tight-rhythm chiptune-adjacent, slightly minor-key tension
  - **Bonus stage** — festive / upbeat / clearly distinguishable mood-shift (see M3)
  - **Boss encounter** (Tier 3) — heavier register, ominous bassline
  - **Capture moment** — tension sting
  - **Rescue moment** — triumphant resolution sting
  - **Stage-complete** — short celebratory cue
  - **Game-over** — one-shot, clean, not drawn-out

- **SFX** — synthesized via shravan:
  - Player laser (short, percussive)
  - Enemy projectile (distinguishable tone from player)
  - Explosion (distinct small/large variants for Tier 1 vs Tier 2/3)
  - Capture-beam activation (warbling, ominous, holds while beam is active)
  - Rescue (positive short chord)
  - Stage-complete / game-over jingles

- **Voice**: none. Arcade-reflex-register game — no voice acting adds value here.

## Narrative framing (light-touch)

Per ADR 0002 — the game carries just-enough narrative to give stakes:

- **Setup** (attract-mode text screen, 2–3 lines): sovereign fleet is lost; you are the last fighter; planetary sanctuary below depends on holding the swarm off.
- **In-game**: no cutscenes, no dialogue, no text overlays during play. Narrative lives in atmosphere (worn-ship design, warm-tint of sanctuary planet in background) not exposition.
- **Game-over screen**: one line. Arcade-short.
- **High-score entry**: initials only. Arcade-classic.

The point: the player should feel the stakes without reading a paragraph.

## Reference games (for design inspiration, NOT for asset copying)

- **Galaga** — the homage subject. Studied only through documented public mechanics per ADR 0001 — no ROM / no disassembly / no sprite-ripping.
- **R-Type** / **Gradius** — arcade-shooter register, depth of field, atmospheric backgrounds (mood reference, not mechanic reference)
- **Resogun** — modern 2.5D-arcade-shooter feel (visual-register reference for depth treatment)
- **Geometry Wars** — reflex-register + readable-enemy-silhouettes at small scale (readability reference)
- **Sine Mora** — 2.5D shmup with atmospheric depth (depth-treatment reference)

Explicitly NOT references beyond Galaga's public mechanics documentation: Galaga sprites / Galaga music / Galaga ROM / Galaga disassembly. The homage is from observation, not from source material.

## Commission + asset pipeline notes

Per ADR 0002, asset production options:
- Newly-created in-house
- Commissioned with clear license (contract template in `commissions/` when applicable)
- Public-domain reference material (classical-astronomy imagery for starfield inspiration, etc.)
- CC-BY community art under license audit

No ROM-ripping. No ML-generated assets trained on Namco art. No Galaga-era or other arcade-era asset theft.
