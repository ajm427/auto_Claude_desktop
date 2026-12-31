# Jobs: everything to build and code

> # ⚠ BIG TASK? BUILD THE TOOL FIRST
> The owner, 2026-12-27: before a big task, write yourself a prompt to build something that makes it efficient (a Blender generator, a game system, a checking tool), build that, then do the task with it.
> Big means three or more of the same kind of thing, or steps a later job will repeat. The prompt to fill in, and the tools that already exist: `Docs/BUILD-THE-TOOL-FIRST.md`.

The live list is on one page, "Castaway: main page" (a private doc) (To do and Built tabs). It replaced the old "Dive build list", which he may delete: do not read or tick that one.

**After each build:** tick an item here only when it is built and play-tested. Then put the same lines on the main page with the Claude Docs connector (tick or remove on To do, add to Built). If only part of a line is done, leave it unticked. If the page can't be updated, write that in BUILD-LOG.md; the next run brings it up to date. Make the same change in `TODO.md` (remove or tick) and `BUILT.md` (a row at the top, with the date): the new main page is filled from those two each morning.

The full design is in `Docs` (start with `Docs/README.md`). `PROPOSAL.md` covers only the gaps and changes. Take one job per run, in this order. The owner approved the proposal numbers; use `Data/Proposed`. Rows still marked "proposed" are open to change.

**Week of 2026-12-27 to 2027-01-02:** the nightly runs follow `WEEK-PLAN.md` (the owner asked for it on 2026-12-26). The project thread keeps off the Unity editor between 2 and 4 AM so the nightly run can use it.

## Done so far
- [x] Unity set up and the game's number tables checked
- [x] Proposal for diver gear, submarine prices and real scale
- [x] Moonlit sea with waves, home atoll and dock
- [x] Rowing to Lantern Reef: steering, timed strokes, current, fast-forward
- [x] 3D models: rowboat and rower, submarine, diver
- [x] Better water: real-size waves, moonlight, wake and oar rings, true horizon

## Next up
- [x] Player looks: male or female, hair color, build
- [x] More natural people: new faces, bodies, hands, clothes and wetsuit
- [x] Five skin tones and eight hairstyles in the look menu
- [x] Diver: swimming, air and surfacing
- [x] Boat stops at islands, dock and marker, and trips can start again

## First playable version
- [x] Lantern Reef dive site, 10–200 m: ledges, boulders and gravel beds
- [x] Collecting ore: phosphorite, barite and diamond gravel
- [x] Selling ore, with money
- [x] Depth and pressure damage
- [x] Fast-forward limits for divers, with the automatic test
- [x] Diver gear to buy: tanks, fins, boosters and bags
- [x] Home atoll boatyard: long oars, sail, outboard motor
- [x] Map menu with its five pages
- [x] Sailing to Guam
- [x] Guam shop, floating on the water
- [x] Submarine shop that rises from the sea, with submarines to buy
- [x] Driving the submarine, with air, hull and depth gauges
- [x] Emergency float-up when air or hull runs out
- [x] Drilling, breaking chunks and the ore basket
- [x] Submarine upgrades, tiers 1–2: hull, air, drill, cargo, thrusters
- [x] Grabber arm
- [x] Speed boat
- [x] Reef sharks
- [x] One small wreck
- [x] Saving the game
- [x] A finished build that runs without Unity
- [x] Wide camera shots at big moments, such as a wreck or the trench

## Polish, asked for by the owner on 2026-12-25 (use Fable for these)
- [x] Wave physics: boats ride, tip and slow on the waves
- [x] Wave polish: shape, foam, spray and light
- [x] New look for the map
- [x] New look for the menus
- [x] New look for the shops

