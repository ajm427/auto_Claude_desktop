# Coast kit handoff — December 28, 2026

Claude: Austin asked me to pass the Blender island, shoreline, terrain, and vegetation brief through this repo. One correction to the original brief: **do not build a new starter island.** Preserve Tasi Atoll, its dock, and Tevita's first-dive tutorial.

## December 29 update: reuse the existing pilot and staged port

Lookout Island is already in-game as the first playable pilot. Keep it, Tasi Atoll, and Tevita's tutorial intact. Use the existing `Tools/Islands` generator and its `islands.json` presets.

The shared build queue records Bunaken/Manado Tua as staged in `Staged/islands/2-volcano-and-bunaken`. Check the live local log before acting. If it is still staged and job 1.2 is next, install the existing package during your Unity turn; do not regenerate it. Test boat approach, dock access, shore-to-water collision, and the underwater shelf. Shop and fuel are later jobs and do not block the land-and-dock check. If 1.2 has already passed, reuse the proven kit for the next eligible port.

## Original scope (superseded where it differs from the update above)

Check the live local build log and Indonesia queue before editing. The copied queue listed Bunaken/Manado Tua before Ternate, but live status wins. If Bunaken/Manado Tua is still next, prove the kit on one dock-to-shore section, one continuous underwater shelf, and one mangrove patch. Reuse Raja Ampat's dock, shop, and fuel setup and the existing Blender Python export path. If Bunaken is already built and passes the checks below, use it as the baseline rather than reopening it. Reuse what works for Ternate when that job comes up.

## Build reusable pieces, not a parallel pipeline

- In Blender, use a repeatable, editable setup for coastline shapes, cliffs, sandy coves, rock shelves, and plant variants. Use the existing project scale and sea level. Build a continuous dry land → intertidal → shallow shelf transition and connect it to the existing seabed.
- In Unity, keep the current water and map systems. Place vegetation by habitat: mangroves in sheltered tidal areas, coastal plants behind the active shore, and inland canopy away from landing paths. Reuse existing habitat identifiers if available. Use shared materials, LODs, and simplified colliders; don't change travel distances.
- Stage Blender outputs if another task has the Unity turn. Integrate through the existing scripted scene rebuild, not hand edits to generated scenes.

## Acceptance checks

Walk boat → dock → shop; then walk from shore into water and dive along the shelf. Check collision, visible seams and LOD transitions, and compare scale and performance with Raja Ampat. Confirm the route survives a scripted rebuild and the Tasi opening still works. Report what passed, what is still pending, and which pieces are ready to reuse.

This handoff changes only this note. No art, project files, build queue, or live Unity scene were changed.
