# The real ocean, checked against the game (2026-12-30)
The owner: (message left out)

**Nothing here is built.** Facts come from web search results read on 2026-12-30 (mostly summaries, not whole papers); the links are at the end. What the game has was found by searching its code and data, not by playing. "Not found" marks what the search could not confirm. Look a number up again before it goes into a table.

## Already right
- Depths of the open sea are real (NOAA ETOPO 2022). Waves move at the true speed for their length and come in sets.
- Storms are born in the east, run west, and some curve north past Japan. None near the equator.
- The sun, the moon and its phases stand where they truly do.
- Black smokers, metal nodules, cobalt crust, a whale fall, methane hydrate, and marine snow that thins with depth.

## Wrong today
| | In the game | Really |
|---|---|---|
| **Waves** | `Sea.cs`: the biggest waves run toward the northeast (headings 37 and 62 degrees) | Around Guam the wind blows from the northeast to east-southeast more than 90% of the time, so the usual sea should run toward the west and southwest [1] |
| **Current** | `RowBoat.cs`: one weak push, set square to the course from home to Lantern Reef | The North Equatorial Current flows west across about 10 to 20 N [2] |
| **Squalls** | `Encounters.cs`: come from any direction at random | Should mostly come with the trade wind (follows from [1]; squalls themselves not looked up) |

## Missing, best first
| # | What | The real thing | In the game | Size |
|---|---|---|---|---|
| 1 | **Currents on the map** | The North Equatorial Current runs west, splits at the Philippines near 12 N: the Kuroshio goes north to Japan, the Mindanao Current south at about 1 m/s [2][3] | Arrows on the map; faster one way, slower the other. The design doc already promises currents that guard the islands | medium |
| 2 | **Earthquakes** | A magnitude 7.8 near Guam in 1993 [4]. A microphone at the bottom of the Challenger Deep heard mostly earthquakes, whales and a typhoon overhead [5] | A rumble, a shake, silt off the walls, then sometimes the mud avalanche (queue 2.7) | medium |
| 3 | **The deep heard as it is** | The same recording: moans of baleen whales, ship propellers, the storm seven miles up [5] | Real sounds of the deep at the trench. Our own sounds, not the recording | small |
| 4 | **Cold water** | Surface 26 to 30 C. Warm to about 120 m in winter, then a steep fall to 400 m and more [1][6]. Coldest, about 1.45 C, near 4,250 to 4,800 m, and then slightly WARMER below, because of the pressure [7] | A temperature dial, a shimmer where the warm water ends | small |
| 5 | **The nightly climb** | Small deep animals rise into the top 200 m at dusk and sink to 200 to 1,000 m at dawn [8]. Depths for the Marianas not found | More life near the surface at night; a "false bottom" on the sonar | medium |
| 6 | **Mud volcanoes** | At least ten between the trench and the islands, up to 50 km wide and over 2 km high. They erupt green-blue mud made of altered deep rock [9] | A dive site found almost nowhere else on Earth | large |
| 7 | **Clam field near the trench** | The Shinkai Seep Field, 5,500 to 5,700 m, about 80 km northeast of the Challenger Deep: beds of clams living on chemicals [10] | A living oasis in the Abyss | medium |
| 8 | **Champagne vent** | On NW Eifuku, whose top is about 1,535 m down: droplets of liquid carbon dioxide rise from the sea floor [11] | A new look inside the volcano vents site | medium |
| 9 | **An erupting undersea volcano** | NW Rota-1, 517 m down: ash and drops of molten sulphur seen in 2004 to 2006, and a landslide by 2010 [12]. Ahyi, 75 m down, stained the sea yellow-green in 2022 [13] | Discoloured water on the surface that leads you to a dive | medium |
| 10 | **Tides** | About half a metre at Guam [14] | Sea rises and falls on the beach; stronger water in Raja Ampat's narrow straits (speeds not found) | medium |
| 11 | **The outer slope of the trench** | The plate cracks as it bends, making giant steps before the trench [15] | Stepped cliffs on the far side of the Challenger Deep | medium |
| 12 | **Right mud at each depth** | Shell mud dissolves below about 4,800 m, leaving brown clay; near the trench there is also glassy diatom ooze. White shell mud was still found in places down to 10,813 m [16] | Sea-floor colours that change with depth | small |

