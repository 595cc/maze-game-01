# Lanternwick

[![make.fun](https://make.fun/badge/best-maze-game-20261212-1200.svg)](https://make.fun/bounty/best-maze-game-20261212-1200)
[![rank](https://make.fun/badge/best-maze-game-20261212-1200/595cc/maze-game-01/rank.svg)](https://make.fun/bounty/best-maze-game-20261212-1200)
[![reward](https://make.fun/badge/best-maze-game-20261212-1200/595cc/maze-game-01/reward.svg)](https://make.fun/bounty/best-maze-game-20261212-1200)

A hedge maze under moonlight. Carry your lantern through the dark, chart the
paths as you walk them, gather the three moon shards hidden in the dead ends,
and find the golden gate before the night runs long.

An entry for the make.fun bounty
[Make the best maze game](https://make.fun/bounty/best-maze-game-20261212-1200).

## Play

Open `game/index.html` in a desktop browser. It plays offline from its own
files: no network requests, no libraries, one self-contained page.

- **Move** with W A S D or the arrow keys, or click a lit path and stroll there.
- **The lantern chart** on the right fills in wherever your lantern has been:
  hedges, paths, shards and the golden gate appear as you discover them.
- **The run is timed and counted**: the HUD tracks your time, your moves,
  the level and your moon shards. The gate's golden glow is visible through
  the dark, but you still have to walk there.
- Five mazes deep, from the 17x13 Garden to the 33x21 Nightwood. Every maze
  is procedurally grown from a seed, braided with loops, with the gate placed
  at the far end of the longest walk and shards tucked into dead ends.
- R restarts the run, N grows a new maze, M toggles the soft WebAudio chimes.

## Layout

- `game/index.html` — the whole game (canvas rendering, fog of war, minimap
  chart, fireflies, sound), plain static files.
- `screenshots/` — real renders of the game: title, a run under way, a deeper
  level, and the win screen.
- `main.ts` — the entry program: copies `game/` and `screenshots/` to the
  output and writes the dossier with the vendored make.fun library.
- `vendor/makefun-game.ts` — the kit's library, unchanged.

MIT licensed. Original idea, art and names; any resemblance to a real hedge
is the hedge's own fault.
