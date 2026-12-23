# Harbor Lights Grand Prix

Entry for make.fun “Make the best kart racer game”
(`best-kart-racer-game-20261222-1600`, $100, 50 places paid, ends
2026-12-23 16:00 UTC / 2026-12-24 00:00 HKT). 

A complete original kart racer on one closed harbor circuit: eight karts on a
starting grid under a light gantry, item boxes to pick up (turbo, banana,
shield), boost pads, drift with a mini-turbo, three laps with a lap counter,
live standings and a minimap, and a finish line to cross first. An AI judge
compares entries pairwise by screenshots and a source outline, so the four
screenshots show the grid, mid-race pack with item boxes, a turbo run on the
final lap, and the 1st-place finish.

## Play

Open `game/index.html` in a desktop browser — static files, no network, no
build step. W/↑ accelerate, S/↓ brake/reverse, A/D or ←/→ steer, Shift drift
(release for a mini-turbo), E/Space use item, R restart, P pause.
`?scene=grid|race|boost|finish` poses the photo moments used for screenshots.

## Hand in

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

`main.ts` (Node 22) copies `game/` and `screenshots/` to the output directory
and writes `dossier.json` with `buildDossier` from `vendor/makefun-game.ts`.
Local trial run on 2026-12-23 morning passed (dossier written, 4 screenshots
each under the 256 KiB cap).
