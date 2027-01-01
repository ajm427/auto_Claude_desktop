# What the code needs from a model
For anyone replacing a boat, a submarine, a person or a wreck with a better-looking one (graphics job P4, 2026-12-30). Keep these and the new model drops in; change one and a wheel, a door or a propeller breaks.

**The list:** `Tools/Models/parts_needed.csv`, every named part with how it moves, which script uses it, and its pivot and size as measured. It is written by `Tools/Models/parts_needed.py`; add a line there when code asks for a new part.
**The check:** `Game/AgentScripts/model-parts.ps1`, about ten seconds, no play. It fails if a part is missing, doubled, turns about another place (3 cm) or is a quarter bigger or smaller, and if the code asks for a part that is not in the list. After a change that was meant: `model-parts.ps1 -Learn`.

## Rules for every model
- Metres, true size, y up, z forward (the bow or the nose). The names are exact, capitals and spaces included.
- A part that moves is an object of its own, with its origin where it turns. Wheels and propellers spin about their own z. Motors and rudders turn about y.
- Do not join a listed part into the hull, and give no other object the same name.
- Materials keep names that `OceanModels.cs` knows (`Paint`); a new one needs a case there, or the scene does not build.

## Numbers that go with a model and are not in it
| Model | Where the numbers are |
|---|---|
| Submarines | `Data/Proposed/submarine_proposed.csv`: how it rests, the drill's tip, lamps, basket, bubbles, the arm, and the room inside (`inside_*`). What stands on the deck inside: `SubWalk.cs` |
| Boats | `BoatRig.cs`: half the length and the widths. `BuildRowing.cs`: where the helmsman stands. `Sea.cs`: where the sea is cut out of the hull. `ShipLights.cs`: the lamps. `OnDeck.cs`: the decks to walk |
| Chart pictures | `Resources/Icons`: run `SubIcons.cs` after a submarine changes |
| People | 21 bones, and pieces called Skin, Hair, Clothes, Shoes, Eyes, Brows, Lashes (`PeopleImporter.cs`, `Human.cs`). The hands are put on the wheel by the bones. Named people also have Kit, and may have Camera: something carried at the hip that is put away when they sit or crouch (`Human.gear`). How far the arms hang out is set for each person (`Human.hang`, 5 degrees; Inés 18) |
| Heat plates | cut for the three work-submarine frames only (`HeatPlates`, `Fittings.cs`) |
