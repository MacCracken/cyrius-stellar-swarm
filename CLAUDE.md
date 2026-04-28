# cyrius-stellar-swarm — Claude Code Instructions

> **Core rule**: this file is **preferences, process, and procedures** — durable rules that change rarely. Volatile state (current version, milestone status, stage count, asset inventory, high-score format) lives in [`docs/development/state.md`](docs/development/state.md). Do not inline state here.

## Project Identity

**cyrius-stellar-swarm** — 2.5D fixed-shooter in Cyrius. Homage to *Galaga* (Namco, 1981).

- **Type**: Binary (game)
- **License**: GPL-3.0-only
- **Language**: Cyrius
- **Version**: `VERSION` at project root is the source of truth
- **Genesis repo**: [agnosticos](https://github.com/MacCracken/agnosticos)

## Goal

Ship a 2.5D fixed-shooter that proves Cyrius carries the arcade-reflex-reflex-gameplay genre. Formation attack + tractor-beam capture + bonus challenging stages, all wrapped in original visuals / audio / lightweight narrative. Tight scope; reflex-gameplay-first register; no narrative bloat.

## Current State

> Volatile state lives in [`docs/development/state.md`](docs/development/state.md).

## Scaffolding

Scaffolded 2026-04-24 via `cyrius init cyrius-stellar-swarm`.

## Quick Start

```bash
cyrius deps
cyrius build src/main.cyr build/cyrius-stellar-swarm
cyrius test src/test.cyr
CYRIUS_DCE=1 cyrius build src/main.cyr build/cyrius-stellar-swarm
```

## Key Constraints

- **Reimplementation from observation, not port.** Namco's source / ROMs never touched. See ADR 0001.
- **Original ship + enemy designs + music + SFX.** Namco IP protection is moderate (less aggressive than Nintendo); distinctiveness bar still real. See ADR 0002.
- **Reflex-gameplay-first, narrative-light.** Arcade register; don't weight the game down with story.
- **No FFI.** Same rule as rest of AGNOS.

## Development Process

### Work Loop

1. Pick next item from `docs/development/roadmap.md`
2. Implement against mabda / kiran / impetus / shravan
3. `cyrius build` → `cyrius test` → run binary
4. Playtest — reflex feel is playtest-gated (arcade controls need to feel sharp to humans, not just pass unit tests)
5. Update CHANGELOG + `state.md` on milestone boundary

### Closeout Pass

1. Full test suite green
2. Manual playthrough — bonus stages + tractor-beam rescue mechanic + high-score persistence all working
3. `cyrius lint` clean
4. `CYRIUS_DCE=1 cyrius build` — release size in CHANGELOG + `state.md`
5. Version triple in sync

## Key Principles

- **Tight controls beat everything.** Fixed-shooter lives or dies on how the ship responds.
- **Formations should feel alive.** Enemies in grid-formation aren't just static targets — they breathe, drift slightly in place, eye the player.
- **Tractor-beam capture is the emotional beat.** Losing a ship to capture and rescuing it later must feel visually + mechanically worth it.
- **Arcade high-scores matter.** Save them with sigil-integrity; players invest in their scores.

## Rules (Hard Constraints)

- **Read genesis repo CLAUDE.md first**
- **Do not commit or push** — user handles git
- **NEVER use `gh` CLI** — curl to GitHub API only
- No Namco asset references in code / comments / assets
- No bee / butterfly / boss-bee enemy silhouettes
- No Galaga-chiptune-theme echoes in shravan music
- No FFI, no ML-assisted art, no ROM-derived anything
- Do not inline volatile state in this file

## Docs

- [`docs/adr/`](docs/adr/) — ADR 0001 (homage-from-observation, Namco-moderate-distinctiveness), ADR 0002 (original ship + creatures + music)
- [`docs/architecture/`](docs/architecture/) — non-obvious invariants
- [`docs/design/`](docs/design/) — ship / creature / music direction
- [`docs/development/roadmap.md`](docs/development/roadmap.md), [`state.md`](docs/development/state.md)

## CHANGELOG Format

Keep a Changelog. Reflex-feel tweaks get a **Feel** subsection.
