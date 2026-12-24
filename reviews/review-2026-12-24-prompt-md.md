# REVIEW_NEEDED — prompt-md ingestion (2026-12-24)

Source file: `sources/prompt-md-17949658284580534897.md` (saved verbatim under `sources/`).

These entries were **saved as their own separate term files** and are listed here because they are similar to something already saved (or share a name with another entry) but are **not the same thing**. Nothing below was silently merged. Please re-prompt / clarify each one: keep separate, merge into the closest term, or rename.

## REVIEW_NEEDED items (17)

### 1. Subdivision Surface
- **Closest existing / related term:** Subdivision (existing)
- **Why it did not match:** Similar but not identical wording: the existing term is the generic 'subdivision' smoothing step from Video 1, while this entry is the specific Blender-style Subdivision Surface modifier that adds resolution to a control cage.
- **Exact source line:** "**Subdivision Surface** — smoothing and adding resolution to a control cage."
- **Source section:** Hard-surface modeling operations (line 113 of `sources/prompt-md-17949658284580534897.md`)

### 2. Transmission
- **Closest existing / related term:** Glass Transmission (existing)
- **Why it did not match:** Broader than the existing term: existing file is about real glass that bends light; this entry covers light passing through glass OR liquid, so it is kept separate.
- **Exact source line:** "**Transmission** — light passing through glass or liquid."
- **Source section:** UV, texturing, and materials (line 205 of `sources/prompt-md-17949658284580534897.md`)

### 3. Emission
- **Closest existing / related term:** Emissive Lighting (existing)
- **Why it did not match:** A material property (light emitted by the material itself) vs the existing lighting-setup term about emissive sources making a scene feel inhabited ('somebody is home'). Related, not the same job in a prompt.
- **Exact source line:** "**Emission** — light emitted by the material itself."
- **Source section:** UV, texturing, and materials (line 204 of `sources/prompt-md-17949658284580534897.md`)

### 4. Bloom
- **Closest existing / related term:** Bloom and Color Grading (existing)
- **Why it did not match:** Only the glow part: the existing term combines bloom with color grading ('the movie look'); this entry is bloom alone, so it is kept separate.
- **Exact source line:** "**Bloom** — glow around bright areas."
- **Source section:** Lighting, camera, and rendering (line 262 of `sources/prompt-md-17949658284580534897.md`)

### 5. Displace
- **Closest existing / related term:** Displacement Mapping (existing)
- **Why it did not match:** The operation verb ('pushing geometry using a texture or noise') vs the existing mapping technique name. Very close in meaning, but wording/technique framing differs, so it is not silently merged.
- **Exact source line:** "**Displace** — pushing geometry using a texture or noise."
- **Source section:** Hard-surface modeling operations (line 121 of `sources/prompt-md-17949658284580534897.md`)

### 6. Bevel segments
- **Closest existing / related term:** Bevel (existing)
- **Why it did not match:** A bevel parameter (number of steps in a rounded bevel), not the bevel operation itself.
- **Exact source line:** "**Bevel segments** — the number of steps in a rounded bevel."
- **Source section:** Hard-surface modeling operations (line 96 of `sources/prompt-md-17949658284580534897.md`)

### 7. Bevel width
- **Closest existing / related term:** Bevel (existing)
- **Why it did not match:** A bevel parameter (how large the rounded edge is), not the bevel operation itself.
- **Exact source line:** "**Bevel width** — how large the rounded edge is."
- **Source section:** Hard-surface modeling operations (line 97 of `sources/prompt-md-17949658284580534897.md`)

### 8. Curve bevel
- **Closest existing / related term:** Bevel (existing)
- **Why it did not match:** Giving a curve thickness (cables and handles) is a different operation from rounding a mesh edge.
- **Exact source line:** "**Curve bevel** — giving a curve thickness; used for cables and handles.[^1]"
- **Source section:** Hard-surface modeling operations (line 124 of `sources/prompt-md-17949658284580534897.md`)

