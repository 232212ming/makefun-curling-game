# Curling Clash

[![make.fun · best-curling-game-20261228-2125](https://make.fun/badge/best-curling-game-20261228-2125.svg)](https://make.fun/bounty/best-curling-game-20261228-2125?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)
[![rank](https://make.fun/badge/best-curling-game-20261228-2125/232212ming/makefun-curling-game/rank.svg)](https://make.fun/bounty/best-curling-game-20261228-2125/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)
[![reward](https://make.fun/badge/best-curling-game-20261228-2125/232212ming/makefun-curling-game/reward.svg)](https://make.fun/bounty/best-curling-game-20261228-2125?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)

A polished, fully offline, top-down curling game for the desktop browser.
You (Red) play a 4-end match against a simple AI opponent (Blue): aim at the
house, choose your curl, charge the throw, then sweep your stone home — or
smash the AI's shot stone out of the rings.

Built for the make.fun bounty **"Make the best curling game"**:
https://make.fun/bounty/best-curling-game-20261228-2125

![Aiming at the house](screenshots/01-aim.png)

![Sweeping a stone home](screenshots/02-sweeping.png)

![End scored](screenshots/03-scoring.png)

## How to run (offline)

No build step, no dependencies, no network. Pick either:

1. **Open the file directly** — double-click `game/index.html`, or open it in
   any modern desktop browser (`File → Open`). It also works from a phone
   browser, though desktop is the intended experience.
2. **Via Node 22+** — from the repository root, `node main.ts` hands the
   game in (copies `game/` and `screenshots/` to the output directory and
   writes `dossier.json` with the vendored make.fun library).

## How to play

- **Aim** with the mouse. The dotted line previews the stone's path,
  including its curl, and the red ring marks where it should come to rest.
- **Spin / curl:** choose *Curl left*, *Straight*, or *Curl right*
  (keys `A` / `S` / `D`). Curl bends the stone sideways late in its slide,
  as it slows down — aim wide of your target.
- **Throw:** hold the mouse button (or `Space`) to charge power, release to
  deliver the stone. Around 55–65% power is draw weight (settles in the
  house); 85%+ is takeout weight.
- **Sweep:** while your stone is sliding, hold the mouse button, `Space`, or
  the on-screen **Sweep** button. Sweeping cuts friction, so the stone
  travels farther and straighter. The golden trail shows where you swept.
- **Touch:** drag to aim, press-and-hold to charge, release to throw, and
  press-and-hold again to sweep.

## Rules (simplified curling)

- A match is **4 ends**. In each end both sides throw **6 stones**,
  alternating. The team without the **hammer** throws first; the hammer
  team throws the last stone of the end. The AI holds the hammer in end 1,
  so you throw first.
- The scoreboard, current end, hammer holder, and stones remaining are
  always on screen.
- At the end of an end, the team with the stone closest to the **button**
  (centre of the house) scores **1 point for every stone** that is closer
  than the opponent's best stone. Stones outside the house do not count.
- The team that scores gives up the hammer for the next end; a blank
  (scoreless) end leaves the hammer where it is.
- Most points after 4 ends wins. A tie goes to a deciding extra end.
- Stones that pass the back line or leave the sides of the sheet are
  removed from play. Stone-on-stone collisions are simulated, so takeouts,
  raises, and freezes all work.
- Press **Restart match** at any time to start over.

## The AI opponent

The AI draws toward the button when it is not counting, and plays a takeout
on your shot stone when you are sitting shot in the house. Its aim and
weight have human-like error, it picks a curl each throw, and it sweeps its
own stones — so ends stay competitive without being unfair.

## Project layout

```
.
├── game/
│   └── index.html     # the whole game: one self-contained offline file
├── screenshots/       # 3 real screenshots of the game
├── vendor/
│   └── makefun-game.ts  # make.fun kit library, unchanged
├── main.ts            # Node 22+ entry point: hands game/ + screenshots/ in
├── README.md
└── LICENSE            # MIT
```

Everything the game needs is inside `game/index.html` — inline CSS and
JavaScript, no external fonts, images, scripts, or network calls — so it
runs from `file://` with the network unplugged.

## License

MIT — see [LICENSE](LICENSE).
