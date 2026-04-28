# cyrius-stellar-swarm — Roadmap

> Milestone plan through v1.0. State lives in [`state.md`](state.md); this file is sequencing.

## Guiding objective

Ship a 2.5D fixed-shooter that proves Cyrius carries the arcade-reflex-reflex genre. Tight scope. Reflex-gameplay-first. No narrative bloat.

## Milestones

### M0 — Scaffold (v0.1.0) — ✅ shipped 2026-04-24

- `cyrius init cyrius-stellar-swarm`
- ADR 0001 (homage-from-observation, Namco-moderate-distinctiveness)
- ADR 0002 (original ship + creatures + music + assets + narrative framing)

### M1 — Core loop (v0.2.0)

*Proves the genre works on Cyrius.*

- `src/ship.cyr` — player ship, left/right movement, shoot-up, bullet entity + render
- `src/formation.cyr` — enemy formation state machine (fly-in → form → break → attack → retry)
- `src/enemy.cyr` — three-tier enemy behavior (basic swarmer + formation-leader; boss tier deferred to M2)
- `src/main.cyr` — game loop, stage progression, score counter, lives counter
- Placeholder assets — solid-color sprites
- Render via mabda; collision via impetus

**Acceptance**: basic stage playable end-to-end. Ship moves + shoots; enemies fly in + form + break + attack; collisions resolve; score increments; stage-complete state fires; game-over state fires on lives=0.

### M2 — Tractor-beam capture / rescue (v0.3.0)

*The signature mechanic differentiating this from generic fixed-shooter.*

- Tier 3 capture-beam boss enemy introduced
- Tractor-beam capture: boss projects beam; if ship is caught, it's lost (counts as 1 life + "captured" state)
- Rescue: if player shoots the capturing boss, captured ship reunites alongside the active ship
- Dual-ship double-firepower render + collision
- Loss of either ship in dual mode returns to single-ship state

**Acceptance**: capture + rescue flow works end-to-end; dual-ship firepower is visible + meaningful; playtest confirms the risk/reward feels arcade-right.

### M3 — Bonus challenging stages (v0.4.0)

*Genre-essential delight.*

- Intermittent stages between main stages (e.g., every 3-4 stages)
- Enemies fly through patterns without shooting
- Bonus points for each hit; perfect-clear bonus
- Music + visual shift from main-stage register to bonus-stage register (festive/upbeat)

**Acceptance**: bonus stages appear on schedule; scoring is satisfying; register-shift feels distinct from main-stage intensity.

### M4 — Art + audio pass (v0.5.0)

- Placeholder sprites replaced with original work per ADR 0002
- Original ship design lands
- Original three-tier enemy creature designs land
- Original music (main + bonus + boss + game-over themes) lands
- Original SFX (laser / explosion / capture / rescue / stage-complete / game-over)

### M5 — Polish + high-score persistence (v0.6.0)

- sigil-integrity-hashed, sankoch-compressed save file
- Top-10 high scores with player initials
- Score entry UI on game-over if qualifying
- Menu screen (title, play, scores, quit)
- Accessibility pass

### v1.0 — Ship (date TBD)

- All M1–M5 complete
- CI matrix green
- Manual playthrough against arcade-reflex-feel targets
- **Possible summer-arc July-drop window candidate** if priority aligns; no committed date

## Post-v1.0 (not scheduled)

- Additional enemy tiers for higher stages
- Co-op mode (two ships, split-screen? shared-screen?)
- Speedrun mode (deterministic physics)

## Why this scope

Modest technical scope compared to cyrius-braid (time-rewind) or cyrius-super-plumber-bros (ragdoll + multi-boss). Reflex-gameplay register doesn't need narrative or structural complexity to land — the tractor-beam mechanic + bonus stages + high-score system provide enough delight. Tight scope makes stellar-swarm a strong **July drop candidate** for the summer-arc supplementary-release window.

See [ADR 0001](../adr/0001-homage-from-observation.md), [ADR 0002](../adr/0002-original-ship-creatures-music.md).
