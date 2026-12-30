# Performance budget
For everyone who adds an animal, island, dive site, effect or shader (the owner, 2026-12-29: (message left out)). The limits are proposals set from what is in the game now; change them here when a measurement says so.

**Aim:** 60 pictures a second at High on the owner's PC (Radeon RX 5700 XT, Ryzen 5 3600X, 2560 x 1440), at the busiest places and not an empty sea. That is 16.7 ms a picture; keep the graphics card and the processor each under 14 ms, so that storms fit.
**How to measure:** `some.ps1 -List "Perf"` with nothing else running, then read `Game/Logs/perf.txt`. In the game: Esc, Graphics, or F3 for the figures. Builders, Blender or another run on the PC make every number worthless.

| Thing | Limit |
|---|---|
| An animal | three grades of model: at most about 12,000 / 5,200 / 1,700 triangles (the 275 animals of 2026-12-29 have middle values of 8,900 / 2,900 / 1,070; the largest is 27,500), one material, pictures at most 1024 |
| Animals at once | 120 (`Life.Most`), from pools |
| Particles of one effect | 400; count them through `Quality.Dots`, unless they hide or show something that matters to play |
| Extra lights at one place | 4 that reach the same thing; no shadows on small ones |
| Things made while playing | no more than 2.5 ms of any picture; spread over pictures, as `ReefDeep` does |
| A new full-screen effect | under 1 ms at 1440p, and a level of `Quality.Knob` that turns it off |
| Ground | in pieces with plainer grades far off, only near the player |

**Rules**
- High is the look the game is made and checked at. Lower and higher settings are changes from it, all in `Quality.cs`. Nothing else may read `QualitySettings` or the render pipeline.
- A setting may never change what can be found, met, earned or seen coming: ore, animals and how far off they can be made out, silt, storms, lamps, sonar.
- Ask `Quality` for a number (`Dots`, `Plants`, `Thin`, `Far`). Do not ask which preset it is.
