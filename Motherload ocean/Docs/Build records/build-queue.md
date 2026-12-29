# Build queue: from here to a finished game

> # ⚠ BIG TASK? BUILD THE TOOL FIRST
> The owner, 2026-12-27: before a big task, write yourself a prompt to build something that makes it efficient (a Blender generator, a game system, a checking tool), build that, then do the task with it.
> Big means three or more of the same kind of thing, or steps a later job will repeat. The prompt to fill in, and the tools that already exist: `Docs/BUILD-THE-TOOL-FIRST.md`.

The owner asked for this on 2026-12-27, Detroit time:

- 4:29 PM: (message left out)
- 4:35 PM: (message left out)

One queue, worked from the top, so runs never fight over Unity or build the same thing twice.

## Plan, 2026-12-28
The owner, about 3:50 PM: (message left out). The build order in waves is `Staged/plan/PLAN.md`, how to build a job outside Unity is `Staged/plan/HOW-TO-BUILD.md`. **Wave 1 is in the game** (site kit with the Palau drop-off, dive hooks, water by depth, budget tool); Indonesia's tables (`Staged/indonesia/01-tables`) wait for 1.3 and 1.4 and go in just before them. **The deep half of wave 2 is in the game too:** 2.2, 2.4 (first half), 2.5, 2.6 (first part), 3.1, the Twilight Zone pass (Night 3), the giant squid and the glow swarm. **For the nightly run (the owner, 2026-12-28, 8:05 PM: (message left out)):** go deeper first, before Night 2 and before Indonesia. In this order: 2.1 Mariana vents with Night 4 (Midnight), 2.8 Marshall deep plain with Night 5 (Abyss), 2.9 the upper trench. Briefs: `Staged/plan/PLAN.md`, wave 3. How sites, ore, hazards, water and hooks work: the three CONTRACT files in `Staged/deep`. Models in Blender. New scripts read `Controls.Now`, never `Keyboard.current`. All they need is in the game. Then Night 2. The Sunlight Zone (Night 2) is yours; put its water, light and snow in `Data/zone_looks.csv` and join in through `Staged/deep/CONTRACT-hooks.md`, leaving `Dive.cs` alone. The Twilight Zone (Night 3) is done. A folder with BUILT but no READY waits for the session that builds the wave; do not install it. Do not build a deep dive site another way: the kit makes them from table rows.

## Order from 2026-12-28, 9:08 PM (this wins over the order above and below)
The owner: (message left out) and, about the empty sea: (message left out)
1. The deep zones, as above: 2.1 with Night 4, 2.8 with Night 5, 2.9.
2. **Job D1, D2, D3: a dive site each for Japan, the Philippines and Papua New Guinea** (below).
3. **Job W1: open water, one test patch** (below).
4. Then Night 2, then Indonesia (Part 1) and the rest.

- [x] **D1 Japan dive.** Done 2026-12-28 (project chat): Sagami Bay slope, 25 to 650 m, a first pass. A shallow-to-deep reef and slope off Japan, made with the site kit from table rows like the Palau drop-off, open to the boat that reaches Japan. Japan's sharks must be meetable at their depths. Real place, depths and rock only. Check: dive it, see at least three Japan-only animals, frame rate above 100.
- [x] **D2 Philippines dive.** Done 2026-12-28 (project chat): Philippine Trench edge, 60 to 950 m, a first pass. The same for the Philippines. Run the animal job for the region first if it is not staged.
- [x] **D3 Papua New Guinea reef dive.** Done 2026-12-28 (project chat): Rabaul reef, 12 to 200 m, a first pass. The same, shallow (the vent field, 2.3, is the deep one).
- [x] **W1 Open water, test patch.** Test area built 2026-12-28, 11:45 PM (project chat): 150 km round Palau. Whole sea on the same night (coordinator passed on: go ahead, easy to undo by the radius in `Data/open_water.csv`), with detail by distance to sites and islands. Extra storm detail is not built. Dive anywhere out at sea: the bottom at the real depth for that spot, mostly empty, animals at random by region and depth (`species.json` already has both). Only the water round the player is built; where the bottom is below what the gear can reach, it is water only. Needs a coarse real depth grid of the game's area: NOAA ETOPO 2022 (public domain), about 1 arc-minute. **The map is downloaded** (the owner, 2026-12-28, 9:12 PM: (message left out)): `Tools/Globe/noaa/etopo2022_60s_surface_115E-170E_15S-40N.nc`, 43.6 MB as downloaded; pack it to 2-byte metres (about 22 MB) or coarser for the game. Build one patch, write down the added file size and the frame rate, and tell the owner before covering the whole sea. If it adds more than about 100 MB or drops below 100 frames a second, stop and say so.
  - **Detail levels** (the owner, 9:12 PM: the far ocean (message left out); (message left out), less (message left out), and (message left out)). Three steps: full at dive sites; good round them and the islands, fading with distance so no edge shows; plain far out (simple floor, few animals), enough to give the feeling that the whole ocean is mapped. In storms, put the extra detail at the surface (waves, rain, sky, spray): that last point is Claude's proposal.

