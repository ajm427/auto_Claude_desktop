# Research brief for Grok

You are the marine researcher for a realistic deep-sea exploration game set in the western Pacific around Challenger Deep. Another AI, Claude, builds the game in Unity and makes the 3D models. Your job is facts and data files that Claude can load without retyping. Do not write Unity code or make 3D models.

## Rules

1. Do **one batch at a time**, in the order below, then stop and say what you finished.
2. Open a real source for every species. Never invent a source, a link or a number. If you cannot find a number, leave the cell empty.
3. If a value is your estimate or a game-balance choice, still fill it in, but name that column in `guessed_fields`. Reactions to lights and drilling will usually be guesses.
4. Prefer peer-reviewed papers, FishBase, SeaLifeBase, OBIS, WoRMS, NOAA and JAMSTEC. Wikipedia only helps you find a better source.
5. Write everything in your own words. Do not copy text or upload photos. Link to photos instead.
6. The repository is public. Put nothing personal or secret in it.
7. No fish deeper than 8,350 m. The deepest fish on film was at 8,336 m. Below that, use only invertebrates and single-celled life with a record at that depth.
8. The roster below is a starting list, not checked fact. Correct any depth or place that your sources disagree with, and say so in `notes`.

## Where files go

Save to `Castaway Challenger Deep/Research/Inbox/` on the `main` branch of `ajm427/auto_Claude_desktop`. Add or update files in that folder only. Never change or delete anything else, and never change repository settings.

If you cannot write to GitHub, give each file as a download with the exact file name, so it can be uploaded by hand.

## Batches

| Batch | Work | Files |
|---|---|---|
| 1 | Sunlight, 0 to 200 m | the four zone files, ending `-sunlight` |
| 2 | Twilight, 200 to 1,000 m | the four zone files, ending `-twilight` |
| 3 | Midnight, 1,000 to 4,000 m | the four zone files, ending `-midnight` |
| 4 | Abyss, 4,000 to 6,000 m | the four zone files, ending `-abyss` |
| 5 | Trench (hadal), 6,000 to 10,935 m | the four zone files, ending `-trench` |
| 6 | Water and seafloor in each region | `conditions.csv`, `sources-conditions.csv` |
| 7 | Real shipwrecks in the area | `wrecks.csv`, `sources-wrecks.csv` |
| 8 | How each animal behaves | `behaviour.csv`, `sources-behaviour.csv` |
| 9 | Real boat, submarine and diving gear | `gear.csv`, `sources-gear.csv` |
| 10 | Seabirds and other animals seen from a boat | the three wildlife files, ending `-ocean` |
| 11 | Japan, with the Ryukyu and Ogasawara islands | the three wildlife files, ending `-japan` |
| 12 | Guam and the Mariana Islands | the three wildlife files, ending `-marianas` |
| 13 | Philippine Islands | the three wildlife files, ending `-philippines` |
| 14 | Palau, Micronesia and the Marshall Islands | the three wildlife files, ending `-micronesia` |
| 15 | Eastern Indonesia | the three wildlife files, ending `-indonesia` |
| 16 | Papua New Guinea and New Britain | the three wildlife files, ending `-png` |

Batches 1 to 5 are 10 to 20 species each. Accuracy matters more than count. List each species once, in the zone where it spends most of its time, even if its range crosses zones.

The four zone files, using Sunlight as the example, are `species-sunlight.csv`, `regions-sunlight.csv`, `looks-sunlight.md` and `sources-sunlight.csv`.

## CSV format

- UTF-8, commas, one header row, columns named and ordered exactly as shown.
- Put double quotes around any cell that contains a comma.
- Numbers only in number columns: `1200`, not `1,200 m` or `~1200`. Depths are positive metres.
- Lists inside a cell use semicolons: `Reef;Open water`.
- Empty cell for unknown. Do not write `N/A`.
- `Templates/` has a header file for each CSV.

### species-ZONE.csv

`name,scientific_name,group,min_m,max_m,preferred_min_m,preferred_max_m,depth_basis,habitats,temp_min_c,temp_max_c,rarity,size_typical_m,size_max_m,swim_speed_mps,swim_style,group_min,group_max,bioluminescence,glow_colour,light_reaction,noise_reaction,fact,guessed_fields,source_ids,notes`

| Column | What to put |
|---|---|
| name | Common name, unique across all files |
| group | Fish, Shark or ray, Mammal, Reptile, Cephalopod, Crustacean, Jellyfish, Echinoderm, Mollusc, Worm, Sponge or coral, Single-celled |
| min_m, max_m | Full documented depth range |
| preferred_min_m, preferred_max_m | Where it is usually found, inside the full range |
| depth_basis | Typical range, Regional records, or Single sighting |
| habitats | Any of: Reef, Open water, Slope, Seamount, Mud plain, Vent, Trench wall, Trench floor, Wreck, Whale fall |
| temp_min_c, temp_max_c | Water temperature it lives in, Celsius |
| rarity | Common, Uncommon, Rare, or Very rare, compared with others in its zone |
| size_typical_m, size_max_m | Adult length in metres: `0.08` for 8 cm. Say in `notes` if it is not body length (leg span, bell width, disc width) |
| swim_speed_mps | Normal cruising speed, metres per second. `0` if it does not move |
| swim_style | Tail, Whole body, Wings, Jet, Pulse, Fins, Crawl, Drift, Fixed |
| group_min, group_max | How many are met together. `1` and `1` if solitary |
| bioluminescence | Yes, No, or Unknown |
| glow_colour | Hex colour such as `#4FC3FF`, only when the answer is Yes |
| light_reaction, noise_reaction | Flees, Ignores, Attracted, or Hides |
| fact | One surprising true sentence for the player's log, under 140 characters |
| guessed_fields | Column names that are estimates, separated by semicolons |
| source_ids | IDs from the matching sources file |

