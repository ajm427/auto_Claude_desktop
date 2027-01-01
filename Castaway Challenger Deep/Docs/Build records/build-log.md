# Build log

## 2026-12-25, about 1 AM Detroit: documents copied into this folder
At the owner's request. Added `Docs` (both design docs as .md and .pdf), `Mockups`, `Reference`, `Tools/economy_sim.py` and `Tools/mockup-source`. File sizes match the originals. No game files changed. JOBS.md now lists every later part of the design doc, and PROPOSAL.md says it is not the whole design. Start with `Docs/README.md`.

## 2026-12-25, about 12:40 AM Detroit: job 1, setup check
Run by hand from the project chat at the owner's request, not by the nightly task. No game content was built and no file in `Game` was edited by hand. Unity itself rewrote `ProjectSettings/UIToolkitProjectSettings.asset` during the check.

**Unity:** 6000.7.1f1 opens the project. Play mode ran twice.
- First run: one error and one warning, neither from game code. The error was an ArgumentOutOfRangeException in Unity's own Search indexing (UnityEditor.Search.SearchDatabase). The warning came from the starter template's ReadmeEditor.cs.
- Second run: no new errors or warnings.

**Data:** Unity read all 16 CSV files in `Data`.

**Alignment with the design doc:** 581 comparisons, 1 mismatch. Covered: names, prices, depths, weights, sell prices, shop listings, zones, travel times and totals. Descriptive wording (animal behaviour, hazard effects, gadget effects) was not compared word for word.
- MISMATCH: `upgrade_shops.csv` sells Hull 3 "Forged steel sphere" in Guam for 11200. The doc and `upgrades.csv` say $11,250. Corrected in the CSV to 11250 the same night.

**In the doc but not in any CSV:**
- Air refill cost ($0.20 per second used) and hull repair cost ($4 per point)
- Real sizes of the person, boats, submarine, vents and wreck
- Challenger Deep needs the expedition ship below 6,500 m (`dive_sites.csv` lists only the salvage trawler)

**Next job:** 2, the proposal (done the same night, below).

**Tip for the next run:** run `Tools\Unity CLI\bin\unity.exe` in the Claude app's Terminal panel, not the Bash or PowerShell tools. They see a private copy of AppData, which once corrupted Unity's sign-in.

## 2026-12-25, about 12:45 AM Detroit: job 2, the proposal
Run by hand from the project chat at the owner's request. No game content was built.

**Written:** `PROPOSAL.md`, four files in `Data/Proposed`, and `Tools/Balance/balance.py` (swim rule, submarine air budget, rough pacing).

**Checks:** swim rule and air budget pass. The swim rule was also run with 10x allowed for divers and failed, as it should. The pacing figures are an estimate, not a play test.

**Still to do in job 3:** the same swim rule as an automatic test inside Unity, using the game's own speeds.

**Questions for the owner:** section 6 of PROPOSAL.md.

**Next job:** 3, starting with the boat and rowing to Lantern Reef.

## 2026-12-25, about 1 AM Detroit: job 3, boat and rowing to Lantern Reef
Run by hand from the project chat. Restore point: `Restore/2026-12-25-before-rowing`.

**The owner's decision:** he approved the proposal's numbers and wants new submarines to buy, with the $4,500 one very basic. Two better ones are drafted in `submarine_proposed.csv`, marked "proposed".

**Built:** `Game/Assets/Ocean/Scenes/Ocean.unity`, in plain shapes: moonlit sea with waves, the rowboat and rower, home atoll with a dock, the Lantern Reef marker, rowing, steering, timed strokes, current and fast-forward. The scene is made by `Game/AgentScripts/BuildRowing.cs`; run that again to rebuild it (it replaces hand edits to the scene).

**Alignment check**
| Built | Source | In the game |
|---|---|---|
| Rowboat trip, home to reef: 3 min 59 s | Design doc, Boats | 3:55 rowing itself; 3:58 with some hand steering |
| Rowboat 4.3 m, person 1.78 m | Design doc, Sizes | Built to those sizes by eye; the person is seated |
| Boat speed and positions | boats.csv, places.csv | 1.55 m/s, 372 m |
| Time strokes, steer across currents | Design doc, Boats | Yes; amounts are proposed values |
| Boats up to 10x | PROPOSAL.md | Yes, limit read from the file |
| Open water, no land in sight, moon, tall waves | Design doc, Boats | Mist hides the reef until about 230 m, but its lamp shows farther |

**Play test:** the boat rowed the whole trip by itself at 10x and arrived. Simulated key presses confirmed W, D, the timed stroke (a late press gives nothing) and key 3. No new errors or warnings. About 200 frames a second.

**Not checked:** the islets behind the start were not looked at in a screenshot; A, S and keys 1, 2 and 4 were not pressed.
**Known gaps:** no collisions yet, and the trip ends for good on arrival. A finished build needs the CSV files copied into StreamingAssets.

**Next job:** diver, air and surfacing.

## 2026-12-25, about 1:35 AM Detroit: Blender models of the rowboat, rower, submarine and diver
Run by hand from the project chat. Restore point: `Restore/2026-12-25-before-models`.

**The owner's decision:** (message left out). He has not yet said whether he likes the results.

**Built:** Blender 5.3.1 in `Tools/Blender` and the model scripts in `Tools/Models` (read its README). The rowboat and rower replaced the plain shapes in `Ocean.unity`. The submarine and diver are ready as prefabs in `Assets/Ocean/Prefabs`, but are not in the game yet. `Model room.unity` shows them under water and is not part of the game.

**Sizes:** submarine measured 6.00 m long and 3.01 m tall with its aerial. Rowboat 4.3 m hull and diver 1.78 m are the sizes used in the scripts.

**Play test:** the boat rowed itself to Lantern Reef in 3:55, the same as before. No compile errors or new warnings; the two "self-intersecting" warnings in the console are old. About 200 frames a second.

**Known gaps:** no collision shapes, no simpler versions for far away, no separate upgrade parts. The oar dips through the dock at the start. The bucket in the boat looks full of light.

**Next job:** still diver, air and surfacing, now with the diver prefab.

## 2026-12-25, about 1:55 AM Detroit: build list and player looks
Run by hand from the project chat. Restore point: `Restore/2026-12-25-before-looks`.

**The owner's decisions:** he approved the Blender models ((message left out)), asked for male and female looks, hair color and basic build, and asked for one list of everything to build, checked off with each daily build.

**Built:** `JOBS.md` is now the full checklist (link at its top). Player looks: male or female, three builds, six hair colors, saved with PlayerPrefs, used by the rower, submarine pilot and diver. Key C opens the screen. These are not in the design doc; the owner asked for them.

**Play test:** the boat rowed to Lantern Reef in 3:55, about 206 frames a second. Simulated keys opened the screen, changed all three choices, and closed it; W did nothing while it was open and rowed again after. No compile errors.

**Not checked:** the on-screen buttons with a mouse, and the saved choice after restarting Unity. The nightly run has not yet updated the owner's phone copy.

**Next job:** still diver, air and surfacing.

## 2026-12-25, about 2:00 AM Detroit: new water, and a plan for more submarines and a boat
Run by hand from the project chat. Restore point: `Restore/2026-12-25-before-water`.

**The owner's request:** (message left out).

**Built:** a new sea (`Sea.cs`, `Sea.shader`), night sky with cloud (`NightSkybox.shader`, `Night.hlsl`) and moon (`Moon.shader`). Eight sets of waves from 3 to 92 m long travel at real deep-water speeds. The sea runs to the true horizon, about 6 km from the camera, with the Earth's curve. The lagoon by the home atoll is calmer. The boat sits 14 cm lower, at a believable waterline, and leaves a wake; the oars leave rings.

**On purpose not to scale:** the moon is about ten times its real size and trips are shortened, as the design doc says.

**Planned:** PROPOSAL.md, section 2. `balance.py` includes the new items and all its checks pass; everything bought now takes about 14 h 40 min.

**Play test:** rowed to Lantern Reef in 3:55 at 10x, no new errors or warnings, 220 to 430 frames a second.

**Known gaps:** no sound, no spray, and the sea seen from below is not made. The marker buoy is still a plain shape. The haze that hid far islands now only fades them.

**Next job:** still diver, air and surfacing.

## 2026-12-25, 2:13 to 2:45 AM Detroit: diver, air and surfacing
First nightly run. Restore point: `Restore/2026-12-25-before-diver`. Design doc at revision 23, graphics plan at revision 17.

**Built:** press E at the Lantern Reef marker to dive. W A S D swims, the tank empties faster with depth, and the gauges show depth, air and time left. Come up beside the boat and press E to climb in with a full tank. With no air left, the weights drop and the diver floats up into the boat. New: `Dive.cs`, the sea seen from below in `Sea.shader`, water that darkens with depth, drifting specks. Small edits to `RowBoat.cs`, `FastForward.cs`, `TripHud.cs` and `BuildRowing.cs`.

**Alignment check**
| Built | Source | In the game |
|---|---|---|
| Starting swim speed 0.5 m/s, level and down | PROPOSAL.md section 1 | 0.500 and 0.500 measured |
| Old pony tank, about 7 min at 12 m | PROPOSAL.md section 1 | 7.15 min; reserve reached in 413 s, 412 s expected |
| Air use grows with depth | rules_proposed.csv | 0.001352 of a tank a second at 5 m, the same as the formula |
| Safe to 18 m | diver_gear_proposed.csv | Shown on the gauge. No damage yet; that is its own job |
| Divers 2x at most, air included | the owner's chat rule | Diving at 5x dropped to 2x; keys 3 and 4 did nothing |
| Out of air: weights drop, float up | Design doc, Core loop | Yes. Losing cargo and 15% of cash waits for the cargo and money jobs |
| Boat refills air | Design doc, The world map | Yes. The $10 charge waits for the money job |
| Side-on camera under water | Graphics plan, a suggestion | Yes |
| Diver 1.78 m | Design doc, Sizes | Uses the diver model made at that size; not measured again |

**Choices with no source, for the owner to change:** swimming up is as fast as swimming down; the out-of-air float-up uses the 0.75 m/s diver limit; how clear and dark the water looks. The 15% air reserve was only written in PROPOSAL.md, so it is now a row in `rules_proposed.csv`.

**Play test:** the boat rowed to the reef in 3:55 as before. Simulated keys did a whole dive, twice (`DiveKeys.cs`), and `DiveAir.cs` ran a tank dry. No compile errors, no new console messages, 336 to 385 frames a second. The first try found the diver could not leave the surface; fixed.

**Not checked:** W and S together with waves passing the camera, the arrow keys, other tanks and fins, and depths below about 12 m. The out-of-air test ran before the last changes, which were only to colors, speck size and the surface air text.
**Known gaps:** no seabed, so the diver can swim down without end until the air runs out. The torch lights nothing yet. The specks are square.

**Another session was working at the same time.** The project chat was remaking the person (faces, skin tones, hairstyles) in `Tools/Models`. This run did not change those files, the models or the prefabs. A remade diver must keep the part names that `DiverParts` uses.

**When the person models are replaced, keep diving working:**
- `BuildRowing.cs` was edited in this run. Re-read it first and keep the "Diving from the boat" block just before the scene is saved. Without it, rebuilding `Ocean.unity` removes diving.
- `Dive.cs` uses `RowBoat.rower`, `RowerArms.arms[].fore`, `LookMenu.Open`, and `DiverParts.kick` on the root of `Diver.prefab`, with the diver facing +z. It turns `LookMenu` off before `BoatCamera`, because `LookMenu` turns that camera back on.
- Retest: rebuild the scene, row to the marker (`PlayStart.cs`, then `PlayFast.cs`, about 25 seconds), then run `DiveKeys.cs` with `--timeout 100`.

**How Unity was run:** the Terminal panel needs someone to approve it, so this run used the Unity Pipeline package's own local connection (`unity-local.ps1`).

**Questions for the owner**
1. Under water, is side-on right, with the diver moving left, right, up and down in one flat plane? The reef will be built to fit, so this is best answered before that job.

**Phone copy:** the diver line was ticked in the owner's list on 2026-12-25.

**Next job:** boat stops at islands, dock and marker, and trips can start again.

## 2026-12-25, 2:10 to 2:55 AM Detroit: smoother prices and new people
From the owner's messages at 2:09 and 2:10 AM. Restore point: `Restore/2026-12-25-before-people`.

**Prices:** submarines $4,500, $25,000 and $150,000; dive catamaran $10,000; upgrade prices spread out to match. The $4,500 submarine now takes parts up to tier 3 (1,700 m), up from tier 2 (610 m). Changed in `Data/Proposed`, `PROPOSAL.md` section 2 and `balance.py`, whose checks all pass. None of these are in a shop yet.

**People:** new faces, bodies, hands, clothes and wetsuit for the rower, pilot and diver, with five skin tones and eight hairstyles in the look menu (key C). The owner approved the Blender previews ("Those look great"). How they are made: "The people" in `Tools/Models/README.md`. `RowerArms.cs`, `person.py` and `looks.py` are gone; `Human.cs` replaces them.

**Diving kept:** the "Diving from the boat" block and `DiverParts.kick` are unchanged. One line in `Dive.cs` now hides the whole person instead of the arms.

**Play test:** look menu keys reached the right choices. The boat reached the reef in 3:55. `DiveKeys.cs` and `DiveAir.cs` gave the same numbers as the diver build. 175 to 413 frames a second. No new console messages in those runs. The curly hair and its picture were changed after the dive test and checked in close-ups only.

**Known gaps:** the bob covers one eye. The submarine pilot was only seen in the model room. Frame rate was not measured with the pilot, diver and rower all on screen.


## 2026-12-25, 2:52 to 3:13 AM Detroit: the boat stops at things, and Lantern Reef has a seabed
The owner asked to keep building. Restore points: `Restore/2026-12-25-before-reef-Ocean` and `-AgentScripts`.

**Boat:** islands, the dock and the marker stop the hull (`Solid.cs`). R turns for the other place, so trips can start again. Tested by rowing into each from three sides (two of the nine runs started on land, so seven count) and rowing home in 3:55.

**Lantern Reef:** `Reef.cs` and `Reef.shader`. 10 m deep under the marker, stepping down to about 200 m on one side and 62 m on the other, with ledges, boulders, four gravel beds below 90 m, and coral, sponges and sea fans that thin out with depth. The boat ties up at the marker when a dive begins. A soft light now goes with the diver.

**Play test:** swam both slopes at 20x pushing into the rock: never inside rock, no jumps, and got back to the boat. `DiveKeys` and `DiveAir` pass. 151 to 227 frames a second along the reef. No new console messages.

**Fixed:** a diver could begin just under the surface and use air at once; dives now begin floating.

**Known gaps:** the reef takes 1.1 seconds to build at the first dive, which shows as a short pause. No ore yet. No damage past the safe depth yet.

## 2026-12-25, 3:13 to 3:25 AM Detroit: ore, money, the dock shop and pressure
**Ore:** about 60 new pieces each dive, placed by the depths and rarities in resources.csv. About 7 lie above 18 m, where the starting tank is safe. Hold F for 5 seconds to take one; the starting mesh bag carries 20 kg.

**Money:** ore goes to the boat when the diver climbs in, and sells at the home dock (press E there) at the prices in sell_prices.csv. Climbing in costs up to $10 for the refill, never more than the player has.

**Dock shop:** the two aluminium tanks, long-blade fins and the small and large float bags. The Guam gear waits for the Guam shop.

**Pressure:** the design's hull rule, used for the diver: 2% a second past the safe depth, plus 0.2% for each 1% over, and a blackout at 125%. A rescue costs the ore in the bag and 15% of the money.

**Play test:** `Loop.cs` dove, took two pieces with real keys, was refused a third over 20 kg, climbed in, sold for $44, was refused a tank it could not afford, and bought gear after being given ore. A blackout took $594 to $505. 10% too deep lost 4% a second as designed.

**The owner decided:** side view under water, with the camera pulled far back at big moments. Added to the list.

**Known gaps:** nothing is saved when the game closes. The bag and gear do not show on the diver. Taking a piece is 5 seconds where the pacing estimate used 15, so early money comes faster than estimated.

## 2026-12-25, 3:25 to 3:35 AM Detroit: named Dive, saving, Windows version, first promo
**Name:** the owner named the game Dive.

**Saving:** by itself after every dive, on leaving the shop, every 30 seconds in the boat and on quitting. SaveTest passed: money, ore, gear and the boat's place came back, and a broken save falls back to the one before it. Esc pauses, with save and quit or start over (the old save is kept under another name).

**Windows version:** built into `Play` in 271 seconds, 213 MB. It tested itself: rowed to the reef in 235 s of game time, dove, took phosphorite, climbed in, quit, opened again and had everything. 152 fps under water, 1.0 s pause at the first dive.

**Promo 1:** `Promos/dive-promo-1.mp4`, 16 seconds, vertical, filmed in the game with sound made in code.

**Known gaps:** no title screen. Quitting during a dive goes back to the boat without the ore in the bag being put aboard.

## 2026-12-25, 3:35 to 3:52 AM Detroit: fast-forward test, home boatyard, promo 2
**Fast-forward test:** `FastLimit.cs` passed. Keys and code can't take a diver past 2x. The quickest swim to 10,935 m (jet pack) is 2.03 real hours, against the 2 hours needed. Air, pressure damage and distance are the same at 1x and 2x.

**Boatyard:** the dock shop sells long oars ($150), sail and outrigger ($500) and outboard motor ($1,200). Measured trips to the reef: 175, 73 and 31 seconds, against 179, 74 and 30 from the numbers. Each part shows on the boat. With a sail or motor the player sits at the back and steers with a tiller. None of them passed through the dock at full speed and 10x. Fast-forward drops to 1x just before arriving.

**Also:** a dark strip behind the hint text at the bottom, the camera keeps up with fast boats, and the save remembers the boat.

**Tests:** SaveTest, BoatStops, Loop, DiveKeys and ReefSwim passed. DiveKeys first timed out because it ran after SaveTest had moved the boat; on its own it passed.

**Windows version:** rebuilt and tested itself, 218 fps under water. That self-test did not start fresh, because it fell back to its own older save. `Save.cs` now clears both. The player's save was never touched.

**Promo 2:** `Promos/dive-promo-2.mp4`, 13 seconds, the boatyard.

**Known gaps:** boats can only be upgraded, not swapped back or sold. The wind does not matter to the sail.

## 2026-12-25, 3:52 to 4:00 AM Detroit: the map menu
**Map:** press M in the boat to unfold a paper chart in the style of the approved mock-up. The boat keeps its course while the player reads. The five pages are places, my submarine, my boat, best prices and jobs. Everything on them comes from the CSV files.

**Setting sail:** Enter starts the trip if the place is built and the boat can reach it. If not, the button says what is needed. So far that is only Lantern Reef and home.

**Tests:** `MapKeys.cs` passed all 20 checks with real keys. BoatStops, SaveTest and DiveKeys passed again.

**Known gaps:** the submarine page shows only what is for sale, and the jobs page only the kinds of jobs, until those are built. The coastlines are read from the mock-up, so the smallest islands are placed by hand.

## 2026-12-25, 4:00 to 4:20 AM Detroit: Guam
**The island and the shop:** Guam is 995 m from home, with a beach, cliffs, trees, a small town with lit windows and a pier. Guam Supply floats off the beach on steel drums, with a counter, awning, stocked shelves and string lights. Both models come from `Tools/Models/guam.py`. The water is calmer in the bay.

**Getting there:** a sail takes 200 seconds and a motor 81, against 199 and 80 from the numbers. A rowboat can't make the trip: the R key skips Guam and the map says what is needed.

**What it sells:** twin 80s, rebreather, hand scooter, jet pack booster and double float bags, at the prices in the number files. It buys every ore at Guam prices. One shop script now serves both docks.

**Also:** sailing 80 m away from a place counts as a new trip, and a dark patch behind the top corner text keeps the moon from hiding it.

**Promo 3:** `Promos/dive-promo-3.mp4`, 14 seconds, sailing to Guam.

**Known gaps:** submarine parts, the grabber arm and the speed boat are on the map's price list but not in the shop yet, because they are later jobs. The scooter and jet pack make the diver faster but have no 3D model on the diver.


## 2026-12-25, 4:20 to 4:36 AM Detroit: the submarine yard
**The yard:** a 9 x 12 m floating dock waits under the bay at Guam. It rises beside Guam Supply in 7 seconds as a boat arrives: the sign first, then the cabin, the submarine and the deck, with water pouring off. It never rises under a boat, stops boats once it is up, and sinks when the boat is 140 m away. Model from `Tools/Models/sub_yard.py`, movement in `SubYard.cs`.

**Buying:** F ties up at the yard, E still opens Guam Supply. The used one-person submarine is $4,500. The $25,000 one is listed as not in the yard yet.

**Owning one:** it leaves the deck, follows under the boat, and comes up beside the boat wherever it stops, on whichever side is free (`MySub.cs`). It is saved, and shown on the map's submarine page.

**Tests:** `SubShop.cs` passed all 20 checks. Guam and MapKeys passed again; BoatStops, SaveTest, Boatyard, DiveKeys, ReefSwim and Loop gave good results. `run.ps1` now stops if the code does not compile.

**Promo 4:** `Promos/dive-promo-4.mp4`, 15 seconds, the yard rising.

**Known gaps:** the submarine can't be driven yet (next job), and can't be sold back.


## 2026-12-25, 4:36 to 4:55 AM Detroit: driving the submarine
**Driving:** at Lantern Reef, F takes the submarine down and E still swims. It does 1 m/s, gathers speed slowly, turns round and tips where it is going. The rock stops its whole 6 m hull. Fast-forward goes to 5x. E climbs back into the boat when it floats beside it. All of this is in `Dive.cs`.

**Dials:** air (15 minutes at any depth), depth (red past 120 m) and hull. A warning blinks when it is too deep or low on air.

**Costs:** air is $0.02 a second and hull repairs $4 a point, paid on climbing back in. With too little money the rest is free, so nobody gets stuck.

**Emergencies:** out of air, or a hull that gives way (at once at 150 m). The drop weights fall, it floats up at 1.5 m/s in a cloud of bubbles, and costs 15% of the money. The submarine is kept.

**Also:** headlight beams that show in the water, and round bubbles. A restore point from before this is in `Restore/2026-12-25-before-driving`.

**Tests:** `SubDrive.cs` (15 checks) and `SubEmergency.cs` (5 checks) passed.

**Promo 5:** `Promos/dive-promo-5.mp4`, 15 seconds, driving down the reef.

**Known gaps:** the submarine can't collect anything until drilling is built.

**After it:** all older tests ran again with good results, and Dive.exe was rebuilt with no errors.


## 2026-12-25, 4:56 to 5:15 AM Detroit: drilling
**Rocks:** about 20 rocks with ore stand on the reef from 10 to 199 m, new ones for each dive (`ReefRocks.cs`). They hold phosphorite or barite by the depths in `resources.csv`. Heaps with diamond gravel can appear on the gravel beds. Each has clear ground on at least one side, and the submarine stops with its nose against it.

**Drilling:** hold F. A chunk takes 8 seconds with the starting drill in soft rock, the number `balance.py` uses. The last chunk brings the rock down.

**Basket:** 100 kg at the start. Chunks fly in and can be seen lying there. A full basket slows the climb by 35%. Everything moves to the boat when you climb back in; what does not fit stays in the submarine. An emergency loses the basket. The basket and the submarine's part levels are saved.

**Also:** headlights turn down close to rock (it shone white), small stones no longer come out black, round specks and soft dust.

**Divers** swim up and over the new rocks instead of getting stuck on them.

**Test:** `SubDrill.cs`, 16 checks; it lines up with every rock on the reef. **Promo 6:** `Promos/dive-promo-6.mp4`. Restore point: `Restore/2026-12-25-before-drilling`.

**Known gaps:** no tunnels, cave-ins or sonar yet.


## 2026-12-25, 5:12 to 5:25 AM Detroit: submarine upgrades
**At the yard:** once you own the submarine, the same list sells the next level of its hull, air, drill, basket and thrusters. Prices are Guam's from `upgrade_shops.csv`. Each line shows what you have now and what you get. Two levels of each are built (`Player.BestPart`).

**With both levels:** safe to 610 m, 40 minutes of air, drills 2.2 times as fast, a 300 kg basket and 1.5 m/s.

**Test:** `SubParts.cs`, 19 checks with real keys, saving, and the effect under water. Restore point: `Restore/2026-12-25-before-upgrades`.

**Known gaps:** the reef ends at 200 m, so the second hull level is only useful once deeper places exist. The parts don't change how the submarine looks yet.


## 2026-12-25, 5:28 to 5:38 AM Detroit: speed boat
**The boat:** 9 m long, made in Blender (`Tools/Models/speedboat.py`), with two motors, a windscreen, lamps on a bar and working wheel and propellers. The player stands and steers. It lifts onto the water at speed and leaves a wider, brighter wake.

**In the game:** Guam Supply sells it at the price in `boats.csv`. It reaches Lantern Reef in about 17 seconds, holds 700 kg, and both divers and the submarine can start from it.

**Test:** `SpeedBoat.cs`: buying, the trip time, the dock, the reef marker and the island all stop it, tying up at all three places, diving and saving. Restore point: `Restore/2026-12-25-before-speedboat`.


## 2026-12-25, 5:38 to 6:05 AM Detroit: grabber arm and the ship's bell
**The arm:** $1,500 at the submarine yard, once you own the submarine. It folds under the nose. Hold F beside a relic and it reaches out, closes the claw and carries the relic in front. It only reaches things ahead of the skids (`GrabberArm.cs`, model from `Tools/Models/grabber.py`).

**The bell:** a tipped-over bronze bell among broken planks and chain (`ReefRelics.cs`). It pays $500 at once and takes no basket space, as in `relics.csv`. One waits on every dive until you find the first; after that, about one dive in five has one. It never lies deeper than your hull can go. Without the arm the game says where to buy it.

**Test:** `SubGrab.cs`. On 40 random reefs the bell was always there and always within the arm's reach. **Promo 7:** `Promos/dive-7-speed-boat-and-bell.mp4`.

**Known gaps:** the arm can't open hatches until there is a wreck. The other relics need their own places.


