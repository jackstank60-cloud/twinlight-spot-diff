# Twinlight — Spot the Difference

[![make.fun · best-spot-the-difference-game-20261216-0400](https://make.fun/badge/best-spot-the-difference-game-20261216-0400.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261216-0400)
[![rank](https://make.fun/badge/best-spot-the-difference-game-20261216-0400/jackstank60-cloud/twinlight-spot-diff/rank.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261216-0400)
[![reward](https://make.fun/badge/best-spot-the-difference-game-20261216-0400/jackstank60-cloud/twinlight-spot-diff/reward.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261216-0400)


An original, offline, single-file spot-the-difference game. Twelve
procedurally painted scenes are each shown twice — the twin quietly hides a
handful of changes. Find them all before the clock runs out.

## How to play

Open `index.html` in any browser. No build step, no network, no assets.

- **Goal:** click every difference on either painting (Original or Twin).
- **Levels:** 12 themed scenes (Dawn Harbour → Moonlit Orchard), each with
  its own palette and foreground dressing — waves, skyline windows, snow,
  rain, bunting, dunes, fireflies… Scenes get denser (16 → 27 motifs) and
  differences grow level by level.
- **Motifs:** 20 hand-drawn vector shapes — houses, boats, trees, lamps,
  kites, balloons, cats, birds, clouds, lanterns, bicycles, umbrellas,
  books, cups, clocks, flowers and more, each wearing a number badge and
  sometimes a stripe / dot / check pattern.
- **Difference types (9):** a motif vanishes, a new one appears, or one
  changes colour, pattern, size, position, orientation (flip or rotate) or
  badge number — generated fresh each run from a random seed.
- **Difficulty:** Easy (fewer changes, 45% more time, 5 hints), Normal
  (3 → 8 changes, 3 hints), Hard (4 → 10 changes, less time, 2 hints,
  1.35× score).
- **Scoring:** 100 pts per find, plus combo bonus for consecutive finds,
  plus remaining seconds; clearing a scene pays a time bonus. The end
  screen awards a Curator's Grade (S / A / B / C…).
- **Mistakes:** clicking a non-difference costs 5 seconds and breaks combo.
- **Hints:** −60 pts each, pulses a dashed ring around one remaining
  difference.
- **Feedback:** found differences pop in with an expanding ring and a
  particle burst, scenes cross-fade between levels, the last five seconds
  tick, and all sound is synthesized with WebAudio (no audio files).
- **Best score** is kept in `localStorage`.

## Tech

One HTML file: Canvas 2D procedural painting (seeded RNG, layered
background / decor / foreground), vanilla JS, no external resources. Works
offline and on touch screens (boards stack vertically on narrow viewports).