## What I would do
Fix the waves, current and squalls first: they are mistakes, and small. Then 1, 2 and 3 together, because they change how the sea feels everywhere. Then 7 and 8, which fit sites that exist. The mud volcano is the best new place, and the largest job.

Changing the wave direction could touch how waves meet the beaches, the calm water at the docks and how boats ride, so `WaveRide`, `Docks` and the beach pictures have to be run again.

## Sources
1. Guam winds and sea: [SPREP](https://library.sprep.org/sites/default/files/2021-04/climate.pdf), [USGS](https://pubs.usgs.gov/of/2014/1130/pdf/ofr2014-1130.pdf)
2. North Equatorial Current: [Qiu 2015](https://tos.org/oceanography/assets/docs/28-4_qiu.pdf), [Rudnick 2015](https://tos.org/oceanography/assets/docs/28-4_rudnick.pdf)
3. Mindanao Current: [Schonau 2015](https://tos.org/oceanography/assets/docs/28-4_schonau.pdf)
4. 1993 earthquake: [USGS archive](https://webarchive.library.unt.edu/web/20090508025943/http://earthquake.usgs.gov/regional/world/events/1993_08_08.php). Its tsunami and damage were not confirmed
5. Sound at the Challenger Deep: [Dziak 2017](https://tos.org/oceanography/assets/docs/30-2_dziak.pdf), [NOAA](https://www.noaa.gov/media-release/seven-miles-deep-ocean-is-still-noisy-place)
6. Water layers near Guam: [Micronesica 1990](https://micronesica.org/sites/default/files/3-_ocean20temperature20structure20and20the20seasonality20of20pelagic20fish20species20near20guam2c20mariana20islands20micronesica20vol.202320no.20220dec.2c201990.pdf)
7. Temperature in the trench: [Scientific Reports 2018](https://link.springer.com/10.1038/s41598-018-30176-4). The figure at the very bottom was not found
8. Nightly climb: [Frontiers 2022](https://www.frontiersin.org/journals/marine-science/articles/10.3389/fmars.2022.782032/full)
9. Mud volcanoes: [review](https://pmc.ncbi.nlm.nih.gov/articles/PMC7015305), [IODP 366](https://iodp.tamu.edu/scienceops/sitesumm/366/366_ss1496.html). The colour of the mud is from memory
10. Clam field: [Ohara 2012](https://pmc.ncbi.nlm.nih.gov/articles/PMC3286937)
11. Champagne vent: [NOAA](https://oceanexplorer.noaa.gov/okeanos/explorations/ex1605/background/mtmnm/media/vent.html), [Eifuku](https://en.wikipedia.org/wiki/Eifuku)
12. NW Rota-1: [Embley 2006](https://www.pmel.noaa.gov/eoi/staff/chadwick/pubs/Embley_2006_Nature.pdf), [USGS](https://pubs.usgs.gov/publication/70030344)
13. Ahyi: [USGS](https://www.usgs.gov/volcanoes/ahyi), [Smithsonian](https://volcano.si.edu/volcano.cfm?vn=284141)
14. Tides: [NOAA, a station near Apra Harbor](https://tidesandcurrents.noaa.gov/benchmarks/1631428.html)
15. Bending plate: [Oakley 2008](https://www.soest.hawaii.edu/moore/pubs/Mariana_forearc-2008.pdf)
16. Sea-floor mud: [2024 study](https://geochemicalperspectivesletters.org/article2425), [Zhang](https://czasopisma.pan.pl//Content/110350/PDF/8_Zhang.pdf)
