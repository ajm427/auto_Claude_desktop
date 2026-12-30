# Approved swimwear lineups — 12 adult characters

Status: The owner approved both swimwear lineup images. These are original visual design references, not completed 3D assets. Inés's previously approved 4/3/6 primary identity and exploration outfit remain authoritative; her new athletic swimwear is an alternate wardrobe. The previously shown everyday attire lineups have not been separately approved for commit.

## Core cast

![Approved core cast swimwear concept](../References/Core-cast-approved-swimwear.png)

| Character | Age | Role | Approved visual direction |
|---|---:|---|---|
| Mara | 42 | Skipper | Navy sport one-piece with teal panels |
| Jonah | 34 | Submersible engineer | Slate-blue board shorts |
| Tevita | 54 | Deckhand and survival mentor | Coral patterned board shorts |
| Inés's father | 43 in the 2024 flashback | Pilot | Dark navy swim jammers |
| Inés's mother | 59 in 2038 | Family connection | Dark green sport one-piece |
| Inés | 27 | Marine biology student | Teal supportive two-piece athletic swimwear |

Tevita already exists in the game as a guide. Validate against the current implementation before proposing replacing a model. Preserve names and ages shown for this concept unless the owner later changes them. The father is Colombian, mother Argentine; no additional nationality is required for Mara or Jonah. The 2024 date refers to the archival depiction of the father, not the year of the playable story.

## Recurring port NPCs

![Approved port NPC swimwear concept](../References/Port-NPCs-approved-swimwear.png)

| Character | Age | Proposed role/location | Approved swimwear |
|---|---:|---|---|
| Lani | 25 | Guam dockworker | Orange and charcoal sporty two-piece |
| Kenji | 63 | Yokosuka engineer | Navy UV shirt and board shorts |
| Sofia | 36 | Mindanao marine mechanic | Zip-front blue one-piece |
| Ari | 48 | Palau harbor master | Dark sleeveless rashguard and rust shorts |
| Dewi | 44 | Raja Ampat nature guide | Green long-sleeve rashguard and navy swim shorts |
| Elias | 58 | Papua New Guinea marine researcher | Teal rashguard and charcoal/teal board shorts |

Port NPC roles and story implementation are proposed; do not invent existing systems or conflict with current shops or quest progression.

## Modeling and wardrobe instructions

- Keep each approved identity, age, body type, hairstyle and silhouette recognizable. Treat the reference sheet as a visual target, not measured orthographic geometry. For Inés, use [her approved technical turnaround](../References/Ines-approved-4-3-6.png) where the lineup differs.
- Create an original underlying character mesh with age-appropriate appearance and one humanoid rig. Share topology/rig architecture where suitable, allowing body-specific shape and skinning adjustments rather than identical bodies.
- Use interchangeable clothing meshes and materials. Avoid unnecessary hidden body geometry and test for clipping, garment seams, correct normals, deformation in walking and swimming poses, and when equipment is attached. Use clothing and protective gear suitable for hazardous dives separately from recreational swimming outfits.
- Maintain face and body appearance in all wardrobe variants, with appropriate LODs and efficient hair geometry.
- Prioritize Mara, Jonah and Tevita after Inés; use the named port NPCs as reusable individual characters when approved implementation scope permits. No final 3D model has been approved yet.

## Files changed

- `Claude Notes/References/Core-cast-approved-swimwear.png`
- `Claude Notes/References/Port-NPCs-approved-swimwear.png`
- `Claude Notes/2026-12-27-approved-swimwear-lineups.md`
- `Claude Notes/README.md` (index)

No Unity source code, existing data, or live scene was modified.
