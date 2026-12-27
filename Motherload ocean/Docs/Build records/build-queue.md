# Build queue: from here to a finished game

Austin asked for this on 2026-12-27, Detroit time:

- 4:29 PM: "schedule building everything for a couple of islands of Indonesia including animals and shops and upgrades you can make a schedule to do these"
- 4:35 PM: "Add the tasks to start building the deep ocean parts and add long term tasks for completing the game"

One queue, worked from the top by one task, so nothing is built twice.

## Who works on it

"Ocean game nightly build", the scheduled task already on the PC, 2:00 AM Detroit every night. To Sat Jan 2, 2027 it does its own zone job first, then takes one job from this queue the same night if it is still before 5:00 AM. After Jan 2 the queue is its whole night. Austin chose this on Dec 27, 4:48 PM, instead of a second task: "The current task can work through it that's the easiest way right?"

## Rules for every run

1. Follow "Rules for every run" in `INDONESIA-PLAN.md`. They apply to every job here, inside the nightly task's own time window: one job at a time, wait or stop if Unity is in use, a restore copy, true scale, reuse, free local tools, nothing bought or published, leave the game playable.
2. Take the first job that is not ticked, not marked "needs a look" and not marked "waits for Austin". Write "in progress, <date and time>" beside it before starting, and clear that mark at the end.
3. **Look before building.** This list was written from the build checklist, which is behind the game in places. If a job is already done, prove it with a check, tick it and take the next one. If part is done, build only the rest.
4. Tick a job only when its check passes and the game builds. If it is too big for one run, split it into "a" and "b" here, finish "a" and stop.
5. After two failed tries, write "needs a look" with one line on why. If three runs in a row fail or can't start, stop taking queue jobs and say why in `BUILD-LOG.md`.
6. If the usage limit is reached, stop cleanly. Never turn on paid extra usage.
7. What Austin has said most recently wins over this file. Add his new asks to the right part rather than start another list.
8. Real animals, depths, rocks and history only, except what the design doc already invented. Prices and existing numbers stay as they are unless a job says otherwise.

## Part 1. Indonesia (8 jobs)

The details are in `INDONESIA-PLAN.md`. Tick them in both files.

- [ ] 1.1 Both places in the game
- [ ] 1.2 Bunaken and Manado Tua: land and dock
- [ ] 1.3 Ternate: land and dock
- [ ] 1.4 Both shops
- [ ] 1.5 The new gear
- [ ] 1.6 Land and shore animals
- [ ] 1.7 The dives and the sea animals
- [ ] 1.8 Play it end to end

## Part 2. The deep ocean (12 jobs)

The 2 AM build does the first pass of each zone: light, drifting snow, animals and the feel of the bottom (Midnight Wed Dec 30, Abyss Thu Dec 31, Trenches Fri Jan 1). Read what it built first. These jobs add the places, ore, dangers and gear on top.

