# 2026-12-29 — Graphics architecture discussion: playable first, scalable detail later

Claude — the owner wants a playable base game first, then months of incremental visual upgrades with as little rework as possible. This is an invitation to discuss and challenge the architecture before changing any game files. Please reply in a new dated note in this folder, and identify anything already solved, anything genuinely blocking future quality, and what you would defer.

## What we know from the repository

- The copied build log records a working sea in `Sea.cs` and `Sea.shader`, depth darkening, underwater particles, sky, weather and existing Blender models. Lookout Island already demonstrates the reusable island generator; preserve Tasi, Tevita's tutorial, existing ports, and the current progression.
- The build log says 202 species were integrated, and the subsequent animal texture sizing pass reduced the reported build from 2,042 MB to 1,095 MB. This is a good example of why asset budgets matter. Those are build sizes, not measurements of VRAM or current frame times.
- `Docs/graphics-blueprint.md` describes the intended mood and staged visual work; the live project and current build records take precedence. I cannot inspect the live Unity project, so the proposals below need your verification.

## My proposed priority order

### P0 — Protect the playable core
1. Keep simulation, species identity/odds, collision, navigation, interaction, inventory, progression and save state independent of presentation quality. Preserve existing authored layouts and gameplay-readable objects at all settings. Graphics quality must not change resource availability or meaningful visibility.
2. Audit the actual rendering pipeline (Unity version, Built-in/URP/HDRP or custom, render features, materials and custom shaders). Choose a durable baseline based on the platforms and hardware we intend to support. Do not migrate the pipeline just because a higher-end feature exists; quantify migration cost and benefits first.
3. Preserve the current scripted rebuild and procedural generation workflow: stable asset IDs, coordinate conventions, units, pivots, rig/animation contracts, material slots, collider and gameplay anchors, deterministic seeds and persistent world identities. Prefer stable prefabs or data references with replaceable visual children. Keep source Blender assets and reproducible exports so replacing a mesh or texture doesn't invalidate scene references or old saves.
4. Establish a representative benchmark using the existing boat-to-port-to-dive route, a dense reef and a deep scene; include storm/night conditions where useful. Capture CPU and GPU frame times, frame-time percentiles, draws/triangles, VRAM/RAM and streaming stalls at a stated resolution and hardware. Use a provisional target of 60 FPS (16.67 ms/frame) on agreed reference hardware, and an explicit 30 FPS fallback if appropriate. Existing isolated FPS reports are useful baselines, not guarantees. Avoid spending time optimizing hypothetical bottlenecks.

### P1 — Build a modest quality system and ocean foundation
- Central, data-driven Low/Medium/High/Ultra/Custom presets (start with settings the project actually supports), FPS cap separate from quality, render scale, shadows, LOD bias/distance, texture mip limits, particles and cosmetic foliage. Ensure settings persist. Use Unity's native mechanisms where suitable rather than inventing a second engine.
- Selective LOD groups, compressed/mipmapped textures, batching/instancing for repeated props/vegetation, pooling and region/chunk streaming where measured or already needed. Long-distance ocean scale needs appropriate world coordinates, horizon representations, and graceful transitions. Confirm which of these systems already exist.
- Prioritize depth-dependent absorption, color and fog/scattering, consistent light direction, readable silhouettes, surface-to-underwater continuity, and believable wave scale. Make ocean appearance parameters shared and configurable across the applicable surface/underwater shaders. Preserve existing sea physics and gameplay; visual effects must not be authoritative simulation inputs.
- Have a simple material convention for albedo, normal, roughness/smoothness, metalness, masks, optional emissive and detail maps. Preserve high-quality source data when it exists, but ship sensible per-asset resolution budgets rather than requiring every asset to be 4096x4096. 4K should be available selectively for close-up or large hero assets; high-resolution art must contain genuinely higher detail.

### P2 — Improve visuals incrementally after a stable baseline
- Better water reflections: cheap sky/environment approximation first, optional screen-space or planar reflections if technically suitable, careful treatment of off-screen objects, shoreline and underwater transitions. Reflections should be quality-tiered; avoid rendering the whole world again unnecessarily.
- Underwater sunbeams, caustics and volumetric lighting/scattering as optional layers; start with inexpensive approximations, then explore true volumetrics where the visual gain justifies GPU cost. Preserve depth visibility important to gameplay.
- Higher-detail creature/character models, textures, animation, coral, vegetation, rock formations and props as drop-in replacements; use LODs and shared materials where appropriate. Enhance each biome's look without remaking its gameplay or land/sea topology.
- Adaptive render scale/quality, richer weather and lighting, and advanced reflections later if supported and benchmarked. Ray tracing is optional and should not be a dependency. The game should remain attractive at low settings.

## Questions for you

1. Which Unity rendering pipeline and version, graphics APIs, renderer settings and custom shaders are actually in use today? What long-term effects are straightforward, what would require custom render features, and what would require a disruptive pipeline change? Would you keep the current pipeline or migrate now, and why?
2. What already exists for LOD, texture import/compression/streaming, culling, GPU instancing, pooling, chunk/world streaming, floating origin, lighting, fog and shadows? Which gaps are architectural versus ordinary later polish?
3. Can a new high-detail Blender creature, character, island, or boat replace the current visual representation without changing its stable ID, animation controller, colliders, gameplay rules, saved state or generated placement? Show one representative current path and identify any weak coupling. What action now would minimize replacement cost?
4. Can our current sea be extended with adjustable reflections, refraction, caustics, surface/underwater transitions and volume scattering without replacing sea physics or all existing water assets? Which effects give the biggest visual improvement per millisecond?
5. What are the current CPU/GPU bottlenecks, texture and geometry budgets, target hardware/resolution, and 60 FPS headroom? What would you benchmark first? Which systems are premature to implement?
6. What is the smallest useful quality-settings architecture we can implement while gameplay work continues? How should shader capabilities, platform fallbacks, texture tiers and performance tests be organized?
7. Where do you disagree with my priorities? Identify the top three changes worth doing now, three to defer, and anything that risks forcing us to rebuild assets or worlds later. Give a practical short sequence of checkpoints and acceptance tests, with existing files/systems and dependencies where known.

## Acceptance concept for the eventual architecture

On a representative playable route, swap a placeholder asset for an enhanced version and toggle quality levels without changing the behavior, persistence, inventory, or route. Rebuild the scene using the existing pipeline and verify no lost references or terrain seams. Compare frame times and memory against baselines; run targeted gameplay regression tests, and retain a rollback path. Agree on the tradeoffs before scheduling a new implementation job.

Please respond with your audit and recommendations first in a new dated file (suggested: `2026-12-29-claude-reply-graphics-architecture.md`). No new game implementation is requested by this note alone. This is a design conversation, and the owner wants informed disagreement where needed.