### 9. Volumetric
- **Closest existing / related term:** Volumetric Lighting (existing)
- **Why it did not match:** The volumetric medium/effect itself (fog, clouds, fire) vs light visible through that medium in the existing lighting term.
- **Exact source line:** "**Volumetric** — a 3D effect such as fog, clouds, or fire."
- **Source section:** FX, simulation, and environment (line 357 of `sources/prompt-md-17949658284580534897.md`)

### 10. Scatter
- **Closest existing / related term:** Poisson Disc Sampling (existing)
- **Why it did not match:** The general act of distributing objects across a surface vs the specific Poisson-disc spacing method already saved. The general term is kept separate until clarified.
- **Exact source line:** "**Scatter** — distributing objects across a surface."
- **Source section:** FX, simulation, and environment (line 346 of `sources/prompt-md-17949658284580534897.md`)

### 11. Splat map
- **Closest existing / related term:** Texture Splatting (existing)
- **Why it did not match:** A terrain texture controlling where materials appear vs the existing blending-at-boundaries meaning of texture splatting. Same word family, different job.
- **Exact source line:** "**Splat map** — a texture controlling where materials appear on terrain."
- **Source section:** FX, simulation, and environment (line 351 of `sources/prompt-md-17949658284580534897.md`)

### 12. Opacity / Alpha
- **Closest existing / related term:** Alpha Mask (existing)
- **Why it did not match:** Transparency control on a material vs the existing alpha-mask cutout technique (slits/holes in leaves). Shared word 'alpha', different technique.
- **Exact source line:** "**Opacity / Alpha** — transparency control."
- **Source section:** UV, texturing, and materials (line 203 of `sources/prompt-md-17949658284580534897.md`)

### 13. Wear and tear
- **Closest existing / related term:** Edgewear (existing)
- **Why it did not match:** An umbrella category (edge wear, scratches, dirt, dust) vs the existing specific edgewear term. The narrower 'Edge wear' bullet was merged into the existing file; this broader entry is separate.
- **Exact source line:** "**Wear and tear** — edge wear, scratches, dirt, and dust that break perfect surfaces."
- **Source section:** UV, texturing, and materials (line 223 of `sources/prompt-md-17949658284580534897.md`)

### 14. Snap (animation meaning: 'a fast, forceful transition')
- **Closest existing / related term:** Snap (geometry meaning, new file in this same source)
- **Why it did not match:** Same spelling, two different meanings inside one source file: aligning geometry to vertices/edges/faces vs a fast animation transition. Saved as two separate entries (snap and snap-animation) — please confirm this split.
- **Exact source line:** "**Snap** — a fast, forceful transition."
- **Source section:** Rigging and animation (line 325 of `sources/prompt-md-17949658284580534897.md`)

### 15. Control Rig (Unreal meaning)
- **Closest existing / related term:** Control rig (general rigging meaning, new file in this same source)
- **Why it did not match:** Same name, two scopes: generic user-friendly controllers over a skeleton vs Unreal's specific animation rigging system. Saved separately (control-rig and control-rig-unreal) — please confirm this split.
- **Exact source line:** "**Control Rig** — Unreal's animation rigging system."
- **Source section:** Unreal Engine and real-time terminology (line 385 of `sources/prompt-md-17949658284580534897.md`)

### 16. Lumen
- **Closest existing / related term:** Global Illumination (existing)
- **Why it did not match:** Unreal's specific dynamic global-illumination-and-reflections system vs the generic global illumination concept already saved.
- **Exact source line:** "**Lumen** — Unreal's dynamic global illumination and reflections system."
- **Source section:** Unreal Engine and real-time terminology (line 373 of `sources/prompt-md-17949658284580534897.md`)

