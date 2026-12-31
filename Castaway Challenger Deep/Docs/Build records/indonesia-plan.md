# Indonesia plan: Bunaken and Ternate, eight builds, 2026-12-28 to 2027-01-04

> # ⚠ BIG TASK? BUILD THE TOOL FIRST
> The owner, 2026-12-27: before a big task, write yourself a prompt to build something that makes it efficient (a Blender generator, a game system, a checking tool), build that, then do the task with it.
> Big means three or more of the same kind of thing, or steps a later job will repeat. The prompt to fill in, and the tools that already exist: `Docs/BUILD-THE-TOOL-FIRST.md`.

The owner asked for this on 2026-12-27, 4:29 PM Detroit: (message left out).

Raja Ampat already has a port. These are two more, chosen by Claude (the owner can swap them): together they make a chain running west from Raja Ampat, and Bunaken lets in the Sulawesi animals that were left out because no port was there.

## Rules for every run

- Read `Docs/Threads/README.md`, the (message left out) part of the week plan, and the newest `BUILD-LOG.md` entries first. What the owner has said most recently wins over this file.
- Take the first job below that is not ticked, whatever the date. Do one job at a time. Tick it when its check passes. After two failed tries, write "needs a look" with one line on why; the next run takes the job after it, unless that job depends on it.
- One job uses Unity at a time. Take it with `powershell -File Tools/unity-turn.ps1 take -Who "nightly build" -What "<job>"` and give it back with `free` (see `Docs/Threads/README.md`). If it says IN USE, check again every five minutes for up to 20 minutes, then log it and stop. Never close or take over another chat's Unity, and never clear another chat's turn.
- Time: about one hour of building for a job, then its checks and the build; then the next job. Start no new job after 8:00 AM and give Unity back by 9:00 AM. Leave the game building and playable.
- Copy only the files the job touches into `Restore/<date>-before-<job>`.
- True scale: 1 unit = 1 m. Boats, docks, doors and people must match the existing ones.
- Reuse what works: Raja Ampat's port for the dock, fuel, shop and map entry; the gear version system; the creature generator; the wildlife log. Do not write second versions of these.
- Free local tools only. No purchases, sign-ups, downloads that need an account, publishing or GitHub.
- Real facts below were checked on 2026-12-27 against the sources at the end. Anything marked PROPOSED is Claude's choice and may be changed to fit the game's current numbers.
- Do not change existing prices or existing items. Add rows only.

## The two places