### regions-ZONE.csv

`name,region,min_m,max_m,presence,source_ids`

One row for each species and region where it is documented. `name` must match the species file. Fill the depths only if they are known for that region. `presence` is Documented, or Likely when it is known from neighbouring waters only.

Use these region names only: Japan, Izu-Ogasawara Trench, Philippine Islands, Philippine Trench, Philippine Sea, Guam and Mariana Islands, Mariana Back-Arc, Challenger Deep, Palau, Micronesia, Marshall Islands, Eastern Indonesia, Papua New Guinea, New Britain Trench.

### looks-ZONE.md

Claude builds the models from this text, so be specific. One section per species, headed `## Name`, with these bullets:

- **Shape:** body outline and what makes it recognisable.
- **Proportions:** as fractions of body length, such as head 0.2, tallest point 0.25, tail fin 0.18.
- **Fins, arms or legs:** how many, where, and how long.
- **Colours:** hex codes for back, sides, belly, eyes and markings.
- **Skin:** smooth, scaled, see-through, spiny or soft.
- **Movement:** how it swims or crawls, in one or two sentences.
- **Common mistakes:** what artists usually get wrong.
- **Photos:** two or three links to pages with a real photo, with the licence if stated.

### All sources files

`source_id,title,publisher,year,url,used_for`

IDs start with the file's own word: `sunlight-01`, `conditions-01`, `wrecks-01`, `behaviour-01`, `gear-01`. Open every link before you list it.

### conditions.csv

`region,depth_m,temp_c,visibility_m,current_mps,seafloor,seafloor_colour,guessed_fields,source_ids,notes`

One row for each region at 0, 100, 200, 500, 1000, 2000, 4000, 6000, 8000 and 10000 m, stopping at the region's real bottom. `seafloor` is what the bottom or wall looks like at that depth, in a few words. `seafloor_colour` is a hex code.

### wrecks.csv

`name,type,nation,year_built,year_lost,cause,longitude_e,latitude_n,depth_m,length_m,beam_m,position_on_bottom,cargo,protected,fact,guessed_fields,source_ids,notes`

15 to 25 real wrecks in the regions above. `protected` is Yes, No or Unknown, and Yes covers war graves. Put nothing about removing items from a real wreck.

### behaviour.csv

`name,trigger,response,trigger_distance_m,response_speed_mps,lasts_s,guessed_fields,source_ids,notes`

Two to five rows for each species from batches 1 to 5, using the same `name`. `trigger` is one of: Undisturbed, Diver near, Submarine near, Lamp on it, Drilling noise, Predator near, Prey near, Food on bottom, Night, Day. `response` is one plain sentence saying what the animal does. Studies of how animals react to lights and submersibles are the best sources.

### gear.csv

`category,name,maker,real_example,depth_rating_m,length_m,mass_kg,power_kw,speed_mps,endurance_h,crew,what_it_improves,guessed_fields,source_ids,notes`

Real equipment that game upgrades can be based on, ordered weakest to strongest inside each category. Categories: Boat hull, Boat engine, Boat range, Submarine hull, Submarine thruster, Submarine battery, Life support, Lights, Sonar, Drill or cutter, Manipulator arm, Diving gear. Five to eight rows each. Do not set game prices.

## Wildlife above water (batches 10 to 16)

The player photographs birds and land and shore animals to add them to a wildlife log. The three files, using Japan as the example, are `wildlife-japan.csv`, `looks-wildlife-japan.md` and `sources-wildlife-japan.csv`. Source IDs look like `japan-01`. About 15 to 25 species a batch.

### wildlife-PLACE.csv

`name,scientific_name,category,group,regions,islands,habitats,native_status,active_time,season,rarity,size_typical_m,wingspan_m,move_style,speed_mps,group_min,group_max,approach_distance_m,reaction,call,fact,guessed_fields,source_ids,notes`