- [ ] **2.1 Mariana volcano vents, 1,000 to 3,000 m.** The dive site itself: chimneys 10 to 15 m tall, vent shrimp and mussels at their real depths, copper, zinc and gold sulfides in the chimney walls. Hot plumes hurt the hull (`hazards.csv`). Check: ore only in its depth band; plume damage as the file says.
- [ ] **2.2 Heat shields, six tiers**, sold where `upgrade_shops.csv` says, with upgrades 1.0 to 3.0 and a visible change on the submarine. Check: each tier cuts plume damage by its number.
- [ ] **2.3 New Guinea vent field, 1,000 to 2,000 m.** A different layout from 2.1: low mounds and a collapsed vent. Check as 2.1.
- [ ] **2.4 Sonar.** The sonar half of the lights and sonar tiers: a ping, a picture of the walls and floor beyond the lamp, ore and hydrate pockets from tier 2, the anglerfish trick told apart. Check: range matches the tier.
- [ ] **2.5 The deep submarines' own bodies.** Separate models for the deep-diving (4,500 m) and full-depth submarines, at real size, with each one's own three upgrades, and new parts showing on the outside. Check: measured sizes, save and load.
- [ ] **2.6 Deep ore and rock.** Every ore not yet in the game and the rock formations that carry it: crusts on seamounts, nodules on the plain, sulfide chimneys, hydrate in the slope. Check: each appears only in its band and sells at every market.
- [ ] **2.7 Deep dangers.** Basalt boulders and charges, hydrate gas blasts, mud avalanches with a 4-second rumble first. Check: each warns, hits and can be escaped.
- [ ] **2.8 Marshall deep plain, 3,500 to 6,000 m.** The dive site: a flat plain, scattered nodules, a whale fall, silt that hides the view after touching down. Check: frame rate above 100, silt clears.
- [ ] **2.9 Challenger Deep, 3,000 to 6,500 m.** The upper slope and the start of the trench walls, with the real depth data already used for the map. Check: a full descent and return in the full-depth submarine.
- [ ] **2.10 Challenger Deep, 6,500 m to the bottom at 10,935 m.** Walls closing in, the narrow floor, abyssite and trench heartstone, snailfish no deeper than about 8,200 m, amphipods, sea cucumbers and xenophyophores below. Cut scene: touching bottom. Check: depth reads 10,935 m on the floor.
- [ ] **2.11 The abyss suit.** Nine parts sold in Japan and the nine tasks that earn them (`abyss_suit.csv`). Split it in two if needed. Check: each task can be finished and is remembered after saving.
- [ ] **2.12 Walking on the trench floor.** Leave the submarine in the suit: slow steps, silt, lamp, tether, and a safe way back. Then play the whole deep ocean from 1,000 m down, fix what is wrong, run the full `all.ps1`, and save six pictures. Check: walk 200 m out and return.

## Part 3. Finishing the game (24 jobs)

**The rest of the places**

- [ ] **3.1 Palau drop-off, 200 to 1,000 m**, with its own wall, animals and ore.
- [ ] **3.2 Micronesia wreck slope, 40 to 800 m**, with wrecks big enough to explore inside. War graves are filmed and left alone.
- [ ] **3.3 Philippines and Raja Ampat dives**, one each, if they have only a port.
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
- [ ] **3.16 The later story.** The empty submersible, the landslide scar and the lost crew. **Waits for Austin:** the secret in the story doc.
- [ ] **3.17 The ending and the choice.** **Waits for Austin:** the two endings, and whether the friends are found.

**Polish**

- [ ] **3.18 Screens.** One look and one layout for every screen, checked at phone-stream, laptop and full monitor sizes. Austin has not said which screen bothers him most; start with the one a new player sees first.
- [ ] **3.19 Sound and music.** Fill the silent places: ports, animals, shops, deep water, and quiet original music made in code.
- [ ] **3.20 Balance.** Play the money path from the first dive to the abyss suit using the test powers. Compare it with the target in the design doc, write the results in `Docs/Money report.md`, and propose changes there. Change numbers only where something is broken.
- [ ] **3.21 Speed and size.** Steady frame rate in every place, shorter loading, smaller game file.
- [ ] **3.22 Settings and saving.** Key changes, controller, volume, text size, several save slots, and old saves still opening.
- [ ] **3.23 Two full playthroughs.** New game to the trench floor, once on foot and by rowboat as a new player would, once at speed. List every fault, fix the worst, add the rest here as new jobs.
- [ ] **3.24 Finished build.** Credits and licences for everything free that was used, full `all.ps1`, a clean build, and a one-page note for Austin on what is in the game and what was left out. Putting it on a store or sharing it is his decision, not a job here.

## About how long

At one job a night from Sun Jan 3: Part 1 ends about Sun Jan 10, Part 2 about Fri Jan 22, Part 3 about Mon Feb 15. Jobs done on nights with time left before Jan 3 bring these dates forward; jobs that need a second night push them back.
