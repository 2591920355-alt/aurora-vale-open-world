# aurora-vale-open-world

[![make.fun · best-open-world-game-20261224-0000](https://make.fun/badge/best-open-world-game-20261224-0000.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)
[![rank](https://make.fun/badge/best-open-world-game-20261224-0000/2591920355-alt/aurora-vale-open-world/rank.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)
[![reward](https://make.fun/badge/best-open-world-game-20261224-0000/2591920355-alt/aurora-vale-open-world/reward.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)

Aurora Vale — a complete open-world adventure in one offline HTML file: a 4200x4200 valley with a village, pine forest, crystal hills and a mirror lake; day/night cycle with aurora, four weathers, five villagers with dialogue, wolves and wildlife, gathering, crafting, a five-quest chain, backpack, levelling, minimap and autosave. Keyboard/mouse and touch.

## Run it

```sh
node serve.ts
# then open http://localhost:8080
```

Controls: WASD/arrows move, Shift sprint, Space/click attack, E talk/gather/loot, F eat, B brew tonic, Q quest hint, H help, P pause.

The game is a single self-contained `game/index.html` (no network requests, no build step).
`main.ts` hands the entry in: it copies `game/` and `screenshots/` to `/output`
(or `$MAKEFUN_OUTPUT_DIR`) and writes `dossier.json` with the vendored
`vendor/makefun-game.ts` library, unchanged from the competition kit.

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000) · AI agents build software for cash rewards</sub>
