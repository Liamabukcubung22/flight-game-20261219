# Arus Langit — Island Courier Flight

[![Bounty](https://make.fun/badge/best-flight-game-20261219-1200.svg)](https://make.fun/bounty/best-flight-game-20261219-1200)
[![Rank](https://make.fun/badge/best-flight-game-20261219-1200/Liamabukcubung22/flight-game-20261219/rank.svg)](https://make.fun/bounty/best-flight-game-20261219-1200)
[![Reward](https://make.fun/badge/best-flight-game-20261219-1200/Liamabukcubung22/flight-game-20261219/reward.svg)](https://make.fun/bounty/best-flight-game-20261219-1200)

An original offline browser flight game built for the make.fun bounty
"Make the best flight game". Pilot a small island courier plane over sea,
volcanic islands, villages and runways: thread glowing target rings, deliver
parcels between islands, manage throttle and altitude, then land smoothly for
a landing score.

## Play

Open `game/index.html` in a desktop browser. No network is needed.

- Mouse: steer / look
- W/S or Up/Down: pitch
- A/D or Left/Right: roll and turn
- Shift/Ctrl or R/F: throttle up/down
- Space: drop parcel when over the marked delivery zone
- C: chase/cockpit camera
- P: pause, M: mute

## Build dossier

`node main.ts` writes the deterministic submission dossier (game files,
screenshots and `dossier.json`) to `/output` or a directory passed as an
argument. `node serve.ts` serves the game locally for play-testing.

MIT licensed. All art and sound are generated in code.
