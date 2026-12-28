# Completion report — Unreal / technical-art glossary (2026-12-25)

## What was added
- **149 term entries** from the user-provided list (`AGENTS/TASKS/modeling-unreal-glossary.md`), grouped in the user's 8 sections:
  - World building and streaming — 16
  - Lighting and global illumination — 20
  - Rendering and post-processing — 23
  - Materials and shading — 22
  - Animation and rigging — 23
  - Geometry and optimization — 19
  - Environment and level art — 14
  - VFX and simulation — 12
  (The 9th section, "The prompt blocks that matter", is not a term list — it is the six prompt blocks below.)
- **66 existing terms upgraded** with the user's Unreal-specific definition (appended to their term files, e.g. Lumen, Nanite, Control Rig, Virtual Shadow Maps, PBR, Subsurface Scattering, Sequencer, Blockout, Niagara, Chaos…).
- **81 new term files** created (one per genuinely new term, e.g. World Partition, Cell, Data Layer, Streaming pool, Light probe, Reflection capture, ORM map, Material function, Full Body IK, Blend space, Montage, Anim notify, Nanite fallback mesh, Distance field, GPU-bound, Memory budget, PCG, Modular kit, Vertex paint, Asset kit, Set dressing, Emitter, Ribbon renderer, Volumetric fog, etc.).
- **2 duplicates merged, not duplicated:** the task's "Virtual Shadow Maps (VSM)" and "Control Rig" entries were merged into the existing `virtual-shadow-maps` and `control-rig` files; the generator's extra files were deleted. Net: **147 distinct terms** from the task (66 upgraded + 81 new).
- **Six prompt blocks** saved as a reusable workflow: `workflows/unreal-tech-art-brief.md` (World / Lighting / Look / Animation / Performance / Deliverable, plus a grouped vocabulary index and a compiled brief).
- **PROMPTING.md**: new Rule 7 (use the Unreal/technical-art vocabulary layer for real-time production; version-dependent behavior is flagged, not assumed).

## Files / commit / push
- Branch: `feat/temple-ocean-batch` (the temple/ocean batch commit `ef32344` is also on this branch).
- **Push blocked at the time of writing:** GitHub auth is invalid (`gh auth token` → "no oauth token"; git push → "could not read Username"). The commit is local; re-auth (`gh auth login`) or a valid token is needed to push and open the PR.

## Ambiguities / flags (not guessed)
- Version-dependent terms: Lumen, Lightmass (legacy vs Lumen in newer Unreal), Nanite, Virtual Shadow Maps, Cascaded shadow maps, DLSS/FSR/TSR, World Partition/OFPA/Data Layers — exact availability/behavior varies by Unreal version; notes say so rather than asserting specifics.
- The task's citation placeholders [1]–[15] were not present in the task file, so entries cite "user-provided terminology list, 2026-12-25" instead of inventing citations.

## Example brief using the six blocks
```
[World] World Partition, 2 km x 2 km, streaming cells, HLOD, no manual sublevels.
[Lighting] Lumen GI, Virtual Shadow Maps, one directional sun, sky light from an HDRI, no baked lightmaps.
[Look] PBR metalness/roughness, 4K textures, texel density 512 px/m, subtle chromatic aberration and film grain.
[Animation] Skeletal mesh, Control Rig, IK legs, blend space for walk/run, root motion enabled.
[Performance] 60 FPS target, 16.6 ms frame budget, Nanite for hero assets, LODs for props, max 2,000 draw calls.
[Deliverable] Unreal project with a persistent level, one data layer, packaged Windows build.
```

## Counts (repo totals after this batch)
- Terms: 509 unique (429 before this batch; +147 distinct Unreal terms, with 2 merged duplicates).
- Sources: video1-snow-globe, video2-jungle, prompt-md, video4-banaras, temple-sky, ocean-bear, unreal-glossary (7).
- Workflows: 7 (added `unreal-tech-art-brief`).
