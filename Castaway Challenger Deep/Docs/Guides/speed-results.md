# How fast the built game runs
Measured by `Game/AgentScripts/bench.ps1` (`Scripts/Bench.cs`): the built game itself, always the same four places, views, hour (11:00), clear weather and warm-up, 2560 x 1440, no vertical sync, no frame limit. Run it before and after a graphics change, with nothing else running: `powershell -File Game/AgentScripts/bench.ps1 -Name step-2-after -Runs 2` (about 4 minutes a run).

## Now: 2026-12-31, 4:15 AM, after the faster rock shader. Compare graphics steps with this table
Two runs, same PC and method as below.

| Place | Preset | Before | Now, pictures a second | Slowest 5% | Card busy |
|---|---|---|---|---|---|
| volcano pier | High | 159 | **173** | 131 | 76% |
| volcano pier | Low | 176 | **186** | 141 | 69% |
| volcano pier | Ultra | 150 | **153** | 138 | 94% |
| large port | High | 189 | **202** | 150 | 74% |
| large port | Low | 201 | **213** | 160 | 69% |
| large port | Ultra | 172 | **179** | 148 | 88% |
| dense reef | High | 68 | **157** | 128 | 82% |
| dense reef | Low | 116 | **157** | 124 | 70% |
| dense reef | Ultra | 51 | **139** | 121 | 91% |
| deep vents | High | 69 | **156** | 128 | 70% |
| deep vents | Low | 126 | **158** | 130 | 60% |
| deep vents | Ultra | 49 | **157** | 127 | 88% |

**What was done.** `bench.ps1 -Costs` leaves out one thing at a time: `Ocean/Reef`, the rock and ground shader, took 56% of every picture under water, and nothing else more than 3% (`costs-2026-12-31-1.csv`). It worked its pattern out four times for every pixel, from three sides each, with stones and coral where there are none, and in the dark where nothing is seen. It now leaves out what counts for nothing. The same frozen moment drawn with both at eight places from 6 to 10,795 m differs by 0.02 of 255 on average, and no value by more than 6 (`Staged/finishing/reef-shader/ReefSame.cs`). Old shader: `Restore/2026-12-31-before-reef-shader`.

**What it means for the graphics steps.** At High every place now runs at 150 or more at 2560 x 1440, with the processor about as much the limit as the card. "No more than 10% slower" (`BUILD-QUEUE.md`, Part B) is now measured from here: 141 on the reef, 140 at the vents.

## Everywhere, 2026-12-31: every dive site and every pier, at High
`bench.ps1 -Sites` (dives and piers, about 13 minutes) or `-Piers` (`Scripts/BenchSites.cs`), one run, 2560 x 1440, 11:00, clear weather. Dives at 15, 50 and 85% of the way along the floor. Table in `sites-2026-12-31-1.csv` and `piers-2026-12-31-1.csv`.

| Dive site | Pictures a second at the three spots | Freeze when the first dive starts, ms |
|---|---|---|
| Lantern Reef | 122, 142, 146 | 1842 |
| Cormoran wreck | 142, 143, 152 | 132 |
| Palau drop-off | 152, 155, 157 | 77 |
| Sagami Bay slope | 154, 152, 155 | 850 |
| Philippine Trench edge | 154, 157, 155 | 101 |
| Rabaul reef | 152, 155, 151 | 1340 |
| Mariana volcano vents | 147, 161, 199 | 12 |
| Marshall deep plain | 160, 158, 212 | 12 |
| New Guinea vent field | 162, 167, 161 | 11 |
| Micronesia wreck slope | 152, 149, 152 | 711 |
| Waigeo reef | 156, 152, 154 | 1862 |
| Manado Tua wall | 154, 152, 152 | 849 |
| Challenger Deep | 153, 200, 209 | 29 |
| East Diamante caldera | 150, 158, 154 | 20 |
| Hafa Adai vent field | 164, 162, 208 | 15 |
| Ternate reef | 151, 154, 150 | 1427 |

Piers: Guam 148, Northern Marianas 145, Palau 155, Micronesia 166, Papua New Guinea 171, Marshall Islands 168, Philippines 166, Raja Ampat 161, Gooseberry Island 159, Halmahera Shore 137, Bunaken 172, Toto Island 157, Ternate 120, Sulawesi Shore 162, Lookout Island 156.

**What it says.** Nothing is below 120, so no place needs mending. The one thing a player would feel is the freeze at the first dive in a shallow reef (its rocks and coral are made then, once a session): since the 9:49 AM build a short fade to black covers it (`Curtain.cs`). Making the reef in small pieces while sailing up would remove it; not done. Not measured: storms, night, and Low or Ultra at these places.

## The first baseline, 2026-12-31, 3:52 to 4:03 AM (queue job P1)
Ryzen 5 3600X, Radeon RX 5700 XT, build of 3:43 AM. 3 runs with 40 s of rest between; the Unity editor was open and idle.

| Place | Preset | Pictures a second | Spread between runs | Slowest 5% | Processor ms | Card busy | Video memory | Draw calls | Triangles, millions |
|---|---|---|---|---|---|---|---|---|---|
| volcano pier | High | 164 | 16.3 | 121 | 5.8 | 75% | 2,569 MB | 937 | 2.26 |
| volcano pier | Low | 173 | 8.1 | 129 | 5.4 | 64% | 1,118 MB | 582 | 1.87 |
| volcano pier | Ultra | 151 | 1.7 | 135 | 4.5 | 92% | 2,722 MB | 1147 | 2.42 |
| large port | High | 193 | 11.4 | 142 | 4.8 | 72% | 2,623 MB | 889 | 2.12 |
| large port | Low | 204 | 12.0 | 152 | 4.5 | 69% | 1,033 MB | 692 | 1.30 |
| large port | Ultra | 173 | 4.3 | 141 | 4.4 | 85% | 2,673 MB | 1124 | 2.17 |
| dense reef | High | 68 | 0.6 | 66 | 13.7 | 97% | 2,760 MB | 623 | 4.59 |
| dense reef | Low | 115 | 1.0 | 111 | 4.7 | 97% | 1,272 MB | 570 | 4.37 |
| dense reef | Ultra | 51 | 0.3 | 50 | 19.6 | 95% | 2,912 MB | 626 | 4.62 |
| deep vents | High | 69 | 0.2 | 68 | 13.1 | 98% | 2,803 MB | 592 | 1.13 |
| deep vents | Low | 126 | 1.0 | 117 | 5.5 | 89% | 1,345 MB | 556 | 1.05 |
| deep vents | Ultra | 49 | 0.1 | 48 | 20.4 | 99% | 2,898 MB | 574 | 1.17 |

**What it says**
- **Under water the graphics card is the limit** (96 to 99% busy). At Low, which draws at 70% size, the same views run nearly twice as fast. So a graphics step for under water has to pay for itself on the card: fewer full-screen passes, cheaper water, before anything new.
- **On land and at the piers there is room**: 150 to 200 pictures a second.
- High holds 60 at 2560 x 1440 at all four, but with only about a tenth to spare under water. Ultra does not: about 50 under water.

**Good to know**
- The rule for every graphics step (`BUILD-QUEUE.md`, Part B): High no more than 10% slower at any of the four. (See the newer table above.)
- Processor ms under water is mostly waiting for the card. This card does not tell the game its own time (it says 0.05 ms), so "card busy" and video memory come from Windows.
- The picture is made at 2560 x 1440 whatever the screen is; the panels on top are drawn at the window's 1600 x 900.
- Polling Windows' counters every moment made the game a third slower; every two seconds does not.