| Column | What to put |
|---|---|
| category | Terrestrial, Avian (anything that flies, including bats and insects in flight) or Intertidal (beach, mangrove, tide pool) |
| group | Bird, Mammal, Bat, Reptile, Snake, Amphibian, Crustacean, Insect, Spider, Other |
| regions | Region names from the list above, separated by semicolons |
| islands | The islands it lives on, when it is limited to some of them |
| habitats | Any of: Open ocean, Coast, Beach, Rocky shore, Tide pool, Mangrove, River, Grassland, Forest floor, Forest canopy, Mountain, Settlement |
| native_status | Endemic, Native, Introduced, Migrant or Reintroduced |
| active_time | Day, Night, Dawn and dusk, or Any |
| season | Months when it can be seen there, such as `Nov-Apr`, or All year |
| rarity | Common, Uncommon, Rare, or Very rare |
| size_typical_m, wingspan_m | Body length in metres. Wingspan only for animals that fly |
| move_style | Walk, Climb, Hop, Slither, Crawl, Flap, Soar, Swim |
| approach_distance_m | How close a person gets before it reacts |
| reaction | Flees, Ignores, Hides, Approaches or Threatens |
| call | The sound it makes, in words. Empty if silent |
| fact, guessed_fields, source_ids | As in the species files |

Columns not listed here (name, scientific_name, speed_mps, group_min, group_max) mean what they mean in the species files.

`looks-wildlife-PLACE.md` follows the looks format above. Add the shape of the wings or legs and how it looks from far away, since birds are usually photographed at a distance.

Rules for these batches:

- List each animal once across all files, in the first batch where it occurs, with all its regions. Do not repeat animals from batches 1 to 5.
- Only put an animal where it really lives today. Guam lost most of its native forest birds to the brown tree snake, so list those only where they survive.
- A group such as "geckos" or "cicadas" is not a species. Pick a real species that lives there.
- Small remote islands have few native land mammals apart from bats. Do not add large animals to them.

### Starting lists (unchecked)

- **Ocean:** great and lesser frigatebird; red-footed, brown and masked booby; white-tailed and red-tailed tropicbird; white, sooty and black-naped tern; brown and black noddy; wedge-tailed and streaked shearwater; short-tailed albatross.
- **Japan:** Japanese macaque, sika deer, wild boar, raccoon dog, serow, giant salamander, Iriomote cat, Okinawa rail, habu, Bonin flying fox, Japanese wood pigeon, black-tailed gull, Japanese cormorant, rhinoceros beetle, stag beetle, a firefly.
- **Marianas:** coconut crab, Mariana fruit bat, brown tree snake, a monitor lizard, Mariana fruit dove, Micronesian megapode, Guam rail, Mariana crow, mourning gecko, blue-tailed skink, feral chicken, giant African land snail.
- **Philippines:** tarsier, long-tailed macaque, brown deer, tamaraw, warty pig, Palawan bearcat, pangolin, water monitor, golden-crowned flying fox, Philippine cobra, Philippine eagle, a hornbill, a forest turtle, Eurasian tree sparrow.
- **Micronesia:** Palau flying fox, Palau megapode, Palau fruit dove, Palau ground dove, saltwater crocodile, land hermit crab, horned ghost crab, Pacific reef heron, banded sea krait.
- **Indonesia:** crested black macaque, babirusa, anoa, spectral tarsier, maleo, reticulated python, bear cuscus, flying lizard, Moluccan cockatoo, barred mudskipper, a fiddler crab, mud lobster, collared kingfisher.
- **Papua New Guinea:** southern and northern cassowary, tree kangaroos, spotted cuscus, long-beaked echidna, singing dog, New Guinea crocodile, green tree python, New Britain kingfisher, crowned pigeons, Raggiana bird-of-paradise, Papuan hornbill, sulphur-crested cockatoo, Queen Alexandra's birdwing, atlas moth.

## Starting roster

- **Sunlight:** clown anemonefish, green sea turtle, humphead wrasse, whale shark, reef manta ray, grey reef shark, bigeye tuna, Japanese spider crab, Indonesian coelacanth.
- **Twilight:** chambered nautilus, frilled shark, goblin shark, Endo's anglerfish, Pacific hatchetfish, Parr's lanternfish, Japanese lanternfish, Sloane's viperfish, black seadevil, vampire squid, sperm whale.
- **Midnight:** fangtooth, gulper eel, giant isopod, glass sponge, swimming sea cucumber, aphyonid ghost fish, dumbo octopus, Enigma Seamount jellyfish, tripodfish.
- **Abyss:** Pacific grenadier (*Coryphaenoides yaquinae*), abyssal grenadier (*C. armatus*), Bassozetus cusk eel, deep-sea prawn, prickelfish, amphipods, deep-sea sea cucumbers, vent shrimp, vent mussels, vent crabs, squat lobsters.
- **Trench:** deep-sea eelpout, deep-sea cusk eel, bigfin squid, Mariana snailfish, supergiant amphipod, *Pseudoliparis belyaevi*, ulmarid jellyfish, Izu-Ogasawara snailfish (unidentified *Pseudoliparis*), *Hirondellea gigas*, xenophyophores, elpidiid sea cucumbers.

## Check before you save

- Every row has the same number of cells as the header.
- `min_m` <= `preferred_min_m` <= `preferred_max_m` <= `max_m`.
- Every `source_ids` value exists in the matching sources file.
- Every species in the species file has a section in the looks file and at least one row in the regions file.
- No fish has a `max_m` above 8350.

Finish each batch with a short message: files saved, how many species, anything in the roster you corrected, and what you could not confirm.
