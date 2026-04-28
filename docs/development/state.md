# cyrius-stellar-swarm — Current State

> Refreshed every release. CLAUDE.md is durable; this is volatile.

## Version

**0.1.0** — scaffolded 2026-04-24. ADR 0001 (homage-from-observation, Namco-moderate-distinctiveness) + ADR 0002 (original ship, creatures, music) landed first. No gameplay code yet.

## Toolchain

- **Cyrius pin**: `5.6.26`

## Creative direction (captured)

- Player: single atmospheric-fighter ship; original silhouette, NOT Galaga-triangle
- Enemies: three-tier hierarchy (basic swarmer / formation-leader / capture-beam boss); all original designs
- Music: new chiptune-inspired synth compositions (main / bonus / boss / game-over themes)
- Narrative: lightweight arcade-register — last fighter of a sovereign fleet defending a planetary sanctuary
- High scores: sigil-hashed + sankoch-compressed persistence

## Milestones

See [`roadmap.md`](roadmap.md). Sequence:
- M0 — scaffold (✅ 2026-04-24)
- M1 — core loop (ship + formation-attack + bullet collision + stage-complete loop)
- M2 — tractor-beam capture/rescue mechanic
- M3 — bonus challenging stages
- M4 — art + audio pass (original ship + creatures + music)
- M5 — polish + high-score persistence
- v1.0 — arcade-reflex-gameplay complete

## Source

Scaffold only.

Planned modules:
- `src/main.cyr` — entry, game loop
- `src/ship.cyr` — player ship physics + controls + render
- `src/formation.cyr` — enemy formation state machine (fly-in / form / break / attack / retry)
- `src/enemy.cyr` — three-tier enemy behavior
- `src/tractor_beam.cyr` — capture / rescue mechanic
- `src/bonus_stage.cyr` — challenging-stages logic
- `src/hud.cyr` — score, lives, stage indicator
- `src/audio.cyr` — original music + SFX via shravan
- `src/save.cyr` — high-score persistence (sankoch + sigil)

## Tests

- `tests/cyrius-stellar-swarm.tcyr` — unit tests (not yet written)
- Playtest gate — reflex feel is playtest-gated

## Dependencies

Folded into Cyrius stdlib. No external git deps.

## Next

1. "When time permits" posture matching other retro-port-lineage titles. Candidate for **July supplementary-drop window** per summer-arc scheduling — tight scope makes it shippable faster than SPB, Braid, SFII-analog, or FF1-RPG.
2. If priority shifts and M1 becomes active: start with `src/main.cyr` game loop + basic ship controls against kiran + mabda.
3. No knife article / receipts piece pre-committed. Project stands on its own.
