# Golden Hour Mail Run

An original offline browser flight game. At golden hour you pilot a small mail
plane over a bay of islands, a lighthouse and a harbour town, thread 8 named
golden rings (Harbour Gate, Lighthouse Loop, Pine Island, Balloon Bend,
Sunset Arch, Coral Cay, Twin Peaks, Golden Final), then land on lit
Runway 36 before the fuel runs out.

## How to play

Open `game/index.html` in a desktop browser. It is a single self-contained
file: no network requests, no external assets, fonts or libraries. All art is
procedural Canvas drawing and all sound is synthesised WebAudio.

- A / D or Left / Right — bank and turn
- W / Up — climb; S / Down — descend
- Shift / Ctrl (or + / -) — throttle up / down
- Space — boost (burns fuel faster)
- Mouse press and drag — steer and pitch (touch works too)
- Enter / click — start or play again
- P — pause; M — mute; R — restart

Scoring: a ring is +100, dead centre +250; a smooth landing +600, a firm one
+300; leftover fuel +4 per percent. Below about 64 knots the plane stalls
(the STALL lamp lights); hitting the sea or a hill ends the run; with the
fuel gone you glide. Missing a ring does not end the game — turn back and
re-approach; the HUD arrow and compass marker guide you. Landing is graded on
sink rate, alignment with heading 000 and centreline offset, and the results
screen shows score, time and a grade (S/A/B/C).

The HUD shows altitude, speed, heading (compass strip and gauges), fuel,
score, ring progress x/8, the next target's name and distance, and an
off-course arrow. The instrument panel carries a lit altimeter, airspeed
gauge, attitude indicator, heading gauge, fuel gauge, throttle bar and
stall/low-fuel warning lamps.

## Layout

- `game/index.html` — the whole game (inline CSS/JS, about 49 KB)
- `screenshots/` — 4 real 1280x720 renders of the game running
- `main.ts` — Node 22 entry point: copies `game/` and `screenshots/` to the
  output directory and writes `dossier.json` using `vendor/makefun-game.ts`
- `vendor/makefun-game.ts` — make.fun's game library, copied unchanged

Run the entry point locally with:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

## License

MIT. See `LICENSE`.

[![make.fun · best-flight-game-20261220-1200](https://make.fun/badge/best-flight-game-20261220-1200.svg)](https://make.fun/bounty/best-flight-game-20261220-1200?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261220-1200)
[![rank](https://make.fun/badge/best-flight-game-20261220-1200/BEIBEIGO111/golden-hour-mail-run/rank.svg)](https://make.fun/bounty/best-flight-game-20261220-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261220-1200)
[![reward](https://make.fun/badge/best-flight-game-20261220-1200/BEIBEIGO111/golden-hour-mail-run/reward.svg)](https://make.fun/bounty/best-flight-game-20261220-1200?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261220-1200)