## True scale, asked for by the owner on 2026-12-25 (afternoon)
The game is now named Castaway: Challenger Deep.
- [x] True distances: Guam 441 km from home, Japan 2,800 km
- [x] Home atoll at real size, Lantern Reef 5 km out
- [x] Real speeds and fuel for the big ships
- [x] A clock, with water and food that run down
- [x] Sleep: 8 hours pass in 2 minutes, then a report and the chart
- [x] Autopilot, and any boat may set out for anywhere
- [x] Stepping-stone docks along the routes
- [x] Rowboats capsize more the farther they are from land
- [x] Crews to hire, who sail on while you sleep
- [x] Day and night on the clock: sun, moon and stars
- [x] Kilometres or miles in settings
- [x] Paid passage back to markets you have reached
- [x] Swimming at a real diver's pace, with a scooter and jet pack you can see
- [x] Guam, Japan and the other real places at true size (plain green hills so far)
- [x] Awake 8 game hours before you can sleep again
- [ ] Trees, cliffs and towns on the big islands; wrecks at real lengths
- [x] Each historical wreck's true length in the data, drawn to scale beside your boat on the chart (2026-12-26)
- [ ] Historical wrecks you can dive, built at those lengths (SMS Cormoran: first model made 2026-12-27, `Tools/Models/cormoran.py`; the dive around her is still to build)
- [x] A chart that zooms in on the boat (+ and -, or the wheel) from the whole ocean down to 18 km across, with a scale bar and the true coasts
- [x] Fishing line on L (meals while you sail or sleep) and the echo sounder marking wrecks within 4 km (trawler and bigger)
- [x] Rain squalls (grey sky, rougher sea, fresh water) and humpback whales on passage
- [x] Work for the bigger ships: the trawler's net on N (catch sells at the next island), the ferry's passengers (fares by the kilometre), survey pay for the research ship and the carrier
- [x] Shopkeepers at the island shops, bigger shop signs, a taller Japan yard with gantry cranes
- [x] Towns, tree crowns and wet sand on the true-size islands (Land.shader)
- [x] Cut scene 2: the terminal at home wakes and quotes the price of passage ($64,000) and hears a faint beacon
- [x] First recorded transmission: the sampling sled at about 100 m on Lantern Reef and its tape from 2024
- [x] Ferry fares cover her fuel (300 seats, $0.30 a km)
- [x] Replay heard tapes: at the radio set in the station hut, which also has a log of its own (2026-12-26)
- [ ] Cut scene 3: the submersible's first launch; a tape at 1,000 m
- [x] A line on the home terminal that counts towards the $64,000 passage home (2026-12-26)
- [ ] Passage home as something to buy (the ending); waits for the owner to settle the two endings in the story doc
- [x] Walking the deck of the bigger ships; a galley; a ship's log (2026-12-26)
- [x] A galley door and a log desk modelled on the ferry, research ship and carrier (the trawler has hers) (2026-12-27)
- [x] HUD: the trawler's fuel figure runs under its bar (big tanks show how far she goes; seen right in the pictures of 2026-12-27)
- [x] First submersible found flooded beside the home dock, $4,500 to repair at the terminal
- [x] Near the surface: waves no longer snatch a diver just under the water back up to float (the flicker the owner saw)
- [x] A clerk behind every counter in the Japan hall
- [x] Things that happen in the night, and dreams, in the waking report
- [x] Test tools for the builder (start the game with -testtools: F6 money, F7 fill up, F8 next market, F9 six hours on)
- [ ] Shop people at the island shops, better signs, a bigger Japan hall
- [x] Money report: `Docs/Money report.md` (2026-12-27)
- [x] Money balance pass: slightly friendlier numbers across the board (the owner, 2026-12-27; list at the end of `Docs/Money report.md`)

## Graphics stages
Each stage waits for the owner's OK on the one before it.
- [ ] 1. Look rules: colors, style and size chart
- [ ] 2. Moonlit surface
- [ ] 3. First dive
- [ ] 4. First islands
- [ ] 5. Deeper water
- [ ] 6. Challenger Deep
- [ ] 7. Smooth running

## Later builds
### Places
- [x] Palau: island, pier and shop (sells air and speed, level 4)
- [ ] Palau: drop-off dive
- [x] Micronesia: island, pier and shop (sells the basket, level 4)
- [ ] Micronesia: wreck slope dive
- [x] Northern Marianas: island, pier and shop (sells the drill, level 4)
- [ ] Mariana volcano vents dive
- [x] Papua New Guinea: island, pier and shop, reached by the salvage trawler
- [ ] Papua New Guinea: vent field dive
- [x] Marshall Islands: island, pier and shop, reached by the salvage trawler
- [ ] Marshall Islands: deep plain dive
- [x] Japan: island, pier and shop, reached by the salvage trawler
- [x] Japan: its own goods (level 5 and 6 parts, the full-depth submarine)
- [ ] Challenger Deep to 6,500 m
- [ ] Challenger Deep to the bottom, 10,935 m

### Boats and submarine
- [x] Racing engine
- [ ] Dive catamaran
- [x] Deep-diving submarine: for sale in Guam, carries level 4 parts (it is the first submarine made a quarter bigger for now)
- [ ] Deep-diving submarine: its own model and its three own upgrades
- [x] Full-depth submarine: for sale in Japan, carries level 6 parts (it is the first submarine made half as big again for now)
- [ ] The full-depth submarine's three own upgrades (drop weights, twin wall cutters, rescue pod)
- [x] Salvage trawler: 16 m, $25,000 at Guam, reaches every island
- [x] Twin diesels for the trawler: $45,000 at the home boatyard, 60 m/s
- [ ] Expedition ship and ship turbines
- [x] Levels 3 and 4 of hull, air, drill, cargo and thrusters, sold at different islands
- [x] Levels 5 and 6 of hull, air, drill, cargo and thrusters, sold at Japan and one other island each
- [x] Lamps, six levels: the beam reaches 9 m at the start and 36 m at level 6
- [ ] Sonar (comes with lamp levels 2 to 6 in the table; not built)
- [ ] Heat shield, six tiers
- [ ] New parts show on the submarine

### Ore and drilling
- [ ] The other ten ores
- [ ] The other six kinds of rock formation
- [ ] Veins, tunnels and cave-ins
- [ ] Island ore prices, with favourite ores

### Gear
- [ ] Gadgets: camera rig, decoy flares, cutting torch, harpoon winch, repair drone
- [ ] Six consumables
- [ ] Five relics

