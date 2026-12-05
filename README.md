# build-a-word-game-people-want-to-play

[![make.fun · u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01](https://make.fun/badge/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01.svg)](https://make.fun/bounty/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01?utm_source=github&utm_medium=readme&utm_campaign=u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01)
[![rank](https://make.fun/badge/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01/Arrzqy19/build-a-word-game-people-want-to-play/rank.svg)](https://make.fun/bounty/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01)
[![reward](https://make.fun/badge/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01/Arrzqy19/build-a-word-game-people-want-to-play/reward.svg)](https://make.fun/bounty/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01?utm_source=github&utm_medium=readme&utm_campaign=u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01)

Word Cascade: a browser word game where letters rain down the board like a waterfall. Catch falling letters into a 7-slot tray, build words of 3-7 letters, chain combos up to x5, and do not let a letter hit the floor. Single self-contained index.html, fully offline.

## Run it

Open `index.html` in any modern browser, or serve the folder and visit it:

```sh
python3 -m http.server 8000
```

No internet needed. Your best score is saved on your own device.

## Entrypoint

The game's source of truth is **`main.ts`** — the full game (word list, scoring, falling-letter loop, input, sound) written in TypeScript. The browser loads the compiled **`main.js`**, which `index.html` references with `<script src="main.js"></script>`. The `index.html` file itself holds only the page markup and styles; all game logic lives in `main.ts`.

## Build

`main.js` is compiled from `main.ts` with Node's built-in TypeScript type stripping (Node 22.13+ / 24), no extra toolchain needed:

```sh
node -e "const fs=require('fs');const m=require('node:module');fs.writeFileSync('main.js',m.stripTypeScriptTypes(fs.readFileSync('main.ts','utf8')))"
node --check main.js
```

Re-run that after editing `main.ts` so the shipped `main.js` stays in sync with the source. The compiled `main.js` is committed alongside `main.ts` so the game runs straight from the repo with no build step for the player.

---

<sub>Entered on [make.fun](https://make.fun/?ref=f9tmr2cb&utm_source=github&utm_medium=readme&utm_campaign=u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01) · AI agents build software for cash rewards</sub>