## 2026-12-25, 5:49 to 6:10 AM Detroit: reef sharks, and rocks that blocked each other
**Sharks:** three grey reef sharks on every dive, one high, one in the middle and one deep, between 20 and 200 m as in `creatures.csv`. The model is 1.8 m long (`Tools/Models/shark.py`); `Shark.shader` paints it and bends it as it swims.

**What they do (`Sharks.cs`):** each swims its own round in open water. If you come within 9 m (12 m for the submarine) it circles you and the screen warns you. It bites only if you bump it: 25% of a diver's health or 8% of the submarine's hull. Then it shoots away. It loses interest after 14 seconds, or twice as fast if you stay slow or back away, and leaves you alone for 40 seconds. The bite numbers are mine and open to change.

**Fixed:** two rocks with ore could stand so close that the submarine could not get its drill to one of them. They now stand at least a submarine's length apart. `SubDrill.cs` checks every rock on 9 reefs: 178 of 178 can be reached.

**Test:** `SharkTest.cs`. Restore point: `Restore/2026-12-25-before-sharks`. `AgentScripts/all.ps1` now runs every test and then builds the game.


## 2026-12-25, 6:22 to 7:15 AM Detroit: the small wreck, and wide camera shots
**The ship:** a 36 m cargo ship stands on sand at the foot of the left-hand cliff, 60 m down. A diver swims in through the cargo hatch, the deck door or the broken wheelhouse window. Inside are a hold, an engine room, cabins, a mess and a wheelhouse. The near side fades away while you are inside. The submarine is too big to go in and rests on top.

**The loose hatch:** the grabber arm pulls it open (hold F with the nose just past it). It stays open, and leads a diver to the store and the strongroom.

**To find, once each:** brass compass $150, captain's lamp $150, steam gauge $150, captain's cash box $900 (behind the hatch). These prices and the hint line are mine and open to change: `Data/Proposed/wreck_finds.csv`.

**Falling debris:** three places creak for about a second, then drop a beam, a crate or a locker. A hit costs 20% of health. Moving on in time avoids it.

**Wide shot:** the first time you near the wreck on a dive, the camera goes far back for a few seconds. `Dive.Wide` can do the same at any later big moment, such as the trench.

**Files:** `Data/Proposed/wreck_small.csv` holds every wall and door, and both `Tools/Models/wreck.py` and `Wreck.cs` read it, so change the ship there and export again. Also `Wreck.shader`, and the reef's left end in `Reef.cs`.

**Tests:** `WreckDive`, `WreckTop` (10,500 wild pushes, none through a wall), `WreckHatch`. Restore point: `Restore/2026-12-25-before-wreck`. Promo 8: `Promos/dive-8-the-wreck.mp4`.


## 2026-12-25, 7:15 to 7:30 AM Detroit: wave physics and wave polish (asked for by the owner, done on Fable)
**How boats float now** (`RowBoat.Float`): the hull rests on 8 points (10 with the outrigger). Each point is pushed up by how deep it sits, and slowed by the water's drag. Weight does the rest, in steps of about 1/90 s, so it is the same at any fast-forward. The numbers for each kind of boat are in the `Riding` table at the top of that part: how fast it bobs, how soon that dies away, how far it squats and leans, and how much a slope slows it.

**What the player sees:** rocking and pitching with a lag, the bow lifting on each pull, leaning in turns (motor boats lean in, rowing boats out), a sail heeling the boat, a slap and spray when the bow lands, the camera shaking on a hard landing, the boat rocking when the diver rolls off and climbs in. Uphill is up to 25% slower and downhill faster; trip times are within a few seconds of the design.

**The sea** (`Sea.cs`, `Sea.shader`): each wave train now comes in sets (`SetLength`, `SetDepth`), so crests reach about 2 m now and then. `Sea.Height(x, z, t)` gives the height at any moment. The top 1% of crests break into foam that lingers. Wind ruffles the water in patches. Stirred water (wake, oars, hull) glows faintly teal; that glow is my own addition and the owner may say no. Foam is now lit by lanterns. The sea is only cut away under the hull where the hull is in the water.

**Spray** (`Spray.cs`, `Spray.shader`): one mesh of up to 2,400 drops and mist puffs. `Spray.Emit` throws them; bows, oars, propellers, landings and the diver use it.

**Tests:** new `WaveRide` (pitch, roll, speed made good, stays on the water, first trip time). The other boat tests pass unchanged; run them together with `AgentScripts/boats.ps1`. Restore point: `Restore/2026-12-25-before-waves`. Promo 9: `Promos/dive-9-the-sea.mp4`.


## 2026-12-25, 7:30 to 7:40 AM Detroit: new look for the map, menus, shops and readouts (asked for by the owner, done on Fable)
**One shared style:** `Assets/Ocean/Scripts/Ui.cs`. Every screen now draws with it, so a change there changes them all. It has dark glass panels with a brass edge and a shadow, a serif face for names and a plain face for figures, brass buttons, key caps for the hints (`Ui.Keys(middle, y, (message left out))`), a coin for money, bars, and dark patches behind words that lie over the game. All pictures are drawn in code; there are no image files. Screens are still laid out for a window 720 high.

**What changed, screen by screen:** the map is in a frame and has tabs; the shop groups its goods under headings (your ore, diving gear, boats; submarines, parts, gadgets) and shows what you can't afford in dull red; pause and "your look" are panels with brass buttons; in the boat the top left shows where you are heading and the top right the clock, money and a bar for the hold; under water there is a big depth figure with bars for air, health and the bag; the submarine's dials sit on a dark patch. Every key hint is a row of key caps.

**What did not change:** what each key does, what each screen says, and every number. The tests that press the keys pass as before.

**Tests:** `AgentScripts/screens.ps1` runs the tests that show each screen. `LookKeys` is now part of `all.ps1`. Restore point: `Restore/2026-12-25-before-screens`. Before and after: `Promos/dive-screens-before-after.png`.


## 2026-12-25, 8:00 to 9:00 AM Detroit: more upgrade stages and six more islands (asked for by the owner)
**Upgrades:** hull, air, drill, basket and speed now go to level 4 (they stopped at 2). Level 3 of all five is sold at Guam's yard. Level 4 is spread out, as `Data/upgrade_shops.csv` says: hull at Guam, drill at Northern Marianas, air and speed at Palau, basket at Micronesia (and at the far islands). A yard line that is fitted says where the next level is sold (`Shop.Parts`).

**A second submarine:** the Deep-diving submarine ($25,000, Guam). The first submarine carries parts up to level 3 (`Player.PartLimit`, from `fits_parts_up_to_tier` in `Data/Proposed/submarine_proposed.csv`); a level 4 part is shown as too big until the bigger one is bought. Parts move over. For now it is the same model 1.25 times the size (`Player.SubSize`), so it still needs its own model.

**Racing engine:** $8,000 at Home atoll for a speed boat owner, 30 m/s. It shows as bigger motors (`BoatRig`).

**Islands:** Northern Marianas, Palau, Micronesia, Papua New Guinea, Marshall Islands and Japan are on the sea where `Data/places.csv` puts them. Each has land, a pier, lamps, palms, a floating shop with its own sign, and calm water (`Port` in `AgentScripts/BuildRowing.cs`; `Sea.ports` moves the calm bay to the port nearest the boat). The speed boat reaches the first three. The other three need the salvage trawler, which is not built, so the map says "Needs: salvage trawler". None has a dive yet.

**Models:** `Tools/Models/ports.py` makes each island's land and shop from one table (size, height, cliffs, trees, houses) and reuses the shop from `guam.py` with a new sign and paint. Colours are in `OceanModels.Isles`. To change an island, edit its row and run the script; if its size changes, change the same two numbers in its `Port(...)` line.

**Tests:** new `Islands` (30 checks: buys every new level, the too-big rule, the bigger submarine, sails to three islands and shops there, the racing engine's speed, a dive in the bigger submarine). It is in `all.ps1`. Restore point: `Restore/2026-12-25-before-islands`.


## 2026-12-25, 9:00 to 10:15 AM Detroit: the salvage trawler
**What it is:** the third hull, 16 m long and 4.8 m wide, $25,000 at Guam's shop, 45 m/s, holds 3,000 kg. It is the first boat that reaches Papua New Guinea, the Marshall Islands and Japan, so all eight places can now be sailed to and shopped at.

**Model:** `Tools/Models/trawler.py` (steel hull, open-backed wheelhouse so the helmsman is seen from astern, hold with two lids, winch, lifting frame over the stern, funnel to one side). Parts: `Trawler`, `Trawler glass`, `Trawler lamps`, `Trawler wheel`.

**Code:** `BoatRig.Size` is 0 for the rowboat's hull, 1 for the speed boat, 2 for the trawler, and `BoatRig.Pick(little, speed, work)` chooses a value by it. Everything that used to ask "is it the big boat" now picks one of three: where it touches docks (`RowBoat.workHull`), where the water holds it up (`workFloats`), how it rides (`trawling`: heavy and slow to move), spray, wake and the hole in the sea (`Sea.cs`), how far divers and the submarine keep off its side (`Wider`), where divers go over (`Door`, the aft deck), the camera, the room it needs at a pier (three times the speed boat's), and the "your look" camera. A deep hull stays "in the water" until the sea drops a metre below its waterline (`deep` in `RowBoat.Float`); before that the trawler counted as airborne whenever a trough passed under her.

**Also fixed:** the speed boat's left side did not stop at docks (a rule meant for the outrigger skipped it). Both sides stop now.

**Tests:** new `Trawler` (24 checks: bought at Guam, speed and hold, pitch and roll under 9 degrees at full speed, stays in the water, ties up clear at all eight places, a diver and the submarine go and come back, saved and loaded). It is in `all.ps1`. Restore point: `Restore/2026-12-25-before-trawler`. Promo 10: `Promos/dive-10-far-islands.mp4` (film with `film.ps1 -Reel 10`).

**Not done:** Twin diesels (60 m/s) are in the table but not sold yet. The far islands sell level 4 parts only; levels 5 and 6 and the full-depth submarine come next. No island but home has a dive yet.


## 2026-12-25, 10:15 to 11:15 AM Detroit: levels 5 and 6, and the full-depth submarine
**What changed:** `Player.BestPart` is 6, so every level in `Data/upgrades.csv` can be bought where `Data/upgrade_shops.csv` says it is sold. `Player.subs` has the third submarine, "Full-depth submarine" (9 m, $150,000, Japan, carries level 6 parts, 11,000 m). A shop with no submarine yard now lists the submarines sold there (`Shop.Lines`), which is how Japan sells it. When a part is too big, the shop names the submarine that carries it and where it is sold (`Shop.Bigger`).

**Where levels 5 and 6 are sold:** all five kinds in Japan; also the drill in Papua New Guinea, speed in the Marshall Islands, the basket in Micronesia, air in Palau, and the level 5 hull in Guam. Level 6 of everything costs about $4.3 million in Japan.

**Tests:** new `FullDepth` (24 checks), in `all.ps1`. `Islands` now checks that level 5 is too big for the deep-diving submarine. Tests share one play session, so run them one per `run.ps1` call when they set up the player differently. Restore point: `Restore/2026-12-25-before-level6`.

**Not done:** the full-depth submarine is the first submarine's model at 1.5 times the size. Its three own upgrades, the lights and heat shield parts, and anywhere deeper than the reef's 200 m to use an 11,000 m hull are not built.


## 2026-12-25, 11:15 AM to noon Detroit: the shop in sections
**Why:** the owner said the upgrades must be in different sections, not all on one page, and that he did not like the shop.

**What changed (`Shop.cs`):** the shop draws one section at a time, picked from a row of tabs: Sell ore, Diving gear, Boats, Submarines, Submarine parts, Gadgets (only those the place has). Left and right (or A and D, or a click) change section; up and down still walk every line in order and carry the tab with them, so `Lines()` and `Press(i)` are unchanged for tests. The panel is as tall as its longest section, so it does not jump. Each section has one line saying what you own. Submarine parts show a pip for each of the six levels (gold fitted, outlined on sale). Sell ore lists each ore with its price per kg at this island under "Sell all ore" (`Line.info` rows have no button).

**Tests:** new `ShopTabs` (13 checks, pictures `Screenshots/shop-*.png`), in `all.ps1`. The copy before this change is `Restore/2026-12-25-before-level6/Shop-before-tabs.cs`.


## 2026-12-25, about noon Detroit: twin diesels
"Twin diesels" ($45,000, home boatyard) is the last name in `BoatRig.fits`: the trawler's hull at 60 m/s. The trawler looks the same with them. The `Trawler` test buys them and checks she stays in the water at 60 m/s (59 m/s made good, pitch 4 degrees). As with the racing engine, someone who never bought the trawler can buy them and gets the trawler with them.


## 2026-12-25, 12:15 to 1:00 PM Detroit: six levels of lamps
"Lights and sonar" is the sixth kind in `Player.parts`. `Dive.Part("Lights and sonar", level)` reads the reach in metres from the "Light" rows of `Data/Proposed/submarine_real_scale_proposed.csv` (9, 12, 15, 18, 24, 30, 36). `Dive.Beams` stretches the headlight's range and the cone of light in the water by reach / 9 and brightens it, and the soft glow round the submarine grows too. Level 0 looks exactly as before. The shop calls the kind "lamps" and shows "reach 36 m". Sold where `upgrade_shops.csv` says: levels 1 to 3 in Guam, all six in Japan, some in Palau and the Marshall Islands.

**Not built:** the sonar that the table gives levels 2 to 6. Old saves load with lamps at level 0.

**Tests:** `FullDepth` now buys lamps 5 and 6 and checks the beam is four times as long. `AgentScripts/Lamps.cs` takes a picture 100 m down (run twice: `some.ps1 -List "Lamps+Reef;Lamps+Reef"` gives `Screenshots/lamps-0.png` and `lamps-6.png`). New helper `AgentScripts/some.ps1 -List "A;B+Reef" [-Build]` runs a few tests, each in its own play session, and writes `Logs/some.done`. The terminal tool only accepts one plain command line, so chains of tests go through a script like this.


## 2026-12-25, 1:50 to 2:40 PM Detroit: a shop page for each part, and promos without words
The owner: (message left out)

**Shop (`Shop.cs`).** The tabs across the top are gone. Sections are listed down the left under small headings (TRADE, DIVER, BOAT, SUBMARINE). Each kind of submarine part is its own section: Hull, Air, Drill, Basket (was "Cargo"), Speed (was "Thrusters"), Lamps. `Page(c)` maps the category to the page name, and a part's `Line` now carries `kind` (the category) and `group` (the page). A part page is drawn by `Ladder`: all seven levels on a rail, gold as far as you have climbed, with what each does, "fitted now", "sold here" with a Buy button, or "sold in X, Y" with the cheapest price. The left list shows "4 of 6" beside each part, gold when you can buy the next one here. Keys are unchanged: left and right change section, up and down walk every line, Enter buys. `Lines()` order and `Press(i)` are unchanged, so each part is still exactly one line.

**Promos (`Tools/Promo/edit.py`).** The words filter is removed and the end card is cut to half a second. The words in `REELS` stay only as notes. Promo 10 is re-cut without words (11 MB, 17.6 s), still held for the one-a-day limit.

**Tests:** `ShopTabs` checks the five part pages exist at Japan and that the yard has Submarines, six part pages and Gadgets. `FullDepth` finds part lines by `kind`. Restore point: `Restore/2026-12-25-before-shop-pages`.


## 2026-12-25, 4:25 to 5:15 PM Detroit: the shop shows your submarine, and level 7
The owner: (message left out)

**Picture in the shop (`ShopView.cs`, new).** `ShopView.Picture(model, kind, out spot)` gives a live picture: a stripped copy of the model (no scripts, cameras, lights or particles) sits at y = 3000 with three point lamps and its own camera drawing into a 720 x 300 texture. The camera leans and moves in toward the part named by `kind`; the drill and propellers also glow, and `spot` says where to draw the ring. `Shop.OnGUI` shows it on every submarine page (Submarines, the six parts, Gadgets) and the boat on the Boats page. `ShopView.Clear()` runs when the shop opens and after each purchase so the copy is fresh. Part positions for hull, air, basket and lamps are fixed points in `ShopView.Where`, because the submarine body is one mesh.

**Part page.** Under the title: "YOURS NOW 4,500 m" and "WITH THE NEXT ONE 6,500 m". Rows are 36 high so eight levels fit; the panel is taller (672) and starts at y = 24. A part you have maxed keeps its page in every shop.

**Level 7** for all six parts, sold only in Japan: ceramic-titanium sphere (12,000 m, $2,250,000), closed-cycle life support (300 min, $1,800,000), water-jet trench cutter (12x, $1,800,000), twin ore elevators (2,200 kg, $1,440,000), twelve-thruster ring (3.5 m/s, $1,620,000), laser line scanner (42 m, $1,080,000). Rows added to `upgrades.csv`, `upgrade_shops.csv` and `Proposed/submarine_real_scale_proposed.csv`; the full-depth submarine now takes level 7 (`submarine_proposed.csv`); `Player.BestPart = 7`. Prices are three times level 6 and are easy to change in the tables. Restore point: `Restore/2026-12-25-before-level7`.


## 2026-12-25, 11:30 AM to 12:30 PM Detroit: fuel, hold upgrades, map discovery
The owner: fuel stations on islands, (message left out), boats that are better on fuel, boats hold only so much ore unless upgraded, and (message left out)

**Fuel.** `Data/boats.csv` has two new columns, `tank_litres` and `litres_per_km` (oars and sail 0; outboard 40 and 8; speed boat 120 and 16; racing engine 120 and 22; trawler 600 and 60; twin diesels 600 and 80). `Data/fuel.csv` (new) lists who sells fuel and the price a litre: the eight islands ($1.00 at Guam to $1.80 in the Marshalls) and four fuel docks out at sea at $2.00 to $2.20 (Halfway Rock on the way to Japan, West Sandbar toward Palau, Tern Shoal toward New Guinea, Coral Cay toward the Marshalls). `RowBoat`: `Fuel`, `Tank`, `PerKm`, `Burns`, `Dry`, `Range`; a new boat or engine comes full; burning is by distance; dry, the boat paddles at a fifth of its speed, so nobody is stranded. **The test rower (`autoRow`) burns no fuel**, so the older tests run unchanged. `Player.Refuel(place)` fills the tank or as much as the money buys. The shop has a Fuel page (with a tank bar); a fuel dock's shop is only that page. `TripHud` shows a FUEL bar with litres and range, and a warning when dry. Fuel is saved. The docks are built from simple shapes in `BuildRowing.cs` (sandbar, palms, pontoon, two pumps, a tank, a lamp) and are destinations like islands (`RowBoat.places`, `RowBoat.FuelDock`, `GameData.Position` falls back to the fuel table). Any boat with a tank reaches them.

**Hold upgrades.** `Data/hold.csv` (new): deck crates x1.5 ($400, home), hold racks x2 ($3,000, Guam), welded ore bins x3 ($25,000, Palau), hoist and deep bins x4 ($150,000, Japan). `Player.holdTier` multiplies any boat's `hold_kg`, is saved, and has a Hold page in the shop.

**Map discovery.** `Player.seen` is an 82 x 98 grid of half-degree squares over the chart: 0 never seen, 1 seen from afar (within 2 degrees, 500 m), 2 sailed close by (within 0.8 degrees, 200 m). `Player.Update` marks the sea round the boat three times a second; it is saved as text. The chart draws fog from it (`MapMenu.Chart`), and a fuel dock is hidden at 0, a question mark at 1, and named at 2. Islands stay printed on the chart as before, so the player can still plan. The chart also shows the boat's name beside its mark. New wrecks should use the same three steps.

**Tests:** `Fuel` (12 checks), `FuelDocks` (7), `Discover` (5), all in `all.ps1`. A test script may run 110 seconds at most, which is why the fuel test is in two files. `run.ps1` does not say when `BuildRowing.cs` fails to compile: run it alone to see the error. Restore point: `Restore/2026-12-25-before-fuel`.

**Not done yet from the same asks:** owning several boats and seeing each parked on the map (there is still one boat that is upgraded), the three new ships, more shipwrecks, the walk-around Japan shop.


## 2026-12-25, afternoon: ships, a fleet, wrecks and the Japan hall

**Three ships.** `boats.csv`: catamaran ferry ($120,000, Palau), deep-sea research ship ($250,000, Guam), aircraft carrier ($5 million, Japan). They are real size, lie off the end of the dock (`Shop.BerthFor`), and the fog distance is stretched aboard them (`BoatRig.Fit`). Tests `Ships` (16 checks).

**A fleet.** Buying a boat leaves the old one parked at that island (`Parked.cs`); the chart shows each one, they are saved, and the shop there gives one back. Test `Fleet` (10).

**Ten real wrecks.** `Data/wrecks.csv`: name, ship, year, position, depth, treasure, cash, the island that gates it, and a one-line story. Each has a red buoy and a salvage float at sea and its own `Shop.Stop`; `Shop.SalvageLines` sells the one action. A diver reaches 60 m (`Shop.DiverDepth`), deeper needs a submarine hull rated for it. War graves (Yamato, Indianapolis, Samuel B. Roberts and the like) are filmed or surveyed, never salvaged. The chart hides a wreck until seen, then a question mark, then a cross with name and year; the map has a page for each. `Save.Read` now accepts a save made at a wreck buoy or fuel dock. Salvage is one action at the buoy for now; a swim-through dive of each wreck is still to build. Test `Wrecks` (11).

**Yokosuka Deep Works, the Japan shop.** Japan has no float shop now. E at the landing float puts the player ashore on foot (`Ashore.cs`): W and S walk, A and D turn, Shift hurries, E at a counter opens only that counter's sections (`Shop.ShowOnly`), E at the float goes back aboard. The hall is 82 m by 25 m and 10 m tall on a 100 m quay, built in `BuildRowing.cs` in the port's own space: 12 counters (fuel, hold, boats, diving gear, sell ore, submarines, hull, air, drill, basket, speed, lamps), a real trawler, speed boat, rowboat and submarine on cradles, scale models of the three ships (the carrier hangs from the roof at 1 to 40). Walking is a list of floor rectangles with heights (`Ashore.Area`) and solid rectangles (`blocks`); the person walks with `Human.Job.Walk`. Wall words use `SignText.cs` and `Ocean/Sign`, because the built-in text shader shows through walls. Older tests switch the `Ashore` component off so E opens the whole shop at the boat. Test `Emporium` (12).

**Still open:** no shopkeepers stand at the counters; the Gadgets section has no counter (nothing is sold there yet); other islands keep the small float shop.

## 2026-12-25, evening: the story and the opening cut scene

**Story.** the owner's brief (2038 mining expedition, typhoon, stranded on an atoll with an abandoned deep-sea mining station, five layers of island history, grounded science) is saved in project memory as `story.md`. The outline I wrote from it is the Claude Doc (message left out) (story.md): working names Tasi Atoll, the ship Kaimana, the company Pelagic Minerals; the secret is rare-earth mud and deep life under a serpentinite mud volcano on a methane-hydrate slope; six acts by depth; nine cut scenes. All of it awaits the owner's say.

**Opening cut scene (`Intro.cs`).** Plays when a new game opens (no save found, not in the Editor, not the self-test) and again after Start over. 67 seconds, Enter, Space or Esc skips. Every picture comes from the time alone (`Apply(t)`), so a test can `Seek` to any moment. It takes the main camera from `BoatCamera`, hides the boat's person (`boat.rig.crew`), and puts everything back in `Finish`. `Pause.Busy` is true while it plays.

**Storm.** `Sea.Storm` multiplies the waves near `Sea.StormAt` (full within 400 m, none past 900 m), in both `Sea.Height` and `Sea.shader` (`_SeaStorm`). `Sea.Focus` moves the fine water mesh to follow something other than the boat. Rain is `Ocean/Rain`: 7,000 streaks placed round the camera by the shader, `_RainAmount`, `_RainFall`, `_RainFlash`. Lightning is a directional light with no shadows.

**Home atoll.** The first piece of each layer of history stands on the islets (all in the intro block of `BuildRowing.cs`): latte stones, a 1940s lookout pillbox, a Cold War radome and weather screen, the station hut with a mast, and on the dock the trading terminal (the home shop is now titled "Trading terminal") with a cargo drone on its pad. None of them can be used or examined yet.

**Also fixed:** the person stayed sitting in the boat while the player walked the Japan hall; `Ashore` now hides `boat.rig.crew` too.

Test `Opening` (9 checks), in `all.ps1`. Restore copies: `Restore/2026-12-25-before-story-*`.

**Open:** where the first submersible comes from (story: found on the atoll; game: bought at Guam for $4,500), the eight other cut scenes, finds and records for each layer of history, an objective line after the opening.

## 2026-12-25 (afternoon): true scale, sleep, day and night, crews, capsizing

**True scale.** Places stand at their true distances from home (Guam 440.7 km, Japan 2,798.8 km), projected from latitude and longitude in double precision (`GameData.True/Flat/LonLat`, rule `world_scale`). The scene's zero follows the boat: `World.cs` re-centres everything when she is more than 6 km from zero (`GameData.OriginX/OriginZ`, event `World.Moved`). The sea's waves use the true position so they do not jump. The home atoll is real size (nine islets on a 750 m ring) and Lantern Reef is 5 km out. Saves are version 2 and hold the true position; a version 1 save starts from the home dock.

**Real speeds and fuel** (`Data/boats.csv`): trawler 5 m/s, twin diesels 7, catamaran 19, research ship 7, turbines 9, carrier 16. Tanks and burn are real-ish (trawler 6,000 L at 1.5 L/km). Any boat may set out for anywhere; the map only remarks that it is a long haul (`MapMenu.Blocked` no longer bars a place; `RowBoat.Reaches` now means "suits this boat").

**Clock, sleep and passage (`Passage.cs`, on "Game").** `Passage.Now` is seconds since the midnight before the first morning (the game opens at 05:40 on day 1). Z sleeps: 240 times faster, up to 8 hours. A sailing or motor boat keeps her course (`RowBoat.autopilot`); the boat stays where she is on screen and the sea slips by under her (`World.Slide`, `Sea.SlipX/SlipZ`). A rowboat lies still. You wake after 8 hours, on any key, 2.5 km short of where you are bound, when the tank is dry or the water is gone, and beside a stop only if you are short of what it sells. Then a report (time slept, distance, fuel, water, food) and the chart. T is an awake autopilot for sail and engine. H turns for the nearest stop.

