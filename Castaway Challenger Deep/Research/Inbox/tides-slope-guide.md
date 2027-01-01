# Tides and the outer trench slope: numbers to build from

For queue job R10. Made 2027-01-01. **Nothing here is in the game or tested in Unity.** Real numbers carry a source id (`sources-tides-slope.csv`). Anything marked PROPOSED, ESTIMATED or STAND-IN is a choice or a guess and may be changed.

## Files

| File | What it holds |
|---|---|
| `tide_places.csv` | Each place's usual high and low, range, year's extremes, and how sure the number is |
| `tide_constants.csv` | The eight parts of each place's tide (size in metres, lag in degrees) |
| `tide_clock.csv` | Speed, yearly factor and start angle of each part, counted from day 1 of the game |
| `tide_checks.csv` | Heights the finished code must give, for a check |
| `slope_steps.csv`, `slope_profile.csv` | Two proposed dives on the outer slope, step by step and as points |
| `sources-tides-slope.csv` | Sources, and two that need a line in the credits |

---

# 1. Tides

| Place | Usual daily range | Biggest | Year's highest / lowest | Pattern | How sure |
|---|---|---|---|---|---|
| Home atoll, Lantern Reef | 0.73 m | 1.09 m | +0.40 / -0.70 | two a day, unequal | ESTIMATED |
| Guam | 0.69 m | 1.02 m | +0.37 / -0.66 | two a day, unequal | measured |
| Northern Marianas | 0.64 m | 0.96 m | +0.34 / -0.63 | two a day, unequal | measured |
| Palau | 1.40 m | 2.08 m | +0.91 / -1.19 | two a day, unequal | measured |
| Micronesia (Chuuk) | 0.57 m | 0.89 m | +0.54 / -0.38 | mostly one a day | measured |
| Papua New Guinea (Rabaul) | 0.63 m | 0.98 m | +0.47 / -0.55 | one a day | measured |
| Marshall Islands (Enewetak) | 0.93 m | 1.40 m | +0.78 / -0.66 | two a day, unequal | measured |
| Japan | 1.12 m | 1.68 m | +0.66 / -1.05 | two a day, unequal | measured |
| Bunaken | 1.12 m | 1.68 m | +0.97 / -0.73 | two a day, unequal | measured 52 km away |
| Ternate | 0.98 m | 1.50 m | +0.85 / -0.66 | two a day, unequal | measured, 29 days only |
| Raja Ampat | 1.37 m | 2.10 m | +1.21 / -0.90 | two a day, unequal | range measured at Waisai, timing borrowed from Ternate |
| Philippines | 1.41 m | 2.19 m | +1.07 / -1.12 | two a day | STAND-IN: Davao, 149 km away in a gulf |

Heights are from the mean sea level, so 0 is where the game's sea stands today. Figures are for the game's first year, from 12 November 2038.

**Correction to `real-ocean-check.md`:** it gives about half a metre for Guam. That is the average of every high and low. From the day's highest to its lowest it is about 0.7 m, and up to 1 m.

## The sum

