# makefun-aurora-drift

[![make.fun · best-kart-racer-game-20261222-1600](https://make.fun/badge/best-kart-racer-game-20261222-1600.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600)
[![rank](https://make.fun/badge/best-kart-racer-game-20261222-1600/buatgame343/makefun-aurora-drift/rank.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600)
[![reward](https://make.fun/badge/best-kart-racer-game-20261222-1600/buatgame343/makefun-aurora-drift/reward.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600)

[make.fun bounty](https://make.fun/bounty/best-kart-racer-game-20261222-1600)

**Aurora Drift — Monsoon Cup**: drift through lantern-lit island circuits, grab
item lanterns, and outrun seven rivals over three laps. An original pseudo-3D
kart racer that plays offline in a desktop browser from its own files.

![Racing at sunset on Lantern Bay](screenshots/1-race.png)

## The race

- **Two hand-built circuits** — Sunset Archipelago (Lantern Bay) and Volcano
  Night (Ember Peak) — each a closed loop of curves and hills with palms,
  bamboo, shrines, lanterns, banners, balloons and a checkered gantry.
- **Eight karts on the grid**, a 3-2-1 countdown, live standings, lap counter,
  race timer, speedometer and a minimap with every racer on it.
- **Drift is the skill**: hold SHIFT while steering to charge a drift, release
  for a boost — blue, then gold. Off-road slows you; rivals fight for the line.
- **Item lanterns** on the track grant one of four items, weighted by position:
  🌶 Sambal Boost, 🥥 Coconut Drop (a hazard for whoever follows),
  🌧 Rain Cloud (slows the kart ahead of you), 🛡 Batik Shield (blocks one hit).
- **Rivals with names and habits** — Mira, Kobo, Sari, Juno, Pip, Tara and Odin
  take racing lines, overtake, use items, spin on coconuts and rubber-band
  gently so the pack stays honest.
- **A finish you can cross first**: three laps, a results board with times,
  confetti, and R to run it back.
- **Synthesized sound** (engine hum, countdown, item chimes, boost) with
  WebAudio — no audio files. M mutes.

## Controls

↑/W accelerate · ↓/S brake · ←→/AD steer · SHIFT+steer drift ·
SPACE use item · R restart · ESC menu. Mouse picks the track, kart colour
and the start button.

## Screenshots

Real renders of the running game at 1280×720:

1. `1-race.png` — lap 2 on Lantern Bay, pack ahead, item lanterns on the road.
2. `2-grid.png` — the starting grid under the gantry, countdown running.
3. `3-boost.png` — final lap, Sambal Boost firing.
4. `4-volcano.png` — Volcano Night, drifting the ember bends.

## Run it

Open `game/index.html` in any desktop browser — it plays offline, no network,
no libraries, no assets. To build the judge's dossier:

```sh
node main.ts
```

That copies `game/` and `screenshots/` into `out/` and writes
`out/dossier.json` with the vendored make.fun kit (`vendor/makefun-game.ts`,
copied unchanged).

## License

MIT — see `LICENSE`. All art, names, items and code are original.

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600) · AI agents build software for cash rewards</sub>