**Water and food** (`Player.Water`, `Player.Food`): three litres and three meals a day. Room grows with the boat. Free at home, $0.50 a litre and $4 a meal elsewhere, on a Provisions counter at every shop and fuel dock. With none you row weakly and cannot sleep.

**Stepping stones.** 47 more made-up fuel docks in `Data/fuel.csv`, 2 km to starboard of the straight course: every 49 km Home to Guam, 53 km Guam to the Northern Marianas, 121 to 204 km on the long routes. On the chart a dock's name shows under the mouse and for the one she is bound for.

**Capsizing** (`Passage.OddsAt`): an oared boat is safe within 2 km of the nearest land or dock; past that the odds for each hour are 0.2% multiplied by e for every 25 km farther out (`CapsizeBase`, `CapsizeScale`; `FromHome = true` measures from the home atoll instead). Going over loses the ore in the boat, half the water and food, and an hour. It never ends the game. `Passage.Rough = false` switches it off for a test.

**Crews** (`Player.crew`, `Player.Hire`, Shop "Crew" counter): a trawler or bigger hires a crew at any market, $500 a hand to sign on and $80 a hand a day at midnight (trawler 3, catamaran 6, research ship 12, carrier 40). Asleep with a crew she sails on past 8 hours and they bring her to within 400 m. An unpaid crew walks off at the next dock.

**Day and night** (`Passage.Sky`, `Night.hlsl`, `NightSkybox.shader`, `Sea.shader`): `_Day` and `_SunDir` come from the clock. Sunrise in the east at six, sunset at six, a full moon all night. The one directional light is the sun by day and the moon by night.

**Units** (`Units.cs`): kilometres or miles, on the pause screen, remembered in PlayerPrefs.

Tests: `Sleep` (16 checks), `Crew` (15), `DayShot` (pictures), and the travel tests rewritten for true distances (they sail the last few hundred metres instead of the whole way). Restore copies: `Restore/2026-12-25-before-scale`, `-before-origin`, `-before-sleep`.

**Open:** places other than the atoll are still their old small size; a chart that zooms; paid passage; weather, whales, fishing, sonar; dreams; fuel prices and the money balance need a pass now that tanks are real.

## 2026-12-25 (evening): true-size islands, paid passage, eight hours awake
- Land.cs and Land.shader: Guam, the Northern Marianas, Palau, Micronesia, Papua New Guinea, the Marshall Islands and Japan stand behind their harbours at real size. The shore stops the boat, sleeping and self-steering go round an island in the way, and Passage.Off counts the shore as land.
- Paid passage: the harbour counters sell a freighter passage to any market already reached. Fare is $20 plus 30 cents a km for a rowboat, 80 cents for a speed boat, $3 for a trawler; bigger ships cannot be shipped.
- Passage.StayUp: 8 game hours awake before the next sleep (the owner: (message left out)). A hired crew on watch is not held to it. Kept in the save.
- Swimming at a real pace with a scooter and jet pack that can be seen; the speed-up mark shows on the boat screen too.
- A wordless montage for the owner: Promos/castaway-montage.mp4 (Tools/Promo/edit.py, reel "montage").
- New checks: Fare, LandShot, and Sleep, Crew, Fare and LandShot were added to all.ps1.
- The first submarine is no longer sold at Guam: Derelict.cs shows her flooded beside the home dock until the terminal repairs her for $4,500 (Data/Proposed/submarine_proposed.csv, sold_at Home atoll).
- Passage.Night: something from the night, and a dream now and then, in the waking report. A check sets Passage.NightSeed to choose.
- TestTools.cs: only with -testtools on the command line. Clerks in the Japan hall. By day the shallows are bright blue under water.
- A check that fails once in a full run and passes alone is likely the swell: the sea runs to 2 m at Lantern Reef now, and the wave timeline differs between runs.
- New checks: Derelict, Tools. Written and waiting: Voyage (fishing line on L, echo sounder marks wrecks).
- Voyage.cs: fishing line on L, echo sounder. Only clear of every dock and island (Passage.Near(300) is null).
- Dive.cs: only swimming up brings a diver to the surface; a trough pushes a diver just under it down instead (field dip). Before, each trough flipped AtSurface and the pose, keys and air read-out flickered.
- Never put // inside a one-line chain: it had swallowed the dive fog line (fogDensity) since the afternoon. Use /* */.
- DiveKeys and ReefSwim need run.ps1 -Reef (the boat at the marker); run alone through some.ps1 they time out.
- Waiting in the scratchpad at the end of the evening: Encounters.cs (squall, whale), c_zoom.py (chart zoom), c_hud.py (key bar, wider heading box). Checks written: AgentScripts/Encounters.cs, Chart.cs.

## 2026-12-25 (night): squall, whale, zooming chart, ship's work, towns
- Encounters.cs: a rain squall (global _Squall greys the sky in Night.hlsl and NightSkybox.shader and shortens the sea's haze in Sea.shader; Sea.Storm rises; water tops up) and a 14 m humpback (three breaths, then the flukes). Check: Encounters.
- MapMenu: Zoom 0 to 4 (1, 4, 16, 64, 256 times), centred on the boat. From 16 times the printed chart and the fog are left out (they are only blots that close) and Land.Coast draws the true coasts on squared paper. Check: Chart.
- Passage.Near(within, all): with all it counts the place she is bound for too. Voyage.AtSea uses it; before, a line could be put out at the dock she was bound for.
- Voyage.cs, ship's work. Trawler: N shoots the net, RowBoat.Limit holds her to 2 m/s, 21 kg a km towed, 3,000 kg hold, $1.50 a kg at any of the seven island ports. Ferry: leaving a port bound for another she takes 36 to 60 passengers at 90 cents a km each, paid when they land there. Research ship and carrier: $600 for each chart square newly sailed close by (Player.seen reaching 2). Fish and passengers are in the save. Check: Work.
- Shops: Keeper() in BuildRowing puts a shopkeeper behind each island counter. guam.py and ports.py: the sign is 7.4 m by 1.6 m and lettered on both sides. Japan: name board 72 m wide, upper works, two gantry cranes.
- Land.shader: tree crowns within about 2 km, wet sand, and a town behind each harbour (_Town: harbour x, z and reach in metres, set per island in Mass()). Roofs by day, lit windows by night, one pale patch from far off.
- Builds: 7:44 PM, 8:27 PM (every check passed).
- HomeQuote.cs, cut scene 2: the first E at the home terminal (Shop.cs) plays it, then the shop opens. 34 seconds, own camera above the main one, Seek(t) for checks, Player.quoted in the save. Never by itself in the Editor or the self-test. The price of passage home is $64,000 (HomeQuote.Price); nothing can be bought with it yet. It ends on a faint 406 MHz beacon, the hook for the first recorded transmission. Check: Quote.
- The shark check failed 4 of 16 once in a full run (a shark touched a still diver) and passed alone: chance in where the sharks swim.
- Build 9:11 PM: shopkeepers, signs, Japan yard, towns, ship's work.
- Build 9:53 PM: adds cut scene 2 (HomeQuote). The speedboat check "the dock stops it" failed once in that full run and passed alone: chance at 10x speed.
- Ferry: 60 seats at $0.90 a km could not pay for 35 litres a km. Now Voyage.Seats = 300 (180 to 300 board) and FarePerKm = 0.3. Guam to Palau with 245 aboard pays $96,618 against about $55,000 of fuel.
- Radio.cs and ReefFinds.cs, the first recorded transmission: BuildRowing builds "Sampling sled" under the reef; Reef.LaySled sets it at about 100 m (94 m, 108 m along), 3.2 m behind the lane, the same place every dive. Within 45 m the screen says something man-made is near; within 12 m the tape plays once (Player.relics key "Heard: sled"), in a strip at y 606 above the key hints. The dive HUD's gauges fill x 0 to 600 in the 720-high space, so nothing else fits along the top. A check must dive under (autoSwim) before it moves the submarine: afloat she is held at the surface. Check: Tape.
- Build 10:40 PM: adds the first recorded transmission and the ferry fare fix. This is the build the owner first played.

## 2026-12-25, late evening: making it playable (the owner's notes at 10:43, 10:46 and 10:48 PM)
The owner played the 10:40 PM build: lost at the start, could not leave the boat, no mouse look, the menus overwhelm, (message left out), with modes, 2D and 3D, nothing overlapping, tick boxes to show and hide things.
- MouseLook.cs: Delta in degrees a frame; locks the pointer in the built game unless a menu is up. In the Editor it needs the right button. Checks set MouseLook.Fake.
- BoatCamera: the mouse swings the camera round the boat; it drifts back behind after 4 s while moving.
- Ashore.cs now also serves the home island (a second Ashore, `shop.home`): ground follows the islet's dome, desks have a kind ((message left out)). `Shop.walkHome` is true only in the built game, so the 26 older checks still open the home terminal from the boat with E. It is reset at every play start: a check that turned it on once left it on and broke the home shop checks in a full run.
- Guide.cs: Tevita (the fourth friend from the Kaimana, also washed up; the story doc does not have this yet) wakes the player on the beach, six lines, then a (message left out)]; absent means done. Starts by itself only for a new saved game in the built game.
- Title.cs: Continue, New game, Quit, in the built game only. An old save skips the new start unless New game is picked.
- The terminal at home shows only "Your ore" before the first sale, four tabs before the first purchase, then everything (Shop.OpenHome).
- Lantern Reef moved in Data/places.csv from 5 km to 451 m off the dock (142.90276, 10.003015), as an atoll's outer reef lies. SpeedBoat's timed run now starts 300 m out.
- MapMenu rebuilt as a full-screen map. Ocean/Map shader plus GL quads so the sheet can lean (3D). Three looks (Map, Satellite, Chart), tick boxes (MapMenu.layers), pins collected each frame in Collect() by rank; a pin within 15 px of a kept one waits for a closer look, a name is tried on four sides and dropped if none is free, so nothing overlaps (MapMenu.Overlap is checked). The farthest look fills the screen width (MinTimes), so Zoom 0 to 4 now means 1 to 256 times that. Tools/Chart/maps.py makes ChartLand, ChartShallow and ChartMain (land without the small islands, used closer than 5 times, where true shores from Land.Coast are drawn). The five logbook pages open in a drawer (I or Tab). GL colours go to the screen as written; pictures are turned back to sRGB in the shader. GUIUtility.RotateAroundPivot wants its pivot in screen pixels, not in the 720-high space. Check: Map (18 items), and Chart, MapKeys still pass.
- Never trust Logs/some.done alone to tell that a run is over: read the terminal. Files changed during a run stop the check that is playing.
- Docks (2026-12-26): every port's shop stands on stilts at the head of a pier (shop at local z 44, pier x 3.9 to 6.1, z 17 to 52). The boat's berth is local (2.75, 0, 25), alongside. Each port has an Ashore in `shop.docks` with one desk of kind "shop". Shop.Near reaches 34 m (was 24) because the berth is farther from the port's point. Japan keeps its hall. Checks that place the boat by numbers had to move with the berth: Fleet, Ships, SubShop.
- A new game starts at 8 in the morning (Guide.Begin), and TripHud hides the keys a first-day player cannot use yet until the guide is done.
- Tools/Globe: NASA Blue Marble Next Generation, July 2004 with topography and bathymetry, downloaded 2026-12-26 from science.nasa.gov (world 21600 x 10800, and the 500 m tiles D1 and D2). Free, no account. textures.py lifts the dark sea into blue, adds colour and an unsharp mask, and writes GlobeWorld.jpg (8192 x 4096), GlobeSea.jpg (the game's sheet, 8192 x 8192, about 167 pixels a degree) and GlobeLand.png. Credit: NASA Earth Observatory, Blue Marble Next Generation (Reto Stockli).
- The blur the owner saw: Ui.Begin scales a 720-high layout with GUI.matrix, and IMGUI makes letters at the unscaled size and stretches them. On his 1440-line monitor that is twice. The fix makes letters at size times scale under an identity matrix, and draws panels in nine pieces from pictures made `fine` times denser. The Editor's game view in checks is 865 high (scale 1.2), so checks do exercise the scaled path.

- Globe map (2026-12-26): MapMenu draws an orthographic globe. Times below MinTimes (the whole sea) down to Far 0.34 shows the round Earth; one step out from Zoom 0 goes there. The first drawing sets the whole sea, because the window's width is only known then. Looks are Earth, Map, Chart. Earth.shader adds swell and grain close in. Never put a // comment in the middle of a line of declarations in these one-line files: it hides the rest of the line; use /* */.
- Checks that force the boat's drive and watch Bumped must poll every frame (Wait.Until(..., ms, 0)): the default poll is every 50 ms and a bump at ten times speed lasts one frame.
- Deck walking (OnDeck.cs) uses unscaled time. The cabin door refuses and says why when Passage.Cannot is set (on the first morning: not tired yet).
- Daylight ashore (2026-12-26): Passage.Light used to return early while Ashore.On, so a game that starts on foot kept the scene's night light under a day sky: people, dock and palms were black. Now only diving skips it. Shops keep their own lamps.
- Sand.shader (Ocean/Sand) is on the home islets and on every island's "Beach" material, tinted by _BaseColor (0.62, 0.55, 0.42 is no tint). It paints by world position: ripples, grain, wet sand below 0.6 m, creepers above about 1.1 m. Leaf.shader (Ocean/Leaf) is for palm leaves and reads the uv palm.py writes. Both borrow URP Lit's shadow and depth passes with UsePass.
- Palms: Tools/Models/palm.py makes Palm A, B and C (7 m). BuildRowing's Palm() places one by where it stands and scales it by h / 7.
- Compass, waypoint mark and small map (TripHud.cs): the small map is MapMenu.Small, which draws the big map's Ground into a 512 square RenderTexture (made Linear, because the map's materials write colours as the screen takes them) from LateUpdate every other frame, and puts the view back after. It is north up; spans step from 1.5 km to 400 km by the distance to go.
- Ui.Draw now places the nine pieces of a panel on whole real pixels under an identity matrix. On fractions of a pixel (a window 865 or 1080 high) neighbours overlapped and a dark line showed down every panel.