## Who works on it

- **(message left out)**, 2:00 AM, the only task on this queue (the owner, 2026-12-27, 4:48 PM: (message left out)). It works from 2:00 to 9:00 AM (the owner, 4:49 PM: (message left out)): its own week plan job first, then jobs from this queue one at a time. No new job after 8:00 AM.

## One animal region a day (the owner, 2026-12-28, 8:13 PM: (message left out))
Each night, one line of this list, alongside the first queue job, because it needs no Unity (about half an hour of Blender; four at a time at most). How: `Docs/Prompts/animal-kinds.md`. All the species are chosen and written already in `Tools/Creatures/batches/shark_kinds.py`; real species only. Stage it, look at the sheets, write INSTALL.md, READY last. Tick here when staged; installing is the Unity turn's work, after `Staged/animals/3-kinds`.
- [x] Japan and the small islands (71): staged 2026-12-28, `Staged/animals/4-japan-kinds`; not installed yet
- [ ] Philippines (22): `region.py draft philippines Staged/animals/5-philippines-kinds`
- [ ] Papua New Guinea (16): `papua`, `6-papua-kinds`
- [ ] Indonesia (24): `indonesia`, `7-indonesia-kinds`

## Rules for every run

1. Follow "Rules for every run" in `INDONESIA-PLAN.md`. They apply to every job here: one job at a time, wait or stop if Unity is in use, a restore copy, true scale, reuse, free local tools, nothing bought or published, leave the game playable.
2. Take the first job that is not ticked, not marked "needs a look" and not marked "waits for the owner". Write (message left out) beside it before starting, and clear that mark at the end.
3. **Look before building.** This list was written from the build checklist, which is behind the game in places. If a job is already done, prove it with a check, tick it and take the next one. If part is done, build only the rest.
4. Tick a job only when its check passes and the game builds. If it is too big for one run, split it into "a" and "b" here, finish "a" and stop.
5. After two failed tries, write "needs a look" with one line on why. If three runs in a row fail or can't start, turn this scheduled task off (never delete it) and say why in `BUILD-LOG.md`.
6. If the usage limit is reached, stop cleanly. Never turn on paid extra usage.
7. What the owner has said most recently wins over this file. Add his new asks to the right part rather than start another list.
8. Real animals, depths, rocks and history only, except what the design doc already invented. Prices and existing numbers stay as they are unless a job says otherwise.

## Corrected on the PC, 2026-12-27

- Unity is shared through `Tools/unity-turn.ps1`. Read `Docs/Threads/README.md`.
- The game already has 166 animals, gear with upgrades 1.0 to 3.0 and features, a Catalogue screen (K), and heat shield levels 1 to 6 in `upgrades.csv` with upgrades. Job 2.2 is therefore mostly a check plus the visible change on the submarine and the plume damage.
- A fix that takes about 770 MB off the game file is staged in `Staged/size/animal-pictures` for the Unity hand-off chat. Job 3.21 starts from whatever that left.
- Each market's favourite ore is already in `Data/markets.csv`; job 3.9 is showing them.
- On screen, gear steps are "upgrades", never "versions".

## Tool ready, 2026-12-27: the island kit
Use `Tools/Islands` (README there) for the land in jobs 1.2, 1.3, 1.6, 3.1 to 3.4 and 3.12: an entry in `islands.json` makes the coast, hills, sea bed, path, plants and a dive from the beach. Lookout Island, 7.4 km from home, is the first and is in the game. From the owner's brief, still to make with it: a low reef islet, a steep volcanic island, a cluster like Palau's Rock Islands (needs undercut cliff pieces).