### Life and danger
- [ ] Six kinds of island job
- [ ] Giant squid
- [ ] Glow swarm
- [ ] Anglerfish
- [x] Trench leviathan (first pass, 2026-12-29)
- [ ] Ghost nets and protected coral
- [x] Basalt boulders and hydrate pockets (2026-12-31, with charges to clear basalt)
- [x] Hot vents and mud avalanches (2026-12-31)
- [ ] Bigger wrecks to explore
- [x] Storms with a forecast

### The abyss suit
- [ ] Nine suit parts and their nine tasks
- [ ] Walking on the trench floor

## Notes for the builder
- To put the person in a new model, call `OceanModels.Person` and add a pose to `Human.cs`; see "The people" in `Tools/Models/README.md`. While the look screen is open (`LookMenu.Open`), ignore the player's other keys.
- Diver job: use `Assets/Ocean/Prefabs/Diver.prefab` (set `DiverParts.kick`), not plain shapes. Submarine jobs: use `Submarine.prefab` (set `SubmarineParts.drilling` and `thrust`). See `Tools/Models/README.md`.
- Diving is `Dive.cs`, on the "Game" object. The next jobs can use its `Depth`, `SafeDepth`, `Air`, `breathingTier` and `swimmingTier`. The player swims in one flat plane beside the boat, seen side-on. The owner confirmed the side view on 2026-12-25, with the camera pulled far back at big moments.
- Lantern Reef is `Reef.cs` and `Reef.shader`. It builds itself at the first dive. `Reef.Height(u, w)` is the ground (u along the dive, w towards the camera), `Reef.gravel` lists the gravel beds and `boulders` the ones in the diver's way. Ore job: put ore where those are, using `Reef.Ground(u)` for the depth in the diver's lane.
- Money, bag, boat hold and gear are in `Player.cs`. The one `Shop.cs` serves every dock through its `stops` (set in `BuildRowing.cs`) and lists whatever diver_gear_proposed.csv says is sold there. A new place needs a stop there, its name in `RowBoat.places` and a calm-water patch in `Sea` if it has a bay. The scooter and jet pack work but still need 3D models on the diver. While `Shop.Open`, ignore the player's other keys.
- Ore is laid out by `ReefOre.cs`. Holding F for 5 seconds takes a piece (`Dive.Pry`); the pacing estimate in `balance.py` assumes 15.
- What is fitted to the rowboat is `BoatRig.cs`: `Fit(name)` changes the parts, the speed and how the player sits. The parts come from `Tools/Models/boatyard.py`. The dock shop lists every boat in boats.csv sold at its `place` that is in `BoatRig.fits`; a boat with another hull (speed boat, catamaran) needs its own model and shop rule.
- `AgentScripts/FastLimit.cs` is the automatic fast-forward test. Run it with `-Reef` after changing swimming speed, air, pressure or fast-forward. `Boatyard.cs` buys and times every boat upgrade; run it without `-Reef`.
- Run `DiveKeys` on its own or first. After `SaveTest` or `Loop` the boat is no longer at the marker, so it times out.
- The map is `MapMenu.cs` (M in the boat). It reads everything from the CSV files. A place only gets "Set sail" when it is in `RowBoat.places`, so add Guam there when it is built. The submarine page shows what is for sale until the player can own one, and the jobs page lists the kinds of jobs until jobs exist. `Tools/Chart/chart.py` draws the paper chart. Test: `MapKeys` without `-Reef`.
- `AgentScripts/Loop.cs` plays dive, collect, sell and buy. Run it on its own: it ends with the diver at 92 m.
- Anything a boat must not row through needs a `Solid` with its outline at the waterline. New places to sail to go in `RowBoat.places`; `RowBoat.SailFor` starts a trip.
- Quick tests: `AgentScripts/run.ps1 -Reef -Tests "ReefTour,ReefSwim"` recompiles, rebuilds the scene, starts at the marker and runs those scripts. `BoatStops`, `DiveKeys` and `DiveAir` work the same way (`BoatStops` without `-Reef`). Results go to `Logs`.
- Scheduled runs can't use the Terminal panel. They can use `Game/AgentScripts/unity-local.ps1`, for example `unity-local.ps1 editor status`. It talks straight to the open editor and does not touch Unity's sign-in. Check first that no other session is using Unity.
- The two new submarines are in `Data/Proposed/submarine_proposed.csv`, their own upgrades in `submarine_upgrades_proposed.csv`, and the catamaran in `boats_proposed.csv`. The owner asked for them on 2026-12-25; the numbers are proposed until he says yes.
- Water: `Sea.Height` in C# and `Sea.shader` hold the same wave formula, so change both together. The sea reads the boat's outline (rowboat only so far) to keep water out of it; another boat needs its own outline. `AgentScripts/seatest.ps1` rows the whole trip at 10x and takes pictures in under a minute.
- The game is called Dive (the owner, 2026-12-25). This folder keeps its old name.
- Saving is `Save.cs`: one save, in AppData/LocalLow/Dive/Dive. It is off in the Editor so tests start fresh. Add anything new the player owns to its `State`. `Pause.cs` is the Esc screen; check `Pause.Busy` before reading keys.
- The Windows version is made by `AgentScripts/build.ps1` into `Play`, and then plays a trip by itself (`SelfTest.cs`). The CSV files are copied into StreamingAssets only while it builds. Rebuild it after each batch of features. The first build took 4.5 minutes.
- The owner asked for promo videos as the game is built. `AgentScripts/film.ps1` films shots in the real game (`Promo.cs`, Editor only), then `python Tools/Promo/edit.py Game/Logs/promo Promos/<name>.mp4` cuts them with words and sound (`film.ps1 -Reel 2` and a last `2` for edit.py make the boatyard one; add new reels in both files). Make one after each batch and send it to him. Never post it unless he asks.
- The owner approved the rowboat, rower, submarine and diver models in the project chat on 2026-12-25.
- Graphics approval has to be written by him, on the main page or in an APPROVALS.md.