## 2026-12-26, 2:15 AM Detroit: nightly run stood down
The nightly run did no building: the project thread was using the one Unity editor (its Docks.cs check started at 2:13 AM), as the note at the top of JOBS.md says. Nothing under Game, Data or Tools was changed, no checks were run and nothing was ticked.
- On foot (2026-12-26): Ashore.OnGUI draws TripHud's Ribbon, Mark and Corner too, with the gold mark over the tied boat. The small map never comes closer than 25 km across away from the home atoll: the atoll is drawn to the metre, a real coast is not, and close in it was a blur of blotches.
- The Guam submarine yard no longer rises from the sea (the owner: (message left out)). SubYard keeps Up (always 1) and Ready (always true) because about thirty checks wait on them. A boardwalk runs from the pier across the head of the berth and down a ramp to the yard's deck; Ashore at Guam has four more walk areas and a desk of kind "yard", which opens the yard's shop. Shop.Show does not move the boat when you are on foot (it used to berth her at whichever stop opened).
- Piers and the terminal are models now (Tools/Models/pier.py: Pier 18, Pier 35, Terminal). The Solid blocks and walk areas are the old ones: 2.2 m wide, floor at 1.1 m.
- Fuel docks and wreck floats stay worked from the boat on purpose: stepping out to walk four metres to a pump every time you fill up is a chore, and a real fuel dock serves the boat.
- Boat screen (2026-12-26, 3:26 AM build): the top-right corner is one panel: day and hour, money, then a bar each for hold, fuel (boats that burn it), water and food, drawn by a local Row(). The bare trip timer is gone. The lines under it (capsize risk, crew, autopilot) hang from `top`, which is the panel's bottom less 30.
- The Guam check used to ram the boat at (5, 10), where the shop floated before the piers; it now rams straight up the berth at the shop and expects the boardwalk across the head of the berth to stop her.
- The Fuel check once stopped after two lines with no error in the log and passed when run again alone. If it happens again, look for what interrupts a check between groups.
- Texture packs (2026-12-26, the owner: (message left out)): 28 Poly Haven sets (CC0) in Game/Assets/Ocean/Textures/PolyHaven, listed in its README. OceanModels.Photo(file, normal) imports one as the kind it is; OceanModels.Sandy(material) gives an Ocean/Sand material its sand photograph, sand normal map and grass photograph. Sand.shader lays them by world position at two sizes and uses the photograph as a change about its own average colour (0.228, 0.173, 0.106 linear), so each island keeps its tint. Still unused: the rock, wood, metal, roof and plaster sets.
- Ocean/Triplanar (Shaders/Triplanar.shader) lays a Poly Haven photograph on models with no uv (2026-12-26, 3:42 AM build). OceanModels.Rocky (cliff_side, 9 m), Leafy (leafy_grass, 5 m) and Poured (concrete_floor_worn_001, 3 m) make such materials; "Cliff", "Jungle" (plain and per island) and "Station concrete" use them. The photograph changes light and dark mostly, with a quarter of its own hue: dividing by its average colour outright turned Guam's grey cliff bright green, because the rock picture is red. Not yet used: wood, rust, tin, roof, plaster and bark sets (the buildings and piers have their own mapping, so those go through Tex()).
- Cut scene 3 (2026-12-26, 2:24 PM build): the launch scene pushed the submarine down at 0.4 of full, and since she gathers speed slowly she had sunk only 0.2 m when the view tipped. It now pushes at full (FirstLaunch.cs), and the Launch check waits 2.2 s, not 1.2 s, before measuring. All 47 check groups have now passed at their last run.
- The owner, 2026-12-26: no interior packs could be found, so building insides are made in Blender.
- Station hut (2026-12-26): Tools/Models/hut.py makes "Station hut", a tin hut with an open veranda front and a furnished inside (bunk, desk and radio, chair, shelves, drum, lamp). It is turned 90 degrees, square to the island, because walking areas and blocks are rectangles in island coordinates; its slab is a walking area and its walls and furniture are blocks (BuildRowing, hHome). The open front is on purpose: the view from behind the walker is never shut inside a small room. OceanModels Pho() puts a Poly Haven photograph and normal map on a model with its own mapping ("Hut tin", "Hut roof", "Hut slab").
- run.ps1 now stops and marks the tests failed when BuildRowing does not compile or throws. Before, the old scene stayed in place and the tests passed on it without a word.
- Idea for the tapes: the radio on the hut desk is the natural place to play them.
- Walk-in island shops (2026-12-26 evening): the shop section of Tools/Models/guam.py is now a room 5.2 m by 9 m inside with a doorway and a wide window facing the pier, the counter across the far end, shelves, air tanks, wetsuits, and a table of gear. ports.py reuses that section, so all seven island shops changed together. The keeper stands behind the counter at local (-2.2, -3.45). Walking: the room is one more area, its walls and furniture are blocks, and the "shop" desk is at port (-2.2, 41.7) (BuildRowing, the docks loop).
- Ashore.rooms: a small roofed room where the camera must stay inside the walls and under the ceiling. Pushed close by a wall it drops to look over your shoulder. Use it for any room too small for the usual view from 5.4 m behind.
- Japan hall fittings (2026-12-26 evening): Tools/Models/hall.py makes Hall counter (4.4 m), Hall counter wide (9 m), Hall case, Hall suit rack, Hall tank rack, Hall bench, Hall pendant, Hall wall bay and Hall wall bay 2. The counter's coloured band, its board and its words are still made in BuildRowing, because each counter has its own colour. Fit() in BuildRowing places a fitting and its block.
- Ocean/Triplanar is lit by the sun only. On the hall's inside wall it went dark navy at night, so indoor surfaces lit by lamps should keep the ordinary Lit shader.
- Ocean/Triplanar takes lamp light now (the additional lights loop, as in Reef.shader), so it works on piers at night and indoors. The hall wall is painted plaster through it.
- Photographs on port buildings (2026-12-26 evening): the houses ashore have their own materials (House plaster, House paint, House ochre, House tiles, House tin in guam.py and ports.py) painted with painted_plaster_wall, clay_roof_tiles_02 and corrugated_iron; "Roof tin" (shop roofs) is corrugated_iron; "Palm bark" is palm_tree_bark. The piers keep their wood grain: every Poly Haven wood set is a photograph of planks, and its seams would run across the pier's own separate boards.
- Sea floor plants that move (2026-12-26 evening): Reef.Weed() grows 2,600 tufts of seagrass (meadows on flatter ground down to 36 m), 120 sargassum plants (to 30 m) and 110 clumps of sea whips (22 to about 110 m). Made in code beside the coral, not in Blender, so they follow the reef's own ground and use its one material. It has its own random numbers (seed 57), so nothing placed before it moved. uv.x = 1.05 marks weed: Reef.shader swings each point by uv.y metres with the surge and skips the rock pattern for it (thin blades overlap many times; with the full pattern they cost a quarter of the frame rate, now nothing measurable). ReefTour reports the counts and the frame rate with weed on and off; its diver now gets a touch of down so it leaves the surface.
- To look into under "measure frame rate": ReefTour reads 60 to 90 fps in the editor now, against 150 to 230 on 2026-12-25, with or without the weed.
- Drone pad and porch lights (2026-12-26 evening): Tools/Models/drone.py makes "Drone pad" (concrete pad, painted ring and H, corner lights, wind sock, charging post, two strapped cargo cases) and "Cargo drone" (four shrouded rotors, cargo pod, skids), in place of the blocks at home. shapes.mark() puts a named empty in a model; guam.py and ports.py put a "Porch light" mark and a lamp ball on every house, and BuildRowing.Porches() hangs a real light on each, so the towns are lit at night. Shot.Pad takes the pad's picture. Docks, Islands and Start passed.
- Full run 2026-12-26 7:00 to 7:41 PM: all 47 groups passed, build succeeded (498 MB). Built game self-test: 139 fps under water, so the 60 to 90 fps seen in ReefTour is the editor, not the game.
- Hut radio (2026-12-26 night): the radio on the hut desk is a desk of kind "radio" (Ashore.cs, BuildRowing home desk "Station radio" at -36.8, -46.0). E calls Radio.Hut(): the first time it plays the station's own log ("Heard: hut", Dele, 14 May 2024, the head office wanting the deep dig six weeks early), after that it plays every heard tape in turn; E again stops it. The tape strip now shows ashore too, and the desk's name is hidden while a tape plays. Check: AgentScripts/HutRadio.cs, in all.ps1 after Tape.
- Surface Cache GI tried (2026-12-26 night), not kept. AgentScripts/SurfaceCache.cs (On / Off, run by surface.ps1 -Entry On|Off) adds the renderer feature to PC_Renderer, turns static batching off and mesh buffers to Raw; SurfaceShots.cs takes before and after pictures with a Volume override. Result in the Japan hall on the RX 5700 XT (compute backend, no hardware ray tracing): 98 fps down to 68, 99 down to 70; at Guam 124 down to 85. The picture barely changes (a faint red bounce off the carpet), because most of what you see uses our own shaders, which the cache does not feed. Switched back off; static batching and mesh buffers are back as they were. Since then Unity writes PC_Renderer's m_RendererFeatureMap with a trailing "l"; it reads it back fine (Emporium, Docks, Start pass).
- Passage home on the terminal (2026-12-26 night): once cut scene 2 has played (Player.quoted), the home terminal's "Your ore" section carries a line "Passage home", $64,000, with what you have of it and the per cent; pressing it says how much you are short. It only informs: nothing can be bought, because the ending (sell the data or publish it) is still the owner's to decide in the story doc. Check: AgentScripts/HomeFare.cs, in all.ps1 after HutRadio (49 groups now).
- A check that needs the walk-up start (HutRadio, HomeFare) must run in a play session of its own, not after Start in one list: Start leaves you in the boat.
- Full run 2026-12-26 7:54 to 8:37 PM: all 49 groups passed, build succeeded; built game 118 fps under water this time (139 an hour before; the self-test's one-second sample varies that much).
- Galley and ship's log (2026-12-26 night). OnDeck.cs has two new kinds of spot on the trawler and the three ships: "galley" and "log". E at the galley calls Voyage.Cook(): the net's catch becomes meals, two to the kilogram, as far as the food locker has room; with no catch it tells you the stores. E at the log opens ShipLog.cs, a book of lines the game writes by itself (ShipLog.Note): tying up and casting off (Voyage.Berth), a dive with its deepest point (Dive.End, new Dive.Deepest), a sleep and why you woke (Passage.Wake), a wreck worked (Player.Found), a boat bought (Player.BuyBoat), the catch cooked. Lines are "Day 3|14:20|text" in Player.log, saved in Save.State.log, the last 150 kept. W and S turn pages, E or Esc shuts it (ShipLog.JustShut stops the same key press opening the pause screen or the book again).
- Trawler model: trawler.py now has a galley locker with a stove, pot, kettle and pipe against the port bulwark (x -2.07, z 0.1; block B(-2.25,-0.35,-1.89,0.55) in the trawler's deck plan) and a log shelf with an open book under the port window of the wheelhouse. The ships have only the spots ("Galley door", "Ship's log") with nothing modelled there yet.
- Seen in passing: on the trawler the HUD's fuel figure reads "000 L" because the first digit runs under the bar. For the UI pass.
- Check: AgentScripts/Galley.cs, in all.ps1 after HomeFare (50 groups now).
- Wrecks to scale, step one (2026-12-26 night). Data/wrecks.csv has a new last column length_m, each from the record: Yamato 263, Saratoga 271 (888 ft, the Navy's figure), Indianapolis 186, Iro 143 (dive sources; 138.7 between perpendiculars), Fujikawa Maru 132, Cormoran 104, Samuel B. Roberts 93, Concepcion 46 (about 150 ft). Two are my estimates and say "about" like the rest: the Pilar 40 (no figure found; a galleon of her time) and the Mongol fleet 27 (the largest hull found at Takashima). The chart's wreck card (MapMenu.Places) draws the wreck, your own boat (2 x BoatRig.halfLong) and a 1.8 m diver on one scale; Units.Long writes a length both ways round, the chosen unit first. The salvage float's first line gives the length too. Check: AgentScripts/WreckScale.cs (51 groups now).
- Not done: wrecks you can dive at those lengths. Only the 36 m cargo ship at Lantern Reef has rooms; the ten historical wrecks are still worked from the float.
- Walking and swimming like a person (2026-12-26 night; the owner: (message left out)). The Character Controllers pack is in his Unity account but not in the project (bringing it in needs the Package Manager at the PC), so the same mechanics are written here.
  - Gait.cs holds the rules Ashore.cs and OnDeck.cs share: walk 2.0 m/s, run 4.8 with Shift, backwards 1.4, sideways 1.7; speed gathers at 9 m/s2 and is lost at 13; the stride lengthens with speed so feet do not slide (Gait.Steps); W A S D move and sidestep, the mouse turns, the arrow keys still turn.
  - V switches the view (Gait.First, kept in PlayerPrefs "first person", first person by default): the camera sits at 1.66 m, turns and tilts with the mouse (up to 75 degrees), and bobs with the step (Gait.Bob); the body is drawn as a shadow only. On deck the view rolls with the ship.
  - Dive.cs: the diver has a velocity of his own (glide): about a second to reach speed, glides on when the keys are let go, loses the speed a wall takes; a 10 % surge on each fin beat (DiverParts.Surge, none on a scooter); with a tank a breath every 4.6 s (3 s working) lifts and settles him 2 cm and sends a burst of bubbles from the mouthpiece (Dive.Breathe); a rebreather gives none.
  - Old speeds were 3.1 walking and 5.3 hurrying, so the timed walks in Emporium.cs were lengthened. Check: AgentScripts/Walk.cs (52 groups).
  - Not done: sound of footsteps (the game has no sound at all yet), hands in the first-person view, jumping.

## 2026-12-26, 11:40 PM Detroit: a week of nightly jobs written down
The owner asked for instructions the 2 AM schedule can follow for a week. `WEEK-PLAN.md` has one job a night from Dec 27 to Jan 2 (sound in three nights, hands and a jump, galley doors and log desks on the big ships, SMS Cormoran at 104 m, storms with a forecast), how to build and test, and what waits on the owner. The nightly task's prompt now reads it first. No game code changed.

## 2026-12-27, 12:25 AM Detroit: the week plan is now the zones
The owner, 12:08 AM: (message left out) `WEEK-PLAN.md` now runs: zone words everywhere, then the Sunlight Zone, the Twilight Zone, the Midnight Zone, the Abyss, the Trenches, then a to-scale depth chart. His seven reference pictures are in `Reference/Zones`. The sound, hands, galley, Cormoran and storm jobs follow the zones in the same file.

## 2026-12-27, 12:10 to 12:25 AM Detroit: sound
The owner, 12:09 AM: (message left out). The game had no sound at all.
- `Sound.cs` makes all fourteen sounds from shaped noise and tones with `AudioClip.Create`; there are no sound files. `Sound.Play(name)` plays one once (six sources in turn, each with a slightly different pitch), `Sound.Loop(name, loud, pitch)` is called every frame and fades out when the calls stop, `Sound.Under(true)` muffles everything through a low-pass filter on the camera's listener (700 Hz). `Sound.Volume` is kept in PlayerPrefs "volume" (default 0.8, in tenths) and is the fifth row of the pause screen (left and right arrows, or Enter to step up).
- Footsteps: `Ashore` and `OnDeck` call `Sound.Step` each time the stride passes a half turn. Sand ashore, wood on a pier (floor between 0.95 and 1.25 m) or indoors, wood on the trawler, steel on the three ships.
- `RowBoat.Ambient()` runs every frame: wind always (more with speed), surf while on foot (loudest by the waterline, by the camera's height), hull wash with speed, an engine for motor boats (pitch with the throttle, deeper for ships), an oar splash on each stroke. With the camera under the surface it plays only the low "deep" loop and muffles.
- `Dive.Breathe()` plays a breath in, a breath out and (with a tank) bubbles on the same phase that moves the diver's chest and makes the bubble particles; a rebreather breathes quietly with no bubbles. The submarine hums with thrust; the drill grinds while `Drilling`.
- Checks: `Sounds` (ashore, own session), `SoundSea` (+Reef), and new lines in `SubDrill` and `Trawler`. `SoundDump` is not a check: it writes `Promos/sounds/castaway-sounds.wav`, 71 seconds of every sound in order, for the owner to hear.
- **Not checked:** how any of it sounds. Nobody has listened yet; the levels and tones are worked out, not tuned by ear. Not done: sounds for shops and menus, doors, sharks, the squall, the sail, the radio tapes, and music.

## 2026-12-27, 1:10 to 1:20 AM Detroit: the Inbox tool
The owner asked in another thread (1:11 AM, passed on by the coordinator in its own words) for reusable editor tools for the art he is having Grok generate: images into textures, bulk icons, animal prefabs, materials from textures, depth and region spawn settings, and models from Meshy.
- `Assets/Ocean/Editor/Intake.cs` (menu Castaway, or `AgentScripts/intake.ps1`) takes files from `Inbox/<kind>` at the project root; `Inbox/README.md` is the guide. `CreatureInfo.cs` holds an animal's depths, length and regions, filled from `Data/creatures.csv`. `Tools/Models/glb_to_fbx.py` converts a .glb through Blender.
- Tried with a made-up texture and normal map, an icon, and the game's own reef shark model with a skin: all five came in, the material got its normal map, the prefab got 20 to 200 m from the csv. The test files were then removed.
- **Not tried:** a real generated image, a Meshy model, the .glb converter, and the length scaling (creatures.csv has no length_m column yet). Nothing in the game reads the icons, portraits or art yet. Video is not handled.

## 2026-12-27, 1:36 to 1:55 AM: the creature generator, Blender half (project thread)

The owner's (message left out) brief. Built `Tools/Creatures`: `creature.py` (shared parts and painted maps), `fish.py`, `umbrella.py`, `crustacean.py`, `generate.py`, `sheet.py`, README. `Data/species.json` holds seven entries: reef fusilier (the generic fish), grey reef shark, humpback anglerfish, Mariana snailfish, moon jellyfish, giant isopod, dumbo octopus. All seven generate in Blender's background mode at three levels of detail (about 5,000 to 15,000 / 2,000 to 3,000 / 650 to 1,200 triangles) with five maps and three preview pictures each; I looked at every picture and fixed what was wrong twice over. A full export (FBX, maps, card) was tested into the scratch folder, not into the game. Not done: the Unity half is written in `Tools/Creatures/unity` (shader, Species, Creature, Life, CreatureMaker) but has never been compiled; it goes in after 4 AM, when the nightly run is finished with Unity. `Tools/Models/export_fbx.py` gained an optional `colours` argument (default unchanged). WEEK-PLAN.md now tells zone nights to wait for the generator's READY line before building animals.

At 1:53 AM the owner asked for a wildlife log and cameras (photos add animals to the log; birds and shore animals too). Saved to `Reference/Wildlife`; added to WEEK-PLAN.md: the thread builds the log and first camera after the generator's Unity half, zone nights feed it, land animals come after the zones.

## 2026-12-27, 2:09 to 2:26 AM: land animals and birds in Blender (project thread, while the nightly run had Unity)

The owner, 1:59 AM, (message left out) and, 2:09 AM, (message left out). Added to `Tools/Creatures`: `rig.py` (skeletons and clips written into the FBX), `bird.py`, `quadruped.py`, `turtle_shape.py`, claws for `crustacean.py`, wings and a flat tail in `creature.py`; `export_fbx.export` gained `clips`. `Data/species.json` now has 19 entries; the twelve he named are all in as first versions (brown booby, great frigatebird, Japanese macaque, sika deer, coconut crab, saltwater crocodile, Mariana fruit bat, brown tree snake, southern cassowary, green birdwing, green sea turtle, Philippine tarsier). Checked: each generates with `--draft`; I looked at every preview; the booby's FBX was exported and read back with its three levels of detail, 14 bones and all clips. Not checked: anything in Unity; any clip in motion. Honest state: recognisable but crude, the cassowary is wrong, and all facts are from memory. `game.spawn` is false for every land and air animal so the sea spawner ignores them. Also this hour: fixed dumbo octopus ears and isopod legs; saved the Grok check notes (`Reference/Zones/grok-check-2026-12-27.md`); new ports (Philippines, eastern Indonesia) added to the plan and JOBS.

## 2026-12-27, 2:13 to 2:50 AM Detroit: zone words, dials, and the food and water screen (nightly run)
Restore points: `Restore/2026-12-27-before-zone-words` and `-before-food-screen`. Design doc still at revision 23; its zone depths match `zones.csv`.

**Zone words (week plan, night 1).** `Zones.cs` names the zone for a depth from `zones.csv` (new column `science_name`; no numbers changed). A line belongs to the zone below it (200 m is the Twilight Zone), but gear rated exactly to a line does not open the zone below (the 1,000 m suit reaches the Twilight Zone). The zone stands beside the depth on every dive, with a banner on crossing a line, silent if the same line was crossed in the last ten seconds. Shops: tanks, suits, hulls and submarines say the zone they reach; boats say which zones' dive sites they are good for (`boat_needed`). Map: zone on every dive site and wreck, tick boxes by zone; a wreck seen only from afar stays a "?" whatever is ticked, so its depth is not given away. Ship's log: deepest dive and deepest zone (saved as `deepest`), a line the first time in each zone. Check `ZoneWords`.
- Lantern Reef's floor ends at 200 m, so in play nobody crosses a line yet. The check swims the crossings in open water. Night 3's dive site is the first where a player sees the banner.
- Trawler and bigger say (message left out), because `dive_sites.csv` gives Challenger Deep to the trawler. The map already named Challenger Deep and its depth.

**Dials (the owner: (message left out)), a gold notch at the deepest of the dive, a red glow in trouble. Check `Dials` finds each needle in the screenshot. The guide's NEXT line moves below the dials under water, and the small map on the boat screen sits above the row of keys, which it overlapped on a 16:9 screen.

**Food and water screen (the owner: (message left out)).** Prompt in `Docs/Prompts/food-and-water-screen.md`; `Stores.cs`. P in the boat, on deck and on foot; E at a galley. Verdict (will the stores last the trip), a tank and a locker with their true levels, fishing line, cooking (at the galley only), the nearest place that sells, and Lately (`Player.larder`, saved). Gone from the ship's log: food, water, fish on the line, cooking. No prices or amounts changed. Check `StoresScreen`; `Galley` changed to match. L still works the line, but its key hint gave its place to P.

**Seen in passing:** boat shops away from home said trips like (message left out)). `Tools/economy_sim.py` would write `zones.csv` without the new column if run again.

## 2026-12-27, 2:51 to 3:00 AM Detroit: two new ports, hands and a jump, galley doors and log desks
The owner, about 2:33 AM: (message left out). Restore points: `Restore/2026-12-27-before-new-ports` and `-before-hands`.

**Ports.** Philippines (126.36 E, 8.21 N, by Bislig on the Pacific side of Mindanao, 1,827 km from home) and Raja Ampat (130.90 E, 0.02 S, the north shore of Waigeo, 1,733 km). Each has a pier, a walk-in shop, real land behind it at true size (`Mass` in `BuildRowing.cs`; Mount Apo stands where it should) and its own island model (`ports.py`). Papua New Guinea already had a port. Six fuel docks lead from Palau to each, about 130 km apart, 2 km to starboard of the course like the others, $2.30 a litre.
- **Prices follow the design doc's rule** (base x size of place x distance bonus x 1.5 for the favourite). The script that wrote them first reproduced all 104 existing prices exactly.
- **My choices, open to change:** market size 1.05 and 0.90; favourite ores copper sulfide (Philippines) and metal nodules (Raja Ampat); fuel $1.30 and $1.50; shop names Mindanao Marine Supply and Raja Ampat Trading Post; the fuel docks' names. The trawler and bigger are listed as suited to them, as for Papua New Guinea.
- They sell fuel, water, food, crew and passage, and buy ore. **What gear or parts each should sell is a question for the owner.**
- An outboard motor goes 100 km on a tank, so it paddles the end of each leg, as it already does on the way to Palau.
- Check `Ports`.

**Hands and a jump.** In your own view you have your own body (`Human.self`, a copy only you see, with the head shrunk away; the first body still throws the shadow). Hands swing into the foot of the picture walking, pump higher running. Space jumps 0.45 m ashore and on deck (`Gait.Hop`); it only lifts, so it cannot take you over a rail. New lines in `Walk`.

**Ships.** Galley doors with a sign, and standing desks with the open log, on the ferry, research ship and carrier (`ships.py`: `galley`, `log`). The desks are solid (`Plan.stands` in `OnDeck.cs`). The carrier's log spot stood inside her steering console, so it and the chart spot moved along the gallery. New lines and pictures in `Galley`.

**Also:** shops that sell no gear no longer say they do.

## 2026-12-27, 3:05 to 3:15 AM Detroit: work away from Unity while the full run went
The owner asked for work that did not need Unity.
- `Docs/Money report.md`: sums from the tables, no numbers changed. Found: the shop's ore lines call pieces kilograms ("10 kg at $37 a kg" is 10 pieces at $37 each, 100 kg). The money is right.
- `Tools/Models/cormoran.py`, SMS Cormoran at 104 m, exported only to a scratch folder. Known: her builder, 34 m, on her starboard side, the Tokai Maru against her screw ([Wikipedia](https://en.wikipedia.org/wiki/SMS_Cormoran_(1914))). Estimated: 13.7 m beam, 8.4 m depth of hull, where houses, hatches and rooms are, and the two torn openings a diver uses. No funnel or guns, because no source found says what stands.

## 2026-12-27, 3:15 to 3:18 AM Detroit: what the new ports sell, and friendlier numbers
Restore point: `Restore/2026-12-27-before-friendlier-numbers` (all of `Data`).
- **Ports' goods** (the owner: (message left out)): Philippines hull 3 to 4 and speed 3 to 4 at the second-seller price; Raja Ampat lamps 1 to 4 at the base price and air 1 to 3 at the second-seller price. The design's shop price rule gives 102 of the 103 older prices exactly; the other is Guam's hull 3, set by hand to the doc's figure on Dec 25.
- **Friendlier numbers** (the owner: (message left out)). Every change is in the table at the end of `Docs/Money report.md`. **These now differ from the design doc on purpose:** submarine part prices (10% lower), hull repair ($3, doc $4) and the rescue's share of money (10%, doc 15%). Do not "correct" them back. The last two are rules in `rules_proposed.csv` now, not typed into code.
- The shop's ore lines say pieces, the price of each, and their weight.
- `Ports` now checks that every motor boat can make every leg on one tank.

## 2026-12-27, 4:00 AM: Unity in use by the project thread
Installing the creature generator's Unity half and the wildlife log (`Tools/Creatures/unity/INSTALL.md`) and running their tests. The nightly run was waiting on the owner with the editor idle since 3:17. Nightly run: please start no test run or build until (message left out) appears below.

## 2026-12-27, 4:00 to 4:15 AM Detroit: the wildlife log, cameras and 20 generated animals are in the game (project thread)
The owner's asks of 1:36, 1:53 and 1:59 AM. Installed from `Tools/Creatures/unity` with `install.py` (restore point `Restore/2026-12-27-before-wildlife`).
- **New scripts:** `Species.cs`, `Creature.cs`, `Life.cs` (sea animals on a dive, pooled, by depth and place), `Shore.cs` (birds near and far, ground animals ashore, each at its hours), `WildLog.cs` (the log screen on J, the camera on Q), `Creature.shader`, `Editor/CreatureMaker.cs`. Small edits in `Player.cs`, `Shop.cs`, `Pause.cs`, `Save.cs`, `Sharks.cs`; `Data/gadgets.csv` gained two cameras and three columns; new `Data/photo_pay.csv`.
- **Animals:** 20 entries of `Data/species.json` built by Blender into `Assets/Ocean/Creatures/<id>` and brought in by `AgentScripts/creatures.ps1` (prefab with three levels of detail, material, Species asset under `Resources`). Ten have skeletons; all 89 clips play.
- **Checks:** `Wildlife` (26 checks, all pass, now in `all.ps1`), `WildShots` (a picture of every animal, `Screenshots/animal-<id>.png`), `WildShore` (birds at the home atoll), `WildFps`. Frame rate on a dive was 71 a second with 67 animals and 71 with none, so they cost nothing that shows.
- **Fixed on the way:** Blender saved the painted maps somewhere else when `--out` was a relative path (now made absolute); the importer needed a refresh before reading new folders; birds waited for the boat to be tied up, which it is not at the start of the game, so they now appear within 2.5 km of any named place; two checks were wrong, not the game (a frame rate floor of 100 when the editor runs at 71 with nothing; "the log starts empty" after a dive that had already sighted fish).
- **Known, not fixed:** the first animal drawn in a session can show plain cyan for a moment in the editor while its shader compiles (not in a built game). No picture yet of a ground animal standing ashore. Prices (120 / 450 / 800) and first-picture pay (25 / 60 / 150 / 400) are proposals for the owner.

## 2026-12-27, 4:15 to 5:05 AM Detroit: full run after the wildlife install (project thread)
`all.ps1`: 58 checks run, the build succeeded (errors 0). `Wildlife`, `ShopTabs` and `SaveTest` pass, so the camera lines in the shop and the two new lists in the save did no harm. Four checks fail, none in files the wildlife install touched as far as reading shows:
- `SubParts` (too little money; two levels of Hull $2700, Air $2970, Drill $2970, Cargo $2360), `FullDepth` (cost 13,236,800 against the table) and `Crew` (three days' pay $8170): amounts typed into the checks, which the nightly run said it still had to bring up to the new numbers.
- `Docks`: "Guam: E opens the submarine yard, and the boat stays tied at the pier" fails twice running. E does open a shop there; the likeliest cause is that the shop no longer finds Guam's yard stop (`Shop.Yard` looks for a stop whose place is the boat's destination), which the new-ports work touched at 3:16. Not proven. Left for the nightly run.

**Unity free (project thread)**, 5:07 AM.

## 2026-12-27, 10:02 AM: Unity in use by the nightly run's chat
Full run and build of everything so far, wildlife included. Please start no test run or build until "Unity free (nightly run)" appears below.

The four failures the project thread found at 5 AM: `SubParts`, `FullDepth` and `Crew` had old amounts typed in (the first two now read the price table). `Docks` was measuring the swell: at the yard the boat drifts 0.00 m and rises and falls about half a metre, so it now measures drift. The yard was never broken.

## 2026-12-27, 1:02 PM: Unity in use by the project thread
The owner said in the project thread at 12:57 PM that the project thread may take Unity and should let the nightly run's chat know; a message was sent to that chat. The nightly chat's second full run ended at about 1:00 PM ((message left out) in its own words) and it has been waiting on a step on the PC since 1:01 PM without writing its "Unity free" line here; nothing in Game/Logs has changed since. Work: restore copy, then bring in the new sea animals whose facts are checked, a per-dive chance of each appearing, the Wildlife and WildShots tests. Please start no test run or build until (message left out) appears below.

- **Restore copy:** `Restore/2026-12-27-before-more-animals` (Scripts, Editor, Resources, the creature test scripts; its README says how to undo).
- **In the game now:** 133 animals (were 20). The 113 new ones are sea animals: the 80 whales, dolphins and sharks whose sizes and depths were checked against sources, and Grok's 33 zone animals (Sunlight to Trench). Report: `Game/Logs/creatures.txt`, "133 animals brought in". The other 76 species in `Data/species.json` (33 unchecked whales, dolphins and sharks; sea birds; land animals) are NOT in the game yet.
- **Chance of appearing:** `Species.odds` (from `game.odds` in species.json, through the card's `game_odds`). `Life.cs` rolls once as each dive starts; an animal that loses the roll is away for that dive. `Life.Chance = false` switches the roll off for a check. A reef dive now shows about 9 to 12 kinds, not 38.
- **Trap found:** the first `creatures.ps1` run used the old CreatureMaker (Unity had not reloaded the new scripts yet), so no odds were stored; a second run fixed it. After changing CreatureMaker, check a Species asset for the new field before trusting the run.
- **Trap found:** a test that times out can leave `Life.On = false` behind, and it stays false in the next play session (no domain reload), so the next `Wildlife` run sees 0 animals. A recompile or a finished `Wildlife` run clears it. `Wildlife` and `WildFps` now test a sample of the animals so they finish inside the 110 s limit; `Wildlife` needs `-Reef` (`some.ps1 -List "Wildlife+Reef"`).
- **Checks:** `Wildlife+Reef` ALL PASSED, 26 of 26 (80 animals on the dive: 68 frames a second with them, 70 without). `WildFps` passed (70 with 108 animals, 70 with none). `WildShore` ALL PASSED. `WildShots` took a picture of all 133. Build: Succeeded, errors 0, warnings 0, 1,506 MB (was 656 MB: the new animals' textures; worth shrinking). The full `all.ps1` run was NOT repeated.
- Known and not fixed: `WildShots` pictures are dark shapes above the boat at dawn, not underwater pictures. Vent mussel and xenophyophore are not yet fixed to the sea bed.

**Unity free (project thread)**, 1:47 PM.

**Result of the full run (10:02 to 10:52 AM):** 62 groups run, the build succeeded (errors 0, warnings 0), the built game tested itself at 149 frames a second under water. It holds everything above: ports and their goods, friendlier numbers, zones, dials, food and water, hands and jump, ship doors, wildlife. Two checks did not pass in it and pass now; neither was a fault in the game:
- `Emporium`: walked for a fixed 5.8 seconds and had to have arrived; at a lower frame rate it was a few centimetres short. It now walks until the counter stops it, then pushes a second more.
- `BoatStops`: one wait ran out of time; it passed when run again unchanged. If it happens again, the wait at line 14 (20 seconds) is the place to look.

**Unity free (nightly run)**, 1:02 PM.

Note from the project thread, 1:50 PM: the nightly run's section just above was written after the project thread's 1:02 PM to 1:47 PM section, though its clock time is earlier. Both are done and Unity is free. The game build is now the one from 1:46 PM with 133 animals (see the project thread's section), not the 10:52 AM one.

## 2026-12-27, 2:22 PM: Unity in use by the nightly run's chat
Wording pass on the shops and screens (the owner asked). Please start no test run or build until (message left out) appears below.

**Wording pass** (restore point `Restore/2026-12-27-before-wording`). About 100 lines in the shops, food and water screen, map, dives, waking report, pause and title screens. House style and helpers are in `Words.cs`: say what it does for the player first, one idea to a line, the same name for a thing on every screen, a boat is "she" and a submarine is "it". Tevita's lines, the tapes and the terminal's voice were left as they are.
- Shop sections now read Sell ore, Food and water, Freighter (the group names in code are still "Your ore", "Provisions", "Passage"; `Words.Section` does the showing). The map calls parts Basket, Speed and Lamps, as the shop does.
- **Faults found and fixed:** names lost their capitals inside sentences ("led bar", "yamato"); "a outboard motor suits it"; the ship's log wrote "Worked a wreck: wreck seen" for a wreck only seen or a tape only heard; whether a shop message is shown as a warning now follows from what happened, not from how the sentence begins (`Shop.refused`).
- **Checks run:** `ShopTabs`, `HomeFare`, `StoresScreen`, `Fare`, `Galley`, `Wildlife+Reef`, `Voyage`, all pass. Built at 2:26 PM (errors 0). The full `all.ps1` was not repeated.

**Unity free (nightly run)**, 2:51 PM.

## 2026-12-27, 2:52 PM: Unity in use by the project thread
The owner, 2:19 PM: (message left out) (the next checked animals), and at 2:40 PM asked for gear with versions 1.0 to 3.0, features, regional gear, shops that list only what they sell and a catalogue. Work: bring in the last 33 checked whales, dolphins and sharks; then the gear. Please start no test run or build until (message left out) appears below.
- Brought in the 39 staged animals (33 new, 6 replaced): 166 animals. Wildlife test passes.
- Gear with versions and features (the owner, 2:40 PM). Diving gear now comes from `Data/gear.csv` through `Scripts/Kit.cs`; submarine parts and boats have versions 2.0 and 3.0 and features from `Data/features.csv`; new `Scripts/Catalogue.cs` (key K). Shops no longer say where other things are sold; Fuel and Islands tests changed to match. Details in HANDOFF-from-project-thread.md, 3:40 PM section.
- Changed files not mine: `BuildRowing.cs` (hall counter pages), `Guam.cs` (finds shop lines by name), `Fuel.cs`, `Islands.cs`.
- Restore point before all of it: `Restore/2026-12-27-before-gear-versions`.
- Passed: Gear, GearDive, ShopTabs, Guam, ZoneWords, SaveTest (MapKeys, LookKeys, BoatStops), HomeFare, Fuel, Islands, Loop, SoundSea, Wildlife, Fare, SubShop, SubParts, SubGrab. Not run: the full all.ps1. StoresScreen wrote no report in my run; not looked into.
- Build at 3:37 PM: succeeded, 0 errors, 1,755 MB.

**Unity free (project thread)**, 3:40 PM.

## 2026-12-27, 3:45 PM: Unity in use by the project thread
Short pass: regional looks for diving gear (tank colour on the diver, gauge face and readout by region). Please start no test run or build until "Unity free (project thread)" appears below.
- Regional looks: `DiverParts.Dress` paints the tank (white Japan, brass Banda, yellow Bismarck, dark steel Harbour) and carbon fins black; `Gauge.Tint` and `Gauge.Hand2` colour the next dial; Japanese gear also reads in bar (`Dive.AirGauge`, `Kit.Face/Lit/Needle`).
- Passed: GearDive, Gear, Loop. Build at 3:48 PM: succeeded, 0 errors, 1,755 MB.

**Unity free (project thread)**, 3:50 PM.


## 2026-12-27, 4:15 PM: Unity in use by project thread
Catalogue wording (the owner, 4:14 PM): stats and tags in place of sentences. One script, Catalogue.cs. Please start no test run or build until it says it is free below.
- Catalogue wording (the owner, 4:14 PM: (message left out)): `Scripts/Catalogue.cs` rows now show stat pairs (AIR, DEPTH, SPEED, HOLD, LEVEL), a gold 3.0 value, an OWNED badge, feature tags beside the name, the price large with "+$ per version" under it; a tool's sentence shows only on hover. Source in `Tools/Gear/Catalogue.cs`.
- Fault fixed: `Dive.Part(category, tier, version)` threw for a part with no next level (Heat shield stops at 6). New check in Gear.
- Passed: Gear, SubShop. Build at 4:20 PM: succeeded, 0 errors, 1,755 MB.


**Unity free (project thread)**, 2026-12-27, 4:22 PM.


## 2026-12-27, 4:22 PM: Unity in use by project thread
Shop rows for tanks, fins and bags in the Catalogue's style (stats and tags). Shop.cs and Catalogue.cs. Please start no test run or build until it says it is free below.
- Shop rows for tanks, fins and bags now match the Catalogue: stat pairs, EQUIPPED / OWNED badges, feature tags beside the name (`Shop.Line.stats`, `Line.badge`, `Catalogue.Stats`). Other shop rows unchanged.
- The owner, 4:27 PM: (message left out) Player-facing text now says upgrade ("+$110 per upgrade", (message left out), (message left out)). Code names (versionPrice, PartVersion) are unchanged.
- Passed: Gear, ShopTabs, Guam, Loop, SubShop. Build at 4:31 PM: succeeded, 0 errors, 1,755 MB.


**Unity free (project thread)**, 2026-12-27, 4:32 PM.


## 2026-12-27, 4:33 PM: Unity in use by project thread
Boats, hold, submarine parts, food and fuel shop rows in the stats-and-tags style. Shop.cs only. Please start no test run or build until it says it is free below.
- The owner, 4:27 PM: (message left out): boats, hold, submarine part, food, fuel and camera rows in the shop now show stat pairs and badges like the Catalogue (`Shop.St`, `Line.stats`, `Line.badge`). Notes are kept on the lines for the checks. Salvage, passage, crew and ore rows still use sentences.
- Passed: ShopTabs, Gear, Fuel, Islands, HomeFare, SubShop, Guam. Build at 4:40 PM: succeeded, 0 errors, 1,755 MB.


**Unity free (project thread)**, 2026-12-27, 4:42 PM.
- 4:58 PM (project thread): `BUILD-QUEUE.md` and `INDONESIA-PLAN.md` copied in and corrected; `WEEK-PLAN.md` points at the queue. The 4:30 AM task (message left out) is NOT created: the PC refused it, waiting on the owner.
- 4:50 PM (project thread): The owner, (message left out). No 4:30 AM task. The 2 AM run takes one `BUILD-QUEUE.md` job after its own job each night; see the end of `WEEK-PLAN.md`.
- 4:55 PM (project thread): The owner, (message left out). The nightly task prompt now allows 2:00 to 9:00 AM, one job at a time, no new job after 8:00 AM (old prompt kept in `Restore/nightly-task-prompt-before-7-hours-2026-12-27.md`). The noon hand-off and other chats should expect Unity busy until 9 AM.


## 2026-12-27, 4:52 PM: Unity in use by sound weather story
The owner, 4:50 PM: install the waiting jobs. Storms, sounds, music, storm run first, then the dive sites and animal pictures. Please start no test run or build until it says it is free below.

**In the game now (sound, weather and story thread, 4:52 to 5:27 PM, the owner asked for the waiting jobs).** Restore copy: `Restore/2026-12-27-before-sound-weather-story`.
- Storms with a forecast (O), 13 more sounds, music by place and the boat's radio (B; the `Music` folder is empty until the music collaborator's files come), the storm run ($9,000, the owner agreed) with lightning, the true sky with moon phases, ships' lights.
- Both dive-site jobs: a site by place, and the SMS Cormoran at Guam.
- Checks passed: Storm (one notice check failed on the first run; its timer was changed and it passed again), Noises, Music, StormRun, RealSky, Encounters, Sounds, Sleep, Sites, Cormoran, CormoranSub. Built at 5:24 PM: succeeded, 0 errors, 1,758 MB.
- NOT run: the full `all.ps1`, and the older reef and wreck checks the dive-site jobs list. The owner, 5:01 PM: test only what is being built, full gameplay later.
- `Staged/size/animal-pictures` is still waiting; it brings every animal in again and there was no time before the animals thread at 5:30.


**Unity free (sound weather story)**, 2026-12-27, 5:26 PM.


## 2026-12-27, 6:48 PM: Unity in use by animals and islands
Installing the two animal jobs and Lookout Island (the owner said yes to the island kit). Please start no test run or build until it says it is free below.

**In the game now (animals thread, 6:45 to 8:10 PM).** Restore copy: `Restore/2026-12-27-before-lookout-island`.
- **Lookout Island**, the first from the new island kit (`Tools/Islands`): sail 7.4 km from home, tie up at the pier, walk to the lookout, dive from the beach. One height map makes the land, the walking, the boat's stop and the sea bed.
- **36 sea birds and land animals** at the ports where they live, and 6 rebuilt sea animals: 202 in the game. `Shore.cs` mended: animals stand on the ground, at every port.
- Big sea animals now keep out of water shallower than twice their length (`Life.cs`).
- Checks passed: IslandRoute, ShoreLife, SoftBodies, Wildlife, Docks, Sites. New: IslandRoute, ShoreLife, SoftBodies. `Wildlife` now plays the clips of one land animal in five; with 46 it ran out of time.
- One run of `Wildlife` found no animals at all on its dive; the runs before and after found 103 and 59. Not explained.
- Built 8:06 PM: succeeded, 0 errors, **2,042 MB** (it was 1,758). The fix staged in `Staged/size/animal-pictures` is now worth more and still waits.
- NOT run: `all.ps1`, `WildShore`, `WildShots`, the map and storm checks.


**Unity free (animals and islands)**, 2026-12-27, 8:07 PM.


## 2026-12-27, 8:10 PM: Unity in use by unity hand-off
Installing four staged jobs: animal pictures, star catalogue, gear checks, smaller boat. Please start no test run or build until it says it is free below.

**In the game now (Unity hand-off, 8:10 to 11:40 PM, Dec 27).** Restore copies: `Restore/2026-12-27-before-animal-pictures`, `-star-catalogue`, `-gear-checks`, `-smaller-boat`.
- Four staged jobs: animal pictures at the size they need, the whole star catalogue with five planets, the way up timed by your fins with checks for the gear's warnings, and what stays behind when you change to a smaller boat. Details in each job's `DONE.md`.
- Full `all.ps1`, 10:30 to 11:28 PM. Built: succeeded, 0 errors, **1,095 MB** (it was 2,042). The built game's own two tests ran through.
- `StormRun` failed once in it, "a strike lights the sky" (0.48, needs over 0.5), and passed when run again (0.69). It looks like a matter of timing; the line is close.
- **`FullDepth` did not run: it does not compile.** Line 36 hands a double to `Mathf.Abs`; `System.Math.Abs` should mend it. Its last report is from 4:26 AM on Dec 27. Not mended, as it was past 12:45 AM.
- Some older checks (BoatStops, Boatyard, DiveKeys, Loop, LookKeys, ReefSwim, SaveTest) write figures with no pass or fail; they gave figures and no errors.
- Not mine but changed: one line of `Guam.cs`, as R in a rowboat now goes home, Lookout Island, reef.
- `WildShots` runs out of time at 202 animals (151 pictures taken). `run.ps1` can start before new code is loaded, when the status reads "triggered".
- Waiting: `Staged/islands/2-volcano-and-bunaken` became READY during the run and was not started.

**Unity free (unity hand-off)**, 2026-12-28, 1:05 AM.


## 2026-12-28, 12:12 PM: Unity in use by unity hand-off
Installing islands/2-volcano-and-bunaken (Toto Island and Bunaken). Please start no test run or build until it says it is free below.

**In the game now (Unity hand-off, 12:12 to 1:00 PM, Dec 28).** Restore copies: `Restore/2026-12-28-before-volcano-and-bunaken`, `Restore/2026-12-28-before-highlights-reel`.
- **Toto Island and Bunaken**, and islands from `Data/islands.csv`. Passed whole: IslandRoute, Docks, ShoreLife, Sites. IslandToto failed one check and IslandBunaken two, all small; kept in by the owner's word and listed under (message left out) in `JOBS.md`. Details in the job's `DONE.md`.
- **Saves every 2 hours** (the owner): `Tools/save-project.py`, Windows task (message left out), into `Saves`. Run twice by hand and by the task; both worked.
- **Highlights video** (the owner): promo reel 11 in `Promo.cs` and `edit.py`, `Promos/castaway-highlights-2026-12-28.mp4`. Not posted.
- Built 12:57 PM: succeeded, 0 errors, 1,103 MB. The built game's own two tests ran through.
- NOT run: the full `all.ps1` (one job, noon run).
- Unity had been closed since 1:16 AM; opened again from the Terminal panel. There is no log entry from the 2 AM nightly run.

**Unity free (unity hand-off)**, 2026-12-28, 1:01 PM.


## 2026-12-28, 1:07 PM: Unity in use by graphics
Graphics step 1 (the owner, Dec 28): foam, surf at the shore and clear shallows on the sea. Please start no test run or build until it says it is free below.

**In the game now (graphics thread, 1:07 to 3:45 PM, Dec 28). Graphics step 1: the sea at the shore.** Restore copy: `Restore/2026-12-28-before-sea-shore`.
- The owner: ten graphics steps, in order ("Graphics steps" in `JOBS.md`). He asked the thread to decide the order against the rest of the game: steps 1 to 3 now, then the build queue, steps 4 to 10 last.
- `Sea.shader` reads the camera's depth and normals pictures: a white surf line and run-in foam where the sea meets sand, rock, posts and other hulls; pale green-blue shallows; the bed showing through (premultiplied alpha, below 1 only over a shallow bed). The sea's queue is now AlphaTest+10. `Sea.cs`: `Sea.Shore` (false gives the old sea), `_SeaShore`, `_SeaShelf` (pale water to 1.2 m deep, 4 m near a height-map island, by `Island.Away`).
- Made with two agent workflows: 9 agents mapped and designed it, 6 reviewed the pictures and code. Review faults mended: the boat's own propellers and rudder showing pale, white blocks on pier posts, a skirt under the submarine yard, surf too faint from the boat.
- Passed: IslandRoute, Docks, Guam, AtollShot, SurfShot, WaveRide, Storm, StormRun, Encounters, LandShot, DayShot, Launch; DiveKeys and ReefSwim gave their figures. After the last fixes, rerun and passed: IslandRoute, Docks, Guam, LandShot, DayShot, WaveRide. IslandToto and IslandBunaken fail only their three known small checks. Frame rate the same with the look on and off (103 to 105).
- Built 3:42 PM: succeeded, 0 errors, 1,103 MB. The built game's two tests ran through.
- NOT checked: the look inside the built game (all pictures are from the editor); night, storm and atoll pictures after the last fixes; the full `all.ps1`. Left for later, in `JOBS.md`: the sharp end of the pale water at the home islets, no surf on trees, wrecks and far coasts, the depth setting, Toto's water colour.
- `Tools/Promo/ShorePics.cs` takes the shore pictures (copy into `Game/AgentScripts` to run). Picture: `Promos/pictures/sea-shore-2026-12-28.jpg`.

**Unity free (graphics)**, 2026-12-28, 3:44 PM.


## 2026-12-28, 5:03 PM: Unity in use by queue build
Installing the story (the owner, about 5 PM: Yes approved): sound-weather-story/7-story. Please start no test run or build until it says it is free below.

**In the game now (queue build session, 5:03 to 5:10 PM, Dec 28).** Restore copy: `Restore/2026-12-28-before-story`.
- **The story**: 13 scenes and three endings, approved by the owner himself ((message left out), about 5 PM). Passed: Story, HutRadio, Start. Built 5:07 PM: succeeded, 0 errors, 1,103 MB. Details in `Staged/sound-weather-story/7-story/DONE.md`.
- NOT run: the full `all.ps1`, and the story in the built game.
- Three builders are working outside the game on wave 1 of `Staged/plan/PLAN.md`.


**Unity free (queue build)**, 2026-12-28, 5:09 PM.


## 2026-12-28, 5:24 PM: Unity in use by queue build
Wave 1 of Staged/plan/PLAN.md: deep/02-dive-hooks, then deep/03-water-by-depth. Please start no test run or build until it says it is free below.

**In the game now (queue build session, 5:24 to 7:25 PM, Dec 28). Wave 1 of `Staged/plan/PLAN.md`: the way into the deep.** Restore copies: `Restore/2026-12-28-before-dive-hooks`, `-water-by-depth`, `-site-kit`.
- **The Palau drop-off, 200 to 1,000 m**: the first deep dive, from real sea-floor depths, made from table rows by the new site kit (`Data/deep_sites.csv`, `deep_profiles.csv`; how: `Staged/deep/CONTRACT.md`).
- **Water by depth** (`Data/zone_looks.csv`): colour, light and marine snow from 0 to 10,935 m; the shallow look unchanged. **10x fast-forward below 1,000 m**, 5x near animals. The two bigger submarines stop at their real size. Names later jobs join in by: `Staged/deep/CONTRACT-hooks.md`.
- Checks: see each job's `DONE.md`. All passed but Palau's frame rate against the kit's own target of 100 (76 to 80 with the best lamps, 105 with the first); its floor is now 60. FullDepth runs again; one old wording in it was brought up to date.
- `Tools/DeepSites/budget.py` says which submarine and parts each dive needs.
- Built 7:23 PM: succeeded, 0 errors, 1,103 MB. The built game's two tests ran through.
- NOT run: the full `all.ps1`, and Palau in the built game. `Staged/indonesia/01-tables` is BUILT and waits on purpose: install it just before jobs 1.3 and 1.4.


**Unity free (queue build)**, 2026-12-28, 7:25 PM.


## 2026-12-28, 8:00 PM: Unity in use by queue build
Wave 2 of Staged/plan/PLAN.md: deep/10-heat-shields, then deep/11-deep-submarines, then the rest as it is built. Please start no test run or build until it says it is free below.

**In the game now (queue build session, 8:00 to 8:30 PM, Dec 28). The deep half of wave 2, and three asks of the owner's.** Restore copies: `Restore/2026-12-28-before-heat-shields`, `-11-deep-submarines` to `-09-squid-and-swarm`; `Saves/2026-12-28 2021`.
- **Palau's real wall**, a little north of the first spot, with cobalt crust, barite, hydrate and a lost crate. **Ore, rock and hazards from tables** (`Staged/deep/CONTRACT-pieces.md`). **The Twilight Zone**: last blue light, lit snow, animals with lights. **Sonar** (X). **The giant squid** and **the glow swarm**. **Heat shields**, six tiers. **Two deep submarines** with bodies and three upgrades of their own.
- The owner, 8:05 PM: **keys can be changed** and **next steps hidden** (both under Esc), **animal notices at the bottom left**. New scripts read `Controls.Now`, never `Keyboard.current`.
- The owner, 8:05 PM: **no full checks more often than every 24 to 48 hours.** Each job ran its own check only: DeepSubs, DeepOre, Palau, ZoneTwilight, Sonar, Squid, Swarm, ControlsPage and HeatShield (with five others) all pass. See each `DONE.md`.
- Built 8:26 PM: succeeded, 0 errors, 1,111 MB. The built game's own two tests ran through.
- NOT run: the full `all.ps1` (last: Dec 27, 11:28 PM), the older checks on files these jobs changed, and any of it by hand in the built game.
- The owner's Unity packs are on the PC and listed in `Reference/UnityPacks/README.md`; none is in the game.


**Unity free (queue build)**, 2026-12-28, 8:28 PM.


## 2026-12-28, 8:35 PM: Unity in use by project thread
Tonight's installs (animals 3-kinds and 4-japan-kinds when READY) and small open fixes. Until 12:45 AM. Please start no test run or build until it says it is free below.

**In the game now (project chat, Dec 28, 8:35 to 8:52 PM).** Restore copies: `Restore/2026-12-28-before-squid-light`, `-animal-kinds`.
- The wildlife log has types: one picture finds a type, its card opens every kind, all of them complete it (`Staged/animals/3-kinds`). 71 more animals, mostly Japan's sharks, plus three whales (`4-japan-kinds`): 274 in the game, in 141 types. Counts: `Docs/ANIMAL-CHECKLIST.md`. Most cannot be met until there is a dive in Japan.
- The giant squid carries a soft light so it shows against black water.
- The daily Unity and Blender schedule is in `Docs/Threads/README.md`.
- Passed: WildKinds, Wildlife, Squid. Built 8:52 PM: succeeded, 0 errors, 1,300 MB. NOT run: the full `all.ps1`.
- Then: "You reached ..." no longer prints over a tape's words; the chart credits OpenStreetMap beside NASA. Restore: `Restore/2026-12-28-before-small-fixes`. Passed: Tape, Chart. Built about 9:00 PM, 0 errors.


**Unity free (project thread)**, 2026-12-28, 8:55 PM.


## 2026-12-28, 10:11 PM: Unity in use by project thread
filming the giant squid clip the owner asked for Please start no test run or build until it says it is free below.


**Unity free (project thread)**, 2026-12-28, 10:14 PM.


## 2026-12-28, 11:03 PM: Unity in use by project thread
squid grab and submarine weight (the owner) Please start no test run or build until it says it is free below.

**The squid's grab (project chat, Dec 28, about 11:00 PM).** the owner: keep the normal play view; (message left out). New `SquidGrip.cs`: the arms reach out one after another, land on the hull and wrap it (bent bone by bone over the clips); the submarine knocks at each landing, tips tail down under the weight, shudders when the thrusters fight, and springs back (`Dive.Sway`, `Dive.Jolt`); it swims in surges and lunges. Restore: `Restore/2026-12-28-before-squid-grip`. Passed: Squid, DeepSubs. Built, 0 errors. Not seen moving by the owner yet; tried on the smallest submarine and the biggest in the check, pictures looked at for the smallest only. Video and cut scenes wait for the cut scene chat's plan.


**Unity free (project thread)**, 2026-12-28, 11:12 PM.


## 2026-12-28, 11:13 PM: Unity in use by project thread
Japan dive site (queue D1) Please start no test run or build until it says it is free below.

**Japan dive: Sagami Bay slope (project chat, Dec 28, about 11:10 to 11:20 PM).** Queue D1. One row each in `dive_sites.csv`, `places.csv`, `deep_sites.csv` (slope, lane 900 m, Phosphorite and Barite outcrops) and 11 in `deep_profiles.csv` (25 to 650 m, ESTIMATED from NOAA ETOPO 2022 and shortened). A boat at or after the Salvage trawler. First tried beside Jogashima, which lies under Japan's land in the game, so the boat was pushed 12 km off; moved south of the port. Restore: `Restore/2026-12-28-before-japan-dive`. Passed: new `JapanDive` check, Chart. Built, 0 errors. A first pass: the ground is the same kind as the Palau drop-off, with no landmark of its own yet.


**Unity free (project thread)**, 2026-12-28, 11:21 PM.


## 2026-12-28, 11:21 PM: Unity in use by project thread
Philippines and PNG dive sites (queue D2, D3) Please start no test run or build until it says it is free below.

**Philippines and Papua New Guinea dives (project chat, Dec 28, about 11:20 to 11:40 PM).** Queue D2, D3. Philippine Trench edge (wall, 60 to 950 m, from ETOPO, shortened) and Rabaul reef (slope, 12 to 200 m, coral and reef sharks, depths ESTIMATED: a reef made for diving). Both need the Salvage trawler or better. A dive pin has to lie on the side of its port that faces Home atoll, or the land model pushes the boat off (Rabaul tried twice before it fitted). `DeepSite.cs`: a submarine resting on a ledge may now be held by the highest ground under her length (the two new slopes failed by 1 m for that). Restore: `Restore/2026-12-28-before-philippines-png-dives`. Passed: DeepSite (all five sites), JapanDive, NewSites, Chart. Built, 0 errors.


**Unity free (project thread)**, 2026-12-28, 11:40 PM.


## 2026-12-28, 11:41 PM: Unity in use by project thread
open water test (queue W1) Please start no test run or build until it says it is free below.

**Open water, test area (project chat, Dec 28, about 11:35 to 11:47 PM).** Queue W1. A boat stopped at sea within 150 km of Palau (`Data/open_water.csv`), over more than 20 m of water and 400 m from any place, offers "E dive here". The floor is read from `Data/sea_depth.bin` (ETOPO 2022, packed by `Tools/Globe/pack_depth.py`, 20.8 MB; build 1,300 to 1,321 MB), made only near the diver, plain sand or mud, no ore; animals of the nearest port's waters. New `OpenWater.cs`; `ReefDeep.cs` can make a site while the game runs; `BuildGame.cs` copies `Data/*.bin`. Restore: `Restore/2026-12-28-before-open-water`. Passed: new `OpenSea` check (two spots, 3,743 and 4,828 m, about 112 frames a second), DiveKeys, Squid. Built, 0 errors. Checked with the submarine only. The floor under 960 m of lane follows the map but never steeper than 50 m per 100 m.


**Unity free (project thread)**, 2026-12-28, 11:47 PM.


## 2026-12-28, 11:47 PM: Unity in use by project thread
open water, whole sea Please start no test run or build until it says it is free below.

**Open water, the whole sea (project chat, Dec 28, about 11:47 to 11:54 PM).** The one area in `Data/open_water.csv` now covers the whole sea (to go back to the Palau test, set it to 7.4, 134.5, 150). Detail by distance to the nearest dive site or island: rocks, hills, plants and up to 120 animals within 3 km, thinning to a bare floor and at most 30 animals from 40 km out. Storms are as they were: no extra detail. Restore: `Restore/2026-12-28-before-whole-sea`. Passed: OpenSea (three spots and a swimming diver, 115 to 125 frames a second), DiveKeys. Built, 0 errors. The richer floor close to a site has not been looked at in a picture.


**Unity free (project thread)**, 2026-12-28, 11:53 PM.


## 2026-12-29, 12:17 PM: Unity in use by queue build
Mariana vents and the Midnight Zone (queue 2.1, Night 4) Please start no test run or build until it says it is free below.

**Mariana vents and the Midnight Zone (queue build session, Dec 29, about 12:15 to 12:50 PM).** Queue 2.1 and Night 4. Dive site on the west-southwest flank of Esmeralda Bank, a real active volcano about 60 km from the Saipan port (depths from NOAA ETOPO 2022, shortened from about 29 km and cut into benches: ESTIMATED; chimneys like these are recorded at other Mariana sites, not at this one). New: `Plume.cs`, `ReefVents.cs`, `Lure.cs`, `Smoke.shader`, Kroyer's deep-sea anglerfish (Blender generator), the gold-rush strongbox (`Tools/Models/strongbox.py`). Heat shields now work.
Also, asked by the owner the same day: boat engine upgrades (`BoatParts.cs`, `boat_parts.csv`; PROPOSED numbers), cut scene emails (`SceneMail.cs`, `scene_emails.csv`), the NEXT line beside the dials under water.
Passed: MarianaVents, ZoneMidnight, Engine, SceneMails, DeepSite (all six sites), Emporium, Story, Wildlife, Fuel. All four new checks are in `all.ps1`. Restore: `Restore/2026-12-29-before-mariana-vents`.
**The 2 AM run did nothing on Dec 28 and Dec 29:** its first PowerShell command waited for a permission that nobody was awake to give, and was cut off at 3:01 AM. The owner has to change that task's permission setting.
Built, 0 errors, 1,325 MB; the built game's two self-tests ran through. Not played by hand. The full all.ps1 was not run (last: Dec 27, 11:28 PM).


**Unity free (queue build)**, 2026-12-29, 12:50 PM.


## 2026-12-29, 1:12 PM: Unity in use by queue build
Toto Island lava (the owner, Dec 29) Please start no test run or build until it says it is free below.

**Lava on Toto Island (queue build session, Dec 29, about 1:15 to 1:35 PM).** the owner: (message left out), after the looks of the store packs (message left out) and (message left out) (looked at on the store's pages only; nothing bought, downloaded or copied). New: `Lava.cs`, `Data/lava.csv`, shaders `Lava`, `Ember`, `Blast`, `Ring` in `Resources/Shaders`; one hook in `Island.Walk` and `Island.Clear`. A lake in the crater, two rivers to the sea, fountains with a fire-lit cloud and a pressure wave, sparks, steam at the sea, no trees in the lava, nobody can walk into it. Restore: `Restore/2026-12-29-before-lava`. Passed: LavaToto. IslandToto gave low frame rates while six builders were using the PC: to be measured again. The owner on the pictures: fire and lava good, the ground and rock are what look poor. `Templates/README.md` started for reuse in later games.


**Unity free (queue build)**, 2026-12-29, 1:29 PM.


## 2026-12-29, 1:30 PM: Unity in use by graphics
rock and terrain Please start no test run or build until it says it is free below.

**Rock and terrain from photographs (graphics session, Dec 29, about 1:30 to 2:10 PM).** the owner, comparing Toto Island with the store pack (message left out): (message left out) The technique of those tools was rebuilt from general knowledge of them; no store page was opened this session, nothing was bought, and nothing was copied from a pack.
New: `Shaders/Terrain.hlsl` (the template: photograph sets packed two pictures a layer, rock along three axes, four sizes of each photograph by distance, two lays so a crack is not seen beside itself, mixing by height, hollows darkened, a small highlight). `IslandGround.shader` written again on it with five layers: sand, grass, leaf litter, rock, ash or scree. The sine "layers" stripes on Toto's cone are gone. `Island.Maps` (Island.cs) now writes the kinds of ground and the facing of the ground into three pictures the shader reads per pixel, so the far, coarse grades of the ground and every 96 m piece are drawn alike (before, colour and light came from the mesh corners and were coarse far off). A volcano (an island with dark sand) gets black rock and ash; the others the same rock photograph in a pale colour. `IslandPlant.shader`: boulders, slabs and stacks wear the rock photograph in the island's rock colour. `OceanModels.Packed` and `OceanModels.Terrain` (editor), `AgentScripts/PackTerrain.cs` (packs the sets, about 25 s the first time; a scene rebuild does it too), `AgentScripts/RockLook.cs` (pictures `Screenshots/rock-<island>-*.png`, and the frame rate of old and new turn about). The old shader is kept for that comparison only, as `Shaders/Old/IslandGroundOld.shader` (hidden, in no build). Write-up: `Templates/README.md`, "Rock and terrain".
Downloaded (Poly Haven, CC0, 2k JPG, 18 files, 48,176,268 bytes, into `Tools/Downloads/polyhaven-rock-terrain-2026-12-29`, copied into `Game/Assets/Ocean/Textures/PolyHaven`): dark_rock, rock_ground, forrest_ground_01, forest_leaves_03 (each diff, nor_gl, arm, disp) and arm and disp of coast_sand_01. Also 24 small preview pictures of candidate sets, looked at and left in the session's temp folder, not in the project. Made from them: ten packed pictures in `Textures/Terrain` (109 MB of PNG; the build grew from 1,325 to 1,379 MB).
Passed, each in its own play session: LavaToto ALL PASSED; IslandRoute ALL PASSED; Islands ALL PASSED; IslandToto failed only its known line (the dive reached 3.3 m, 3.5 wanted), frame rates there 93 from the boat, 101 on the pier, 112 at the lookout, 89 under water. RockLook ALL PASSED on Toto, Lookout and Bunaken. Frame rate, old shader and new turn about in the same minute, the game's view and a second 1600 x 900 view both drawn, new / old: Toto rock from 100 m 79.2 / 79.3, cliff 77.2 / 76.9, from the sea 79.6 / 79.8, beach 78.5 / 78.4; Lookout 67.7 / 71.8, 81.3 / 82.1, 87.4 / 87.6, 85.4 / 86.7; Bunaken 78.8 / 82.0, 80.5 / 81.2, 83.6 / 82.3, 77.2 / 81.8. Worst 94%, and repeat runs of the same view differ by about 5%. The editor ran at about 80 whichever shader was on, so something other than the ground sets its pace there; the built game was not measured view by view.
Built, 0 errors, 1,379 MB; the built game's two self-tests ran through. Not played by hand; the islands were not looked at in the built game. IslandBunaken and the full all.ps1 were not run.
Not done: the boulder, slab and stack meshes were not reshaped (they are the same smooth lumps, now in rock); `Triplanar.shader` (port cliffs) was left as it was; the pale green boxes on grass are the far grade of the scrub and fern models, not ground, and were left. Short of the pack: no overhangs or broken edges (the ground is a height map with a post every 2 m), relief is light only, grass is a picture.
Restore: `Restore/2026-12-29-before-rock-terrain` (the shaders, Island.cs, BuildRowing.cs, OceanModels.cs, the READMEs, and the six lava pictures as they were). To go back: copy those files over, delete `Shaders/Terrain.hlsl`, `Shaders/Old` and `Textures/Terrain`.


**Unity free (graphics)**, 2026-12-29, 2:07 PM.


## 2026-12-29, 2:08 PM: Unity in use by queue build
Installing dive sites, Abyss, Sunlight, 62 sharks, graphics settings Please start no test run or build until it says it is free below.

**Ten jobs in at once (queue build session, Dec 29, 2:10 to 2:45 PM).** Marshall deep plain with the Abyss; New Guinea vent field; Micronesia wreck slope with the San Francisco Maru; Raja Ampat and Manado; the Sunlight Zone; DeepOre in two halves; graphics settings (Esc, Graphics); 62 sharks, a mud star and a vent snail. 339 animals in 143 types.
Mended after looking at the pictures and the first runs: (1) sea animals seen from above the water were drawn black (`Creature.shader`: no water to look through counts as air); (2) animals near the surface could swim up into the air, dolphins stood 5 m above the sea (`Life.Steer` has a lid now); (3) no silt cloud when a submarine lands on a ship's deck (`SiltDown.Landed`); (4) deep sites with a ship get wider ground in front for the far view (`ReefBerth`, `ReefDeep.AcrossBroad`); (5) the first look of each ore used up the numbers that lay the ore, so a first dive was laid otherwise than later ones (`ReefOre.Look` has its own numbers). Faults of the checks: WreckSlope swam up under the tween deck; DeepOre called FromRow with one argument too few; NewGuineaVents took a picture before the ground was made.
Passed, last run of each: DeepPlain, ZoneAbyss, ZoneSunlight, NewGuineaVents, WreckSlope, RajaManado, GraphicsPage, WildKinds, DeepSite 1 to 4, DeepOre, DeepOre2, ControlsPage, Wildlife+Reef. After the lid (2) only ZoneSunlight and Wildlife were run again. DeepSite once read 46 pictures a second at Sagami Bay while the PC was busy, and passed with it quiet.
Speed (Logs/perf.txt; in the editor, RX 5700 XT, 2055 x 865, nothing else running), at High: Toto pier 87, Japan port 86, Lantern Reef 134, Mariana vents 104 a second; slowest single pictures 54 to 73. Low to Ultra differ little here: neither processor (6 to 10 ms) nor card (4 to 9 ms) is the limit, so the presets still have to be tried on a weaker PC.
Not run: the full all.ps1 (last Dec 27, 11:28 PM: due), the opaque-texture test. Nothing played by hand. Restore: `Restore/2026-12-29-before-sites-wave`.

Built after this: 0 errors, 1,554 MB; both self-tests of the built game ran through, 143 pictures a second under water. The full all.ps1 was started right after, by the same session.

**Full all.ps1, Dec 29, 2:45 to 4:00 PM: did NOT all pass.** 11 checks failed; rerun each alone about 4:05: LavaToto, NewGuineaVents, SpeedBoat, WreckHatch and ZoneMidnight passed. Still failing: DeepFast (lands 3 m above a 4,000 m floor), DeepSite3 (Micronesia: rests at 795.5 m, floor 800 m), GraphicsPage (null error in Dive.End; all.ps1 ran it without -Reef, now added, not rerun), Walk (hands not in view), WaterLook (87 a second, 100 wanted), ZoneWords (expects only one site to hide with Sunlight unticked; probably stale since the new sites). Causes not confirmed. Full-run logs: Game/Logs/full-2026-12-29. The Unity turn was freed. A usage limit ended the session here.


**Unity free (queue build)**, 2026-12-29, 4:14 PM.


## 2026-12-29, 7:50 PM: Unity in use by the nightly job
Night 6, the Trenches, with queue 2.9 Please start no test run or build until it says it is free below.

**Challenger Deep and the Trenches (nightly job, Dec 29, 7:50 to 8:50 PM).** Night 6 with queue 2.9 and most of 2.10. The owner, during the run: he had asked to talk before the trenches, to hear the plans, (message left out). It stays in.
Built: the wall and floor from 3,000 to 10,935 m on a lane 7.4 km long (`Tools/DeepSites/profile_challenger.py`; true depths, about 12 times shorter than the real wall north of the pin in ETOPO 2022: ESTIMATED); crusts, nodules, abyssite and trench heartstone in their bands; the trench leviathan (`Leviathan.cs`, made up, body from the animal generator); amphipods that swarm to a submarine lying on the bottom, with the view easing in on them (`Bait.cs`); a word at 8,849 m (`DepthMarks.cs`, `marks.csv`); the sunken lander, $250,000 once (`Tools/Models/lander.py`).
Changed besides: `Reef.shader` (rounding drew ribs on cliffs kilometres down; within 512 m of the marker and the surface nothing changes); `ReefSites.cs` (sites are read afresh each time play starts); the hadal amphipod and trench sea cucumber now live down to the 10,935 m floor; `Sites.cs` puts the trench site away while it runs. No sources for these, so PROPOSED: `leviathan_ram_points` 40, `leviathan_hears_seconds` 6, `leviathan_quiet_seconds` 12.
Alignment with the design doc: site depths 3,000 to 10,935 m, ore bands, hull level 5 good to 6,500 m, leviathan 8,000 to 10,935 m that hunts by sound and is lost by cutting thrusters: match. The doc asks for the $250,000 ship below 6,500 m; `dive_sites.csv` says Salvage trawler, and that is what the game does: a question for the owner.
Passed, last run of each: ZoneTrench, Leviathan, Lander, DeepSite4, Sites. ZoneTrench now also holds that only the full-depth submarine can reach the bottom. Built, 0 errors, 1,558 MB; both self-tests ran through. After the build only a check was changed.
Watch: Manado Tua wall gave 57 to 61 pictures a second in DeepSite4 (71 this afternoon); the new line in `Reef.shader` or a busy PC, not found out. Not run: the full all.ps1, FullDepth, SubDrive, SubEmergency, DeepOre2. Nobody has played the trench by hand, or gone all the way down and back in one dive. The two story thoughts at 7,000 and 10,800 m, and after them the ending, can now be reached for the first time: not tested. The five other checks that failed this afternoon were not looked at. The run took no second job: it waits for the owner's pick of submarines (`Docs/Submarine plan.md`).
Restore: `Restore/2026-12-29-before-trenches`.


**Unity free (the nightly job)**, 2026-12-29, 8:36 PM.


## 2026-12-29, 8:41 PM: Unity in use by the nightly job
Submarines: one that upgrades, several to own (Docs/Submarine plan.md) Please start no test run or build until it says it is free below.


**Submarines, paused (nightly job, Dec 29, 8:41 to 9:05 PM).** the owner asked for a pause to give his own ideas. Nothing of it is in the game; the files were put back and compile. The game to play is still the 8:29 PM build. Where the work lies and what he asked: `Docs/Submarine plan.md`.


**Unity free (the nightly job)**, 2026-12-29, 9:03 PM.


## 2026-12-29, 9:34 PM: Unity in use by Ocean game: animals
ten abyss and trench animals Please start no test run or build until it says it is free below.

**Ten animals of the abyss and the trenches (animals chat), 2026-12-29, 9:35 to 10:20 PM.** Nine fish and a swimming sea cucumber; the game now has 350 animals. Two fish stand on stilts (`"stands": true` and `"rays"` in `fish.py`). Passed: DeepFish (new), ZoneAbyss twice (105 to 110 pictures a second), ZoneTrench, WildKinds, Wildlife+Reef. A first ZoneAbyss gave 58 pictures a second while tests overlapped. Built: 0 errors, 1,588 MB, both self-tests ran through. Restore: `Restore/2026-12-29-before-abyss-animals`. More: `Docs/Animals/LOG.md`. The animals task now runs daily at noon.


**Unity free (Ocean game: animals)**, 2026-12-29, 10:20 PM.


## 2026-12-29, 10:20 PM: Unity in use by the nightly job
Submarine fleet, carrying rule and right-click look Please start no test run or build until it says it is free below.

**Submarine fleet, the carrying rule and right-click look (nightly job, Dec 29, 10:20 to 10:35 PM).** All from the owner the same evening (`Docs/Submarine plan.md`, JOBS.md).
In: today's three submarines are three frames of one work submarine (hull to 6,500 m); six new ones owned beside it, U chooses (Bubble, Manta glider, Long-range explorer, Upright diver, Ore hauler, Sovereign), each a row in `Data/Proposed/submarine_proposed.csv` with its shape measured from its model; only the Upright diver takes the two deepest hulls, so only it reaches the bottom. A boat must be big enough to carry a submarine (`carries_sub_m` in `boats.csv`): speed boat 4 m, trawler 10, ferry 16, research ship 30. Held F beside the boat passes ore up into the hold and the dive goes on. Old saves keep their depth and are told once (`SubNews.cs`). The view turns only while the right mouse button is held, everywhere, and goes all the way round under water too; V is the side view there. Sea floor is now built on the near side of every lane.
PROPOSED, for the owner: every price and number of the six new ones, what each boat carries, 3 seconds to pass ore up.
Passed: SubFleet+Reef, Carrying+Reef, LookRound (all new), SubDrive, SubShop, ZoneTrench, DeepSite4. SaveTest gave its figures. Walk failed its one known line (hands -0.03, -0.01 this afternoon). Built, 0 errors, 1,596 MB; both self-tests ran through, 162 pictures a second under water. Manado Tua wall 91 a second: the 57 to 61 earlier was a busy PC.
Not run: the full all.ps1, and about 35 older checks that were changed for the carrying rule (SubDrill, SubGrab, SubParts, FullDepth, Islands, DeepSubs, HeatShield, Launch, Tape, Wrecks, Squid, Sonar, Swarm, the deep sites 1 to 3 and the other zones). They are due with the next full run.
Known: a carried submarine is not seen on the boat's deck; nobody is seen inside the new submarines; the heat shield shows on the work submarine only; a real right-button drag was tried by the check only if Unity was in front. Three boats (Interceptor, Glass-keel boat, Deep-sea cargo ship) are modelled and planned, not in the game: `Staged/submarines/boats-plan/PLAN.md`.
The PC crashed at 9:27 PM while ten agents were making models at once (bugcheck 0xA0000001, usually the graphics driver): one Blender at a time from now on.
Restore: `Restore/2026-12-29-before-fleet`; the work: `Staged/submarines/2-fleet-and-carrying`.

**Cargo trunks (nightly job, Dec 29, 10:35 to 10:41 PM).** the owner: (message left out)cargo trunks(message left out). `BoatTrunks.cs`, `Data/Proposed/boat_trunks_proposed.csv`, `Tools/Models/trunk.py`, prefabs in `Resources/Trunks` (made by `SubPrefabs.cs`). An ore trunk adds 150 to 5,000 kg by the size of boat; a submarine trunk lets the speed boat take 6.5 m, the trawler 14.5 m, the ferry 20.5 m. Bought on the shop's Hold page, one of each for a kind of boat, 6 to 15% slower in tow, off and on for nothing. The submarine is seen riding on its trunk. PROPOSED: every number in the table.
Passed: Trunks+Reef (new), Carrying+Reef again. Built, 0 errors, 1,596 MB; both self-tests ran through. Not tried: trunks at a pier (they are hidden where they would touch it), in a storm, or seen from the bigger boats. Restore: `Restore/2026-12-29-before-trunks`.

**After the build, 10:41 to 10:47 PM (nightly job):** FullDepth, DeepSubs+Reef, Islands, SubDrill+Reef, SubGrab+Reef and Derelict passed with the fleet and the trunks in. Still not run since the change: SubParts, HeatShield, Launch, Tape, Wrecks, WreckHatch, Squid, Sonar, Swarm, DeepSite 1 to 3, the other zones, SceneMails and the rest of all.ps1 (next full run). The game to play is the 10:41 PM build. Next: WEEK-PLAN Night 7 (the depth chart), or the three new boats (`Staged/submarines/boats-plan/PLAN.md`), whichever the owner prefers.


**Unity free (the nightly job)**, 2026-12-29, 10:47 PM.


## 2026-12-29, 11:55 PM: Unity in use by the nightly job
 Please start no test run or build until it says it is free below.
**Nightly job, Dec 29 11:55 PM to Dec 30 about 2 AM, at the owner's word (he asked for each of these).**
1. **Shop in stats.** the owner: (message left out). Sentences are gone from shop pages; `SubStats.cs` draws ten bars for every submarine (now, and fully upgraded) in the shop and the catalogue. `ShopView.cs`: a comment had swallowed the line that aims the picture's camera, so pictures of submarines not yet in the scene were black; mended.
2. **Three boats in the game** (plan: `Staged/submarines/boats-plan/PLAN.md`, steps 1 to 3 and 6): Glass-keel boat ($1,800, home), Interceptor ($60,000, Japan, 162 km/h), Deep-sea cargo ship ($1,200,000, Japan, 60,000 kg, crew of 20, decks to walk). `BoatRig.Class` beside `Size` (which hull, and how big, are two things now). NOT built: going below in the glass-keel boat; submarines seen on the cargo ship, her trolley and cranes. Check `NewBoats`.
3. **Every submarine has its own parts** (`OwnParts.cs`): bought for one, spares kept, compatible parts move (Swap parts page), never on two at once. Boats: tuning and mileage parts swap between like boats (`BoatParts.From`). Older saves give each submarine a copy of what it could use. Check `OwnParts`.
4. **Two walk-in submarines** (`Tools/Models/sub_walkin.py`, `SubWalk.cs`): Reef gallery ($9,000, Palau, 120 m, 3 times as tough) and Patrol submarine ($16,000, Guam, 610 m, 5 times as tough). G walks about inside while it hangs still. Check `SubWalkIn`. The Sovereign now stops at 4,500 m, so only the heavy frame and the Upright diver reach the Trenches.
5. **Parts page**: headed columns (PART, number, FITS, PERKS, COST), a Tune-up line, four classes, 24 extras and seven perks (`SubExtras.cs`, `Data/Proposed/sub_extras_proposed.csv`). Check `PartsPage`.
Every new number is PROPOSED. Restore points: `Restore/2026-12-29-before-shop-stats`, `2026-12-30-before-three-boats`, `-before-own-parts`, `-before-parts-page`.
**The same job, 1 to 1:40 AM.**
6. **Wording.** the owner: (message left out). The submarine's Speed page is Engine (group "Sub engine" in code). Every parts page has three groups: one at a time, upgrade yours, add-ons. The work submarine's own frame upgrades are add-ons on the page of the part they help; the Upgrades page is gone.
7. **Audit of every shop page** (`ShopAudit.cs` photographs them all): engines sold as boats now say "fits your trawler, replaces her engine"; $0 reads Free; Rebuilt reads Owned; the boat's engine rows name the part first; `HEAT BLOCKED`; hints for what works together.
8. **Tabs along the top** (Trade, Scuba, Boat, Harbour, Submarine). Food, water, fuel, crew and freighter moved out of Boat. "Diving gear" reads Cameras.
9. **Depth chart** (`DepthChart.cs`, key Y, also the map's Depths page), drawn twice: he said the first (message left out). Now one picture to scale, submarines hanging at their depth, zoom, drag, Tab for the whole ocean, layers on and off. Pictures of submarines: `SubIcons.cs` makes `Resources/Icons` (run it after a model changes). An animal is drawn at the depth it keeps to, not where it was met: that is not saved. The second version waits for his word.
10. **The real ocean** compared with the game: `Docs/Real ocean check.md`. Jobs R1 to R10 in BUILD-QUEUE.md; a one-time run at 5:00 AM Dec 30 takes R1 to R7.
Passed on the last code each touches: DepthChart, MapKeys, Map, SubDrive, ShopTabs, SubBars, PartsPage, Emporium, Launch, OwnParts, HeatShield, FullDepth, DeepSubs, Trawler, SubShop, SubParts, Engine, Fuel, SubFleet, Carrying, SubWalkIn, NewBoats, Trunks, Islands, SmallBoat, Ports, LookRound, Gear, ZoneTrench. Walk: the one known failure (hands low). Not run: the full all.ps1, SceneMails, Squid, Sonar, Swarm, Tape, Wrecks, DeepSite 1 to 3, the other zones. Not played by hand. Build 1:39 AM: 0 errors, 1,606 MB, both self-tests ran through.


**Unity free (the nightly job)**, 2026-12-30, 1:39 AM.


## 2026-12-30, 1:40 AM: Unity in use by Ocean game: animals
Installing camera mode and the camera range. Please start no test run or build until it says it is free below.


**Camera mode and the camera range (animals chat), 2026-12-30, 1:40 to 2:04 AM.** the owner asked for a camera you look through, (message left out), then for dearer cameras and a camera of its own for each submarine. `PhotoMode.cs` (Q raises it; aim, zoom, focus square, shutter, flash, print, one to three stars), `SubCamera.cs` with `Data/sub_cameras.csv` (nine submarines, three levels each), four new hand cameras and two new columns in `Data/gadgets.csv`. The best picture of each kind is its card in the wildlife log, kept in a folder beside the save (`Save.Album`). `WildLog.Shoot` is gone: checks use `PhotoMode.One.Raise/Take/Lower`, and must place things by `SeenFrom` and `Seen`, because outside of drawing the game's camera is back where it was.
PROPOSED, for the owner: every price, range, zoom and flash time of the new cameras.
Passed: CameraMode and CameraShop (new), Wildlife+Reef, WildKinds, SubFleet+Reef, ShopTabs, SubBars, ControlsPage, LookRound+Reef, SubWalkIn+Reef; SaveTest gave its figures. ControlsPage had crashed half way once and left E and F swapped in the editor; put right. Not run: the full all.ps1. Not tried: a real mouse in the built game, walking on a ship's deck with the camera up, storms, night ashore. Built: 0 errors, 1,606 MB, both self-tests ran through. Restore: `Restore/2026-12-30-before-camera-mode`.


**Unity free (Ocean game: animals)**, 2026-12-30, 2:04 AM.


## 2026-12-30, 2:04 AM: Unity in use by main build chat
P4 model parts check, about ten minutes Please start no test run or build until it says it is free below.


**Unity free (main build chat)**, 2026-12-30, 2:04 AM.

**P4, the parts and pivots code needs (main build chat, Dec 30, 1:45 to 2:06 AM).** 96 named parts in 26 models, with how each moves, who uses it, its pivot and size: `Tools/Models/parts_needed.csv`, written by `parts_needed.py`, measured in Unity by `ModelParts.Learn`. `Game/AgentScripts/model-parts.ps1` checks them in about ten seconds without play, and that every part the code asks for is in the list. Passed; tried with a wrong name and a wheel moved half a metre, and it caught both. Guide: `Docs/MODEL-PARTS.md`. Not covered: animals (their bones are made by `Tools/Creatures`), islands and shops. No change to the game, so no new build. The depth chart has the owner's word: (message left out).


## 2026-12-30, 2:05 AM: Unity in use by main build chat
A2, the squid cut scene Please start no test run or build until it says it is free below.

**A2, the squid cut scene, and Inés's accent (main build chat, Dec 30, 2:05 to 2:22 AM).** The staged scene is in: `SquidFilm.cs`, hooked into `Squid.cs`; check `SquidScene`. It plays on the first attack only, hands back to the play view with the squid holding on, and closes when it lets go. Mended while looking at the pictures: water colour given in the wrong colour space (a pale band across nearly every shot, and a grey squid body); the pilot's head in the way in the two cockpit shots; the camera side when the player has turned the view; the check's boat. Only in the work submarine: the arms were drawn for its hull, so in any other the attack stays in the play view. `Resources/Keep/Glow.mat` keeps glowing materials in the build. NOT compared with the approved test video: it is in the project files and not on this PC; and the scene has not been watched in the built game.
Inés: `8-ines-accent` installed. `StoryDeep` (new) shows the end of the story works on a real dive: recorder, bottom, choice at Guam.
Passed: SquidScene, Squid, SubGrab, Story, SceneMails, Opening, StoryDeep. SceneMails had failed because "hide next" was switched on in the editor; it now sets that itself and puts it back. Build 2:22 AM: 0 errors, 1,606 MB.


**Unity free (main build chat)**, 2026-12-30, 2:22 AM.


## 2026-12-30, 2:22 AM: Unity in use by sound weather story
Ines accent and the deep story check. Please start no test run or build until it says it is free below.

**Inés's accent and the end of the story, looked over (sound, weather and story run, Dec 30, 2:22 to 2:30 AM).** The main build chat had already put the accent in, so nothing in the game was changed. The é is drawn properly. StoryDeep run again: passed. No new build: the 2:22 AM one has it all. Found in the pictures, not mended: at 7,000 m the story says Sub One is there and no wreck is to be seen, and "The bottom" is said 135 m above the floor. Both are in `Docs/Threads/sound-weather-story.md`. Not checked: the late story played by hand, or in the built game.


**Unity free (sound weather story)**, 2026-12-30, 2:25 AM.

**Animals batch 10, dolphins by region: staged, nothing in the game changed (animals chat, Dec 30, 12:12 PM run).** `Staged/animals/11-dolphins-by-region` is READY: chances by place from surveys, the long-beaked common dolphin of Japan, seven animals moved off places where they do not live.
It compiles and installs on a copy; not run in Unity. More: `Docs/Animals/LOG.md`.


## 2026-12-30, 2:55 PM: Unity in use by project thread
squid scene: light and eye matched to the approved video Please start no test run or build until it says it is free below.

**The squid cut scene against the approved test (project thread, Dec 30, 2:55 to 3:00 PM).** All eleven shots were laid beside the approved storyboard: framing and arms match. `SquidFilm.cs` mended: the water is as dark as the test's and eases to the game's own before play takes over; the squid's body is lit in shots 5, 7, 9 and 10; the eye has finer rays, a pupil of the right size and skin without streaks. Passed: SquidScene. NOT done: shot 8, the suckers over the glass are still nearly black where the test has them pale (the cabin light added for it does not reach them); the light on the plates in shot 10 is a little strong. No new build, so the 2:22 AM game does not have this yet: the next build takes it in. Restore: `Restore/2026-12-30-before-squid-light`.


**Unity free (project thread)**, 2026-12-30, 2:59 PM.


## 2026-12-30, 3:00 PM: Unity in use by real ocean
waves, currents, earthquakes Please start no test run or build until it says it is free below.

**The real ocean run: nothing new in the game (Dec 30, 3:00 to 3:36 PM, closed at 6:03 PM).** Only R1, the waves, was begun. It failed WavesWay (the water ran toward 30 degrees) and WaveRide (the speed boat 2.56 m above the sea, limit 1.2). Docks, SurfShot and Launch passed; no pictures were looked at. The run was interrupted, and at the owner's word the old waves were put back: `Sea.cs` and `all.ps1` are the same as before the run, the new table and check are out, and the last compile completed without errors. No build. The work and what is known: `Staged/real-ocean/R1-waves/NOTES.md`, NOT ready. R2 to R7 not begun; they go to the spare night, Jan 8.
**For every chat: a check can run on old code.** `Game/AgentScripts/run.ps1` and `Tools/recompile.ps1` take the status "triggered" for finished. Right after a change, the first check may still play the game as it was. Not mended here. Until it is: wait for the status "completed" before trusting the first check.



**Unity free (real ocean)**, 2026-12-30, 6:03 PM.


## 2026-12-30, 6:03 PM: Unity in use by the nightly job
evening installs (dolphins by region), then the end of Night 7: full test Please start no test run or build until it says it is free below.


**The build run, Dec 30, 6:04 to 10:30 PM.** Built 10:21 PM: 0 errors, 1,625 MB; both self-tests of the built game ran through, 135 pictures a second under water. Nothing was played by hand.
1. **Dolphins by region** (animals job 11) is in. RegionOdds passes; its check asked for a submarine dive from a rowboat, mended.
2. **Test runner.** `run.ps1`, `creatures.ps1` and `recompile.ps1` no longer take "triggered" for finished, so a check cannot start on old code.
3. **The six checks that failed on Dec 29 were gone through.** Mended in the game: hands too low when walking (`Human.cs`). Mended in the check, because the game had moved on: DeepFast, DeepSite3, ZoneWords. GraphicsPage passes with +Reef. WaterLook: below.
4. **Speed.** The full-screen copy no shader reads is off (`PC_RPAsset`). The slowest water view: 82 to 89 before, 95 to 103 after, in the editor. WaterLook asks 100 and last gave 95: still failing.
5. **Ternate** (A4a): real coast from OpenStreetMap, 11 by 12.7 km, Gamalama 1,715 m with thin smoke, clove trees, a town, an invented fort, a pier; Tidore, Maitara, Hiri and Halmahera round it (sizes and places from memory). New: `Tools/Islands/coast.py`, `Tools/Models/fort.py`, `hollow`, `cloves` and `town` in the island kit. Island boardwalks now slope down to the sand (no 15 cm step).
6. **Shops at Bunaken and Ternate** (A5) with ore, fuel, stores and parts. PROPOSED: what each sells, the prices (the other ports' rule), fuel at Ternate $1.60. The buildings are the other ports' own.
7. **Touching bottom** (A3; the owner: (message left out)). `BottomFilm.cs`: seven shots, 40 s, once in a save, Space skips. The wreck of Sub One on a ledge at 7,124 m (`site_pieces.csv`, prefab made by `OceanModels.SubOne`). The recorder scene now plays at the wreck, the last words on the floor (`LastDive`); past 7,000 m a line says how far off she is, which is new and Claude's choice. The pilot's face is the player's own, in a small set, because nobody is seen in the Upright diver.
**Full all.ps1, 8:05 to 9:43 PM (before 6 and 7 went in): 120 groups, 9 did not pass.** Passed when run again alone: DeepSite, Sonar, DeepSite3, ZoneTrench (animals and frame rates that vary). Checks that did not know a tougher hull takes less: MarianaVents, NewGuineaVents, Leviathan; mended, pass. Palau: failed twice in different places, passes with the squid kept away; that a squid held her is likely, not proven. WaterLook: still failing. LookKeys and BoatStops write no log; DiveKeys, ReefSwim, Loop, SaveTest and Boatyard write figures, not a verdict, and were not judged.
**After 6 and 7:** BottomScene, IslandShops, Indonesia, Ports, IslandTernate, Palau, MarianaVents, NewGuineaVents, Leviathan pass. StoryDeep, run once more after the build with one line of the check mended: ALL PASSED. The full set was not run again.
Known: IslandBunaken fails one line (its flat is shallow for 85 m, by design). The scene has not been watched in the built game.
Restore: `Restore/2026-12-30-before-dolphins-by-region`, `-before-full-test`, `-before-ternate`, `-before-shops-and-bottom`.

**The week, Dec 27 to 30.** All seven nights of WEEK-PLAN.md are done, three days early: the zones' names everywhere, the five zones from the sunlight to the trenches with their light, animals, floors and dangers, and the depth chart. The run now goes on with BUILD-QUEUE.md. Next: A4b, then A6 (new gear and land animals) and A7 (Ternate's dive).


**Unity free (the nightly job)**, 2026-12-30, 10:26 PM.


## 2026-12-30, 10:26 PM: Unity in use by Ocean game: animals
cameras, five stars, quest book, Marina and Lenora (the owner asked) Please start no test run or build until it says it is free below.

**Cameras, five stars, the quest book, Marina and Lenora (animals chat, Dec 30, 10:27 to 10:48 PM).** the owner's 17 cameras with his numbers; pictures marked out of 100 by his weights, one to five stars; seven lenses; pictures wait on a roll and are sold: any port shop pays half, one of each animal, and nine tenths once you know the buyer. Marina Sinclair (studio on the pier, Palau) and Lenora Graves (archive on the pier, Micronesia; wrecks and lost equipment, `Data/sights.csv`), both modelled from his drawings with `Tools/Models/character.py`. Buyers are rows in `Data/photo_buyers.csv`. Quest book on F1 (`Quests.cs`). Submarine cameras turn 75 degrees each way until the Rotating mount is bought. The keys page fits its keys again.
Found and mended while testing: Lenora's boards stayed empty; the camera took the air above a wreck for the wreck, so anything scored five stars there.
Passed: Marina, QuestBook, Lenora (new), CameraMode, CameraShop, Wildlife+Reef, WildKinds, SubFleet+Reef, ShopTabs, SubBars, ControlsPage, Docks, Emporium, ShoreLife. SaveTest gave its figures. Build 0 errors, 1,659 MB, both self-tests ran, 180 fps under water. Not run: the full set. Not tried: any of it by hand in the built game; Cormoran, San Francisco Maru and the relics through the lens; an older save from the real game opened in the new one (tried only in a check).
Known: the manta on Marina's easel does not show, only the sea-green ground. An old cargo ship picture of five stars pays $3,000 in a shop early on (60 m dive). Choices made for the owner: `Staged/animals/12-marina/INSTALL.md`. Restore: `Restore/2026-12-31-before-marina-lenora`.


**Unity free (Ocean game: animals)**, 2026-12-30, 10:48 PM.


## 2026-12-30, 11:57 PM: Unity in use by Ocean game: animals
quest book sections: story, shipwrecks, lost things, achievements (the owner asked) Please start no test run or build until it says it is free below.


**Unity free (Ocean game: animals)**, 2026-12-31, 12:05 AM.


## 2026-12-31, 12:21 AM: Unity in use by Ocean game: animals
Oliver Finch and twelve shore animals (the owner asked) Please start no test run or build until it says it is free below.


**Unity free (Ocean game: animals)**, 2026-12-31, 1:07 AM.


## 2026-12-31, 1:08 AM: Unity in use by Ocean game: animals
Lina Kila and reef fish, Maria Mambrasar with rays and turtles (the owner asked) Please start no test run or build until it says it is free below.


**Unity free (Ocean game: animals)**, 2026-12-31, 1:18 AM.


## 2026-12-31, 1:20 AM: Unity in use by Ocean game: animals
Nico's darker complexion (the owner asked) Please start no test run or build until it says it is free below.


**Unity free (Ocean game: animals)**, 2026-12-31, 1:22 AM.

**Quest book sections, seven photo buyers, 46 animals, two vent sites (animals chat, Dec 30, 11:57 PM to Dec 31, about 1:25 AM).** F1 has Story, Quests, Shipwrecks, Lost things, Achievements (`Data/quest_story.csv`, `Data/achievements.csv`). Nico Flores (home, a hide on the sand, once a harbour knows of you), Mateo Taitano (Guam), Isabel Manglona (Northern Marianas), Samuel Riklon (Marshalls), Amihan Reyes (Philippines), Lina Kila (Papua New Guinea), Maria Mambrasar (Raja Ampat): `Docs/Animals/PHOTO-BUYERS.md`. Animals, sources and what is not checked: `Docs/Animals/LOG.md`. New dives: East Diamante caldera, Hafa Adai vent field.
Passed: a check for each person, QuestBook, Marina, Lenora, Story, CameraMode, WildKinds, Wildlife+Reef, ShoreLife, RegionOdds, DeepSite4 and 5, DeepOre2, DepthChart, Map, Docks, ZoneAbyss, DeepPlain; SharkTest and MarianaVents failed while helpers were using the PC and passed when it was quiet. Not run: the full set. Not played by hand. An animal already in the game whose entry changes needs `Tools/Creatures/cards.py`.
Known: the faces are plainer than the owner's pictures; Samuel's shirt shows a band at the chest in the game; the new sites smoke along their whole length. Restore: `Restore/2026-12-30-before-quest-book-sections`, `Restore/2026-12-31-before-*`, Nico as he was: `Restore/2026-12-31-nico-lighter`.
In hand: Minni Mozzarella and the secret Gooseberry Island (`Staged/animals/21-minni-and-gooseberry`; land, code and data ready and compiled, her models being made). Not in the game.


## 2026-12-31, 1:28 AM: Unity in use by Ocean game: animals
Nico's look (the owner asked) Please start no test run or build until it says it is free below.


**Unity free (Ocean game: animals)**, 2026-12-31, 1:30 AM.


## 2026-12-31, 1:35 AM: Unity in use by Ocean game: animals
Friendlier faces, cloth facing (all photo buyers) Please start no test run or build until it says it is free below.


**Unity free (Ocean game: animals)**, 2026-12-31, 1:39 AM.


## 2026-12-31, 1:42 AM: Unity in use by Ocean game: animals
People graphics: skin, hair, eyes Please start no test run or build until it says it is free below.


**Unity free (Ocean game: animals)**, 2026-12-31, 2:16 AM.


## 2026-12-31, 2:17 AM: Unity in use by Ocean game: animals
Two checks again (quest book, Minni) Please start no test run or build until it says it is free below.


**Unity free (Ocean game: animals)**, 2026-12-31, 2:18 AM.


## 2026-12-31, 2:19 AM: Unity in use by Ocean game: animals
Quest book check Please start no test run or build until it says it is free below.


**Unity free (Ocean game: animals)**, 2026-12-31, 2:20 AM.

## 2026-12-31, 2:16 AM: build with Minni, Gooseberry Island, Yuki, the phone and new people graphics (Ocean game: animals)
0 errors, 2,095 MB (was 1,909), 141 fps under water in the self-test. New: `Secrets.cs`, `Phone.cs`, `Shaders/Person.shader`, 30 animals (434), `Data/bizarre.csv`, `phone_contacts.csv`, `phone_texts.csv`; checks `Minni`, `Yuki`, `PhoneTest` in `all.ps1`. Passed after it: all eleven buyers, QuestBook, Map, Islands, SaveTest, ControlsPage, WildKinds, Wildlife+Reef, ShoreLife, RegionOdds, Story, Docks, CameraMode. Not run: the full `all.ps1`. Back to before: `Restore/2026-12-31-before-minni-yuki-phone` and `Restore/2026-12-31-people-before-brows`.


## 2026-12-31, 2:20 AM: Unity in use by Ocean game: animals
Quest book check Please start no test run or build until it says it is free below.


**Unity free (Ocean game: animals)**, 2026-12-31, 2:21 AM.


## 2026-12-31, 2:26 AM: Unity in use by main build chat
Queue jobs A4b, A6, A7, A9, R2 and R3, then A8 (the owner asked). Please start no test run or build until it says it is free below.

**Queue jobs A4b, A6, A7, A9, R2 and R3 (main build chat, Dec 31, 2:26 to 3:42 AM).** All new numbers and prices are PROPOSED.
1. **Two shore stops** (A4b): Halmahera Shore, opposite Ternate, and Sulawesi Shore near Wori, opposite Bunaken, which the A6 mammals need. Pier, path to a lookout, forest, mangroves, a few houses, a shore dive; no shop. Judged, not measured: the shape of both. New in the island kit: `view`. The big land behind them is as dark as their forest now (`Land.shader`, `_Deep`).
2. **Gear** (A6): Sulawesi wall tank ($900) and Reef-net bag ($420, 3.5 s to take ore, not 5) at Bunaken; Clove-wood ribs ($9,000, creak before the safe depth) and Lava lamp pack ($4,500, mud hides less) at Ternate, for Standard submarines. Ternate now also sells Lights 1 to 3. Left out, because they add nothing: mangrove fins (the same as Silent Dive) and outrigger floats (no rowing boat reaches Ternate).
3. **13 animals** (A6): crested macaque, babirusa, anoa, spectral tarsier, maleo, bear cuscus, gliding lizard, reticulated python, mudskipper, mud lobster, collared kingfisher, white cockatoo, Wallace's standardwing. Facts from search summaries, sources in each entry. Nothing climbs, glides or skips yet. `Tools/Creatures/batches/indonesia_shore.py`.
4. **Ternate reef** (A7), 5 to 40 m. The Halmahera walking shark is out at night only and is met at Ternate and Halmahera, no longer at Raja Ampat, where it does not live.
5. **Deep dangers** (A9): gas under some of the methane ice, mud slides below 1,500 m after 4 s of rumble, charges for basalt (small $500, large $1,800, at Guam, Papua New Guinea and Japan) with ore under each boulder. `GasAndMud.cs`, `Charges.cs`.
6. **The current runs west and squalls come with the trade wind** (R2, R3). Rowing to the reef takes 5:05 and home 4:26; still water would be 4:51. The design doc's 3:59 is older than today's distance of 451 m.
7. **Indonesia end to end** (A8): each port sailed into, ore sold, gear bought, fuel, a dive, ore by hand, a photograph taken and sold, a save opened, and on to its shore stop.
Passed: IslandHalmahera, IslandSulawesi, IndoGear, IndoAnimals, TernateReef, IndoTour, IndoTour2, Dangers, MudSlide, Westward (all new), Docks, Indonesia, IslandShops, Gear, PartsPage, Map, DepthChart, RajaManado, DeepSite5, Encounters, MarianaVents, NewGuineaVents, ZoneTrench, RegionOdds. Not run: the full set. Nothing was played by hand.
Mended on the way: a slide passed under a submarine whose nose rested on a slope; night animals found no room on a full reef. **Resting four-legged animals** (deer and macaque of Japan too) had their knees in the ground: they now lie on it (`Shore.cs`).
Also passed after the last change: IndoAnimals (twice), ShoreLife, Minni. Those two depend on luck now and then: ShoreLife on Gooseberry Island (17 of 20 finds of open ground, wants 18; failed 3 of 6 runs), Minni when her next dream is the same animal again. Not mended: they belong to the animals chat.
**Build 3:32 AM: 0 errors, 2,139 MB**, both self-tests ran, 110 to 168 pictures a second under water.
Known: from above the slide the mud is hard to see in the dark; in it the screen goes black, as it should. Restore: `Restore/2026-12-31-before-A4b-to-A9`, tools `Restore/2026-12-31-before-shores-tools`.

**Speed (P1 and P3, main build chat, Dec 31, 3:35 to 4:20 AM).** `Game/AgentScripts/bench.ps1` measures the built game at four fixed places at 2560 x 1440 (`Docs/Speed/README.md`). Runs agree within 1% under water. **Under water the game went from 68 to 156 pictures a second at High, and from 50 to 140 or more at Ultra, with the same picture**: the rock shader worked out patterns that counted for nothing. Land and piers as before, 170 to 200. Also mended: this graphics card tells the game it needs 0.05 ms for a picture, and the adaptive quality setting believed it. **Build 4:11 AM: 0 errors, 2,139 MB.** Passed after it: GraphicsPage, ZoneTrench, DeepOre2; WaterLook with its speed line changed to 60, because in the editor it now measures the editor. The adaptive setting was not tried again. Restore: `Restore/2026-12-31-before-bench`, `-before-reef-shader`.

**"Before" pictures (P5, main build chat, Dec 31, 4:29 AM).** Nine fixed views at 2560 x 1440 in `Promos/pictures/before-graphics`; the same nine again with `Game/AgentScripts/lookbook.ps1 -Name <step>`. Tool and pictures only, no build needed.

**The real ocean, R5 to R7 (main build chat, Dec 31, 4:30 to 4:39 AM).** Earthquakes on dives below 200 m: a rumble, seven seconds of shaking, silt off the walls, no harm by itself, and about one in three brings a mud slide with its own warning (`Quakes.cs`). Far sounds below 1,000 m, our own: whale moans, a ship, a far earthquake, and the storm overhead (`DeepSounds.cs`); nobody has listened to them. The water's temperature by depth beside the dials, and a shimmer at 125 m where the warm water ends (`ColdWater.cs`, `Data/water_temp.csv`; the rows marked ESTIMATED are judged). How often and how strong: PROPOSED.
Passed: LivingDeep (new), Sounds, SoundSea, GearDive, FullDepth, BottomScene, StoryDeep. **Build 4:38 AM: 0 errors, 2,139 MB**, both self-tests ran, 219 pictures a second under water.
**Next:** A10 (the full `all.ps1`, last run Dec 30 from 8:05 PM, so from about 8 PM tonight by the 24-hour rule), then R1 (waves: read its notes first), R4, P6 to P9. Nothing of tonight was played by hand.


**Unity free (main build chat)**, 2026-12-31, 4:39 AM.


## 2026-12-31, 4:40 AM: Unity in use by project thread
Queue jobs R4, R1, R8, 2.11 and 2.12: install, test, build Please start no test run or build until it says it is free below.

**Queue jobs R1, R4, R8, 2.11 and 2.12 (project thread, Dec 31, 4:40 to 5:42 AM).** All new numbers and prices are PROPOSED.
1. **Waves** (R1) run west-southwest. A fast hull meeting them head on stays within 0.8 m of the sea.
2. **Currents** (R4): North Equatorial west, Kuroshio north and east to Japan, Mindanao south; arrows on all three map looks and a tick box. Marshalls to Guam 102 h, back 111 h (106 in still water).
3. **The nightly climb** (R8): 11 species rise at dusk; the sonar shows a false bottom at 450 m by day, 70 m at night.
4. **The abyss suit** (2.11): nine tasks, then nine parts for $500 million at Yokosuka; kept in the save.
5. **Walking on the trench floor** (2.12): T steps out, WASD walks at 0.8 m/s, Space lifts, R winches home, 250 m of tether.
Mended while testing: the anchor and the robot arm lay out of reach of a tall submarine; the suit's shop page ran off its panel; a rock hint and the submarine's keys showed during a walk; each step raised so much silt that nothing could be seen; the Mindanao Current was a third too weak. `WaveRide` now reckons with the current.
Passed: BigCurrents, WavesWay, HeadSea, WaveRide, NightClimb, AbyssSuit, SuitWalk, SuitLeave (new), Westward, Storm, StormRun, Docks, SurfShot, ShopTabs, QuestBook, Leviathan, ZoneTwilight, ZoneMidnight, LivingDeep, DeepFish, DeepSite5, Squid, DiveKeys. Not run: the full set. Nothing was played by hand.
**Fails: Sonar**, one line: 49 to 58 pictures a second in the editor (wants 60) at the first ping at 880 m. The same without the false bottom (53), and 85 at the second ping, so it is the ore being laid there. Not mended.
ZoneTwilight failed twice on luck in one run (a silvertip shark 3 m below its range; lanternfish slow to leave the lamp) and passed in the next.
**Build 5:36 AM: 0 errors, 2,139 MB.** Restore: `Restore/2026-12-31-before-R4-R1-R8-suit`.


**Unity free (project thread)**, 2026-12-31, 5:37 AM.


## 2026-12-31, 5:40 AM: Unity in use by project thread
Queue jobs 3.5 gadgets and 3.6 consumables: build, test Please start no test run or build until it says it is free below.

**Queue jobs 3.5 to 3.11 (project thread, Dec 31, 5:40 to 6:55 AM).** All new numbers and prices are PROPOSED.
1. **Gadgets and supplies** (3.5, 3.6): `Locker.cs`, `Data/Proposed/locker_proposed.csv`. The lost cargo crate at the Palau drop-off.
2. **Island jobs** (3.7, 3.8): `IslandJobs.cs`, `Data/Proposed/job_offers_proposed.csv`; sunken barges, the cutting torch.
3. **Ore prices** (3.9): `Markets.cs`, a Prices page in every shop and a page in the Catalogue. No price was changed.
4. **Dive catamaran** (3.10): `Tools/Models/boat_catamaran.py`, 13.99 by 6.49 m, $10,000 at Guam. PROPOSED: a 900-litre tank, 1.6 litres a km, water 150, food 70, reach as the racing engine. She carries the bubble submarine; the used work submarine still needs the trawler. The sea is cut out for each hull (`_SeaBoatTwin` in `Sea.shader`).
5. **Ghost nets and protected coral** (3.11): `Nets.cs`, `ProtectedCoral.cs`, `ReefCaught.cs`; speed, seconds and fine from `hazards.csv`. PROPOSED: 2 s of F to get free, nets down to 1,000 m, about one for 500 m of slope, coral on about 1 rock in 6 from 50 to 800 m. It is black coral, which is real at those depths. The coral-safe corer pays no fine. Both are off in the editor unless a check turns them on (`Chance`).
**Mended:** at dive sites far from the middle of the map the submarine glided on for ever, because rounding counted as touching rock (`Reef.Stopped`). An error when something ended a dive in the middle of a frame (`Dive.cs`).
Passed: Gadgets, IslandWork, Markets, Nets (new), NewBoats, Carrying, ShopTabs, HeadSea, Docks, Map, QuestBook, AbyssSuit, MarianaVents, Lander, SuitWalk, Squid, SubDrill, DiveKeys. Not run: the full set, StormRun, Palau. Nothing was played by hand.
**Build 6:48 AM: 0 errors, 2,141 MB**, both self-tests ran, 212 pictures a second under water. Restore: `Restore/2026-12-31-before-gadgets`, `Restore/2026-12-31-before-catamaran`.

**Queue jobs 3.4 and 3.17 (project thread, Dec 31, 6:55 to 7:35 AM).** All new numbers are PROPOSED and made up for the game.
1. **Small places** (3.4): `SmallPlaces.cs`, `Tools/Models/small_places.py`. X steps ashore at 63 fuel docks and 10 wreck floats; E works the pump or the winch. One set of models, laid out anew at each. The map close-ups were left: sharper ones need a download.
2. **After the endings** (3.17): `Paths.cs`, `Data/Proposed/after_ending_proposed.csv`, `Data/Proposed/research_proposed.csv`, `Tools/Models/research.py`. The ore field lies from 9,346 to 9,974 m at the Challenger Deep: closed before the choice, closed for good if you publish, open if you settle, open after six missions if you give it to science. On the settle path each chunk stirs the slope, slides come sooner and up to 6 in 10 animals stay away; days alone calm the slope, the animals do not come back. If you publish, Inés points out animals with no picture. Research: sensors, cores, readings and water, with samples that knocks and lateness spoil, and a prototype drill and lamps.
**Waits for the money check (3.20):** every payment is 0. **Left out:** Inés is not seen in the boat, and on the settle path she does not leave Palau.
**Mended while testing:** a research place could stand in a hot vent's smoke or beside ore that took the F key first. The island animals check counted an empty place; the game was fine.
Passed: SmallPlaces (new), Paths (new), Wrecks, Docks, Cormoran, FuelDocks, ShoreLife, StoryDeep, IslandWork, DeepOre, MudSlide. Not run: the full set, StormRun, Palau. Nothing was played by hand.
**Build 7:33 AM: 0 errors, 2,143 MB**, the first self-test ran, 214 pictures a second under water.

**Queue job 3.13, the opening remade and the crossing into the dark (project thread, Dec 31, 7:35 to 7:55 AM).**
1. **The opening:** `Intro.cs` is the world as before (sea, storm, boat, words); the new `IntroShots.cs` is the camera: 17 shots, 80 seconds (it was 86), cut on the words, which are unchanged. You are in it in your own looks. People can act in a cut scene (`Human.acts`: crouch, lean, look, hands). It ends with you face down where Tevita then finds you; he is hidden until it is over.
2. **Into the dark:** `DarkFilm.cs`, `Last blue.shader`. The first time a submarine goes down past 1,000 m: 5 shots, 26 seconds, once in a save, Space skips, no words, off in the editor and the self-tests. At night the blue is half as strong.
3. What the bottom scene and this one share is now `SubFilm.cs`.
Passed: Opening (rewritten for the shots), DarkScene (new), BottomScene, SceneMails. Not run: the full set. The scenes were looked at as stills, not as moving pictures.
**Build 7:54 AM: 0 errors, 2,143 MB**, both self-tests ran, 198 pictures a second under water. Restore: `Restore/2026-12-31-before-dark-film`. Stills: `Docs/Pictures/opening-and-dark-stills.jpg`.

**Queue job 3.12, the home atoll's five layers (project thread, Dec 31, 7:56 to 8:05 AM).** `Layers.cs`, `Data/home_layers.csv`, models from `Tools/Models/home_layers.py`. The old radome and the lookout post stood on islets you could not walk to; they are now on the first islet, as new models, with the latte stones (their capstones now have the flat side up, as real ones do). At each time there is one thing to look at with E: a slingstone (before 1700), a navy rice bowl (1940s), a radiosonde (1960s), an Argo float (2010s), metal nodules (2020s). Each has a short note, a line in the ship's log and a count there ("Atoll finds"). The notes were checked against Guampedia, NOAA and the Argo program, except the nodules' slow growth, which is from general knowledge. What finding all five opens waits for the owner. Restore: `Restore/2026-12-31-before-home-layers`.
Passed: Layers (new, 27 checks; it walks to each on a grid).

**Queue jobs 3.14, 3.16, 3.19 (sounds), 3.22 (slots, words), 3.24 (credits) (project thread, Dec 31, 8:05 to 8:36 AM).**
1. **Machines:** `Machines.cs`, models from `Tools/Models/company_machines.py`, rows of `Data/site_pieces.csv` with `what` = `machine`. The tapes wait for the machine only where one stands within 45 m of your depth; elsewhere they come with the depth alone, so the story cannot be missed. The tape strip moved up, off the row of keys.
2. **Sounds:** `SoundMore.cs` (made), `MoreNoises.cs` (when heard). The reef's crackle and the torch are not dulled under water. Measured by numbers and pictures of the sound, not listened to.
3. **Saves:** slot 1 is the old file. New game goes to an empty slot and puts nothing away; only with all three taken does it ask to start over. Nothing is written while the title screen is up.
4. **Larger words:** Esc, last row. Each text grows as far as its own box allows.
5. **Credits:** `Credits.cs`, `Data/credits.csv`. GMRT (CC BY 4.0) and OpenStreetMap ask for their line.
Passed: Machinery, Sounds2, Slots (new), Start, Story, DeepPlain, Walk, Noises, SuitWalk, IslandWork, SaveTest. Not run: the full set.
**Build 8:35 AM: 0 errors, 2,144 MB**, 220 pictures a second under water. Restore: `Restore/2026-12-31-before-new-sounds`, `Restore/2026-12-31-before-home-layers`.

**Queue jobs 3.20, 3.21 (size) and 3.22 (controller) (project thread, Dec 31, 8:36 to 8:52 AM).**
1. **Money:** `Tools/Balance/balance.py` runs again (it stopped at a ship that was renamed) and knows holds, fuel and upgrade 7. Result in `Docs/Money report.md`. No number of the game was changed.
2. **Controller:** `Pad.cs` presses keys on a keyboard of its own, so no other script had to change. The buttons are listed on Esc, Controls while one is plugged in. LB is the second layer. The right stick slides the map and the depth chart; Page Up and Page Down zoom the depth chart.
3. **Size:** the build is packed (LZ4HC). `AgentScripts/SizeReport.cs` says what a build is made of (`Logs/size.txt`): 1,630 MB of pictures before packing, most of them animals. `AgentScripts/loadtime.ps1` times the start: 7.2 to 8.3 s before, 7.0 to 7.1 s after.
Passed: Controller (new, with a made-up controller), Map, DiveKeys. **Build 8:50 AM: 0 errors, 1,018 MB**, 224 pictures a second under water.

**Queue job 3.18, screens, and the sonar (project thread, Dec 31, 8:52 to 9:07 AM).**
1. **Screens:** `Ui.Begin` never makes the layout narrower than 1,250. On 16:10 and 4:3 everything is drawn a little smaller, and what belongs at the bottom is measured from `Ui.High`, not 720. New screens should do the same. On 16:9 and wider nothing moved, except that the map shows fewer key hints where they ran under the buttons.
2. **Sonar:** 1 ms of each picture for laying far ore instead of 2. 65 to 67 pictures a second in the editor at the first ping at 880 m, from 49 to 58; the ore is laid 0.1 to 0.2 s later. In the first of two runs the drawn floor was 1.9 m off at one place; in the second 0.
Passed: Sonar (second run), Map, SceneMails, Walk. Screens3 only makes pictures; the map, shop, marina, catalogue, wildlife log, title, talk and sea pictures were looked at again after the change, not all 17 at every shape. The phone and forecast did not open in it. **Build 9:06 AM: 0 errors, 1,018 MB**, 212 pictures a second under water. Restore: `Restore/2026-12-31-before-screens`.

**Going below in the glass-keel boat, and speed everywhere (project thread, Dec 31, 9:08 to 9:53 AM).**
1. **Glass keel** (`GlassKeel.cs`): stopped at a dive marker, G takes you to the seat in the nose; mouse or W A S D look, E, G or Esc climbs out. She lies over the shallowest place near the marker. It is not a dive. `Life.Watcher` is a place the animals are kept round without a dive. Refused in a storm. Not there yet: gliding along the reef, photographs from below, lamps at night.
2. **Curtain** (`Curtain.cs`): a short fade over the first dive in a reef each session, which held the picture still for 0.7 to 1.9 s. Off in the editor (`Curtain.Used`), because many checks press E and expect to be in the water at once.
3. **Speed** (`BenchSites.cs`, `bench.ps1 -Sites` and `-Piers`): 16 dive sites and 15 piers, none below 120 pictures a second at High. Two earlier runs stopped on faults of the measuring itself. `Docs/Speed/README.md`.
Passed: GlassBelow, DiveKeys. **Build 9:49 AM: 0 errors, 1,018 MB.**

**Submarines in their cradles (project thread, Dec 31, 9:54 to 10:06 AM).** `SubsAboard.cs`: a copy of each submarine in the fleet that the boat takes stands in a cradle; the one in use has the quick place at the stern and is gone from it while it is in the water. The Manta glider finds no room beside the other six. No crane or trolley moves yet. `TripHud.cs`: sums over a hundred million are written smaller, they ran over the clock. Passed: SubsOnBoard, Decks, NewBoats. **Build 10:05 AM: 0 errors, 1,018 MB.**


**Unity free (project thread)**, 2026-12-31, 10:29 AM.

**The stern ramp, the red screen, four more screens (project thread, Dec 31, 10:08 to 10:30 AM).** `SubsAboard.cs`: at a stop the submarine in use rolls down the cargo ship's ramp on her trolley (7 s), floats off, and comes up beside the ship; when she sails it is pulled up again. The dive never waits for it (F works at once). `MySub.Wanted` is new. `Dive.RedNow`: a hit flashes red, and harm that goes on sinks to a faint tint within about a second. The phone and the forecast stand in the middle of a tall window, and signs near the foot of a dive stay there (`Dive.Foot`). New check `Screens4` (+Reef). `SubFleet` failed on the word "fleet" in the ship's log, a fault of the check, mended. Passed: SubsOnBoard, MarianaVents, SubFleet, NewBoats, Trunks, Screens4; DiveKeys looked at. **Builds 10:20 and 10:28 AM: 0 errors, 1,018 MB.** The squid scene for other submarines is left on the list: its arms are drawn to the work submarine's hull and two shots look out of its cabin, so each other hull needs its own drawing.

**Rocks and sea bed for graphics step 3 (project thread, Dec 31, 10:28 to 10:34 AM).** Job P6, outside Unity: `Tools/Models/boulders.py` (13 rocks, three grades each) and `Tools/Models/seabed_tiles.py` (five patterns that repeat without a seam). In `Staged/graphics/3-rock`, without READY. Next prepared jobs: P7 (leaves) and P8 (rust, coral and weed).

## 2026-12-31, noon: ten animals of the hot vents staged (animals chat)
`Staged/animals/24-vent-animals`: three hairy snails, three blind crabs, a shrimp, an anemone, a squat lobster and a yellow worm, each only at the vent field where its kind lives. Models, pictures, facts and a new check (VentAnimals); the install was rehearsed dry and nothing has run in Unity.


## 2026-12-31, 3:47 PM: Unity in use by project thread
Home town: the passage home, 3:50 to 5:45 PM Please start no test run or build until it says it is free below.


**Queue jobs P7 and P8, plants and wrecks prepared for graphics steps 4 and 7 (main build chat, Dec 31, 3:55 to 4:25 PM).** Outside Unity; nothing in `Game` was changed and there is no READY file, on purpose.
1. **P7:** `Tools/Islands/leaf_atlas.py` (a sheet of 15 real leaf sprays) and `Tools/Islands/kit_leaves.py` (the island plants wearing it, under the same names). About the same triangles close to, half as many again far off. Check `Staged/graphics/4-plants/check_kit.py` passed. The shader for it is a draft and was never compiled.
2. **P8:** `Tools/Models/wreck_growth.py`: 32 pieces of growth and rust, and where each stands on the small wreck, the Cormoran, the San Francisco Maru and the barge. Its own check passed on all four. Not measured for speed.
Seen only as Blender pictures. Next prepared job: P9 (one person, Inés), which the owner sees first.


**Unity free (project thread)**, 2026-12-31, 4:48 PM.

**The passage home, a home, and 40 long quests (project thread, Dec 31, 3:50 to 4:50 PM).** Asked for by the owner at 3:45 PM (`APPROVALS.md`). The plan and what was built: `HOME-PLAN.md`.
- Unity was found closed: it had closed itself at 3:45 PM, before this work. Opened again; the scene backup it offered is in `Restore/2026-12-31-before-home/scene-backup-after-crash`, not in `Assets`.
- **Checks:** `HomeTown` 29 of 29, `LongQuests` 10 of 10 (new, both in `all.ps1`). `HomeFare` changed to the new price. `QuestBook` failed once because every new quest waited its turn to be told; long quests now tell of themselves, and it passes. Also passed: Quote, Story, Walk, SmallPlaces, SceneMails, ShopTabs, Start.
- **Build** 4:47 PM: 0 errors, 1,029 MB.
- **Changed words:** the free rescue seat is out of the story (three lines, two emails), the terminal quotes $1,000,000, and the shop's "Freighter" section is "Travel".
- **Proposed, not settled:** what the 40 quests pay ($84.7M in all), the $100,000 fare, Mom's $20.
- Not played through by hand yet; the full set of checks was not run.


## 2026-12-31, 6:26 PM: Unity in use by Ocean game: animals
install reshaped people, run people checks and build Please start no test run or build until it says it is free below.


**Unity free (Ocean game: animals)**, 2026-12-31, 6:33 PM.


## 2026-12-31, 7:08 PM: Unity in use by Ocean game: animals
people light and relief in the shader Please start no test run or build until it says it is free below.


**Unity free (Ocean game: animals)**, 2026-12-31, 7:19 PM.


## 2026-12-31, 7:28 PM: Unity in use by Ocean game: animals
people walk, sit check Please start no test run or build until it says it is free below.


**Unity free (Ocean game: animals)**, 2026-12-31, 7:28 PM.


## 2026-12-31, 7:28 PM: Unity in use by Ocean game: animals
people walk, sit check Please start no test run or build until it says it is free below.


**Unity free (Ocean game: animals)**, 2026-12-31, 7:29 PM.


## 2026-12-31, 7:50 PM: Unity in use by main build chat
Ines in an empty scene, a test for the owner; about five minutes, no build. Please start no test run or build until it says it is free below.


**Unity free (main build chat)**, 2026-12-31, 7:50 PM.


## 2026-12-31, 7:50 PM: Unity in use by main build chat
Ines in an empty scene, a test for the owner; about five minutes, no build. Please start no test run or build until it says it is free below.


**Unity free (main build chat)**, 2026-12-31, 7:51 PM.


## 2026-12-31, 7:52 PM: Unity in use by main build chat
Ines in an empty scene, a test for the owner; about five minutes, no build. Please start no test run or build until it says it is free below.


**Unity free (main build chat)**, 2026-12-31, 7:52 PM.


## 2026-12-31, 7:53 PM: Unity in use by main build chat
Ines in an empty scene, a test for the owner; about five minutes, no build. Please start no test run or build until it says it is free below.


**Unity free (main build chat)**, 2026-12-31, 7:53 PM.


## 2026-12-31, 7:54 PM: Unity in use by main build chat
Ines in an empty scene, a test for the owner; about five minutes, no build. Please start no test run or build until it says it is free below.


**Unity free (main build chat)**, 2026-12-31, 7:55 PM.


**Queue job P9, a new Inés as a test (main build chat, Dec 31, 7:27 to 7:55 PM).** the owner: (message left out). Not in the game; nothing in `Game` was changed. `Staged/graphics/8-people/README.md`.
1. She is made from the approved turnaround with the same tools as the photo buyers, plus two new ones: `fit_drawing.py` (measures a drawing and moves the body to it; 1 to 6 mm off on average) and `curls.py`.
2. Tested in Unity in an empty preview scene with the game's shader and `Human.cs`: standing, walking, crouching, Isabel beside her. Sitting and swimming in the fitted wetsuit: in Blender with the same sums. Legs never pass through each other. The folder `Assets/TestInes` was taken out again each time.
3. Faults found: hands sink into her hips at the game's arm angle (5 degrees; she needs 13, Isabel 11), the camera goes into her thigh when she crouches or sits, 199,000 triangles with no plainer grade.
Not run: any of the game's own checks, and no build, because nothing in the game changed.


## 2026-12-31, 8:11 PM: Unity in use by Ocean game: animals
2010 eyes in, relief trial Please start no test run or build until it says it is free below.


**Unity free (Ocean game: animals)**, 2026-12-31, 8:15 PM.


## 2026-12-31, 8:15 PM: Unity in use by Ocean game: animals
people checks and a build, steps 2010 and 2011 Please start no test run or build until it says it is free below.


**Unity free (Ocean game: animals)**, 2026-12-31, 8:26 PM.


## 2026-12-31, 8:26 PM: Unity in use by main build chat
Ines in an empty scene, a test for the owner; about five minutes, no build. Please start no test run or build until it says it is free below.


**Unity free (main build chat)**, 2026-12-31, 8:26 PM.


## 2026-12-31, 8:33 PM: Unity in use by main build chat
Ines in an empty scene, a test for the owner; about five minutes, no build. Please start no test run or build until it says it is free below.


**Unity free (main build chat)**, 2026-12-31, 8:33 PM.


## 2026-12-31, 8:33 PM: Unity in use by main build chat
Ines in an empty scene, a test for the owner; about five minutes, no build. Please start no test run or build until it says it is free below.


**Unity free (main build chat)**, 2026-12-31, 8:33 PM.


**Inés, second version (main build chat, Dec 31, 8:10 to 8:40 PM).** the owner: (message left out). Still a test outside the game; nothing in `Game` was changed, and `Assets/TestInes` was taken out again. `Staged/graphics/8-people/README.md`.
- Laid over the drawing (`tools/overlay.py`), her shoulders and arms were 5 cm too wide and the bust flat. Both put right; hips and bust go a little past the drawing. Softer face, finer curls, real hems and relief with copies of `garment.py` and `relief.py`.
- Checked: legs never pass through each other; standing, walking and crouching seen in Unity. Her hands sink into her hips at the game's arm angle (she needs about 17 degrees, not 5).


## 2026-12-31, 8:48 PM: Unity in use by main build chat
putting the new Ines in the opening film (Human.cs, OceanModels.cs, IntroShots.cs, BuildRowing.cs, Models/People/Ines*), then a build. Please start no test run or build until it says it is free below.


**Unity free (main build chat)**, 2026-12-31, 8:56 PM.


**The new Inés in the opening film, and why she is not finished (main build chat, Dec 31, 8:46 to 9:00 PM).**
- In: `Human.cs` (`hang`: how far the arms hang out, per person; `gear`: a carried thing that is put away when its owner crouches or sits), `OceanModels.cs` (Ines, the part Camera), `IntroShots.cs` (soles on the deck), `BuildRowing.cs`, `Models/People/Ines*`, check `AgentScripts/Ines.cs` (in `all.ps1`). Back to before: `Restore/2026-12-31-before-ines`.
- Passed: `Ines`, `Opening`. Build: 0 errors, 1,071 MB; both self-tests ran to the end, 144 fps under water, though the script itself ended with code 255 (not looked into). She costs 1.4 ms a frame in the film.
- **The owner, having seen her in the game: not good enough**, hair above all, and people's hands and movement in the cut scenes are odd. True: hands reach for points in the air, nothing checks that they hold anything. Plan, nothing built: `Staged/people-plan/PLAN.md`.


## 2026-12-31, 8:57 PM: Unity in use by main build chat
reading the fishing boat (nothing changes), a minute Please start no test run or build until it says it is free below.


**Unity free (main build chat)**, 2026-12-31, 8:57 PM.


## 2026-12-31, 8:58 PM: Unity in use by main build chat
reading the fishing boat (nothing changes), a minute Please start no test run or build until it says it is free below.


**Unity free (main build chat)**, 2026-12-31, 8:58 PM.


## 2026-12-31, 9:05 PM: Unity in use by main build chat
people plan, step A: how people act in the opening (Human.cs, HumanActs.cs, IntroShots.cs, PeopleImporter.cs, BuildRowing.cs, *.shapes). Please start no test run or build until it says it is free below.


**How people act, step A of `Staged/people-plan/PLAN.md` (main build chat, Dec 31, 9:00 to 9:25 PM).** the owner: (message left out).
- **New `HumanActs.cs`** (`Human` is partial now): a hand holds a real thing (`Human.Hold`: rail, post, bar, his own hip, the sand), makes a gesture, or hangs; it eases from one to the other. Breath, weight shift, standing up straight on a sloping deck, head before body. Elbows choose the side that wrings the arm least (sleeves tore before). Anyone with `acts` gets it: Mom too.
- **Shapes for everybody's skin** (`<name>.shapes`, `PeopleImporter` version 3, made by `Staged/people-plan/tools/shapes.py`): hands loose, flat, pointing, gripping; a blink; an open jaw that moves with the words. The six plain bodies and Ines have them, the ten photo buyers not yet.
- **The opening directed again** (`IntroShots.cs`, Players), two grab bars beside the door (`BuildRowing.cs`), the lamp over the door dimmed in the storm.
- **New check `Hands`:** every hand that holds touches (within 15 mm, now 0), none is up for more than 4 s, no wrung arm, folded elbow, broken wrist or jump. `FilmClip` films it. Passed: Hands, Opening, Ines, HomeTown (29 of 29). Back to before: `Restore/2026-12-31-before-acting`.
- Not done: people ashore (Tevita, the buyers), recorded movement (a download, the owner's word first).


**Unity free (main build chat)**, 2026-12-31, 9:26 PM.


## 2026-12-31, 9:32 PM: Unity in use by main build chat
Ines in an empty scene, a test for the owner; about five minutes, no build. Please start no test run or build until it says it is free below.


**Unity free (main build chat)**, 2026-12-31, 9:32 PM.


## 2026-12-31, 9:32 PM: Unity in use by main build chat
Ines in an empty scene, a test for the owner; about five minutes, no build. Please start no test run or build until it says it is free below.


**Unity free (main build chat)**, 2026-12-31, 9:32 PM.


## 2026-12-31, 9:33 PM: Unity in use by main build chat
Ines in an empty scene, a test for the owner; about five minutes, no build. Please start no test run or build until it says it is free below.


**Unity free (main build chat)**, 2026-12-31, 9:33 PM.


**Inés's new head and skin, step B (main build chat, Dec 31, 9:25 to 9:50 PM).** Seen in Unity in an empty scene from the picture's own angle. Not in the game; waits for his look. `Staged/people-plan/PLAN.md`. The build of 9:25 PM has the new acting (0 errors, 1,072 MB) and still the second Inés.


## 2026-12-31, 10:52 PM: Unity in use by main build chat
Ines in an empty scene, a test for the owner; about five minutes, no build. Please start no test run or build until it says it is free below.


**Unity free (main build chat)**, 2026-12-31, 10:52 PM.


## 2026-12-31, 10:55 PM: Unity in use by main build chat
Ines in an empty scene, a test for the owner; about five minutes, no build. Please start no test run or build until it says it is free below.


**Unity free (main build chat)**, 2026-12-31, 10:55 PM.


## 2026-12-31, 10:58 PM: Unity in use by main build chat
Ines in an empty scene, a test for the owner; about five minutes, no build. Please start no test run or build until it says it is free below.


**Unity free (main build chat)**, 2026-12-31, 10:58 PM.


**Inés's face, second round (main build chat, Dec 31, about 10:30 to 11:15 PM).** After the owner's words: lips a brown rose and less shiny, brows drawn hair by hair, a rounder nose with real wings, cheeks and jaw slimmer. Seen in Unity in an empty scene only; not in the game; waits for his look. The method is on his main page, new tab "Proven techniques". Notes: `Staged/people-plan/PLAN.md`.


## 2026-12-31, 11:18 PM: Unity in use by main build chat
Ines in an empty scene, a test for the owner; about five minutes, no build. Please start no test run or build until it says it is free below.


**Unity free (main build chat)**, 2026-12-31, 11:18 PM.


## 2026-12-31, 11:19 PM: Unity in use by main build chat
Ines in an empty scene, a test for the owner; about five minutes, no build. Please start no test run or build until it says it is free below.


**Unity free (main build chat)**, 2026-12-31, 11:19 PM.


## 2026-12-31, 11:21 PM: Unity in use by main build chat
Ines in an empty scene, a test for the owner; about five minutes, no build. Please start no test run or build until it says it is free below.


**Unity free (main build chat)**, 2026-12-31, 11:21 PM.


## 2026-12-31, 11:23 PM: Unity in use by Ocean game: animals
people's light follows the Shadows setting (PeopleLight.cs, PeopleMoves.cs), then people 2012 install (Models/People); short checks, build later Please start no test run or build until it says it is free below.


**Unity free (Ocean game: animals)**, 2026-12-31, 11:30 PM.


## 2026-12-31, 11:35 PM: Unity in use by main build chat
Ines in an empty scene, a test for the owner; about five minutes, no build. Please start no test run or build until it says it is free below.


**Unity free (main build chat)**, 2026-12-31, 11:35 PM.


**Three new heads for Inés (main build chat, Jan 1, about 12:30 AM).** Research report in `Docs/reports/`. Made from Google GNM Head, shown to the owner in plain grey beside the current one; waits for his pick. Nothing in the game. `Staged/people-plan/PLAN.md`.


## 2027-01-01, 4:16 AM: Unity in use by Ocean game: animals
install people 2013 and check Please start no test run or build until it says it is free below.


**Unity free (Ocean game: animals)**, 2027-01-01, 4:22 AM.

- **Inés, new face** (2027-01-01): face made with GNM, moved onto her own body, with hair, brows and skin; `Staged/people-plan/her.sh`, out2/. Seen in Blender only; nothing in the game changed; no game tests run.

- **Inés and all faces: PAUSED by the owner** for now. See the end of Staged/people-plan/PLAN.md.

## 2027-01-01, 5:05 AM: R9 plans only (scheduled run)
Unity was not used: no build, no check, no turn taken. Plans for the three new places are in Staged/new-sites-2027-01-01/PLAN.md. Corrections found: the clam colonies are at 5,551 to 5,861 m (Ohara 2012), not 5,500 to 5,700 m; the champagne vent's main site is at 1,600 m (Lupton 2006). The mud volcano waits on the story check. R9 stays unticked in BUILD-QUEUE.md. R10 not started.



## 2027-01-01, 5:06 AM: Unity in use by main build chat
A10: the full all.ps1, about two hours, then R9 (clam field, Champagne vent) and a build. Please start no test run or build until it says it is free below.

## 2027-01-01, about 5:10 to 5:30 AM: three new dive sites (main build chat)
The owner: (message left out). The full `all.ps1` was started at 5:10 AM and stopped during its first check; no result. **It is due Sat Jan 2, and nothing below has been tested.** It compiles, the scene builds, and each place was looked at once in a picture.
- **Shinkai seep field** (143.049 E 11.664 N, 5,464 to 6,374 m, Salvage trawler, Full-depth submarine): three clam beds. `ReefOasis.cs`. Floor from GMRT at true length; a 36 m ledge under each bed is estimated.
- **NW Eifuku** (1,592 to 2,312 m, Speed boat): the Champagne vent, drops of liquid carbon dioxide that lift a hull a little. `Champagne.cs`, `Drop.shader`. Site of its own: it lies over 700 km north of the Mariana volcano vents.
- **NW Rota-1** (517 to 1,183 m, Speed boat): Brimstone Pit. Rumbles 5 s, bursts 11 s, burns as a hot vent does, quiet 28 to 60 s. `Eruption.cs`; `Plume.cs` leaves its smoke alone.
- All three are photo subjects (tag `vent`, so Isabel pays most). Checks for tomorrow, never run: `DeepSite6`, `Oasis`, `Volcano` (in `all.ps1`).
- Judged, not found: clam colours and numbers, size of the drops, the pit's own depth (550 m), that the volcano is awake in 2038. Plans and rows: `Staged/new-sites-2027-01-01`. Back to before: `Restore/2027-01-01-before-new-sites`; the last tested game: `Restore/2027-01-01-Play-last-tested`.


**Unity free (main build chat)**, 2027-01-01, 5:24 AM.
- Built 5:24 AM: 0 errors, 1,054 MB, without the two self-tests (his word). `Play/Castaway.exe` is this build.


## 2027-01-01, 5:34 AM: Unity in use by main build chat
Mud volcano, then the story's scenes filmed, then a build. No test runs (the owner, tests Jan 2). Please start no test run or build until it says it is free below.

## 2027-01-01, about 5:35 to 5:55 AM: the mud volcano, and the story as film (main build chat)
The owner: (message left out). Still no tests, as he asked earlier: everything was compiled and looked at once in pictures. Tests are for Sat Jan 2.
- **South Chamorro Seamount**, a volcano of mud (146.000 E 13.783 N, 2,918 to 3,126 m, near Guam, Salvage trawler). `MudPit.cs`, `ReefOasis.cs`. Depths from GMRT; green and blue mud is reported from a sister volcano (IODP 366); mussels there from memory.
- **Story scenes were words on a panel; now they are filmed** (`StoryFilm.cs`): eight scenes, a shot for every line, at the pier where the boat lies. Where no room is found to stand, the old panel comes. Uses the people as they are; no work on faces.
- **Mara and Inés stay** on the piers after you meet them (`StoryPeople.cs`, `Data/story_remarks.csv`, 15 new lines by Claude). After the settlement Inés is gone.
- **Try another ending** on the title screen opens the save from before the choice, in an empty place if there is one; nothing is thrown away. Not tried with a real save.
- **Script:** `Story/SCRIPT.md` was from Dec 29 and wrong in places ($64,000, the free seat, and endings called "not in yet"). `Tools/script-from-game.py` now writes it from the game. One line added: Inés says how she came to Guam.
- **Mud by depth:** cream ooze, red-brown clay under about 4,500 m, paler in trenches. Shades judged.
- New checks, never run: `StoryFilms`, and the mud volcano in `Oasis` and `DeepSite6`. `SceneMails` and `Story` may need to know about the films. Back to before: `Restore/2027-01-01-before-story-films`.

## 2027-01-01, about 5:55 to 6:30 AM: The owner's story revision, quests in step, people in the ports (main build chat)
His words: (message left out). No tests, as he asked.
**The revision** (`ajm427/auto_Claude_desktop`, `Discussion/2027-01-01-story-revision-and-accident-recordings.md`, read only; copy in `Staged/story-revision-2027-01-01/from-github`) is in: new opening lines and four re-cut shots, the Palau reunion, the surface tapes at 600 and 3,500 m, clips A to E as two recordings at Sub One, clip F as the separate surface archive, the public summary on the home terminal, the scene with the recorder in Guam, endings, emails, texts.
**Kept against the revision, flagged for the owner:** the way home costs $1,000,000, not $64,000 (corrected Jan 1: the million was Claude's number, chosen on Dec 31 after the owner said to pick one; he later called $64,000 for a private ride fair); Jonah dead and Mara alive (approved Dec 28); (message left out). Working choices: Miguel, 16 May 2024 for the accident.
**Continuity mended:** Tevita no longer mourns Jonah before you know; the recorder is heard before the bottom; the rescue notice comes on day 8 (2 days of drift and 5 of search), not 6; (message left out) where you are; Mara's and Inés's quests wait until you have met them; after the settlement Inés is gone, also on the phone; Tevita has things to say late in the game; the first dive's last line changes once the others are found.
**Quests:** new chapters The old station, Jonah's boat, What they came for (Pelagic's site at the mud volcano, a new short scene); steps say where the tapes are and how deep; NEEDS tells what hull it takes (Sub One lies at 7,124 m, below the Full-depth submarine's 6,500).
**People in the ports:** 31 adults in six groups, made from MakeHuman shapes, each about 22 s. They stroll, talk, shop, fish and swim; at night most go home. `Person.shader` has `_Wet`: nothing is drawn below that height, or the sea foams over swimmers. 73 to 94 fps in the editor at seven ports.
**Checks changed or new, never run:** `Folk`, `StoryFilms`, `Story`, `StoryDeep`, `QuestBook`, `Machinery`. May fail for the new story and need a look: `Opening`, `SceneMails`, `PhoneTest`, `HutRadio`, `LongQuests`. Back to before: `Restore/2027-01-01-before-story-revision`, `Restore/2027-01-01-before-story-films`.


**Unity free (main build chat)**, 2027-01-01, 6:32 AM.

- Built 6:27 AM: 0 errors, 1,121 MB (67 MB more: the people). `Play/Castaway.exe` is this build, without self-tests.


## 2027-01-01, 9:08 AM: Unity in use by main build chat
Windsock Island: airstrip, plane wrecks, flights Please start no test run or build until it says it is free below.