## Part 1. Indonesia (8 jobs)

The details are in `INDONESIA-PLAN.md`. Tick them in both files.

- [ ] 1.1 Both places in the game. In progress, 2026-12-28, 4:40 PM (queue build session: the tables only, `Staged/indonesia/01-tables`)
- [x] 1.2 Bunaken and Manado Tua: land and dock. **In the game since 2026-12-28** (`Staged/islands/2-volcano-and-bunaken/DONE.md`, with its rows for 1.1). Left for 1.4 and 1.6: shop, fuel, the mainland shore stop, land animals
- [ ] 1.3 Ternate: land and dock
- [ ] 1.4 Both shops
- [ ] 1.5 The new gear
- [ ] 1.6 Land and shore animals
- [ ] 1.7 The dives and the sea animals
- [ ] 1.8 Play it end to end

## Part 2. The deep ocean (12 jobs)

The 2 AM build does the first pass of each zone: light, drifting snow, animals and the feel of the bottom (Midnight Wed Dec 30, Abyss Thu Dec 31, Trenches Fri Jan 1). Read what it built first. These jobs add the places, ore, dangers and gear on top.

- [ ] **2.1 Mariana volcano vents, 1,000 to 3,000 m.** The dive site itself: chimneys 10 to 15 m tall, vent shrimp and mussels at their real depths, copper, zinc and gold sulfides in the chimney walls. Hot plumes hurt the hull (`hazards.csv`). Check: ore only in its depth band; plume damage as the file says.
- [x] **2.2 Heat shields, six tiers** **In the game, 2026-12-28.** They do nothing until 2.1: add `Reef.Shares["Hot vent"] = () => player.PlumeShare();`., sold where `upgrade_shops.csv` says, with upgrades 1.0 to 3.0 and a visible change on the submarine. Check: each tier cuts plume damage by its number.
- [ ] **2.3 New Guinea vent field, 1,000 to 2,000 m.** A different layout from 2.1: low mounds and a collapsed vent. Check as 2.1.
- [ ] **2.4 Sonar.** First half in the game, 2026-12-28 (X). Left: 2.4b, pockets, buried ore, nodule and mud fields (`reef.Finds()`), the lure told apart. The sonar half of the lights and sonar tiers: a ping, a picture of the walls and floor beyond the lamp, ore and hydrate pockets from tier 2, the anglerfish trick told apart. Check: range matches the tier.
- [x] **2.5 The deep submarines' own bodies.** **In the game, 2026-12-28.** Separate models for the deep-diving (4,500 m) and full-depth submarines, at real size, with each one's own three upgrades, and new parts showing on the outside. Check: measured sizes, save and load.
- [ ] **2.6 Deep ore and rock.** First part in the game, 2026-12-28 (`Staged/deep/CONTRACT-pieces.md`). Left: 2.6b, every ore on every site, when the sites are there. Every ore not yet in the game and the rock formations that carry it: crusts on seamounts, nodules on the plain, sulfide chimneys, hydrate in the slope. Check: each appears only in its band and sells at every market.
- [ ] **2.7 Deep dangers.** Basalt boulders and charges, hydrate gas blasts, mud avalanches with a 4-second rumble first. Check: each warns, hits and can be escaped.
- [ ] **2.8 Marshall deep plain, 3,500 to 6,000 m.** The dive site: a flat plain, scattered nodules, a whale fall, silt that hides the view after touching down. Check: frame rate above 100, silt clears.
- [ ] **2.9 Challenger Deep, 3,000 to 6,500 m.** The upper slope and the start of the trench walls, with the real depth data already used for the map. Check: a full descent and return in the full-depth submarine.
- [ ] **2.10 Challenger Deep, 6,500 m to the bottom at 10,935 m.** Walls closing in, the narrow floor, abyssite and trench heartstone, snailfish no deeper than about 8,200 m, amphipods, sea cucumbers and xenophyophores below. Cut scene: touching bottom. Check: depth reads 10,935 m on the floor.
- [ ] **2.11 The abyss suit.** Nine parts sold in Japan and the nine tasks that earn them (`abyss_suit.csv`). Split it in two if needed. Check: each task can be finished and is remembered after saving.
- [ ] **2.12 Walking on the trench floor.** Leave the submarine in the suit: slow steps, silt, lamp, tether, and a safe way back. Then play the whole deep ocean from 1,000 m down, fix what is wrong, run the full `all.ps1`, and save six pictures. Check: walk 200 m out and return.

