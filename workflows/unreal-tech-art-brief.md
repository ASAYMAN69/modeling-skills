# Workflow — Unreal / technical-art brief (six prompt blocks)

**Source:** user-provided terminology list (`AGENTS/TASKS/modeling-unreal-glossary.md`, 2026-12-25). This is a production-vocabulary layer, not a transcript harvest.

## The six prompt blocks (as given by the user)

1. **World** — "World Partition, 2 km × 2 km, streaming cells, HLOD, no manual sublevels."
2. **Lighting** — "Lumen GI, Virtual Shadow Maps, one directional sun, sky light from an HDRI, no baked lightmaps."
3. **Look** — "PBR metalness/roughness, 4K textures, texel density 512 px/m, subtle chromatic aberration and film grain."
4. **Animation** — "Skeletal mesh, Control Rig, IK legs, blend space for walk/run, root motion enabled."
5. **Performance** — "60 FPS target, 16.6 ms frame budget, Nanite for hero assets, LODs for props, max 2,000 draw calls."
6. **Deliverable** — "Unreal project with a persistent level, one data layer, packaged Windows build."

## How the vocabulary groups into the six blocks

- **World:** World Partition, Cell, Level streaming, Persistent level, Sublevel, One File Per Actor (OFPA), Data Layer, HLOD, LOD, Cull distance, Occlusion/Frustum culling, Streaming pool, World composition, Level bounds, World origin rebasing.
- **Lighting / GI:** Global illumination (GI), Lumen, Baked lighting, Lightmap, Lightmass, Light probe, Reflection capture, SSR, Ray-traced reflections, VSM, CSM, Contact shadow, AO/SSAO, Indirect/Direct lighting, Sky light, HDRI, Exposure, Auto exposure.
- **Look / post:** Color grading, LUT, Tone mapping, Chromatic aberration, Bloom, DOF, Motion blur, Vignette, Film grain, Lens flare, Post-process volume, Anti-aliasing, TAA, DLSS, FSR, TSR, Render pass, Beauty pass, Compositing, Sequencer, Level Sequence, Camera cut track, Cine Camera.
- **Materials:** PBR, Base color/albedo, Roughness, Metallic, Specular, Normal map, Height map, AO map, ORM map, Mask map, Master material, Material instance, Material function, Shader, Subsurface scattering, Clearcoat, Anisotropy, POM, Triplanar mapping, World-aligned texture, Decal, Texel density.
- **Animation / rigging:** Skeletal mesh, Skeleton, Bone, Socket, Skeletal animation, Control Rig, IK, FK, Full Body IK, Retargeting, Root motion, Blend space, State machine, Animation blueprint, Montage, Anim notify, Additive animation, Layered blend, Sync group, Motion warping, Morph target/blendshape, Facial rig, Pose browser.
- **Geometry / optimization:** Nanite, VSM, Draw call, Poly budget, Triangle count, Overdraw, Shader complexity, Texture streaming, Mipmap, LOD bias, Instancing, Nanite fallback mesh, Collision mesh, Convex hull, Distance field, Frame budget, GPU-bound, CPU-bound, Memory budget.
- **Environment / level art:** Landscape, Heightmap, Splat map, Foliage tool, PCG, Biome, Modular kit, Trim sheet, Vertex paint, Mesh blending, Decal, Asset kit, Blockout, Set dressing.
- **VFX / simulation:** Niagara, Emitter, GPU particles, Sprite particle, Mesh particle, Ribbon renderer, Chaos, Destruction sim, Fracture, Fluid sim, Volumetric fog, VDB.

## Note on the user's "examples" of the vocabulary layer
The user named GI, World Partition streaming, color grading, chromatic aberration, skeletal animation, and Control Rig as examples of this layer — all are in the term files above (several were merged into existing entries where the concept already existed).

Compiling the six blocks into one reusable brief:
```
[World] World Partition, 2 km x 2 km, streaming cells, HLOD, no manual sublevels.
[Lighting] Lumen GI, Virtual Shadow Maps, one directional sun, sky light from an HDRI, no baked lightmaps.
[Look] PBR metalness/roughness, 4K textures, texel density 512 px/m, subtle chromatic aberration and film grain.
[Animation] Skeletal mesh, Control Rig, IK legs, blend space for walk/run, root motion enabled.
[Performance] 60 FPS target, 16.6 ms frame budget, Nanite for hero assets, LODs for props, max 2,000 draw calls.
[Deliverable] Unreal project with a persistent level, one data layer, packaged Windows build.
```
