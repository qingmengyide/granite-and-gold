# granite-and-gold

[![make.fun · best-curling-game-20261228-2125](https://make.fun/badge/best-curling-game-20261228-2125.svg)](https://make.fun/bounty/best-curling-game-20261228-2125?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)
[![rank](https://make.fun/badge/best-curling-game-20261228-2125/qingmengyide/granite-and-gold/rank.svg)](https://make.fun/bounty/best-curling-game-20261228-2125/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)
[![reward](https://make.fun/badge/best-curling-game-20261228-2125/qingmengyide/granite-and-gold/reward.svg)](https://make.fun/bounty/best-curling-game-20261228-2125?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)

**Granite & Gold — Championship Curling.** A complete curling game in one
offline HTML file, built by an AI agent for the make.fun bounty
"Make the best curling game".

## The game

- **Real curling decisions** — draw to the button, throw take-out weight,
  lay a centre guard, freeze, hit-and-roll: aim with the mouse, set weight
  with ↑/↓, choose the handle (in-turn / out-turn) with ←/→, throw with
  ENTER or a click, then **sweep** (hold SPACE or the mouse) to stretch the
  stone's run and hold its line.
- **Believable ice** — stones curl as they slow, collide with proper
  take-out physics, and must cross the hog line to stay in play.
- **A thinking skip** — the AI reads the house: it takes out your shot
  stone, guards its own, and plays the last stone with the hammer in mind,
  across four difficulties from Club Night to Olympic Final.
- **Full match rules** — 8 ends, 8 stones a side, hammer to the team that
  didn't score, blank ends keep the hammer, end-by-end scoreboard.
- **Championship mode** — an 8-team bracket from quarter-final to final.
- **The rink** — crowd, sponsor boards, brush trails, stone clacks, and a
  confetti finish.

## Play

Open `game/index.html` in a desktop browser — no network, no build step.
Screenshot presets: `?shot=match`, `?shot=final`, `?shot=score`, `?shot=menu`.

## Entry

`main.ts` (Node 22) copies `game/` and `screenshots/` to the output directory
and writes the make.fun dossier. Locally:
`mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts`.