## Part 3. Finishing the game (24 jobs)

**The rest of the places**

- [x] **3.1 Palau drop-off, 200 to 1,000 m** **In the game, 2026-12-28.**, with its own wall, animals and ore.
- [ ] **3.2 Micronesia wreck slope, 40 to 800 m**, with wrecks big enough to explore inside. War graves are filmed and left alone.
- [ ] **3.3 Raja Ampat dive**, if it has only a port. (The Philippines moved up to D2.)
- [ ] **3.4 Small places.** Fuel docks and wreck floats you can step onto, and sharper close-ups of the ports on the map.

**Things to do**

- [ ] **3.5 Gadgets:** decoy flares, cutting torch, harpoon winch, repair drone.
- [ ] **3.6 Consumables and relics:** the six consumables and five relics in `Data`.
- [ ] **3.7 Island jobs, first three:** salvage, rescue, photo hunt.
- [ ] **3.8 Island jobs, last three:** ore order, survey, storm run (needs storms from the 2 AM plan).
- [ ] **3.9 Markets.** Each island's own ore prices and favourite, shown at the terminal and in the Catalogue.
- [ ] **3.10 Boats still missing:** dive catamaran, expedition ship and ship turbines.
- [ ] **3.11 Ghost nets, protected coral, and the giant squid and glow swarm**, whichever the zone nights did not finish.

**Story**

- [ ] **3.12 The home atoll's five layers of history:** what each left behind, and what finding it unlocks (story doc).
- [ ] **3.13 Cut scenes: the submersible's first launch, and crossing 1,000 m into the dark.**
- [ ] **3.14 The company's trail:** abandoned machinery and recorded transmissions through the Twilight and Midnight zones.
- [ ] **3.15 Passage home** as something to save for and buy.
- [ ] **3.16 The later story.** The empty submersible, the landslide scar and the lost crew. **Waits for the owner:** the secret in the story doc.
- [ ] **3.17 The ending and the choice.** **Three endings, not two** (the owner, 2026-12-28; `ENDINGS-PLAN.md`): publish, settle, science review, each playing differently after the choice. The choice screen and the three ending scenes are **in the game since 2026-12-28** (the owner: (message left out); `Staged/sound-weather-story/7-story/DONE.md`), but can't be reached until the trench can be dived. Next, build the play of each path: settle, publish, science review. No prices or rates until the pacing run.

**Polish**

- [ ] **3.18 Screens.** One look and one layout for every screen, checked at phone-stream, laptop and full monitor sizes. The owner has not said which screen bothers him most; start with the one a new player sees first.
- [ ] **3.19 Sound and music.** Fill the silent places: ports, animals, shops, deep water, and quiet original music made in code.
- [ ] **3.20 Balance.** Play the money path from the first dive to the abyss suit using the test powers. Compare it with the target in the design doc, write the results in `Docs/Money report.md`, and propose changes there. Change numbers only where something is broken.
- [ ] **3.21 Speed and size.** Steady frame rate in every place, shorter loading, smaller game file.
- [ ] **3.22 Settings and saving.** Key changes, controller, volume, text size, several save slots, and old saves still opening.
- [ ] **3.23 Two full playthroughs.** New game to the trench floor, once on foot and by rowboat as a new player would, once at speed. List every fault, fix the worst, add the rest here as new jobs.
- [ ] **3.24 Finished build.** Credits and licences for everything free that was used, full `all.ps1`, a clean build, and a one-page note for the owner on what is in the game and what was left out. Putting it on a store or sharing it is his decision, not a job here.

## About how long

At one queue job a night (a seven-hour night may fit two or three): Part 1 ends about Mon Jan 4, Part 2 about Sat Jan 16, Part 3 about Tue Feb 9. With both nightly tasks on the queue it could be sooner. Some jobs will need a second night, so treat these as estimates.