## Asked by the owner on 2026-12-25, 11:09 AM
- [x] Fuel: motor boats burn it; fuel stations on islands; a few small plots of land at sea to park and refuel (the one unrealistic thing allowed); boats differ in fuel use
- [x] Each boat holds only so much ore, with hold upgrades
- [x] The map shows where every boat you own is parked
- [x] High-speed catamaran ferry
- [x] Deep-sea research ship
- [x] Aircraft carrier
- [x] More historical shipwrecks with treasure
- [x] A massive shop in Japan that you walk around in

## Asked by the owner on 2026-12-25, 11:19 AM
- [x] Shop shows the boat or submarine and highlights the part being upgraded; lots more shop detail
- [x] One more level (7) for every upgrade
- [x] Map discovery: sailing across an area opens it on the map (fog); fuel docks show as a question mark from afar and by name close by
- [x] Put new wrecks on the chart the same way

## Asked by the owner on 2026-12-25, 10:43 to 10:48 PM (before anything else: (message left out))
- [x] A new player knows where to go: guide line with the next step and its key
- [x] Getting out of the boat and walking at home
- [x] Mouse turns the view
- [x] Main menu a new player is not overwhelmed by: title screen, and the terminal opens up as you trade
- [x] Start washed up on shore with someone asking if you are okay (Tevita)
- [x] Map like Google Maps: full screen, modes, 2D and 3D, nothing overlapping, tick boxes to show and hide things
- [ ] Screen layout (the UI) reworked; ask the owner what he pictures once he has seen the new build
- [x] Docks and walk-in shops at every port (pier, post on stilts, counter). Still from the boat: fuel docks, wreck floats, and the Guam submarine yard
- [x] Roomier boats you can walk around on, the opening scene's boat too (OnDeck.cs: G at the helm of the trawler, ferry, research ship and carrier; Kaimana.fbx, 27 m, in the opening)
- [ ] Then: asset packs in (picks are in memory), the lighting experiment, cut scene 3 fix (Launch check), next story pieces

## Asked by the owner on 2026-12-26, 12:27 to 12:29 AM (the map again, and the look of everything)
(message left out)
- [x] The map as the Earth itself: a globe from far out, NASA's Blue Marble picture closer, the game's shores sharp close up, the home atoll's lagoon, swell on the water close in (MapMenu.cs, Earth.shader; pictures from Tools/Globe/textures.py)
- [x] Daylight while on foot, real sand on every island, and three real coconut palms (Passage.cs, Sand.shader, Leaf.shader, Tools/Models/palm.py)
- [x] In the boat: a compass with a gold mark for the way to go, the same mark out on the water, and a small live map in the corner (TripHud.cs, MapMenu.Small)
- [x] Panels drawn on whole pixels: no dark lines in them (Ui.Draw)
- [x] The compass, the gold mark (over your boat) and the small map on foot too (Ashore.cs)
- [x] The Guam submarine yard as a dock that is always there, with a boardwalk from the pier and someone to ask (SubYard.cs, BuildRowing.cs)
- [x] Real piers and a real trading terminal in place of boxes (Tools/Models/pier.py)
- [x] Boat screen: one panel top right with day, money and bars for hold, fuel, water and food (TripHud.cs)
- [x] Poly Haven texture sets (CC0) downloaded; real sand, grass, rock, leafy ground and concrete in the game (Textures/PolyHaven, Sand.shader, Triplanar.shader)
- [x] Cut scene 3: the submarine sinks properly (FirstLaunch.cs)
- [x] Station hut you can walk into, furnished (Tools/Models/hut.py)
- [x] Poly Haven tin, roof, plaster and bark sets on the port buildings, shop roofs and palms (the piers keep their wood grain, see BUILD-LOG)
- [x] Insides for the Guam supply shop and the Japan hall, made in Blender (no interior packs: The owner, 2026-12-26): every island shop is a walk-in room (guam.py), and the hall has new counters, cases, racks, benches, lamps and wall bays (hall.py)
- [x] Words and panels sharp on his 2560 by 1440 monitor, and smooth edges in the 3D picture (Ui.cs, PC_RPAsset MSAA 4)
- [x] NASA's credit line: shown small on the map's Earth look. When the game gets a credits screen, add (message left out) there too
- [ ] Closer than the NASA picture is sharp (about 500 m a pixel) the map shows the game's own drawn shores. A sharper source for the ports themselves (a top-down picture of the game's own 3D harbour, or free Landsat) is the next step if he wants more
- [x] Seagrass meadows, sargassum weed and sea whips that sway with the surge (Reef.Weed, Reef.shader)
- [x] Cargo drone pad and drone as real models (Tools/Models/drone.py), and a porch light on every island house
- [x] Walking at a person's speeds with sidestepping and a first-person view (V); a diver with momentum, fin surge and breath bubbles (2026-12-26)
- [x] Sound, all made in code (Sound.cs): footsteps on sand, wood and steel, surf, wind, oars, hull wash, engines, and under water the muffling, breathing, bubbles, submarine motor and drill; a volume setting on the pause screen (2026-12-27)
- [ ] Sound still to come: The owner has not heard it yet (sample in Promos/sounds); shops, doors, tapes, sharks, squalls and the sail are in (Dec 27); he has not heard those either. The tapes have no voices
- [x] Hands in the first-person view, and a jump with Space (2026-12-27)
- [x] Inbox tool for generated art: textures with materials, icons, portraits, concept art and animal models with depths and regions (Inbox/README.md, Editor/Intake.cs; 2026-12-27)
- [ ] Nothing in the game shows icons, portraits or art from the Inbox yet; the first screens to use them are the hold and shop lists (icons) and the people you talk to (portraits)

