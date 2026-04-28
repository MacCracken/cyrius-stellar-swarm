# cyrius-stellar-swarm

> 2.5D fixed-shooter in Cyrius. Homage to *Galaga* (Namco, 1981).
> A **LIGHT\*OCEAN\*STUDIOS** production.

---

## What this is

A 2.5D fixed-shooter in the tradition of *Galaga* (Namco, 1981), reimplemented from observation in Cyrius. Classic arcade-reflex gameplay: pilot a single ship defending against descending enemy formations, with the iconic tractor-beam-capture-and-rescue mechanic and bonus challenging stages.

Adds **Namco / the Masaya-Nakamura-era arcade lineage** to the Cyrius game-library foundational-creator tribute sequence alongside Bushnell (Atari), Miyamoto (Nintendo), Carmack (id), Turmell (Midway), Blow (indie), Yu Suzuki (Sega racing), Okamoto (Capcom fighting).

## Creative direction

- **2.5D visual treatment** consistent with Cyrius game-library house style: parallax starfield background (multiple depth layers), depth-tinted enemy formations so the attack-grid breathes even before waves launch, tractor-beam visual showcase (beam projects from boss-enemy with depth perspective), ship tilt on movement, explosion particles drifting across Z-planes.
- **Original ship design** — NOT Galaga's triangle-with-engines silhouette. Design direction: sleek, purpose-built atmospheric fighter, distinct from both Galaga and modern sci-fi fighter archetypes. Specific design TBD.
- **Original enemy creatures** — NOT Namco's bees / butterflies / boss-bees. Three-tier enemy hierarchy matching Galaga's gameplay rhythm (small/basic → mid-tier → boss-tier with capture-beam ability). Aesthetic direction TBD — could go biomechanical / mechanical / pure-geometric / organic-alien.
- **Original music** — new chiptune-era-inspired synth compositions. NOT Galaga's chiptune theme or any Namco signature arcade music.
- **Narrative framing** — lightweight, arcade-register. Player is the last fighter of a sovereign fleet defending a planetary sanctuary against mechanized invader formations. Enough stakes to make high scores feel meaningful without weighing down pure reflex-play.

## What this isn't

- **Not a direct Galaga port.** Original source never touched. Structural fidelity to documented public mechanics, not byte-equivalence.
- **Not using Namco assets.** Ship / enemies / music / sound FX all original. Namco's IP protection is less aggressive than Nintendo's but still real; distinctiveness bar is *moderate* (above cyrius-bb's Atari-relaxed, below cyrius-super-plumber-bros' Nintendo-strict).
- **Not a modern shooter.** No bullet-hell, no twin-stick, no reverse-shoot-em-up. Classic fixed-shooter: player moves left/right only, ship stays at bottom, shoots up, enemies approach from above.
- **Not narrative-heavy.** Reflex-gameplay-first register. Lightweight story framing only.

## Signature mechanics to preserve (genre-convention, not copyrighted)

- **Formation attack**: enemies fly in patterns, form into a grid at the top, then break formation to attack in waves
- **Tractor-beam capture**: boss-tier enemy can capture the player's ship with a tractor beam; player can rescue their ship later by shooting the capturing boss, resulting in dual-ship double-firepower
- **Bonus challenging stages**: intermittent stages where enemies fly through without shooting; player shoots as many as possible for bonus points
- **Progressive difficulty**: enemy speed + aggression + formation complexity scales across stages

All four are genre-convention; stellar-swarm preserves the mechanical shape while building original visuals / audio / narrative on top.

## Dependencies

All first-party, all Cyrius-native:

| Subsystem | Purpose |
|-----------|---------|
| [mabda](https://github.com/MacCracken/mabda) | GPU rendering (2.5D parallax starfield, depth-tinted sprites) |
| [kiran](https://github.com/MacCracken/kiran) | Game engine (input, scene, input-buffer for rapid-fire) |
| [impetus](https://github.com/MacCracken/impetus) | Physics (bullet-collision, formation-movement, tractor-beam mechanic) |
| [shravan](https://github.com/MacCracken/shravan) | Audio (original chiptune-inspired synth) |
| [hisab](https://github.com/MacCracken/hisab) | Vector / transform math |
| [sankoch](https://github.com/MacCracken/sankoch) | High-score file compression |
| [sigil](https://github.com/MacCracken/sigil) | High-score integrity hash |

No C. No FFI.

## Build

```sh
cyrius deps
cyrius build src/main.cyr build/cyrius-stellar-swarm
cyrius test src/test.cyr
```

## Status

**0.1.0 — scaffold.** ADR 0001 (homage-from-observation, Namco-moderate-distinctiveness) + ADR 0002 (original ship + creatures + music + assets). "When time permits" posture; tight scope makes it a **candidate for the July supplementary-drop window** per summer-arc scheduling, but no committed date.

## License

GPL-3.0-only.

---

*Part of [AGNOS](https://github.com/MacCracken/agnosticos). See also: [cyrius-doom](https://github.com/MacCracken/cyrius-doom), [cyrius-braid](https://github.com/MacCracken/cyrius-braid), [cyrius-bb](https://github.com/MacCracken/cyrius-bb), [cyrius-super-plumber-bros](https://github.com/MacCracken/cyrius-super-plumber-bros), [cyrius-nba-jam](https://github.com/MacCracken/cyrius-nba-jam), [encom-hits](https://github.com/MacCracken/encom-hits).*
