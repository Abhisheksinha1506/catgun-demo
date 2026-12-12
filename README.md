# Catgun

![Concept art: A one-cat army with a pellet gun holds the pantry against mice, roaches and a giant rat boss.](docs/concept-art.svg)

## Overview

Catgun is an animal-themed shooter fan tribute. The source archive
contains only a CloneCD cue sheet (`CATGUN_DEMO.cue`), an `.nfo`, and
audit documentation — the 230 MB disc image itself was never included.
The audits suggest only that "Catgun" is an animal-themed shooter, so
this build is an original side-view run-and-gun starring a cat with a
pellet gun versus an army of vermin.

## Features

- Side-view run-and-gun with run, jump, and a rapid pellet gun.
- Three themed levels — Kitchen, Pantry, Cellar — each with two waves.
- Four enemy types: mice (chasers), roaches (flying sine-hover), rats
  (slow tanks), and a boss that lunges and spits projectiles.
- Temporary pickups: Fish heals, Yarn grants speed, Catnip grants
  damage — all with expiry timers.
- Scrolling camera, parallax shelves, particle bursts, screen shake on
  hits, score attack, and wave-clear bonuses.
- Full session loop: title screen, three-level campaign, victory and
  game-over screens, and instant restart — all verified headlessly.

## How to play / controls

Open `game/index.html` in a browser.

- **Arrow keys / WASD** — move left and right.
- **Up / W** — jump.
- **J / Z / Space / X** — shoot pellets in the facing direction.
- **Enter** — start, or return to the title after game over / victory.

Clear each wave to advance; clearing a level's second wave moves to the
next level. The Cellar ends with a boss fight. Losing all health ends
the run; your score persists for the session.

## Getting started / run

No build step, no npm install, no bundler, and no network access.
Open `game/index.html` directly in any modern browser, or serve the
folder statically if you prefer a local HTTP origin. Checks:

```
node --check game/js/*.js game/tests/*.js
node game/tests/smoke.js
```

The smoke suite runs 15 headless checks covering data sanity, movement
and jumping, projectile spawning and damage, enemy contact damage,
pickup effects, wave and level progression, the complete three-level
victory path, the game-over path, and a long randomized simulation for
stability. It exits non-zero on any failure, so regressions cannot slip
through silently.

## Game content

- **Kitchen** — mice, then mice plus roaches; teaches spacing.
- **Pantry** — roach swarms and the first rats.
- **Cellar** — rats and mice, then the boss with a roach escort.

Enemies spawn just off-screen and converge on the player. Ground enemies
walk straight at you, roaches weave through the air on sine paths, and
rats soak up punishment with triple the mouse's health. The boss adds
periodic lunges and arcing spit projectiles, so positioning and jump
timing matter in the finale. Waves spawn enemies in a shuffled queue so
encounters vary run to run, and every clear pays a bonus scaled by wave
number — greedy players who grab pickups between waves will outscore
pure run-and-gun players on the same stage.

## Project structure

- `game/js/data.js` — player stats, enemy table, level/wave compositions,
  pickup definitions, world dimensions.
- `game/js/sim.js` — pure simulation core (`create`, `start`, `step`)
  with no DOM access; fully headless-testable.
- `game/js/render.js` — canvas renderer with parallax background,
  sprites drawn procedurally, HUD, and title/end screens.
- `game/js/game.js` — keyboard input and requestAnimationFrame shell.
- `game/tests/smoke.js` — 15 headless checks.
- `wiki/` — evidence audit and design notes.
- `docs/` — build plan, playtest notes, known issues.

## Roadmap / known issues

Possible extensions: weapon pickups (spread, rapid fire), more enemy
archetypes, boss phases, WebAudio sound, and persistent high scores.
Known limitations: procedural art only, single hero, no weapon variety
beyond the damage buff, and no audio — the original CD audio tracks are
not in the archive. See `docs/KNOWN_ISSUES.md`.

## Background / history

"Catgun" appears in old-game archives as a CloneCD demo disc. The cue
sheet lists one data track and nine CD-audio tracks, but only the cue
text file survives in this package — the image, subtitles, and audio
are all absent. This tribute preserves the title's animal-shooter
premise as an original game.

## Credits

All code, art, and design are original work for this tribute. No assets
were extracted from the source archive.

## Disclaimer / no affiliation

Unofficial fan project for archival and educational purposes. Not
affiliated with or endorsed by the original developers or any rights
holder. All trademarks belong to their respective owners.

## License

MIT License — see `LICENSE`.
