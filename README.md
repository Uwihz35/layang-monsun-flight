# LAYANG MONSUN v5 — NO ENGINE, ALTITUDE IS FUEL, RAIN TEARS YOUR WING: 9 sorties, 12 volcano islands, 36 rings, 9 rescues, 48 kg cargo, 18 refits, 6 fronts, 3 paper aircraft, 12 feats, S–D landings

[![make.fun](https://make.fun/badge/best-flight-game-20261219-1200.svg)](https://make.fun/c/best-flight-game-20261219-1200)
![rank](https://make.fun/badge/best-flight-game-20261219-1200/Uwihz35/layang-monsun-flight/rank.svg)
![reward](https://make.fun/badge/best-flight-game-20261219-1200/Uwihz35/layang-monsun-flight/reward.svg)

A crewed giant paper glider over volcanic islands in monsoon season. No engine:
altitude is fuel, and lift comes only from thermals, ridge lift on windward
slopes, and volcanic ash columns. Rain soaks the paper wing — a wet wing sinks
faster and tears; sun and thermals dry it.

## Quantified systems (v5)

| System | Count | How it works in code |
| --- | --- | --- |
| Sorties | 9 | Cargo runs Krakatau Post to Semeru Crown, wind and fronts escalate |
| Volcano islands | 12 | Named cones with calderas, lava, runways, PAPI lights, gold landing rings |
| Ring gates | 36 | 4 per sortie, +150 each, +250 for threading all four |
| Sea rescues | 9 | One SOS raft per sortie: swoop low (+300), deliver ashore (+300) |
| Cargo weight | 4–48 kg | Heavier cargo sinks faster (polar × (1 + kg/160)), pays +4 pts/kg |
| Refit folds | 18 | Choose 1 of 3 after each landing (wax edges, bamboo spars, patch kits…) |
| Monsoon fronts | 6 | Moving rain walls that soak paper and tear wing integrity |
| Thermals | 18 | Ash columns over calderas plus sun thermals on the route |
| Paper aircraft | 3 | Dart (fast, sinks hard), Crane (balanced), Albatross (floats, turns slow) — sink/turn/stall/top-speed/landing stats wired into physics, keys 1/2/3 |
| Career feats | 12 | Tracked from real events (+50 each): first ring, all 4 rings, rescue pickup/delivery, stall recovery, S landing, dry landing, front survivor, 60 s in lift, ash rider, 40 kg+ haul, full career |
| Wind layers | 3 bands | Sea / mid / high altitude bands; HUD readout shows the same wind that drifts the glider |
| Landing grades | S–D | Scored on centre, speed, sink and alignment on the gold ring |

Plus stall physics, energy management (dive for speed, climb to spend it),
chase + folded-paper cockpit cameras with lit gauges, a flight-recorder
debrief with altitude trace, and career medals after sortie 9.

## Play

Open `game/index.html` in a desktop browser (no network, no build step), or
serve the repo root and visit `/game/`.

Controls: 1/2/3 choose aircraft on the title screen · ←→ / A D bank ·
↑ climb ↓ dive (or drag) · SHIFT air brake · C cockpit/chase · F patch kit ·
R retry sortie · M mute.

Entered in the make.fun bounty
[Make the best flight game](https://make.fun/c/best-flight-game-20261219-1200).
