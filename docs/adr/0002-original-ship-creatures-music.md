# 0002 — Original ship, creatures, music, assets

**Status**: Accepted
**Date**: 2026-04-24

## Context

[ADR 0001](0001-homage-from-observation.md) committed cyrius-stellar-swarm to reimplementation-from-observation with Namco-moderate-distinctiveness. This ADR pins specific creative-direction decisions for ship / enemy / music / asset sourcing.

## Decision

### Player ship

- **Original design, not Galaga-triangle silhouette.** Design direction: atmospheric fighter — sleek, purpose-built, recognizable from a distance at small screen size. Small enough to navigate formation-attacks but substantial enough to feel consequential when captured/rescued.
- Specific silhouette TBD. Constraints: NOT narrow-triangular prow + swept-back wings + twin side-engines (Galaga's shape). Alternative directions: wedge-shaped; swept-forward with ventral thrusters; segmented modular body; ultra-minimal geometric. User / artist picks when M1 visuals land.
- Palette: bold primary accent (NOT red-and-white — Galaga's palette) on a grounded base tone. Could be cyan-on-graphite, gold-on-navy, or similar.
- Subtle tilt-on-movement for 2.5D character-card feel when sliding left/right.

### Enemy creatures

**Three-tier hierarchy** matching Galaga's mechanical rhythm; all original designs:

- **Tier 1 — Basic swarmer**: small, numerous, attacks in formations of 8-10. Gameplay role: easy to shoot, teaches formation-break pattern to player. Specific design TBD — NOT Namco's bee silhouette.
- **Tier 2 — Formation-leader**: mid-size, fewer per wave (2-4), leads formations and initiates attack-breaks. Gameplay role: rewards aggressive early-shooting. NOT Namco's butterfly silhouette.
- **Tier 3 — Capture-beam boss**: large, slow-moving, only 1-2 per stage. Has the tractor-beam capture ability. Gameplay role: risk/reward — kill it for big points, or let it capture your ship and rescue later for dual-ship double-firepower. NOT Namco's boss-bee silhouette.

Aesthetic direction open — biomechanical / mechanical / pure-geometric / organic-alien. Hybrids possible (e.g., Tier 1 geometric, Tier 3 organic-biomechanical). User / art director picks. Constraint: must not confuse with Galaga's bee-butterfly-boss lineage at any silhouette distance.

### Bonus-stage enemies

- Distinct from the main-stage three-tier roster
- Fly through without shooting — player goal is to hit as many as possible for bonus points
- Design direction: visually distinct (maybe more decorative / celebratory than threat-coded) to signal *"this is the arcade-bonus-stage delight, not a life-threatening encounter."*

### Music

- **New original compositions** in chiptune-era-inspired synth register
- NOT Galaga's signature chiptune theme
- Suggested structure: main game theme (loops across main stages); bonus-stage theme (different — festive / upbeat); boss-approach theme (brief, tense); game-over theme (short, elegiac)
- Composer TBD. Possible register: arcade-chiptune-reverent OR modern-chiptune-revival OR synth-cinematic. Probably arcade-chiptune-reverent given the genre.

### Sound effects

- All original synthesis via shravan
- Core SFX: laser shot, enemy hit, explosion, capture beam activation, rescue, bonus-stage-enter/exit, stage-complete, game-over
- Register: era-appropriate arcade — punchy, short, instantly recognizable

### Narrative framing (lightweight)

- Player = *last fighter of a sovereign fleet defending a planetary sanctuary*
- Enemies = mechanized invader swarms emerging from deep space
- No cutscenes; story framing lives in title-screen text and maybe end-of-game flavor
- Stakes: every waive defended protects the sanctuary; losing = planetary vulnerability
- Avoids any accidental echo of specific arcade-era cabinet-lore (if Galaga or contemporary cabinets had any narrative flavor, cyrius-stellar-swarm doesn't inherit it)

### High-score persistence

- sigil-integrity-hashed, sankoch-compressed save file
- Top-10 scores with player initials
- Score entry UI on game-over if qualifying
- Tamper-detection: corrupt-hash refuses-to-load, doesn't crash

## Consequences

- **Positive**
  - Every asset production decision is a real creative choice, not a tracing / porting task.
  - Ship and enemy silhouettes become the project's visual identity; no confusion with Galaga possible.
  - Open-scope design direction lets commissioned artists (if applicable) interpret fresh.
- **Negative**
  - Creative decisions have to land before serious art production begins; upfront direction work.
  - Feel-fidelity to arcade-Galaga-rhythm requires playtest discipline.
- **Neutral**
  - `docs/design/` populated with design direction sheets as M5 art pass lands.

## Alternatives considered

- **Ship-design-echoing-Galaga-silhouette to preserve visual genre-memory.** Rejected. Distinctiveness bar demands original ship.
- **ML-generated-art trained on Galaga sprites.** Rejected — contradicts sovereignty stance + IP boundary.
- **Licensed Namco assets via formal partnership.** Budget-prohibitive, contradicts GPL-3.0-only distribution model.
- **Heavier narrative register.** Rejected — arcade-reflex-first register preserves Galaga-spirit. Story goes where SPB goes; stellar-swarm is for reflex-play.