## Asked by the owner, 2026-12-27, about 2:20 to 2:35 AM (in the nightly run's own chat)

- [x] Food and water out of the ship's log, with a screen of their own on P (prompt: `Docs/Prompts/food-and-water-screen.md`)
- [x] The submarine's air, depth, hull and basket dials fixed and upgraded
- [x] The language of zones everywhere: dives, shops, boats, map, log (week plan, night 1)

## Asked by the owner, 2026-12-27 (creature generator, wildlife log)

- [x] Creature generator, Blender half: species list, three body generators, painted maps, levels of detail, previews, seven first animals
- [x] Creature generator, Unity half: install and test `Tools/Creatures/unity` (shader, Species assets, prefabs, spawner with pooling, editor window), a check, pictures in the game's water, frame rate with a full sea
- [ ] Creature generator: better dumbo octopus and isopod; generators for rays, cetaceans, eels, squid and nautilus, crabs and shrimp, echinoderms, sessile animals, turtles; swap the old reef shark and anglerfish over
- [x] Wildlife log screen (his concept picture in `Reference/Wildlife`): zones with counts, All / Captured / Sighted / Undiscovered, cards, detail panel
- [x] Cameras: Pocket camera ($120, home atoll), Dive camera ($450, Palau), Camera rig ($800, Palau, on the submarine); Q takes a picture, J opens the log; a first picture pays by rarity (prices and pay are proposals for the owner)
- [x] Animals of the air and shore (`Shore.cs`): sea birds near and far at any place within 2.5 km; ground animals once ashore at a port
- [x] (seen 2026-12-27, evening: `Screenshots/ashore-*.png`) Wildlife, still to look at: a ground animal standing ashore (crab at night at the home atoll, deer and macaque in Japan) has not been seen in a picture yet; only two near birds appear in the first seconds
- [ ] Cameras to buy and a way to take a picture; a photo marks the animal Captured (prices proposed for the owner)
- [ ] Bone rigs and animation clips in the generator (the owner asks for rigs for land animals and birds), exported in the FBX and played in Unity
- [ ] Bird generator: brown booby, great frigatebird; flap, glide, soar, dive, land, take off, walk, perch, preen; three ranges with a flat picture far off; simple flocks
- [ ] Coconut crab (from the isopod's parts, with claws, sideways walk) and green sea turtle
- [ ] Quadruped and primate generators: sika deer, Japanese macaque, Philippine tarsier; then saltwater crocodile, brown tree snake, Mariana fruit bat, cassowary, birdwing butterfly
- [ ] Species list: range, island limits, elevation, distance from coast, activity times, season, weather, nesting, movement type, social behaviour, conservation status; habitat-based spawning on land
- [x] New ports (the owner, 2:02 AM): the Philippines (Pacific side of Mindanao) and eastern Indonesia (Raja Ampat), each with a dock, a market and fuel, fuel docks on the way from Palau, and which boats reach them; on the map
- [x] What the new ports sell (the owner: (message left out)): Philippines hull 3 to 4 and speed 3 to 4; Raja Ampat lamps 1 to 4 and air 1 to 3

### Gear versions and features (the owner, 2026-12-27, 2:40 PM)
- [x] Diving gear: 25 models, versions 1.0 to 3.0, features with hover text, regional tanks, air gauges by model
- [x] Shops list only what they sell and never say where other things are sold; catalogue screen (K) says where everything is sold
- [x] Submarine parts and boats: versions 2.0 and 3.0, features (Life Alert, Backup Tank, Depth Alarm, Tally Tag, No Fuel, Fuel Saver, Nuclear)
- [x] Regional look of gear on the diver and on the gauges (tank colour, dial colour, bar readout for Japanese gear)
- [ ] Regional looks could go further: wetsuit colours, a different dial face shape, fins other than carbon
- [ ] Versions or features for gadgets and cameras, only where one makes sense
- [x] In-dive tests for Silent Dive, Turn-Back Marker and Depth Alarm; update AgentScripts/FastLimit.cs to read Data/gear.csv
- [x] Changing to a smaller boat: stores cross as far as she has room, the rest waits on the boat you left
- [x] Shrink the game file: 2,042 MB with 202 animals, now 1,095 MB

### Music by the music collaborator (the owner, 2026-12-27, about 4:10 PM, in the sound, weather and story thread)
(message left out).
- [x] Music switch and volume on the pause screen, separate from the other sounds
- [x] Music that changes with the place: title, home island, open sea by day and by night, ports, and the five zones under water
- [x] Music for events: shipwreck, shark circling, shark attack, storm, whale, capsized, big find
- [x] A radio on the boat that plays the songs the player picks
- [ ] The music collaborator's files put in the game, each with his name for it, and his name in the credits

### The sky and ships at night (the owner, 2026-12-27, about 5 PM)
- [x] Stars right for the date and place, and moon cycles (day 1 is 12 November 2038)
- [x] Lights for ships at night
- [x] Storm run job in the Marshall Islands, $9,000 (the owner: (message left out)); lightning in storms
- [x] A real star catalogue in place of the 224 written by hand, and the planets

### Islands and shore animals (the owner, 2026-12-27, evening: the island kit brief, then (message left out))
- [x] The island kit: one entry makes an island's coast, hills, sea bed, path, plants, habitats and a dive from its beach (`Tools/Islands`)
- [x] Lookout Island, 7.4 km from home: pier in a cove, dark headland, mangrove inlet, path to a lookout, dive from the beach
- [x] Toto Island, a steep volcano with a steaming crater, and Bunaken with Manado Tua (2026-12-28; no shop or fuel at Bunaken yet)
- [x] Credits: "© OpenStreetMap contributors", for Bunaken's coast
- [ ] With the same kit: a low reef islet, a cluster like Palau's Rock Islands
- [ ] From the brief, not built: tidal pools, understory along the trail, undercut limestone cliffs, tides (the game has none)
- [x] 36 sea birds and land animals at the ports where they really live, and 6 rebuilt sea animals: 202 in the game
- [x] The note (message left out) in the working files (`Docs/BUILD-THE-TOOL-FIRST.md`)


## Asked by the owner, 2026-12-29
- [x] (message left out): an Engine page at every port shop, four levels each of fuel tank, mileage and engine power, for every boat that burns fuel. Data: `boat_parts.csv`. The numbers and prices are proposals
- [x] (message left out): 13 emails, `scene_emails.csv`; a new cut scene needs a row there
- [x] (message left out): under water. In the boat and ashore it stays under the compass, which has the top of the screen
- [ ] A small arrow on the HUD panels that opens a size slider (0 to 100) and a choice of corner. He asked for an opinion first: Claude is for it; waiting for his yes
- [ ] Graphics settings: Low, Medium, High, Ultra, Custom and Adaptive, a rate limit, a test that picks the best, figures on F3, and a performance budget for all new work. Built outside Unity, `Staged/finishing/02-graphics-quality`; waits for the Unity turn
- [x] Approved: fuel at Bunaken $1.60 a litre; the best sonar 220 m

## Small fixes for later (the owner, 2026-12-28: once more important things are finished)
The owner: (message left out) Something that does disrupt play is still mended at once.
- [x] Bunaken: a 15 cm step where the pier's boardwalk meets the sand (at 3.8, 68.2). It can be walked over.
- [ ] `IslandToto` and `IslandBunaken` stop their dive on a clock and call it a failure at 3.3 m and 1.4 m, where 3.5 m is asked. The sea floor is as designed; the checks need a longer swim, or to begin nearer the wall.
- [ ] Toto's crater: the ash shows repeating stripes seen from above.
- [ ] Home atoll and ports: the pale water ends in a fairly sharp edge where the islets' sand stops 1.3 m down. A deeper sand shelf round them (in `BuildRowing.cs`) would let it fade.
- [ ] Trees and mangroves standing in water, wrecks, reef tops and the far real coasts get no surf line: their shaders have no depth-normals pass.
- [ ] The shore look needs the ambient-occlusion setting to stay on (it makes the depth picture early). To make it safe for good: Depth Texture Mode = Force Prepass in `Game/Assets/Settings/PC_Renderer.asset`. `Sea.Shore = false` switches the look off.
- [ ] Toto: the shallows are the same turquoise as a coral island's; darker water over black sand would suit it.
- [x] (message left out) can print over the words of a tape (`Radio.cs` strip and the arrival message share a spot).
- [ ] A hull in a plume keeps the whole screen red for as long as it burns: perhaps too much.
- [ ] Vent chimneys stand close together, about five to a bench: perhaps too many.
- [x] Speed: the render pipeline copies the whole screen each picture (`m_RequireOpaqueTexture` in `PC_RPAsset`) and no shader reads it (searched 2026-12-29). Turn it off, look at the sea and a dive, measure before and after.
- [ ] Speed (job 3.21): the level 7 submarine lamps and a full set of animals take a deep dive from about 105 frames a second to 80 in the editor.
- [ ] Silt: the lamp's beam shines through the murk and is cut off sharply at the submarine's nose.
- [x] The giant squid is so dark that it is hard to see, passing or holding on. A little more light on it.
- [ ] Palau's shop, balance job: about 92 rocks a dive on the wall now.
- [ ] A Controls line on the title screen; mouse buttons and a controller.
- [ ] Bunaken's reef wall is about 80 m of shallow swimming from the beach: a long way on a small tank. Perhaps a way to dive nearer the wall from the boat.

## Graphics steps (the owner, 2026-12-28: (message left out))
**Order (the owner, 2026-12-28, about 3:50 PM): (message left out).** Steps 2 to 10 start Jan 10, see `BUILD-QUEUE.md`, Part B. (This replaces the thread's own earlier choice of doing steps 2 and 3 first.)
Worked through in order by the graphics thread with several agents at once. Each step: map, design, build, test for frame rate, pictures.
- [x] 1. The sea at the surface: surf at the shore, pale shallows, the bed showing through (2026-12-28). Not done: more foam on the open sea (the plan's optional step 4)
- [ ] 2. Underwater light: light shafts, haze with distance, colour by depth, a look for each zone
- [ ] 3. Repeating ground textures: Toto's ash stripes, the Cormoran's hull, the sea bed's tiles
  - Begun 2026-12-29 (the owner asked for rock and terrain templates after the volcano pack): the ground of the three kit islands is photographs now and Toto's ash stripes are gone (`Templates/README.md`, "Rock and terrain"; `BUILD-LOG.md` of that day). Still to do in this step: the Cormoran's hull, the sea bed's tiles, the port islands' cliffs (`Triplanar.shader`), reshaped boulders.
- [ ] 4. Trees and plants: leaf shapes, colour variety, wind sway
- [ ] 5. The sky: fuller clouds, sunrise and sunset, haze at the horizon
- [ ] 6. Storms: spray off wave tops, darker clouds, a wet boat
- [ ] 7. Wrecks: rust, coral and weed growth, silt
- [ ] 8. The diver and people: smoother swimming, better wetsuit and tank
- [ ] 9. Boat wakes and splashes: bow waves, oar splashes, a trail
- [ ] 10. Overall finish: glow on lights, colour grading, softer shadows
**Decided by the owner, 2026-12-29:** the San Francisco Maru stays where she is, on the Micronesia wreck slope, though that is about 48 km from her true position. (message left out)

## Asked by the owner, 2026-12-29, about 8:25 PM
- [x] He had asked to talk before the trenches, to hear the plans: (message left out) No hold. Tell him the plan before anything big is added there.
- [x] To settle: (message left out) **In the game, 2026-12-29:** the Upright diver, the only one that reaches the bottom.
- [x] The first submarine must not reach the bottom of Challenger Deep. It could not before either (1,700 m, or 2,540 m with every upgrade); the `ZoneTrench` check now holds that for good.
- [x] **Submarines.** (message left out) Researched, with a line-up to pick from: `Docs/Submarine plan.md`. Waits for his pick; build nothing before. **In the game, 2026-12-29:** one work submarine with three frames, six others.
- [ ] **Submarines and boats, the owner's ideas** (2026-12-29, 9 PM): nine pictures in `Reference/Submarines`; a boat must be big enough to hold a submarine to take it to sea; ore is brought up and placed on the boat; players may own several submarines. All in `Docs/Submarine plan.md`. Going ahead with agents since about 9:07 PM (his word). **The submarines, the carrying rule and passing up ore are in the game, 2026-12-29.** Left: the three boats (Interceptor, Glass-keel boat, Deep-sea cargo ship): modelled, with a plan in `Staged/submarines/boats-plan/PLAN.md`.
- [x] **Cargo trunks** (the owner, 2026-12-29): fixed to a boat to carry more ore or a bigger submarine. See `Docs/Submarine plan.md`. After the fleet and carrying rules. **In the game, 2026-12-29, 10:41 PM:** towed behind the boat, `BoatTrunks.cs`, prices proposed.
- [x] **Look round in 360 degrees with the mouse** (the owner, 2026-12-29, 9:40 PM): (message left out); he chose right-click everywhere, on foot too. Written and compiled with the fleet in `Staged/submarines/2-fleet-and-carrying`; goes in with it. **In the game, 2026-12-29, 10:33 PM.**

## Asked by the owner, 2026-12-30, just after midnight
- [x] **Shop in stats, not sentences.** (message left out) Bars in `SubStats.cs`, in the shop and the catalogue (K).
- [x] **Upgrades belong to one boat or submarine.** (message left out) `OwnParts.cs`, `BoatParts.cs`; the shop's page says FOR whom, Tab changes the submarine, and Swap parts moves them.
- [x] **Two cheaper, bigger submarines to walk about in**: (message left out). Patrol submarine and Reef gallery, `Tools/Models/sub_walkin.py`, `SubWalk.cs`, key G.
- [x] **Not every submarine reaches the trenches.** Sunlight: Reef gallery. Twilight: Bubble, Patrol. Midnight: work submarine, Manta. Abyss: deep frame, Long-range explorer, Ore hauler, Sovereign (was Trenches). Trenches: heavy frame, Upright diver.
- [x] Three new boats: Interceptor, Glass-keel boat, Deep-sea cargo ship.
- [ ] Glass-keel boat: going below to look through the glass (`Staged/submarines/boats-plan/PLAN.md`, section 3). For now she is sold as a plain boat.
- [ ] Submarines seen on the cargo ship's cradles, and her trolley and cranes working (same plan, section 5).
- [x] **Parts page with headings** (the owner, 2026-12-30, about 1:20 AM, on a picture of the Air page): (message left out) Columns PART, the number, FITS, PERKS, COST; a Tune-up line with the number it gives; ITEM and COST over every other page.
- [x] **Classes, extras and perks**: (message left out). Four classes (Light, Standard, Heavy, Upright); 24 extras in `Data/Proposed/sub_extras_proposed.csv`; perks Silent Running, Shark Guard, Ore Saver, Backup Tank, Life Alert, Depth Alarm, Tally Tag. All PROPOSED.
- [x] **Shop wording, audit and tabs** (2026-12-30, 1 to 1:30 AM): (message left out).
- [x] **Depth chart**: (message left out) (2026-12-30).
- [ ] **The real ocean**: `Docs/Real ocean check.md`, BUILD-QUEUE.md Part 2b, from 5 AM on 2026-12-30.
  - [x] Current runs west, squalls come with the trade wind, earthquakes, sounds of the deep, cold water with a dial (2026-12-31). Left: the waves' direction, currents on the map, the nightly climb.
- [x] **Speed under water**: 68 to 156 pictures a second at High, 2560 x 1440, same picture (2026-12-31, `Docs/Speed/README.md`).

## Asked by the owner, 2026-12-30, about 8:10 PM
- [x] **Touching bottom**: the cut scene as planned, and a wreck of Sub One where the story says she lies. (message left out). In the game the same evening.
- [x] Ternate: the island and its dock, and shops with fuel at Ternate and Bunaken (2026-12-30).
- [ ] For the owner to look over: fuel at Ternate $1.60 a litre, and what the two new shops sell.
- [x] Shore stops on Halmahera and Sulawesi, 13 of their land animals, a wall tank, a fast ore bag, creaking hull ribs, amber lamps, and Ternate's reef with the walking shark at night (2026-12-31).
- [ ] For the owner to look over: the prices of those four ($900, $420, $9,000, $4,500) and of the charges ($500 and $1,800 are the design doc's; where they are sold is not).
- [ ] Not made yet: climbing, gliding and skipping (cuscus, tarsier, flying lizard, mudskipper all walk or slide), the standardwing's dance, mounds of the mud lobster.

## Asked by the owner, 2026-12-30 late and 2026-12-31, in the animals chat
- [x] **Quest book sections**: the main story, quests, shipwrecks, lost things, achievements (F1). In the game 2026-12-31.
- [ ] **A phone for calls and texts**: not started; brief and three questions in `Docs/Briefs/phone-brief.md`, for the sound, weather and story chat.
- [x] **Nico Flores** (home atoll, birds and shore animals) with 12 new birds and shore animals. In the game 2026-12-31.
- [x] **Mateo Taitano** (Guam, sharks) with the sharks put right by region. In the game 2026-12-31.
- [x] **Isabel Manglona** (Northern Marianas, vent life) with two new vent sites. In the game 2026-12-31.
- [x] **Samuel Riklon** (Marshall Islands, abyssal life) with 10 abyssal animals. In the game 2026-12-31.
- [x] **Amihan Reyes** (Philippines, whales and dolphins); no whale or dolphin was missing, chances put right. In the game 2026-12-31.
- [x] **Lina Kila** (Papua New Guinea) with 12 reef fish. In the game 2026-12-31.
- [x] **Maria Mambrasar** (Raja Ampat) with 5 rays and 4 sea turtles. In the game 2026-12-31.
- [x] **Minni Mozzarella and the secret Gooseberry Island**: person, 19 frogs, geese and cats, sanctuary, tattoo mission, secret achievement. In the game 2026-12-31.
- [x] **Yuki Nakamura** (Japan, the bizarre) with 11 animals; redone less anime-like at the owner's word. In the game 2026-12-31.
- [x] **The phone** (F2): texts with two answers, calls, contact photos from the owner's pictures, Nico without one. In the game 2026-12-31. All texts are drafts for the owner.
- [x] **People's graphics**: own shader for skin, hair, eyes and cloth; hair as strands; brows levelled; cloth turned right way out (Samuel's shirt band). In the game 2026-12-31.
- [ ] To look into: the quest book check found only 8 kinds of animal that no buyer but Marina is known for. Count them properly; if true, Marina may need something that stays hers.
- [ ] People, still open: Maria's brow line is painted hard on her skin; Minni's hair is 190,000 triangles (watch the frame rate on her island); goose clips are not played; frogs are 2 to 12 cm and hard to photograph; a wetter, deeper eye; the player and the shop clerks have the new shader but not the strands.
- [x] **Faces and bodies nearer his pictures**: one or two passes each on the new people. Still plainer than the pictures: a real likeness needs sculpted faces. Marina and Lenora have small improvements waiting in `Staged/people/3-faces`, not in the game.
- [ ] For the owner to look over: every line the four new buyers say, and their multipliers (`Docs/Animals/PHOTO-BUYERS.md`).
