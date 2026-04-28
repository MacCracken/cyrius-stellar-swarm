# 0001 — Homage from observation, Namco-moderate-distinctiveness

**Status**: Accepted
**Date**: 2026-04-24

## Context

*Galaga* (Namco, 1981; designer credit traditionally split across Namco's internal team during the Masaya-Nakamura era) is the canonical arcade fixed-shooter. Its ROM, assets, and specific sprites/music/sounds are Namco's IP.

Namco's IP-enforcement posture is **moderate** — noticeably less aggressive than Nintendo (SPB-strict), Capcom (SFII-strict), or Ferrari (why cyrius-sunset-drive can't have a Testarossa). Namco is not known for widespread litigation against fan projects or retro homages — but the IP is still theirs, and Namco's parent Bandai Namco does protect the specific Galaga / Pac-Man / Xevious silhouettes and music cues.

Cyrius-Stellar-Swarm's distinctiveness bar sits between cyrius-bb's Atari-relaxed (Atari SA effectively tolerates respectful homages) and cyrius-super-plumber-bros' Nintendo-strict (every detail audit-reviewable).

## Decision

**cyrius-stellar-swarm is a reimplementation from observation.** Mechanics trace to documented public sources (gameplay footage, industry retrospectives, academic arcade-history writing). The Galaga ROM is never disassembled, emulated-and-instrumented, or fed to any tool including ML-based analysis.

Distinctiveness requirements:

- **Ship design**: NOT Galaga's triangle-with-engines silhouette. Original sleek-atmospheric-fighter design. Specifically avoid the narrow-triangular prow + side-engines-with-tapered-wings shape that's Galaga's signature.
- **Enemy creatures**: NOT Namco's bees / butterflies / bosses. Original three-tier creature hierarchy (small basic swarmer / mid-tier formation-leader / large-capture-beam-boss). Aesthetic direction open — biomechanical, mechanical, pure-geometric, or organic-alien — but must not echo Namco's specific silhouettes.
- **Music**: NOT Galaga's chiptune theme or any Namco-signature arcade melody. New original compositions in chiptune-era-inspired synth register.
- **Sound effects**: original synthesis via shravan — laser / explosion / capture-beam / bonus-stage SFX all new.
- **Narrative framing**: lightweight arcade-register story independent of Galaga's non-existent narrative. Player is the last fighter of a sovereign fleet defending a planetary sanctuary; specific story framing TBD but must not accidentally echo any Galaga-era cabinet lore.

Mechanics preserved (genre-convention, not copyrightable):
- Formation-attack pattern where enemies form a grid at top then break to attack in waves
- Tractor-beam capture + rescue-and-double-ship mechanic
- Bonus challenging stages
- Progressive difficulty curve

## Consequences

- **Positive**
  - Respects Namco's commercial IP.
  - Preserves AGNOS's sovereignty stance — same rule refuses C dependencies AND refuses reverse-engineering-the-incumbent-binary shortcuts.
  - Produces a legitimately independent implementation. Ship and enemy design get real creative work rather than copy-tracing Galaga's sprites.
  - Distinctiveness at both aesthetic AND IP-respect levels. Namco lawyers seeing stellar-swarm see a different game.
- **Negative**
  - Feel-fidelity (the specific Galaga-rhythm of formation-fly-in-then-break) requires playtesting against documented gameplay footage references.
  - Every creative decision earns scrutiny against *"could this be confused with Namco IP?"*
- **Neutral**
  - Creature and ship design become real creative commissions (if budget allows). Otherwise in-house / public-domain-reference / CC-BY-licensed art.

## Alternatives considered

- **ROM reverse-engineering**. Easy. Rejected on ethical + cultural grounds.
- **Do a different fixed-shooter (Centipede / Defender / Space Invaders) to avoid Namco entirely**. Considered — Atari's Centipede or Williams's Defender would be Atari-relaxed-distinctiveness like cyrius-bb. Rejected because Galaga specifically adds Namco-lineage to the tribute sequence (Bushnell-Atari-already-tributed-via-bb; Namco deserves its own slot) and the tractor-beam-capture mechanic is uniquely Galaga, worth preserving as the genre's signature delight.
- **Strict Nintendo-grade distinctiveness review on Namco material**. Rejected as over-strict — Namco's enforcement reality doesn't warrant it. Moderate bar is appropriate.
