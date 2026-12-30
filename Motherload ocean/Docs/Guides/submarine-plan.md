# Submarines: a plan to choose from (2026-12-29)
**PROPOSAL. Nothing here is built. The owner picks first.**

The owner, 2026-12-29: (message left out) Earlier the same evening: (message left out) and the first submarine must not reach the bottom of Challenger Deep.
The design doc agrees with the first part: "You own one submarine and rebuild it part by part, and each new part shows on the sub itself."

## 1. Today's three become one: the work submarine
The three bodies in the game stay as three looks of one submarine. It changes as its hull is upgraded, instead of being traded in. It stops at 6,500 m (hull level 5, as in `upgrades.csv`). It never reaches the bottom of the Challenger Deep.

## 2. Different submarines to choose from
| Submarine | Size | Depth | Good at | Bad at | Real one behind it |
|---|---|---|---|---|---|
| Winged flyer | about 6 m long, 3 m across | about 300 m (guess for 2038) | speed, exploring, photos | hardly any cargo, no big drill | DeepFlight Super Falcon: 5.9 to 6.7 m long, 100 to 120 m deep |
| Glass bubble | about 4 m (to look up) | 1,000 m | seeing all round, animals, passengers | slow, small cargo | Triton 3300/3: three people, 1,000 m |
| Work submarine (today's) | 6 to 9 m long | up to 6,500 m by upgrades | drilling, the all-rounder | not the fastest or the deepest | crewed research submarines such as Shinkai 6500 |
| Upright deep diver | 8.1 m tall, 2.3 by 1.7 m | the very bottom | falls and climbs fast, the only one for the deepest trench | one person, little cargo | Deepsea Challenger, 2012: these are its real sizes |
| Seabed crawler | about 12 m long (made up) | 6,000 m | a huge load of nodules and mud | very slow, flat ground only | robot nodule collectors such as Patania II; a crewed one is invented |

**Is an upright one needed?** Not by physics: Limiting Factor went to the bottom many times and is not a tall torpedo. But it is real and it has a reason: an upright hull falls and climbs quickly, so more of the dive is spent at the bottom. Deepsea Challenger took 2 hours 37 minutes down.

## 3. What 2038 could add
- **Ceramic floats and housings.** Real already on robots (Nereus), lighter than titanium. No crewed ceramic hull was found, so a crewed one in 2038 is a fair guess and not a fact. The game's level 7 hull is ceramic and titanium already.
- **Big clear hulls that go deep.** An acrylic two-person Triton for 4,000 m has been announced.
- **A crewed station on the sea bed.** China is building one for about 2,000 m, for six people for up to a month, planned for about 2030. In 2038 a station could be a place to dock.
- **More robots, fewer crews.** Japan's ministry chose a robot to follow Shinkai 6500, whose hull is expected to last into the 2040s. An old research submarine sold second-hand in 2038 would be believable, and so would small helper robots.

## 4. How it would be built, if he agrees
1. Work submarine: join today's three into one that changes with its hull. Old saves have to open: whoever owns the second or third gets the work submarine at that hull.
2. The upright deep diver, first of the new ones: the trench needs it. New body, its own way of moving, a drill or claw that works from a standing hull, a camera that fits something tall. `Dive.cs` assumes a long, lying hull, so this is the biggest job.
3. The flyer and the bubble. 4. The crawler.
The player can own several and picks one at the boat before a dive.

## 5. For the owner to decide
- Which of the five, and is anything missing?
- Own several and choose, or trade in?
- Prices, and how much each carries. None are proposed yet.

## Sources
Read through search summaries on 2026-12-29; the pages were not opened one by one. Bubble and crawler sizes were not found.
- Deepsea Challenger: https://whoi.edu/what-we-do/explore/underwater-vehicles/deepseachallenger/ (8.1 m in dive attitude; Wikipedia says 7.3 m), https://en.wikipedia.org/wiki/Deepsea_Challenger
- Limiting Factor: https://en.wikipedia.org/wiki/DSV_Limiting_Factor , https://tritonsubs.com/subs/t36000-2/
- Triton 3300/3: https://tritonsubs.com/subs/t3300-3/ ; the 4,000 m acrylic one: https://www.boatinternational.com/yachts/news/triton-ceo-patrick-lahey-titanic-wreck-dive-after-oceangate-sub-disaster-larry-connor
- Super Falcon: https://en.wikipedia.org/wiki/DeepFlight_Super_Falcon
- Ceramics: https://www2.whoi.edu/site/marinerobotics/advanced-materials-for-deep-submergence-operations , https://pmc.ncbi.nlm.nih.gov/articles/PMC6747781/
- Sea bed station: https://www.scmp.com/news/china/science/article/3298328/beijing-approves-construction-first-south-china-sea-deepwater-space-station
- Shinkai 6500's successor: https://www.armyrecognition.com/news/navy-news/2024/japan-replaces-shinkai-6500-with-advanced-unmanned-submersible-amid-global-deep-sea-race
- Patania II: https://www.offshore-energy.biz/deme-introduces-patania-ii

# The owner's own ideas (2026-12-29, about 9 PM). These win over the line-up above
(message left out)
Before that: (message left out)

**His nine pictures** are in `Reference/Submarines`. They are other people's designs (one is a stock picture with a watermark, one shows a real product): take the idea, size and feel, and draw our own shapes. Copy no hull, logo or colour scheme. The same goes for Subnautica.

| Picture | Claude's reading, to confirm |
|---|---|
| 1 blue bubble | the small one with the big window |
| 2 and 3 mantas | the fast winged one, perhaps with a second look |
| 4 blue and yellow | a bigger, fast explorer |
| 5 classic black | a big, heavy long-range submarine |
| 6 white, low in the water | a boat with a cabin under the waterline, early in the game |
| 7 black and gold giant | a very late, very expensive one |
| 8 black and orange | the fastest boat |
| 9 container giant | the cargo boat: carries submarines and a lot of ore |

**The carrying rule, against today's boats** (length by beam from `BoatRig.cs`): rowboat 4.2 m, speed boat 9.6 by 2.7 m, trawler 16 by 5.4 m, ferry 42 m, research ship 76 m, carrier 333 m. Today a submarine follows any boat under water, so this is a real change. The first submarine (6 m, $4,500) would need the trawler ($25,000). Dive sites that open with the outboard motor or the speed boat (Palau, Micronesia, the Mariana vents) could then only be reached with a submarine once the player owns a trawler. **Decided by the owner, 2026-12-29:** (message left out) So: scuba from the rowboat, then the speed boat with the Bubble submarine, then the trawler with the work submarine.

**State of the work.** Paused at his word. Step 1 (today's three as one work submarine, several to own, U to choose, old saves) is written and compiles, but has never run in Unity. It is in `Staged/submarines/1-one-sub-and-a-fleet`; the game's files are back as they were. Restore: `Restore/2026-12-29-before-submarines`.

**Cargo trunks (the owner, 2026-12-29, about 9:15 PM):** (message left out)
Claude's proposal for them, not built: a trunk is bought at a port and fixed to one boat, which shows it (on the deck or towed astern). Two kinds: an ore trunk adds kg to the hold; a submarine trunk is a cradle that lets the boat carry a submarine one size longer. A boat slows down a little with one on, and bigger boats take more of them. Built after the fleet and carrying rules are in and tested, because it adds to the same two numbers (hold and longest submarine). Prices, sizes and how many are to be proposed in a table.

# Own parts, and two to walk about in (the owner, 2026-12-30)
In his words: (message left out)

What was built (every number PROPOSED, in `Data/Proposed/submarine_proposed.csv`):
- Air, drills and lamps fit any submarine that takes their level. Motors and baskets fit submarines with the same `mount` (Small, Medium, Large, Tall). Hulls and heat shields never move. A replaced part is a spare. The work submarine's three frames share one set.
- A new submarine comes with the parts in `hull_from` and `parts_from`. An older save gives every submarine a copy of what it could use, so nothing is lost.
- Boats: tuning and mileage parts move between the speed boat and the glass-keel boat, and between the research ship and the cargo ship; the price difference is paid. Fuel tanks never move.
- `tough_times` divides the damage of a blow: Patrol submarine 5, Reef gallery 3. Too great a depth still breaks any hull.
- The grabber arm and camera rig go with whichever submarine you take.

# Classes, extras and perks (the owner, 2026-12-30, 1:20 AM)
- **Classes** (column `class`): Light (Bubble, Manta), Standard (work submarine, Long-range explorer), Heavy (Reef gallery, Patrol, Ore hauler, Sovereign), Upright (Upright diver). Motors and baskets move inside a class; air, drills and lamps fit any; hulls and heat shields never move.
- **Extras** (`Data/Proposed/sub_extras_proposed.csv`, `SubExtras.cs`): 24, each for one class or one submarine, at most two to a page. An extra adds to a number (air, storage, drill, light, speed, dive speed, strength, camera) or brings a perk. It is on one submarine at a time and moves free to another it fits.
- **Perks**: Silent Running (animals let you come twice as close), Shark Guard (bites do nothing), Ore Saver, Backup Tank, Life Alert, Depth Alarm, Tally Tag.
- A parts page shows only the levels the submarine takes, and the first one that is too big for it.