| | Bunaken and Manado Tua (North Sulawesi) | Ternate (North Maluku) |
|---|---|---|
| Position | 1.62 N, 124.76 E | 0.79 N, 127.38 E |
| Straight-line distance | 306 km from Ternate, 711 km from Raja Ampat, 1,250 km from Palau | 406 km from Raja Ampat, 1,072 km from Palau |
| Real land | Manado Tua is an inactive volcanic cone over 600 m high. Bunaken lies low beside it. Mangroves (Rhizophora, Sonneratia) | One volcano, Gamalama, 1,715 m, still active. Clove trees on the slopes. Old stone forts: Tolukko, Kalamata, Oranje |
| Real sea | Coral walls 25 to 50 m tall; 200 to 1,840 m deep between the islands | Reef flat and slope around the volcano |
| Character PROPOSED | Dive village on stilts by a mangrove, the wall right off the dock | Spice port under the volcano, a stone fort above the quay, thin smoke at the summit |
| Shop PROPOSED | "Manado Tua Dive House": deep-wall diving gear | "Gamalama Trading Post": boat and submarine work gear |
| Market size PROPOSED | 0.95 | 0.9 |
| Pays extra for PROPOSED | Gold sulfide | Platinum crust (Metal nodules is Raja Ampat's) |
| Boat needed PROPOSED | Same as Raja Ampat | Same as Raja Ampat |

If another port already has one of those favourite ores, pick a free one. If the map's edge cuts off either place, extend the map rather than move the island.

## New gear (all PROPOSED)

Same rules as the rest of the gear (`Data/gear.csv`, `Data/features.csv`, `Scripts/Kit.cs`; the 3:40 PM section of `HANDOFF-from-project-thread.md` says how it is built): levels 1.0, 2.0 and 3.0, each step half the base price for diving gear and a quarter for submarine parts and boats, short feature names with a plain sentence on hover, and an Indonesian look. Set the numbers so each sits between its neighbours in the existing tables: a 1.0 here should match a cheaper model at 3.0. If a feature already exists under another name, use that name. Drop any item that adds nothing new.

| Item | Sold at | Base price | Feature |
|---|---|---|---|
| Sulawesi wall tank | Bunaken | $900 | Wall Marks: the gauge shows the depth you turned at and your way back up |
| Mangrove fins | Bunaken | about the middle of the current fins | Soft Kick: animals let you closer |
| Reef-net bag | Bunaken | about the middle of the current bags | Quick Clip: collecting takes less time |
| Clove-wood hull ribs (submarine part) | Ternate | near hull tier 3 | Creak Warning: you hear the hull before it takes damage |
| Lava lamp pack (submarine lights) | Ternate | near lights tier 3 | Warm Beam: cuts through stirred-up mud |
| Outrigger floats (small boats) | Ternate | between the sail and the speed boat | Steady: lower chance of capsizing |

Both shops also sell the ordinary items a port this size should have, picked from existing rows. Shops list only what they sell and never say where else to buy; the Catalogue does that.

**Corrected on the PC, 2026-12-27:**
- On screen the steps are called "upgrades", never "versions" (the owner, 4:27 PM). Rows read as stats and tags, with sentences only on hover.
- "Wall Marks" is the existing Turn-Back Marker (`turn_back`): use that name. "Soft Kick" does what Silent Dive (`silent`) does: use that key and name, or drop the fins if they add nothing. Quick Clip, Creak Warning, Warm Beam and Steady are new.
- Fitting a submarine part of the next level starts again at 1.0; a named part such as the hull ribs must fit that ladder (`upgrades.csv`, `upgrade_shops.csv`) rather than sit beside it.
- Gear with a regional look takes it from the `look` column (`DiverParts.Dress`, `Kit.Face`): add an "indonesia" look there.

## Animals

Use `Grok/checked-2026-12-27b/wildlife-indonesia.csv` and `looks-wildlife-indonesia.md` for shapes and colours. Many of its sources are front pages only, so check each size before building.

- **Bunaken and Manado Tua, land and shore:** crested black macaque, babirusa, anoa, spectral tarsier (night), maleo, bear cuscus, flying lizard, reticulated python, mudskipper, fiddler crab, mud lobster, collared kingfisher. The large forest mammals live on the Sulawesi mainland, not these small islands, so give them a mainland shore stop beside the port (PROPOSED).
- **Ternate, land and shore:** white cockatoo, Wallace's standardwing (28 cm; lives on Halmahera and Bacan, so put it on a Halmahera shore stop across the strait), reticulated python, collared kingfisher, mudskipper, fiddler crab. The Moluccan cockatoo in Grok's file belongs to Seram and Ambon: leave it out.
- **Bunaken, sea:** Indonesian coelacanth (seen at 115 to 219 m, 12 to 21 C, up to 1.4 m, brown-grey with white mottling, rests in caves on the slope, very rare). It is the prize sighting. It is already in the game (`Resources/Species/indonesian-coelacanth`): only add this place to it. Also turtles, reef fish schools and any whales, dolphins and sharks already in the game whose range covers these waters.
- **Ternate, sea:** Halmahera walking shark (Hemiscyllium halmahera, to 68 cm, 5 to 10 m, brown with clusters of dark spots and scattered white ones). It walks on its fins over the reef; show it at night. It is already in the game (`halmahera-walking-shark`): only add this place and the night rule.

Each new animal needs its log entry, portrait, place, active time and chance of appearing. The animals chat owns birds, land animals, mammals and insects: read what it has finished, and build only what is still missing.

## The eight jobs (all in the game, 2026-12-28 to 31: see `BUILD-LOG.md`)

- [x] **Job 1, Mon Dec 28. Put both places in the game.** Rows for places, markets, sell prices, dive sites, boats that can reach them, and fuel. Map entries with labels and discovery. A plain landing at each so you can sail there and tie up. Check `Indonesia.cs`: sail from Raja Ampat to Ternate to Bunaken; both appear on the map in the right place; prices load.
- [x] **Job 2, Tue Dec 29. Bunaken and Manado Tua: land and dock.** The cone at true height, the low island, mangroves, stilt village, dock, fuel, and the mainland shore stop. Three pictures. Check: the walk from boat to shop door, true sizes, frame rate no worse than Raja Ampat.
- [x] **Job 3, Wed Dec 30. Ternate: land and dock.** Gamalama at 1,715 m with thin smoke, clove slopes, the fort above the quay, dock, fuel, and the Halmahera shore stop. Three pictures. Same checks.
- [x] **Job 4, Thu Dec 31. Both shops.** Buildings, signs, interiors, a shopkeeper each, and the pages for the ordinary items they sell. Check: walk in, buy, sell, leave, save and load, at both.
- [x] **Job 5, Fri Jan 1. The new gear.** The table above: rows, versions, features, looks, hover text, Catalogue entries. Check: buy, upgrade, change back and save each one; every feature does what its hover text says.
- [x] **Job 6, Sat Jan 2. Land and shore animals** for both places, as listed. Check: each appears only at its place and time, can be photographed, and lands in the log.
- [x] **Job 7, Sun Jan 3. The dives and the sea animals.** Manado Tua wall (reef to 220 m, with coelacanth caves) and Ternate night reef (5 to 40 m, with the walking shark). Check: depths, animal bands, air and light behave as at Lantern Reef.
- [x] **Job 8, Mon Jan 4. Play it end to end.** Sail in, dive, photograph, sell, buy and leave, at both. Fix what is wrong, run the full `all.ps1`, build, and save six pictures to the Library. Write a short summary in `BUILD-LOG.md`.

If a job is not finished in its run, the next run finishes it and the later jobs move one day. When all eight are ticked, the scheduled task turns itself off, or says in the log that it should be turned off.

## Sources

- Bunaken National Park: https://en.wikipedia.org/wiki/Bunaken_National_Park
- Ternate: https://en.wikipedia.org/wiki/Ternate
- Indonesian coelacanth: https://en.wikipedia.org/wiki/Indonesian_coelacanth and https://link.springer.com/10.1038/s41598-019-57042-1
- Halmahera walking shark: https://www.fishbase.se/summary/67088
- Wallace's standardwing: https://en.wikipedia.org/wiki/Semioptera
- Halmahera wildlife (white cockatoo and others): https://ecoregions.worldwildlife.org/ecoregions/aa0106