`hours` = hours since 2038-11-12 00:00 **UTC** (game local time minus the place's time zone).

```
height = sum over the eight parts of
  factor x size x cos( start_degrees + degrees_per_hour x hours - lag )
```

- `factor` and `start_degrees` come from the newest block in `tide_clock.csv` that has begun. `hours` is always counted from the first day, also in later blocks. The blocks cover six years.
- Between places, blend the finished **heights** by distance, not the sizes and lags.
- Work it out about once a game minute. It is too slow to see frame by frame.

**Checked:** at Guam the sum gave 20 published high and low waters of 2 to 9 January 2027 within about 2 cm once the different zero was taken out. At nine stations the average daily high and low came within about 3 cm of the published ones. `tide_checks.csv` compares the same sum, so the code should agree to 1 cm.

## What to look at in the game

Questions for whoever builds it, since the code was not seen:
- **Moving the sea or the land.** One sea height that waves, boats, docks, swimming, beaches and the shore look all read is the safe way. Anything that treats the surface as 0 will break.
- **Docks.** Piers stand still. At Palau, Raja Ampat and the Philippines the deck may be 2 m higher over the water at low tide. Floating docks or a ladder would answer it.
- **Shallows.** The home atoll loses up to 0.7 m of water. Check that no boat is left aground in her own berth, and that Bunaken's swim still works.
- **Saves and fast-forward** need nothing: the height follows from the date.
- PROPOSED: an off switch on the settings page, and a small tide line on the map at each port.

## Currents in the narrow straits

| Place | Fastest | Average | Source |
|---|---|---|---|
| Mansuar Strait, Raja Ampat | 1.48 m/s | 0.41 m/s | measured, April 2013 (T6) |
| Patinti Strait, between Bacan and Halmahera | 1.7 m/s, and 2.5 m/s at a few spots | up to 0.6 m/s | model checked against measurements (T7) |

The flow turns with the tide. The exact lag between height and flow was not found: PROPOSED, strongest halfway between high and low, still at each. Do not put these speeds in the open sea.

---

# 2. The stepped outer slope

**Where.** South of the Challenger Deep, on the side facing the home atoll. The straight line from home to the Deep (168 km) crosses it. The steps begin somewhere 60 to 115 km from the deepest line, so the player already sails over them.

**Why.** The Pacific plate cracks as it bends down into the trench. Each crack drops one side, like a stair.

| Fact | Number | Source |
|---|---|---|
| Average step | 148 m | S1 |
| Tallest step | 320 m | S1 |
| All steps added up | 3,121 m | S1 |
| Number of steps across the slope | about 21 | worked out: 3,121 / 148 |
| Average flat between steps | about 5.5 km | worked out: 115 km / 21 |
| First steps | 115 km out (S1), 70 to 110 km (S2), 60 to 100 km (S4) | |
| Tallest steps | 10 to 35 km from the axis | S2 |
| Overall slope, inner 80 km | 1 to 7 degrees, average 3.7 | S3 |
| Age of this sea floor | about 149 million years | S4 |
| Earthquakes | yes, on this slope, near 143.1 E, 11.1 N | S4 |
| Broken rock on the south side | photographed at 10,835 m | S5 |

Farther north (14 to 19 N) steps of 500 to 700 m stand within 10 km of the axis (S6). They were not reported here, so they are left out.

## The one trap

The Challenger Deep site squeezes its wall about 12 times sideways. **Do not do that here.** Squeezed 12 times, this gentle slope becomes one steep ramp of about 38 degrees and the steps vanish. Shorten only the **flats**, from about 5.5 km to 300 to 350 m, and keep each step at its true height. The dive is then a piece of the slope, not all of it.

## Two dives, PROPOSED

Boat as for the Challenger Deep. Hull ratings are from the game's hull table; check them against the submarines now sold.

**First steps, 5,600 to 5,910 m, 1.6 km long.** Three low steps: 60, 110 and 90 m. Inside the 6,500 m hull's limit.

**Great steps, 8,000 to 8,940 m, 3 km long.** Five steps: 180 m, **320 m** (the real tallest), 90 m back **up** so that there is a trough, 240 m and 150 m. Needs the 11,000 m hull.

- **Depths are ESTIMATED.** They come from a smooth curve fitted to the slope in S3. Read the true line from the ETOPO 2022 data the game already uses, due south from 11.35 N, 142.2 E, and move both sites to fit before building.
- **Faces:** 45 degrees, broken at the top with rubble at the foot. This is a guess. Under the sea floor such cracks dip 50 to 80 degrees off Japan (S7), and worn faces lie flatter.
- **A step that faces away** is real: off Japan 94 of 199 cracks do (S7). One trough per dive is enough.
- **See:** pale mud lying on every flat, bare dark rock on the faces. PROPOSED, from the mud work already in the game.
- **Feel:** the lamp finds the floor, then the floor stops. The next one is up to 320 m down in the dark.
- **Danger:** nothing new. The earthquakes and mud slides already in the game belong here more than anywhere.

---

# Not found

- Measured tides at the Philippine port itself, or the timing at Waisai.
- Step heights measured at the Challenger Deep alone. The figures are for the southern Mariana Trench as a whole.
- The true angle of the step faces there.

Papers were read through a reading tool that reports their figures, not page by page. Look at S1 again before quoting it outside the game.