### 17. Lightmass
- **Closest existing / related term:** Global Illumination (existing)
- **Why it did not match:** Unreal's specific baked global illumination system vs the generic global illumination concept already saved.
- **Exact source line:** "**Lightmass** — Unreal's baked global illumination system."
- **Source section:** Unreal Engine and real-time terminology (line 392 of `sources/prompt-md-17949658284580534897.md`)

## Aliases merged into existing terms (transparency list — not counted above)

These were judged to mean **exactly the same thing** as an existing term (acronym / spelling / synonym with the same definition), so the existing file was updated with the new source line instead of creating a duplicate. Listed here so they can be challenged:

- **PBR** → merged into `pbr-materials` (PBR = physically based rendering, the same concept the existing file covers).
- **Displacement map** → merged into `displacement-mapping` ('map' vs 'mapping'; both definitions describe real vertex/geometric movement). The separate verb **Displace** was NOT merged — see REVIEW_NEEDED item 5.
- **Edge wear** (two words) → merged into `edgewear` (spelling variant only, same meaning). The broader **Wear and tear** entry was NOT merged — see REVIEW_NEEDED item 13.
- **Subsurface** → merged into `subsurface-scattering` (short label whose definition is the subsurface-scattering definition).

## Brand-new terms (NEW — no close match in the previous saved material)

378 new term files were created from this source (full list in `terms.json` and the README term index). Names, grouped by the source section they came from:

