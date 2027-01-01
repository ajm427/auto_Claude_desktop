# People who buy photographs
The owner, 2026-12-30: (message left out)

## In the game
| Who | Where | Pays more for | Since |
|---|---|---|---|
| Marina Sinclair | Palau | marine life (her own rules) | 2026-12-30 |
| Lenora Graves | Micronesia | wrecks x3 to x10, lost equipment x1.5 | 2026-12-30 |
| Nico Flores, 11 | Home atoll, a bird hide on the sand west of the dock | birds and shore animals x2 | 2026-12-31 |
| Mateo Taitano, 26 | Guam | sharks x2 | 2026-12-31 |
| Isabel Manglona, 36 | Northern Marianas | vent life x4 | 2026-12-31 |
| Samuel Riklon, 68 | Marshall Islands | the Abyss x3, the Trenches x2 | 2026-12-31 |
| Amihan Reyes, 27 | Philippines | whales and dolphins x2 | 2026-12-31 |
| Lina Kila, 24 | Papua New Guinea | reef fish x2 | 2026-12-31 |
| Maria Mambrasar, 25 | Raja Ampat | rays and sea turtles x3 | 2026-12-31 |
| Minni Mozzarella | Gooseberry Island, secret: on no chart until found | frogs x10, geese x10, cats x3, any other animal x1.5; her next tattoo x25 | 2026-12-31 |
| Yuki Nakamura, 23 | Japan, a corner of the hall at Yokosuka | the bizarre x3 (her list, `Data/bizarre.csv`, 48 animals) | 2026-12-31 |

That is all eleven. Minni's brief, with the owner's lines word for word: `Docs/Briefs/minni-and-gooseberry-brief.md`.

**Gooseberry Island** (`Secrets.cs`): 5 km across, between Palau and Yap. Nothing names it before it is found: not the map, H, the shops, the wildlife log, her quest or her phone number. Within 35 km the wind carries honking, once each time you pass; within 5 km it is found and charted for good. Shops do not buy for Minni: what is hers must be brought to her. Her third tab is the next tattoo: clues to an animal she will not name; a picture of it, two stars or better, pays 25 times. Secret achievement "Honk If You're Rich": every goose in five stars. Check `Minni.cs`.

**The phone** (`Phone.cs`, F2, the owner 2026-12-30 and 31): lent by the harbour office at the story scene `contact`. Contacts are `Data/phone_contacts.csv`, texts `Data/phone_texts.csv` (two answers each), photos `Resources/Faces`, cut from the owner's own pictures. **Nico has no phone** (the owner). No signal under water. A call tells what they pay most for and what the pictures you carry are worth to them. All the texts are drafts for the owner. Check `PhoneTest.cs`.

**How people are drawn** (2026-12-31): `Shaders/Person.shader` for skin, cloth, hair and eyes. After a person is made, three tools work on the finished file, in this order (`Staged/people/5-graphics/make.sh` runs them for everyone): `Tools/Models/brows.py` (inner brow ends up, or the face reads as angry), `facing.py` (loose cloth turned right way out, or it shows as a grey band), `strands.py` (flat hair cards and tube locks become strands). Yuki was first drawn as anime and redone to match the others at the owner's word.

**Names** (the owner, 2026-12-31, (message left out)): Nico Flores was Oliver Finch, Mateo Taitano was Kai Santos, Isabel Manglona was Elena Cruz, Samuel Riklon was Arthur Whitmore. Use only the new names.

**Chosen for the owner, open to his word:** every multiplier above but Lenora's; every line the new people say (drafts in `Data/photo_buyers.csv`); that Nico appears only once a harbour office has heard of you (the story says nobody else is on the atoll before that); where each room stands; what is in each room.

## A new person, start to finish
1. Turnaround picture into `Reference/People/<first name>-turnaround.png`.
2. Person: a function in `Tools/Models/character.py` or a script beside it (`Staged/people/2-oliver-kai/<name>/`). Bodies: `child()` in character.py for a child, `Staged/people/2-oliver-kai/isabel/builds.py` for grown builds. Give Blender absolute paths. No two cloth surfaces within 5 mm of each other: they flicker in the game.
3. Room: a model named in the row's `room`, with a material called "Studio canvas" or "Archive chart" in it (Studio.cs hangs pictures on a copy of it). On a pier: size and furniture spots of `Tools/Models/lenora_archive.py`. On an island: `Tools/Models/nico_hide.py` and `boards` = small.
4. A row in `Data/photo_buyers.csv`: `pays` is tag=times, first match wins. Tags: a realm (avian, terrestrial, intertidal, marine), a family (shark), a zone title (The Abyss), a type name from the wildlife log, `vent`, `cetacean` (whales, dolphins, porpoises), `reef` (bony fish that prefer 40 m or less), a sight tag, `sight` for all wrecks and equipment, `*`. `after` is a story scene that must have played before the person is there.
5. A hair colour in `OceanModels.Character`; the four pictures and `.people` into `Game/Assets/Ocean/Models/People`.
6. A check like `Game/AgentScripts/Mateo.cs`, added to `all.ps1`.
