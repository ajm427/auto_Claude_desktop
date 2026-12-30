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
- **One time only, 5:00 AM on Wed Dec 30:** the "real ocean" run takes R1 to R7 of Part 2b, with Unity given back by 11:30 AM.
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
- [x] **A2. The squid cut scene in the game** (in since 2026-12-30, 2:22 AM; waits for the owner's eye on the stills), matched shot by shot to the approved test video ("Cut scenes/Squid attack" in the project files). If the arms look worse than in the test, use hand-animated arms as the plan says. Staged by the project thread: `Staged/cutscene-squid` (`patch.py`, check `SquidScene`), compiled outside Unity, never run in it. Check: plays once in full, then play goes on in the normal view.
- [ ] **A3. Touching bottom (rest of 2.10).** (2026-12-30: the way to the endings works on a real dive, check `StoryDeep`: the recorder at 7,000 m, the bottom at 10,800 m, the choice at Guam. Left: the cut scene.) the owner, 2026-12-29: tell him the plan before anything big is added here. The upright submarine he asked about is in the game. The first pass of Challenger Deep is in. Left: the cut scene at the bottom in the approved style, and the choice screen and endings reached from there. Check: depth reads 10,935 m on the floor; each ending can be reached.
- [ ] **A4. Ternate: land and dock (1.3).** `INDONESIA-PLAN.md`, Job 3. `Staged/indonesia/01-tables` goes in just before it (1.1).
- [ ] **A5. Both shops, and Bunaken's fuel (1.4).** Job 4. Fuel at Bunaken is approved at $1.60 a litre.
- [ ] **A6. The new gear and the land animals (1.5, 1.6).** Jobs 5 and 6. Two nights if needed.
- [ ] **A7. Ternate's dive (1.7).** Job 7. The Manado Tua wall is already in the game: build only what is missing.
- [ ] **A8. Play Indonesia end to end (1.8).** Job 8.
- [ ] **A9. Deep dangers (2.7).** Charges for basalt boulders, hydrate gas blasts, mud avalanches with a 4-second rumble first. R5 (earthquakes) may already have built the mud avalanche: look first. Check: each warns, hits and can be escaped.
- [ ] **A10. Ready for graphics.** Finish any open P job, run the full `all.ps1`, and read ChatGPT's answer (asked for by Jan 8). Write what is accepted beside the step it belongs to in Part B.

If nights are lost, A9 gives way first, then A8. P1 to P4 are not dropped: they decide the rest.

## Graphics preparation

Small jobs, beside the main one. P1 to P4 come from the main game chat's note to ChatGPT of 2026-12-30 (`2026-12-30-claude-graphics-start-jan-10.md` in the project files).

- [ ] **P1. Measure the built game at 2560 x 1440**, at High, at the four benchmark places: volcano pier, large port, dense reef, deep vents. Nothing else running on the PC, so do it first in a run. This is the baseline for every later step.
- [ ] **P2. Turn off the full-screen copy no shader reads** (`JOBS.md`, "Speed"). Measure before and after.
- [ ] **P3. Mend the GraphicsPage check** (null error in the full run on Dec 29) **and look into WaterLook** (87 pictures a second, limit 100).
- [x] **P4. Write down the part names and pivots code needs** (done 2026-12-30, 2:05 AM: `Docs/MODEL-PARTS.md`, `Tools/Models/parts_needed.csv`, check `Game/AgentScripts/model-parts.ps1`) on boats, submarines and people, and check them automatically. A1 is done, so this is next.
- [ ] **P5. "Before" pictures.** The same views each time: home atoll, Guam, Toto, Lantern Reef, a deep site, a storm, sunrise, a wreck, a boat under way. Kept in `Promos/pictures/before-graphics`.

Made in Blender or as textures, outside Unity, staged in `Staged/graphics/<step>`. One a night at most, and only with time left:

- [ ] **P6. For step 3:** boulders and cliff pieces with real broken shapes, sea-bed tiles.
- [ ] **P7. For step 4:** leaf shapes and colour variants for the trees and plants already in the game.
- [ ] **P8. For step 7:** rust, coral and weed pieces that fit the existing wrecks.
- [ ] **P9. For step 8:** one person from ChatGPT's approved turnarounds, as the test of the whole path. The owner approved the current people on Dec 25, so show him the test before replacing anyone.

Do not start graphics steps 3 to 10 in the game before Jan 10. Step 2 may keep what is already in (sunbeams, colour by depth).

---

## Part 2b. The real ocean (the owner, 2026-12-30, 1:30 AM: (message left out))

Facts, what the game has today and sources: `Docs/Real ocean check.md`. A one-time run at 5:00 AM on Wednesday, December 30 takes jobs R1 to R7 in this order, one at a time, as far as it gets. Every new number is PROPOSED.

- [ ] **R1 Waves the right way.** `Sea.cs` runs them northeast; the usual sea runs west and southwest. Check `WaveRide`, `Docks` and beach pictures.
- [ ] **R2 The current the right way.** `RowBoat.cs`: west, not square to the course home to the reef. A new player in the rowboat must still reach the reef and get back.
- [ ] **R3 Squalls with the trade wind.** `Encounters.cs`: mostly from the northeast to east-southeast.
- [ ] **R4 Currents on the map.** The North Equatorial Current west, the Kuroshio north, the Mindanao Current south; arrows on the map, faster with it, slower against it.
- [ ] **R5 Earthquakes.** A rumble, a shake, silt off the walls, sometimes the mud avalanche of 2.7. Each warns and can be escaped.
- [ ] **R6 The sounds of the trench.** Far earthquakes, whale moans, ships, a storm overhead. Our own sounds.
- [ ] **R7 Cold water.** Temperature by depth on a dial, and a shimmer where the warm water ends.
- [ ] **R8 The nightly climb.** Small deep animals rise at dusk and sink at dawn.
- [ ] **R9 New places, one at a time, his word first on each:** mud volcano, clam field, Champagne vent.
- [ ] **R10 Later:** an erupting undersea volcano, tides, the stepped outer slope of the trench, the right mud at each depth.

Where they go after that run: any of R1 to R7 left over takes the spare night (Fri Jan 8), then the top of Part C. R8 waits in Part C. R9 and R10 wait for the owner's word.

---

# Part B. From Sun Jan 10: graphics first

Every night takes the first open graphics step. Saturdays (Jan 16, 23, 30) are game nights and take the top of Part C. Time left on a graphics night also goes to Part C.

The owner, 2026-12-29, 10:21 PM: (message left out). These are the steps in `JOBS.md`, the owner's later list. They are not (message left out) of `Docs/Graphics plan.md`, the older art stages, each of which still waits for his approval.

**Held for the owner (asked 2026-12-30):** steps 2 and 10 cover the same work as older stages (light rays and a look for each depth, stages 3 and 5; matching colours and final fixes, stage 7). Until his yes is written here, take the next step that is not held.

**For every step:** read ChatGPT's accepted notes for it, design, build, then measure at the four benchmark places against P1. Each new effect has its own setting on the Graphics page. No step may make High more than 10% slower at any of the four, without saying so. Looks never change what a player can find, meet or see coming. Pictures before and after from the P5 views. True scale. No star dust whale.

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
- [ ] **2. Underwater light.** (Held for the owner, see above.) Improve the colour by depth, haze and sunbeams already in; then rippling light on shallow floors; a look for each zone.
- [ ] **3. Ground and rock.** Port cliffs, sea-bed tiles, the Cormoran's hull. Toto, Lookout Island and Bunaken have the new rock; carry the same template on.
- [ ] **4. Trees and plants.** Leaf shapes, colour variety, wind sway.
- [ ] **5. The sky.** Fuller clouds, sunrise and sunset, haze at the horizon.
- [ ] **6. Storms.** Spray off wave tops, darker clouds, a wet boat. Extra detail in storms, as the owner suggested on Dec 28.
- [ ] **7. Wrecks.** Rust, coral and weed growth, silt.
- [ ] **8. The diver and people.** Smoother swimming, better wetsuit and tank.
- [ ] **9. Boat wakes and splashes.** Bow waves, oar splashes, a trail.
- [ ] **10. Overall finish.** (Held for the owner, see above.) Glow on lights, colour grading, softer shadows. Last, because every step before it changes them.
- [ ] Small look faults, with the step they belong to: sharp pale edge round the home atoll (3), Toto's ash stripes and water colour (3), no surf on trees, wrecks and far coasts (3), lamp beam cut off in silt (2), red screen for as long as the hull is in vent smoke (2), vent chimneys too close together (3).

**PROPOSED, waits for the owner: a different order, 2, 3, 9, 5, 6, 4, 7, 8, 10.** Wakes move from about Jan 26 up to Jan 14. Plants move from about Jan 14 and 15 back to Jan 20 and 21. Sky and storms come about a day earlier. Wrecks and everything after them move by a day at most, and the end date is the same. Use it only when he says yes.

Late or never, agreed with ChatGPT: true volumetric light, planar reflections, texture streaming, ray tracing, a move to HDRP.

---

# Part C. The rest of the game

Saturdays from Jan 16, then every night from about Feb 2. About 26 nights of work.

**The bottom of the trench**
- [ ] **2.11 The abyss suit.** Nine parts sold in Japan and the nine tasks that earn them (`abyss_suit.csv`). Two nights. Check: each task can be finished and is remembered after saving.
- [ ] **2.12 Walking on the trench floor.** Slow steps, silt, lamp, tether, a safe way back. Then play from 1,000 m down and fix what is wrong. Check: walk 200 m out and return.

**Things to do**
- [ ] **Glass-keel boat:** going below to look through the glass (`Staged/submarines/boats-plan/PLAN.md`, section 3); submarines seen on the cargo ship, her trolley and cranes.
- [ ] **R8 The nightly climb**, if the 5 AM run did not reach it (Part 2b).
- [ ] **3.5 Gadgets:** decoy flares, cutting torch, harpoon winch, repair drone.
- [ ] **3.6 Consumables and relics:** the six consumables and the last relics in `Data`.
- [ ] **3.7 Island jobs, first three:** salvage, rescue, photo hunt.
- [ ] **3.8 Island jobs, last three:** ore order, survey, storm run.
- [ ] **3.9 Markets.** Each island's favourite ore and prices, at the terminal and in the Catalogue.
- [ ] **3.10 The dive catamaran.** Look first at the expedition ship and ship turbines, which the earlier queue also listed.
- [ ] **3.11 Ghost nets and protected coral.**
- [ ] **3.4 Small places.** Fuel docks and wreck floats you can step onto, sharper close-ups of the ports on the map.
- [ ] **2.4b and 2.6b. Look first:** sonar for pockets, buried ore and the false lure; every ore on every site. The Dec 29 dive sites may have finished these.

**Story**
- [ ] **3.17 Playing on after each ending** (`ENDINGS-PLAN.md`): publish, settle, science review. About three nights. No prices or rates until the money check.
- [ ] **3.13 The opening, remade** in the approved cut scene style, and crossing 1,000 m into the dark. About two nights.
- [ ] **3.12 The home atoll's five layers of history.**
- [ ] **3.14 The company's trail** in the deep.
- [ ] **3.15 Passage home** as something to save for and buy.
- [ ] **3.16 The later story. Look first:** the story the owner approved on Dec 28 may cover it. If so, tick it. If a secret is still undecided, it waits for the owner.

**Polish**
- [ ] **3.18 Screens.** One look for every screen, checked at phone-stream, laptop and full monitor sizes. The HUD size slider and corner choice wait for the owner's yes.
- [ ] **3.19 Sound and music.** Fill the silent places; the music collaborator's music in the game, with a credit.
- [ ] **3.20 Money check**, from the first dive to the abyss suit. Results in `Docs/Money report.md`; change numbers only where something is broken.
- [ ] **3.21 Speed and size**, loading time and game file, and the graphics settings on a weaker PC.
- [ ] **3.22 Settings and saving.** Controller, text size, several save slots, old saves still opening.
- [ ] **3.23 Two full playthroughs.** After graphics and game jobs, so they test the finished thing. Once as a new player, once at speed. Fix the worst, list the rest.
- [ ] **3.24 Finished build.** Credits and licences, full `all.ps1`, a clean build, a one-page note for the owner. Putting it on a store or sharing it is his decision.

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