- **Geometry and topology** (51): Vertex, Edge, Face, Polygon, Tri, Quad, N-gon, Mesh, Topology, Edge flow, Edge loop, Edge ring, Pole, Manifold, Non-manifold, Normals, Flipped normals, Recalculate normals, Shading, Smooth shading, Flat shading, Auto Smooth / Shade Smooth by Angle, Silhouette, Proportions, Scale, Pivot point, Transform, Applied transforms, Origin, Duplicate linked, Instance, Collection, Parenting, Hierarchy, Empty, LOD, Polycount, Triangle budget, Decimation, Retopology, Remesh, Voxel remesh, Boolean, Boolean cleanup, Watertight, Shell / Solidify, Hollowing, Wall thickness, Intersection, Z-fighting, Clipping
- **3D printing and CAD** (27): Manifold, Chamfer, Fillet, STL, OBJ, 3MF, STEP, IGES, Solid modeling, Parametric, Draft angle, Tolerance, Clearance, Interference fit, Press fit, Snap fit, Living hinge, Overhang, Support material, Bridging, Layer height, Wall count, Infill, Orientation, Slicer, G-code, Resin trap
- **Organic modeling and sculpting** (28): Retopology, Remesh, Sculpting, Base mesh, Blockout volumes, Voxel sculpting, Dynamic topology / Dyntopo, Multiresolution, Anatomy, Landmarks, Muscle insertion, Fat pads, Facial landmarks, Primary forms, Secondary forms, Tertiary details, Asymmetry, Wrinkle map, Blend shapes / shape keys, Corrective shape key, Cloth folds, Gravity folds, Microfiber / fuzz, Hair cards, Groom, Feather cards, Scale cards, Pores
- **Hard-surface modeling operations** (50): Primitive, Blockout, Block-in, Extrude, Inset, Chamfer, Bevel segments, Bevel width, Loop cut, Slide, Knife, Bridge edge loops, Fill, Grid fill, Spin, Screw modifier, Lathe, Profile curve, Sweep, Loft, Array, Mirror modifier, Symmetry, Subdivision Surface, Control cage, Support loops, Crease, Shrinkwrap, Snap, Proportional editing, Solidify, Displace, Simple Deform, Lattice, Curve bevel, Bezier curve, NURBS, Sweep profile, Hard-surface modeling, Kitbashing, Greeble, Panel line, Seam, Rivet, Bolt / screw head, Vent, Inset panel, Chamfered corner, Fillet, Thickness variation
- **Pipeline, formats, and production terms** (35): Blockout, Turntable, Beauty pass, Asset, Pipeline, High-poly, Low-poly, Game-ready, Bake, Look development / Lookdev, Wireframe, Clay render, Viewport, Scene inspection, GLB / glTF, FBX, USD / USDZ, Alembic, DAE, PLY, Blend file, .uasset, .umap, Texture resolution, Texel, Mipmap, Compression, LOD chain, Collision mesh, Convex hull, Socket, Pivot, Forward axis, Up axis, Unit scale
- **Rigging and animation** (47): Snap (animation), Rig, Armature, Bone, Joint, IK, FK, Control rig, Deform bone, Weight painting, Skinning, Vertex group, Rigid weighting, Smooth weighting, Joint collapse, Candy wrapper, Pole target, Retargeting, Mixamo, Humanoid rig, Facial rig, Blendshape, Morph target, Keyframe, Interpolation, Bezier interpolation, Linear interpolation, Constant interpolation, Graph editor, Dope sheet, NLA, Action, Cycle, Walk cycle, Run cycle, Idle, Anticipation, Follow-through, Overlap, Secondary motion, Easing, Blocking, Spline, Lip sync, Phoneme, Root motion, In-place animation
- **UV, texturing, and materials** (45): UV mapping, UV unwrap, UV island, UV seam, Texel density, UDIM, Overlapping UVs, UV packing, Lightmap UV, Texture map, Albedo / Base Color, Diffuse, Roughness, Metallic, Specular, Glossiness, Normal map, Bump map, Height map, Curvature map, Position map, Thickness map, ID map, Opacity / Alpha, Emission, Transmission, IOR, Clearcoat, Sheen, Anisotropy, Metalness/roughness workflow, Specular/glossiness workflow, Shader, Node graph, Texture baking, Bake cage, Trim sheet, Texture atlas, Decal, Material ID, Wear and tear, Cavity dirt, Rust streaks, Grime gradient, Roughness breakup
- **Lighting, camera, and rendering** (43): Render, Render engine, Rasterization, Ray tracing, Path tracing, Direct light, Indirect light, HDRI, Environment map, Key light, Fill light, Rim light, Practical light, Area light, Spot light, Point light, Sun light, Three-point lighting, God rays, Caustics, Contact shadow, Exposure, White balance, Color management, Filmic / AgX, Bloom, Focal length, F-stop / aperture, Shutter speed, Motion blur, Camera angle, Three-quarter view, Orthographic view, Isometric view, Hero shot, Turntable, Beauty pass, Render pass, Compositing, Denoising, Sample count, Noise, Fireflies
- **Unreal Engine and real-time terminology** (35): Control Rig (Unreal), Unreal Engine, Blueprint, Actor, Component, Level, World Partition, Nanite, Lumen, Virtual Shadow Maps, Material Editor, Material Instance, Master material, Texture sampler, Post-process volume, Sequencer, Level Sequence, Cine Camera, Virtual production, MetaHuman, IK Rig, Chaos, Niagara, Landscape, Foliage tool, HLOD, Lightmass, Source control, Cooking, Packaging, Optimization, Draw call, Overdraw, Shader complexity, Frame budget
- **FX, simulation, and environment** (25): Simulation, Cloth sim, Hair dynamics, Rigid body, Soft body, Fluid sim, Smoke sim, Fire sim, Geometry nodes, Scatter, Instancing, Foliage, Terrain, Heightmap, Splat map, Asset library, Megascan, Photogrammetry, LiDAR scan, Point cloud, Volumetric, VDB, Destruction sim, Fracture, Debris

## Notes on repeated names inside the source file itself

Some names appear twice in the source with the same meaning (e.g. Manifold, Retopology, Remesh, Blockout, Chamfer, Fillet, Turntable, Beauty pass). Those were kept as **one** term file each, with both verbatim source lines listed — repeated wording, not two different techniques. The two genuine homonyms (Snap, Control Rig) were split into separate files and appear in REVIEW_NEEDED above.
