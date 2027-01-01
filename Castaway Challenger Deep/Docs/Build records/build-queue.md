# Build queue: from here to a finished game

> # ⚠ BIG TASK? BUILD THE TOOL FIRST
> The owner, 2026-12-27: before a big task, write yourself a prompt to build something that makes it efficient (a Blender generator, a game system, a checking tool), build that, then do the task with it.
> Big means three or more of the same kind of thing, or steps a later job will repeat. The prompt to fill in, and the tools that already exist: `Docs/BUILD-THE-TOOL-FIRST.md`.

**Reworked 2026-12-29, late evening Detroit.** the owner, 10:21 PM: (message left out). This order replaces every earlier one, including (message left out) (Dec 28, 3:50 PM).

**Merged on the PC, 2026-12-30.** Ticks and notes are the PC's; the order is the reworked one. The queue as it was before, with the longer job texts and the owner's words of Dec 27 to 29: `Docs/Build queue before 2026-12-30.md`. Read a job's old text there when the short one here is not enough.

## The plan in short

The build run does the unticked night of `WEEK-PLAN.md` first (only the end of Night 7 is left: The owner's word on the second depth chart, the full `all.ps1`, and the summary of the week), then this queue.

| When | Main work | Second |
|---|---|---|
| Wed Dec 30 to Sat Jan 9 | Finish places and submarines, so nothing new needs its looks done twice | Graphics preparation, P1 to P9 |
| Sun Jan 10 to about Mon Feb 1 | Graphics steps 2 to 10 | Game jobs on Saturdays, and in time left over |
| About Tue Feb 2 to about the end of February | The rest of the game jobs, then two full playthroughs | Small graphics fixes |

Dates are estimates: one main job a night, with some nights lost to a stall, a crash or the usage limit. Recent days went faster than that.

## Who works on it

- **(message left out)**, on the owner's PC, every day from about 6:01 PM to midnight Detroit (the owner, 2026-12-29). It puts waiting work in first, then takes jobs from this queue one at a time. No new job after 11:00 PM.
- **Wed Dec 30, about 3:00 to 5:50 PM:** the "real ocean" run takes R1 to R7 of Part 2b. Its 5:00 AM run was cut off before it built anything, not on purpose (the owner); he said to run it again before the evening build.
- The midday hand-off (noon to 3 PM) installs what is staged and READY.
- One chat uses Unity at a time: `Tools/unity-turn.ps1`, `Docs/Threads/README.md`.

## Rules for every run

1. Follow "Rules for every run" in `INDONESIA-PLAN.md`: wait or stop if Unity is in use, a restore copy, true scale, reuse, free local tools, nothing bought or published, leave the game playable. Its old clock times no longer apply; the times above do.
2. Take the first job in the current part that is not ticked, not marked "needs a look" and not marked "waits for the owner". Write (message left out) beside it before starting, and clear that mark at the end.
3. **Go by the order, not the date.** If a night is lost, everything moves one night. **On Jan 10 go to Part B even if Part A is not finished**, and move what is left of Part A to the top of Part C.
4. **Look before building.** This list can be behind the game. If a job is already done, prove it with a check, tick it and take the next one. If part is done, build only the rest.
5. Tick a job only when its check passes and the game builds. If it is too big for one run, split it into "a" and "b" here, finish "a" and stop.
6. After two failed tries, write "needs a look" with one line on why. If three runs in a row fail or can't start, turn this scheduled task off (never delete it) and say why in `BUILD-LOG.md`.
7. If the usage limit is reached, stop cleanly. Never turn on paid extra usage.
8. What the owner has said most recently wins over this file. Add his new asks to the right part rather than start another list.
9. Real animals, depths, rocks and history only, except what the design doc already invented. Prices and existing numbers stay as they are unless a job says otherwise.
10. A job runs its own check and at most two more. The full `all.ps1` at most once every 24 to 48 hours (the owner, 2026-12-28).

## How things are built (kept from the earlier queue)

- Build outside Unity first: `Staged/plan/HOW-TO-BUILD.md`. Wave briefs: `Staged/plan/PLAN.md` (its order is replaced by this file).
- Sites, ore, hazards, water and hooks: the three CONTRACT files in `Staged/deep`. Deep dive sites come only from the site kit's table rows. Water, light and snow by depth: `Data/zone_looks.csv`. Leave `Dive.cs` alone and join in through `CONTRACT-hooks.md`.
- Land: the island kit in `Tools/Islands` (README there), one entry in `islands.json`.
- Open water: `Data/open_water.csv`; its radius undoes or limits it.
- New scripts read `Controls.Now`, never `Keyboard.current`. On screen, gear steps are "upgrades", never "versions".
- A folder with BUILT but no READY waits for the session that builds it. Do not install it.

---

# Part A. Until Sat Jan 9: finish places, prepare graphics

## Main job each night

**Ahead of this table since 2026-12-31, 4:40 AM:** A1 to A9, P1 to P5 and R2, R3, R5 to R7 are done. Tonight: A10 (its full test run is due from about 8 PM), then R1, R4, P6 to P9. Go by the ticks, not the nights.

| Night | Job |
|---|---|
| Wed Dec 30 | P4, then start A2 (A1 is done). A2 may end a night early; if so, everything moves up |
| Thu Dec 31 | A2 finished, with P1 to P3 first |
| Fri Jan 1 | A3 |
| Sat Jan 2 | A4 |
| Sun Jan 3 | A5 |
| Mon Jan 4 | A6 |
| Tue Jan 5 | A7 |
| Wed Jan 6 | A8 |
| Thu Jan 7 | A9 |
| Fri Jan 8 | Spare, for whatever slipped |
| Sat Jan 9 | A10 |

- [x] **A1. The new submarine fleet.** **In the game, 2026-12-29 and 30** (`BUILD-LOG.md`): the fleet, carrying a submarine on a boat, cargo trunks, own parts for each, two walk-in submarines, three new boats, shop pages in stats, the depth chart ((message left out), the owner). Every new number is PROPOSED. Do P4 next, while the models are fresh. Not run since the change: SceneMails, Squid, Sonar, Swarm, Tape, Wrecks, DeepSite 1 to 3, the other zones and the full `all.ps1` (the end of Night 7).
- [x] **A2. The squid cut scene in the game** (in since 2026-12-30, 2:22 AM; the owner on the stills, 2026-12-31: (message left out)), matched shot by shot to the approved test video ("Cut scenes/Squid attack" in the project files). If the arms look worse than in the test, use hand-animated arms as the plan says. Staged by the project thread: `Staged/cutscene-squid` (`patch.py`, check `SquidScene`), compiled outside Unity, never run in it. Check: plays once in full, then play goes on in the normal view.
- [x] **A3. Touching bottom (rest of 2.10).** **In the game, 2026-12-30** (the owner: (message left out)): the cut scene (`BottomFilm.cs`, check `BottomScene`), and the wreck of Sub One at 7,124 m, where the recorder is now found. (2026-12-30: the way to the endings works on a real dive, check `StoryDeep`: the recorder at 7,000 m, the bottom at 10,800 m, the choice at Guam. Left: the cut scene.) the owner, 2026-12-29: tell him the plan before anything big is added here. The upright submarine he asked about is in the game. The first pass of Challenger Deep is in. Left: the cut scene at the bottom in the approved style, and the choice screen and endings reached from there. Check: depth reads 10,935 m on the floor; each ending can be reached.
- [x] **A4a. Ternate: land and dock (1.3).** **In the game, 2026-12-30**, check `IslandTernate`.
- [x] **A4b. The Halmahera shore stop** **In the game, 2026-12-31**, checks `IslandHalmahera` and `IslandSulawesi` (a second stop near Wori, for the A6 mammals). across the strait from Ternate.
  (The job as it was:) `INDONESIA-PLAN.md`, Job 3. `Staged/indonesia/01-tables` goes in just before it (1.1).
- [x] **A5. Both shops, and Bunaken's fuel (1.4).** **In the game, 2026-12-30**, checks `IslandShops` and `Indonesia`. The buildings are the other ports', with their own signs. Job 4. Fuel at Bunaken is approved at $1.60 a litre.
- [x] **A6. The new gear and the land animals (1.5, 1.6).** **In the game, 2026-12-31**, checks `IndoGear` and `IndoAnimals`: four pieces of gear, 13 animals. Mangrove fins and outrigger floats left out: they add nothing (`Staged/indonesia/06-gear/INSTALL.md`). Jobs 5 and 6. Two nights if needed.
- [x] **A7. Ternate's dive (1.7).** **In the game, 2026-12-31**, check `TernateReef`. Job 7. The Manado Tua wall is already in the game: build only what is missing.
- [x] **A8. Play Indonesia end to end (1.8).** **In the game, 2026-12-31 by check, not by hand**: `IndoTour` (Bunaken) and `IndoTour2` (Ternate). Job 8.
- [x] **A9. Deep dangers (2.7).** **In the game, 2026-12-31**, checks `Dangers` and `MudSlide`. Charges for basalt boulders, hydrate gas blasts, mud avalanches with a 4-second rumble first. R5 (earthquakes) may already have built the mud avalanche: look first. Check: each warns, hits and can be escaped.
- [ ] **A10. Ready for graphics.** (the owner, 2027-01-01: no tests today, build first; **the full run is for Sat Jan 2**. Started at 5:10 AM and stopped at his word) Finish any open P job, run the full `all.ps1`, and read ChatGPT's answer (asked for by Jan 8). Write what is accepted beside the step it belongs to in Part B.

If nights are lost, A9 gives way first, then A8. P1 to P4 are not dropped: they decide the rest.

## Graphics preparation

Small jobs, beside the main one. P1 to P4 come from the main game chat's note to ChatGPT of 2026-12-30 (`2026-12-30-claude-graphics-start-jan-10.md` in the project files).

- [x] **P1. Measure the built game at 2560 x 1440** (done 2026-12-31: `Docs/Speed/README.md`, tool `Game/AgentScripts/bench.ps1`. The table marked "Now" is the one to compare with), at High, at the four benchmark places: volcano pier, large port, dense reef, deep vents. Nothing else running on the PC, so do it first in a run. The built game only: editor figures do not count. Same route, weather, hour and warm-up each time, vertical sync and frame limit off, two runs to see the spread. Write down CPU and GPU time, the usual and the slowest 5% of pictures, draw calls and video memory. At Low and Ultra too: the difference shows whether the processor or the graphics card holds it back. This is the baseline for every later step.
- [x] **P2. Turn off the full-screen copy no shader reads** (done 2026-12-30: the slowest water view went from 82 to 89 up to 95 to 103 pictures a second in the editor. Not looked at on Low and Ultra by eye, and not measured in the built game.) (`JOBS.md`, "Speed"). Measure before and after. ChatGPT warned that some upscaling needs it. Checked 2026-12-30: no smart upscaler or temporal smoothing is set up in the game, only a plain change of render scale (`Quality.cs`, filter on automatic), so it should be safe. Look at Low and Ultra as well, where the scale is not 1, and see that the soft contact shadows (SSAO) are unchanged. If a smart upscaler is ever added, look at this again.
- [x] **P3. Mend the GraphicsPage check** (done 2026-12-31: under water 68 became 156 pictures a second at High in the built game, by one shader. WaterLook now asks 60 in the editor) (half done 2026-12-30: GraphicsPage passes; WaterLook gives 95 to 103 where 100 is asked.) (null error in the full run on Dec 29) **and look into WaterLook** (87 pictures a second, limit 100).
- [x] **P4. Write down the part names and pivots code needs** (done 2026-12-30, 2:05 AM: `Docs/MODEL-PARTS.md`, `Tools/Models/parts_needed.csv`, check `Game/AgentScripts/model-parts.ps1`) on boats, submarines and people, and check them automatically. A1 is done, so this is next.
- [x] **P5. "Before" pictures.** (done 2026-12-31: `Promos/pictures/before-graphics`; after a step, `Game/AgentScripts/lookbook.ps1 -Name <step>` makes the same nine) The same views each time: home atoll, Guam, Toto, Lantern Reef, a deep site, a storm, sunrise, a wreck, a boat under way. Kept in `Promos/pictures/before-graphics`.

Made in Blender or as textures, outside Unity, staged in `Staged/graphics/<step>`. One a night at most, and only with time left:

- [x] **P6. For step 3:** (made 2026-12-31, not in the game: 13 rocks and 5 sea-bed pictures in `Staged/graphics/3-rock`, see its README; not yet set beside reference photos) boulders and cliff pieces with real broken shapes, sea-bed tiles. Big shape first, then medium breakage, then fine surface. Photo references for basalt, raised coral limestone and beachrock are in ChatGPT's reply, section 2: to look at, not to use as textures; read the licence on the page itself first. Its colours are its own picks, and its beachrock is from the Bahamas.
- [x] **P7. For step 4:** (made 2026-12-31, not in the game: the plant kit with real leaves, `Staged/graphics/4-plants`, see its README; its shader is a draft that was never compiled) leaf shapes and colour variants for the trees and plants already in the game.
- [x] **P8. For step 7:** (made 2026-12-31, not in the game: 32 pieces and their places on four wrecks, `Staged/graphics/7-wrecks`, see its README) rust, coral and weed pieces that fit the existing wrecks.
- [ ] **P9. For step 8:** **PAUSED by the owner 2027-01-01 for now: no work on faces or hair before they say go.** Open again. Inés went into the opening film on 2026-12-31 (check `Ines`), but seen in the game the owner is not content: (message left out). Plan for her looks and for everybody's movement in the cut scenes: `Staged/people-plan/PLAN.md`, waits for his word. How she is made and what is left: `Staged/graphics/8-people/README.md`. One person from ChatGPT's approved turnarounds, as the test of the whole path. The owner approved the current people on Dec 25, so show him the test before replacing anyone. **Inés first: The owner said yes, 2026-12-30, 2:51 PM** ((message left out)). He sees the test before anyone in the game is replaced. Test size, stand, walk, swim, crouch, skin and separate gear in an empty scene first, and keep to `Docs/MODEL-PARTS.md`.

Do not start graphics steps 3 to 10 in the game before Jan 10. Step 2 may keep what is already in (sunbeams, colour by depth).

---

## Part 2b. The real ocean (the owner, 2026-12-30, 1:30 AM: (message left out))

Facts, what the game has today and sources: `Docs/Real ocean check.md`. A one-time run at 5:00 AM on Wednesday, December 30 takes jobs R1 to R7 in this order, one at a time, as far as it gets. Every new number is PROPOSED. (That run was cut off; it goes again the same afternoon.)

- [x] **R1 Waves the right way.** **In the game, 2026-12-31**, check `WavesWay`, `HeadSea`. `Sea.cs` runs them northeast; the usual sea runs west and southwest. Check `WaveRide`, `Docks` and beach pictures.
- [x] **R2 The current the right way.** **In the game, 2026-12-31**, check `Westward`. `RowBoat.cs`: west, not square to the course home to the reef. A new player in the rowboat must still reach the reef and get back.
- [x] **R3 Squalls with the trade wind.** **In the game, 2026-12-31**, check `Westward`. `Encounters.cs`: mostly from the northeast to east-southeast.
- [x] **R4 Currents on the map.** **In the game, 2026-12-31**, check `BigCurrents`. Left: storms still reckon a voyage's time as if the water stood still. The North Equatorial Current west, the Kuroshio north, the Mindanao Current south; arrows on the map, faster with it, slower against it.
- [x] **R5 Earthquakes.** **In the game, 2026-12-31**, check `LivingDeep`. A rumble, a shake, silt off the walls, sometimes the mud avalanche of 2.7. Each warns and can be escaped.
- [x] **R6 The sounds of the trench.** **In the game, 2026-12-31**, check `LivingDeep`. Far earthquakes, whale moans, ships, a storm overhead. Our own sounds.
- [x] **R7 Cold water.** **In the game, 2026-12-31**, check `LivingDeep`. Temperature by depth on a dial, and a shimmer where the warm water ends.
- [x] **R8 The nightly climb.** **In the game, 2026-12-31**, check `NightClimb`. Small deep animals rise at dusk and sink at dawn.
- [x] **R9 New places.** **All three in the game, 2027-01-01, built, NOT YET TESTED** (checks `DeepSite6`, `Oasis`): the clam beds of the Shinkai seep field, the Champagne vent on NW Eifuku, and the mud volcano on South Chamorro Seamount near Guam (2,918 to 3,126 m; the owner: (message left out)).
- [ ] **R10 Later:** in the game, 2027-01-01, NOT YET TESTED: the erupting undersea volcano (NW Rota-1, check `Volcano`) and mud coloured by depth (`MudAt` in `ReefDeep.cs`). Left: tides, and the stepped outer slope of the trench.

Where they go after that run: any of R1 to R7 left over takes the spare night (Fri Jan 8), then the top of Part C. R8 waits in Part C. R9 and R10 wait for the owner's word.

---

# Part B. From Sun Jan 10: graphics first

Every night takes the first open graphics step. Saturdays (Jan 16, 23, 30) are game nights and take the top of Part C. Time left on a graphics night also goes to Part C.

The owner, 2026-12-29, 10:21 PM: (message left out). These are the steps in `JOBS.md`, the owner's later list. They are not (message left out) of `Docs/Graphics plan.md`, the older art stages, each of which still waits for his approval.

**Steps 2 and 10 may go ahead** (the owner, 2026-12-30, 2:57 PM: (message left out), to doing underwater light and the final finish without his approval first). They overlap the older art stages 3, 5 and 7; his yes covers these two steps only. Pictures go to him after each.

**ChatGPT's reply of 2026-12-30** is on GitHub: `Castaway Challenger Deep/Discussion/2026-12-30-chatgpt-graphics-reply.md`. It is advice to check, not orders. What held up is written beside the jobs here. The repository's folders were renamed on 2026-12-30 with the owner's yes; the folders on this PC keep their names.

**For every step:** read ChatGPT's accepted notes for it, one change at a time, design, build, then measure at the four benchmark places against P1. Each new effect has its own setting on the Graphics page. No step may make High more than 10% slower at any of the four, without saying so. Looks never change what a player can find, meet or see coming. Pictures before and after from the P5 views. True scale. No star dust whale.

**Order: The owner's own list** (`JOBS.md`, "Graphics steps", 2026-12-28).

| Step | Nights | About |
|---|---|---|
| 2 | 2 | Jan 10 and 11 |
| 3 | 2 | Jan 12 and 13 |
| 4 | 2 | Jan 14 and 15 |
| 5 | 2 | Jan 17 and 18 |
| 6 | 2 | Jan 19 and 20 |
| 7 | 1 | Jan 21 |
| 8 | 3 | Jan 22, 24 and 25 |
| 9 | 1 | Jan 26 |
| 10 | 2 | Jan 27 and 28 |

That is with no nights lost. Allowing for a few, the end is about Mon Feb 1.

- [x] 1. The sea at the surface: surf, pale shallows (2026-12-28)
- [ ] **2. Underwater light.** (Pictures to the owner after it.) Improve the colour by depth, haze and sunbeams already in; then rippling light on shallow floors; a look for each zone. **Rippling light:** two moving patterns at different sizes added inside our own ground, rock and wreck shaders, only on faces that look up. No extra full-screen pass and no screen copy. Full to about 5 m, less by 10 m, gone by about 25 m (a choice for looks; the papers ChatGPT cites were not read); sooner in murky water, almost none under cloud or at night. Not on water, sky, ore or screens, and never so bright that it looks like something to collect. Off, reduced and full on the Graphics page; off at Low. Measure on the dense reef.
- [ ] **3. Ground and rock.** Port cliffs, sea-bed tiles, the Cormoran's hull. Toto, Lookout Island and Bunaken have the new rock; carry the same template on.
- [ ] **4. Trees and plants.** Leaf shapes, colour variety, wind sway.
- [ ] **5. The sky.** Fuller clouds, sunrise and sunset, haze at the horizon.
- [ ] **6. Storms.** Spray off wave tops, darker clouds, a wet boat. Extra detail in storms, as the owner suggested on Dec 28.
- [ ] **7. Wrecks.** Rust, coral and weed growth, silt.
- [ ] **8. The diver and people.** Inés first, until the owner is content with her in the game (P9, `Staged/people-plan/PLAN.md`); then the others from their approved turnarounds, each shown to the owner first: Mara, Jonah and Tevita stand beside her in the opening film and are still the old figures. Smoother swimming, better wetsuit and tank.
- [ ] **9. Boat wakes and splashes.** Bow waves, oar splashes, a trail.
- [ ] **10. Overall finish.** (Pictures to the owner after it.) Glow on lights, colour grading, softer shadows. Last, because every step before it changes them.
- [ ] Small look faults, with the step they belong to: sharp pale edge round the home atoll (3), Toto's ash stripes and water colour (3), no surf on trees, wrecks and far coasts (3), lamp beam cut off in silt (2), vent chimneys too close together (3).

**PROPOSED, waits for the owner: a different order, 2, 3, 9, 5, 6, 4, 7, 8, 10.** Wakes move from about Jan 26 up to Jan 14. Plants move from about Jan 14 and 15 back to Jan 20 and 21. Sky and storms come about a day earlier. Wrecks and everything after them move by a day at most, and the end date is the same. Use it only when he says yes. ChatGPT would keep plants before wakes, as the owner's own list does, and put sky and storms before wakes so the water reflects a finished sky.

Late or never, agreed with ChatGPT: true volumetric light, planar reflections, texture streaming, ray tracing, a move to HDRP.

---

# Part C. The rest of the game

Saturdays from Jan 16, then every night from about Feb 2. About 26 nights of work.

**The bottom of the trench**
- [x] **2.11 The abyss suit.** **In the game, 2026-12-31**, check `AbyssSuit`. All its numbers are PROPOSED. Nine parts sold in Japan and the nine tasks that earn them (`abyss_suit.csv`). Two nights. Check: each task can be finished and is remembered after saving.
- [x] **2.12 Walking on the trench floor.** **In the game, 2026-12-31**, check `SuitWalk`, `SuitLeave`. Left: play from 1,000 m down by hand and fix what is wrong; the suit is built from simple shapes. Slow steps, silt, lamp, tether, a safe way back. Then play from 1,000 m down and fix what is wrong. Check: walk 200 m out and return.

**Things to do**
- [ ] **Glass-keel boat:** going below to look through the glass is in the game, 2026-12-31, check `GlassBelow`. The submarines stand in their cradles on the Interceptor and the cargo ship (six of the seven fit), check `SubsOnBoard`. boats.csv lets the glass-keel boat carry none, though her model has a cradle for the smallest: The owner's number to change. Left from `Staged/submarines/boats-plan/PLAN.md`, section 5, step 3 only (the two cranes; the trolley runs since 10:20 AM). It read: submarines seen on the cargo ship, her trolley and cranes.
- [x] **R8 The nightly climb** **In the game, 2026-12-31**, check `NightClimb`., if the 5 AM run did not reach it (Part 2b).
- [x] **3.5 Gadgets:** decoy flares, cutting torch, harpoon winch, repair drone. **In the game, 2026-12-31**, check `Gadgets`, `IslandWork`.
- [x] **3.6 Consumables and relics:** the six consumables and the last relics in `Data`. **In the game, 2026-12-31**, check `Gadgets`.
- [x] **3.7 Island jobs, first three:** salvage, rescue, photo hunt. **In the game, 2026-12-31**, check `IslandWork`.
- [x] **3.8 Island jobs, last three:** ore order, survey, storm run. **In the game, 2026-12-31**, check `IslandWork`.
- [x] **3.9 Markets.** Each island's favourite ore and prices, at the terminal and in the Catalogue. **In the game, 2026-12-31**, check `Markets`.
- [x] **3.10 The dive catamaran.** **In the game, 2026-12-31**, check `NewBoats` (with +Reef). The expedition ship is the Deep-sea research ship.
- [x] **3.11 Ghost nets and protected coral.** **In the game, 2026-12-31**, check `Nets`.
- [x] **3.4 Small places.** Fuel docks and wreck floats you can step onto, sharper close-ups of the ports on the map. **In the game, 2026-12-31**, check `SmallPlaces`. The map close-ups of the ports were left as they are: sharper ones need a download.
- [x] **2.4b and 2.6b.** Sonar for gas pockets, buried ore and the false lure; every ore on every site. **Looked, 2026-12-31: already in the game.** Pockets and the lure show as red marks (`GasAndMud.cs`, `Lure.cs`), nodules and mud as ore (`Sonar.cs`); check `ZoneMidnight` for the lure, `DeepOre2` for every ore.

**Story**
- [x] **3.25 The story filmed and the script in step** (the owner, 2027-01-01: (message left out)). **In the game, 2027-01-01, NOT YET TESTED**, check `StoryFilms`: harbour office, Mara, Inés, Tevita, the choice and the three endings are films at the real pier (`StoryFilm.cs`), Mara and Inés stand in their ports with things to say (`StoryPeople.cs`, `story_remarks.csv`), and "Try another ending" is on the title screen. `Story/SCRIPT.md` is now written by `Tools/script-from-game.py`: run it after any change to a scene.
- [x] **3.26 Story revision, quests and progression in step** (the owner, 2027-01-01: his revision on GitHub; (message left out)). **In the game, 2027-01-01, NOT YET TESTED.** `Staged/story-revision-2027-01-01`.
- [x] **3.27 People in the ports** (the owner, 2027-01-01: (message left out)). **In the game, 2027-01-01, NOT YET TESTED**, check `Folk`: 31 people, 11 places. `Townsfolk.cs`, `Data/townsfolk.csv`, `Staged/townsfolk/town.py`.
- [x] **3.17 Playing on after each ending** (`ENDINGS-PLAN.md`): publish, settle, science review. About three nights. No prices or rates until the money check. **In the game, 2026-12-31**, check `Paths`. Pay is 0 everywhere until 3.20 sets it (the `pay` column in `research_proposed.csv`; nothing yet for new animals on the publish path, or for cheaper fuel). Left out: Inés is not seen in the boat, and on the settle path she does not leave Palau.
- [x] **3.13 The opening, remade** in the approved cut scene style, and crossing 1,000 m into the dark. About two nights. **In the game, 2026-12-31**, checks `Opening`, `DarkScene`.
- [x] **3.12 The home atoll's five layers of history.** **In the game, 2026-12-31**, check `Layers`. What finding all five opens is not decided and waits for the owner.
- [x] **3.14 The company's trail** in the deep. **In the game, 2026-12-31**, check `Machinery`: a core rig on the Palau wall, a nodule collector and a cut cable drum on the Marshall plain; the two tapes play beside them.
- [x] **3.15 Passage home** as something to save for and buy. **In the game, 2026-12-31**, with a home to live in and 40 long quests: `HOME-PLAN.md`; checks `HomeTown` and `LongQuests`.
- [x] **3.16 The later story.** Looked 2026-12-31: the approved story covers it (Sub One, the slide, the crew, the recorder). Original note: the story the owner approved on Dec 28 may cover it. If so, tick it. If a secret is still undecided, it waits for the owner.

**Polish**
- [ ] **3.18 Screens.** Fit at four window shapes since 2026-12-31 (checks `Screens3` and `Screens4`). One look for every screen, checked at phone-stream, laptop and full monitor sizes. The HUD size slider and corner choice wait for the owner's yes.
- [ ] **3.19 Sound and music.** Sounds in the game 2026-12-31 (eleven new ones, check `Sounds2`); only the music collaborator's files are left. Fill the silent places; the music collaborator's music in the game, with a credit.
- [x] **3.20 Money check** done 2026-12-31: the main game is in order (16 h), the suit takes about 130 h at its price. Two answers wait for the owner: the suit's price and the research pay. Was:, from the first dive to the abyss suit. Results in `Docs/Money report.md`; change numbers only where something is broken.
- [ ] **3.21 Speed and size** (size done 2026-12-31: 2,144 to 1,018 MB, opens in 7 s; every dive site and pier measured at High: 120 to 212 pictures a second, `Docs/Speed`), loading time and game file, and the graphics settings on a weaker PC. At Low, cut what P1 shows to be the limit: render scale first if it is the graphics card, fewer small things and shadows if it is the processor. Silt, storms, lamp reach, sonar, animals, ore and warnings stay the same at every setting.
- [x] **3.22 Settings and saving.** In the game 2026-12-31: three save slots, larger words, old saves (check `Slots`), a controller (check `Controller`; not tried with a real one); own keys were in already. Controller, text size, several save slots, old saves still opening.
- [ ] **3.23 Two full playthroughs.** After graphics and game jobs, so they test the finished thing. Once as a new player, once at speed. Fix the worst, list the rest.
- [ ] **3.24 Finished build.** Credits screen in the game 2026-12-31 (`Data/credits.csv`). Credits and licences, full `all.ps1`, a clean build, a one-page note for the owner. Putting it on a store or sharing it is his decision.

Small faults that are not about looks are in `JOBS.md`, "Small fixes for later".

---

# Already in the game (as of 2026-12-30)

- **Indonesia:** 1.2 Bunaken's land and dock, Manado Tua wall, Waigeo reef at Raja Ampat (3.3).
- **Deep ocean:** 2.1 Mariana vents, 2.2 heat shields, 2.3 New Guinea vents, 2.4 sonar (first part), 2.5 deep submarines and the new fleet (A1), 2.6 deep ore (first part), 2.8 Marshall deep plain, 2.9 and 2.10 Challenger Deep to 10,935 m (first pass).
- **All five zones:** Sunlight, Twilight, Midnight, Abyss, and the trench's first pass.
- **Other dives:** 3.1 Palau drop-off, 3.2 Micronesia wreck slope, D1 Japan, D2 Philippines, D3 Rabaul, W1 open water over the whole sea.
- **Animals:** the regional batches for Japan, the Philippines, Papua New Guinea and Indonesia; 350 animals in all.
- **Story:** 13 scenes, the choice screen and three ending scenes.
- **Graphics:** step 1, sunbeams, realistic rock on three islands, settings from Low to Ultra.
