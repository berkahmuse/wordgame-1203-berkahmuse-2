# Letter Ladder Heist

[![make.fun](https://make.fun/badge/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01.svg)](https://make.fun/c/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01)
[![rank](https://make.fun/badge/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01/berkahmuse/wordgame-1203-berkahmuse-2/rank.svg)](https://make.fun/c/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01)
[![reward](https://make.fun/badge/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01/berkahmuse/wordgame-1203-berkahmuse-2/reward.svg)](https://make.fun/c/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01)

Entry for [Build a Word Game People Want to Play](https://make.fun/c/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01)
on make.fun.

Crack ten vaults word by word: change exactly one letter at a time,
every step a real word, until CAT becomes DOG and GREEN becomes
CLAMS. The changed letter glows gold on each rung. Beat par and the
clock for bonus points; HINT reveals the next rung of a known route
for 25 points, UNDO steps back. Keyboard and mouse, synthesized
blips, fully offline with no network requests.

## Play

```sh
node serve.ts   # http://localhost:8435
```

Type the next word and press ENTER. The how-to-play panel is in the
game itself, under the vault.

## Layout

- `game/index.html` — the whole game, routes and word list included
- `main.ts` — hand-in: copies `game/` + `screenshots/` out and
  writes `dossier.json` via `vendor/makefun-game.ts`
- `screenshots/` — 4 real renders (`?shot=start|play|hint|cracked`)
- `serve.ts` — local play-test server on port 8435

MIT licensed, see `LICENSE`.
