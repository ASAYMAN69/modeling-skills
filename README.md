# Modeling Skills

A growing knowledge base of 3D-modeling / photorealism prompt keywords, harvested from videos one transcript at a time. Each term gets its own file: what it does, where to use it, the exact source line, and a prompt-ready phrasing.

**Maintained by:** the dedicated `modeling` AgentBus sub-agent (see [AGENTS.md](AGENTS.md)). Send new transcripts to the main experiments session and they get delegated here.

## The core rule (Video 2)

> "Give each keyword a job. Tell the AI exactly where to use it."

Generic keywords still look like a game. Keywords paired with a **specific fix on a specific element** are what make a scene look real.

## Workflows

- [Snow globe — 9 keywords](workflows/snow-globe-9-keywords.md) — cumulative layering: form → surfaces → light → atmosphere → camera → post. Ends in "the movie look."
- [Jungle — 16 keywords in two rounds](workflows/jungle-16-keywords.md) — round 1 generic terms, round 2 term+fix, and the rule above.
- [Prompt-md glossary — brief Claude like a technical director](workflows/prompt-md-glossary.md) — the 12-part prompt formula (role → task → dimensions → topology → materials → lighting/camera → deliverable → verification render) behind the Claude/Blender videos, plus the full terminology harvest.
- [Video 4 — Banaras ghat, 8 keywords](workflows/video4-banaras-8-keywords.md) — Hindi+English transcript; the same 8-step pipeline (form → materials → instancing → shadows → water → emissive → particles → post).
- [Temple in the sky, 9 keywords](workflows/temple-sky-9-keywords.md) — transcript with 9 named keyword steps; 8 distinct names visible (user says 9), 2 existing terms updated, 7 ambiguous user terms saved separately + REVIEW_NEEDED.
- [Ocean bear, 12 lines](workflows/ocean-bear-12-lines.md) — poetic/ambiguous keyword lines; 3 existing terms updated (roughness, ambient occlusion, soft shadows), 16 new files, all flagged REVIEW_NEEDED. The transcript has ~20 distinct lines, not 12 — kept every line and reported the mismatch.
- [Unreal / technical-art brief — six prompt blocks](workflows/unreal-tech-art-brief.md)
- [Realism keywords — eight (per the user's claim)](workflows/realism-eight-keywords.md)
- [SPK_1 performance — 12 techniques](workflows/spk1-performance-12-techniques.md) — game-dev/rendering performance keywords; 4 existing terms updated + 7 new; 'file S' garbled and the 12-vs-more-lines count flagged. — short poetic transcript; 8 ambiguous keyword files, all flagged REVIEW_NEEDED. The transcript does not clearly delimit the eight; every line is listed for clarification. — the user's World / Lighting / Look / Animation / Performance / Deliverable blocks plus the full 149-term vocabulary grouped by block.

## Reference data (not keywords)

Saved non-keyword material for later 3D modelling — **not** listed in `terms.json`/`terms/`:
- [Repository shortlist CSV](data/repository-shortlist.csv) (+ [note](data/README.md)) — a ranked repository shortlist for later reference, not a keyword/skill.
- [physicallybased.info](sources/reference/physicallybased-info/) (+ [note](sources/reference/README.md)) — saved PBR-values database content for reference.
- [ambientCG](sources/reference/ambientcg/) (+ [note](sources/reference/README.md)) — saved ambientCG content (free PBR materials/HDRIs/models, CC0) for reference.

## Prompting rules

See [PROMPTING.md](PROMPTING.md) for the pipeline order, the job-assignment rule, and a copy-paste prompt template.

## Term index

**524 unique terms** — the original 24 (from 26 keyword occurrences across 2 source videos; ★ = appears in both videos), plus 378 harvested from the prompt-md glossary (3rd source), 4 from Video 4 (Banaras ghat, 4th source), 7 from the temple-in-the-sky transcript (5th source; 2 existing terms updated + 7 new ambiguous user terms), and 16 from the ocean bear transcript (6th source; 3 existing terms updated + 16 new ambiguous/poetic user terms). Similar-but-not-the-same entries are flagged for clarification in [reviews/review-2026-12-24-prompt-md.md](reviews/review-2026-12-24-prompt-md.md) (17), [reviews/review-2026-12-24-video4.md](reviews/review-2026-12-24-video4.md) (4), [reviews/review-2026-12-25-temple-sky.md](reviews/review-2026-12-25-temple-sky.md) (7), and [reviews/review-2026-12-25-ocean-bear.md](reviews/review-2026-12-25-ocean-bear.md) (16). The Unreal/technical-art glossary (7th source, user-provided list) added 66 upgraded existing entries and 81 new term files (147 distinct terms; 2 duplicates were merged back into existing files). An 8th source, the realism transcript (2026-12-25) A 9th source, the SPK_1 performance transcript (2026-12-27), added 4 updated existing terms (frustum culling, occlusion culling, draw call, LOD) and 7 new terms (billboard imposters, light baking, object pooling, mesh quantization, tree shaking, procedural generation, code audio synthesis); trim sheets was not appended (label only). The user's '12 words' match the 12 named techniques, but the transcript has extra garbled/context lines — flagged in the review., added 8 new ambiguous/poetic term files (darkness, light, heads-falling, things-fade, shower, thinkers, your-eye, comment-milkshake); all are flagged REVIEW_NEEDED and none matched an existing term exactly.

### Geometry & form
- [Bevel](terms/bevel.md) — rounds hard edges
- [Subdivision](terms/subdivision.md) — smooths faceted geometry
- [Procedural modeling](terms/procedural-modeling.md) — builds objects piece by piece from parts
- [Displacement mapping](terms/displacement-mapping.md) — real geometric breakup (cliffs)
- [Fractal tree](terms/fractal-tree.md) — recursive branching canopy
- [Alpha mask](terms/alpha-mask.md) — cut slits/holes in surfaces (leaves)

### Materials & surfaces
- [PBR materials](terms/pbr-materials.md) — wood looks like wood, metal shines like metal
- [Procedural texture](terms/procedural-texture.md) — generated grain/pattern
- [Glass transmission](terms/glass-transmission.md) — real glass that bends light
- [Texture splatting](terms/texture-splatting.md) — blends materials at boundaries
- [Turbulence texture](terms/turbulence-texture.md) — breaks surfaces into strands
- [Edgewear](terms/edgewear.md) — chipped/frayed used edges
- [Subsurface scattering](terms/subsurface-scattering.md) — light through leaves/skin/wax

### Lighting
- [Emissive lighting](terms/emissive-lighting.md) — "somebody is home"
- [Soft shadows ★](terms/soft-shadows.md) — grounding + atmosphere (both videos)
- [Ambient occlusion](terms/ambient-occlusion.md) — darkened cracks/seams
- [Volumetric lighting](terms/volumetric-lighting.md) — visible light shafts
- [Global illumination](terms/global-illumination.md) — light bounced between surfaces

### Effects, camera & post
- [Particle system ★](terms/particle-system.md) — snow, spray, dust (both videos)
- [Flow map distortion](terms/flow-map-distortion.md) — rushing water direction
- [Planar reflection](terms/planar-reflection.md) — mirrored water/glass
- [Poisson disc sampling](terms/poisson-disc-sampling.md) — natural scatter spacing
- [Depth of field](terms/depth-of-field.md) — background melts away
- [Bloom and color grading](terms/bloom-color-grading.md) — "the movie look"


### Prompt-md glossary terms (378 new)

Harvested from the 3rd source (`sources/prompt-md-17949658284580534897.md`); 12 further glossary entries were merged as new usage into the ★/original terms above (bevel, PBR materials, procedural texture, displacement mapping, ambient occlusion, subsurface scattering, global illumination, volumetric lighting, soft shadows, depth of field, particle system, edgewear).

#### Geometry & form / topology
- [Vertex](terms/vertex.md)
- [Edge](terms/edge.md)
- [Face](terms/face.md)
- [Polygon](terms/polygon.md)
- [Tri](terms/tri.md)
- [Quad](terms/quad.md)
- [N-gon](terms/n-gon.md)
- [Mesh](terms/mesh.md)
- [Topology](terms/topology.md)
- [Edge flow](terms/edge-flow.md)
- [Edge loop](terms/edge-loop.md)
- [Edge ring](terms/edge-ring.md)
- [Pole](terms/pole.md)
- [Manifold](terms/manifold.md)
- [Non-manifold](terms/non-manifold.md)
- [Normals](terms/normals.md)
- [Flipped normals](terms/flipped-normals.md)
- [Recalculate normals](terms/recalculate-normals.md)
- [Shading](terms/shading.md)
- [Smooth shading](terms/smooth-shading.md)
- [Flat shading](terms/flat-shading.md)
- [Auto Smooth / Shade Smooth by Angle](terms/auto-smooth-shade-smooth-by-angle.md)
- [Silhouette](terms/silhouette.md)
- [Proportions](terms/proportions.md)
- [Scale](terms/scale.md)
- [Pivot point](terms/pivot-point.md)
- [Transform](terms/transform.md)
- [Applied transforms](terms/applied-transforms.md)
- [Origin](terms/origin.md)
- [Duplicate linked](terms/duplicate-linked.md)
- [Instance](terms/instance.md)
- [Collection](terms/collection.md)
- [Parenting](terms/parenting.md)
- [Hierarchy](terms/hierarchy.md)
- [Empty](terms/empty.md)
- [LOD](terms/lod.md)
- [Polycount](terms/polycount.md)
- [Triangle budget](terms/triangle-budget.md)
- [Decimation](terms/decimation.md)
- [Retopology](terms/retopology.md)
- [Remesh](terms/remesh.md)
- [Voxel remesh](terms/voxel-remesh.md)
- [Boolean](terms/boolean.md)
- [Boolean cleanup](terms/boolean-cleanup.md)
- [Watertight](terms/watertight.md)
- [Shell / Solidify](terms/shell-solidify.md)
- [Hollowing](terms/hollowing.md)
- [Wall thickness](terms/wall-thickness.md)
- [Intersection](terms/intersection.md)
- [Z-fighting](terms/z-fighting.md)
- [Clipping](terms/clipping.md)

#### Modeling operations / hard-surface
- [Primitive](terms/primitive.md)
- [Blockout](terms/blockout.md)
- [Block-in](terms/block-in.md)
- [Extrude](terms/extrude.md)
- [Inset](terms/inset.md)
- [Chamfer](terms/chamfer.md)
- [Bevel segments](terms/bevel-segments.md)
- [Bevel width](terms/bevel-width.md)
- [Loop cut](terms/loop-cut.md)
- [Slide](terms/slide.md)
- [Knife](terms/knife.md)
- [Bridge edge loops](terms/bridge-edge-loops.md)
- [Fill](terms/fill.md)
- [Grid fill](terms/grid-fill.md)
- [Spin](terms/spin.md)
- [Screw modifier](terms/screw-modifier.md)
- [Lathe](terms/lathe.md)
- [Profile curve](terms/profile-curve.md)
- [Sweep](terms/sweep.md)
- [Loft](terms/loft.md)
- [Array](terms/array.md)
- [Mirror modifier](terms/mirror-modifier.md)
- [Symmetry](terms/symmetry.md)
- [Subdivision Surface](terms/subdivision-surface.md)
- [Control cage](terms/control-cage.md)
- [Support loops](terms/support-loops.md)
- [Crease](terms/crease.md)
- [Shrinkwrap](terms/shrinkwrap.md)
- [Snap](terms/snap.md)
- [Proportional editing](terms/proportional-editing.md)
- [Solidify](terms/solidify.md)
- [Displace](terms/displace.md)
- [Simple Deform](terms/simple-deform.md)
- [Lattice](terms/lattice.md)
- [Curve bevel](terms/curve-bevel.md)
- [Bezier curve](terms/bezier-curve.md)
- [NURBS](terms/nurbs.md)
- [Sweep profile](terms/sweep-profile.md)
- [Hard-surface modeling](terms/hard-surface-modeling.md)
- [Kitbashing](terms/kitbashing.md)
- [Greeble](terms/greeble.md)
- [Panel line](terms/panel-line.md)
- [Seam](terms/seam.md)
- [Rivet](terms/rivet.md)
- [Bolt / screw head](terms/bolt-screw-head.md)
- [Vent](terms/vent.md)
- [Inset panel](terms/inset-panel.md)
- [Chamfered corner](terms/chamfered-corner.md)
- [Fillet](terms/fillet.md)
- [Thickness variation](terms/thickness-variation.md)

#### Rigging & animation
- [Snap (animation)](terms/snap-animation.md)
- [Rig](terms/rig.md)
- [Armature](terms/armature.md)
- [Bone](terms/bone.md)
- [Joint](terms/joint.md)
- [IK](terms/ik.md)
- [FK](terms/fk.md)
- [Control rig](terms/control-rig.md)
- [Deform bone](terms/deform-bone.md)
- [Weight painting](terms/weight-painting.md)
- [Skinning](terms/skinning.md)
- [Vertex group](terms/vertex-group.md)
- [Rigid weighting](terms/rigid-weighting.md)
- [Smooth weighting](terms/smooth-weighting.md)
- [Joint collapse](terms/joint-collapse.md)
- [Candy wrapper](terms/candy-wrapper.md)
- [Pole target](terms/pole-target.md)
- [Retargeting](terms/retargeting.md)
- [Mixamo](terms/mixamo.md)
- [Humanoid rig](terms/humanoid-rig.md)
- [Facial rig](terms/facial-rig.md)
- [Blendshape](terms/blendshape.md)
- [Morph target](terms/morph-target.md)
- [Keyframe](terms/keyframe.md)
- [Interpolation](terms/interpolation.md)
- [Bezier interpolation](terms/bezier-interpolation.md)
- [Linear interpolation](terms/linear-interpolation.md)
- [Constant interpolation](terms/constant-interpolation.md)
- [Graph editor](terms/graph-editor.md)
- [Dope sheet](terms/dope-sheet.md)
- [NLA](terms/nla.md)
- [Action](terms/action.md)
- [Cycle](terms/cycle.md)
- [Walk cycle](terms/walk-cycle.md)
- [Run cycle](terms/run-cycle.md)
- [Idle](terms/idle.md)
- [Anticipation](terms/anticipation.md)
- [Follow-through](terms/follow-through.md)
- [Overlap](terms/overlap.md)
- [Secondary motion](terms/secondary-motion.md)
- [Easing](terms/easing.md)
- [Blocking](terms/blocking.md)
- [Spline](terms/spline.md)
- [Lip sync](terms/lip-sync.md)
- [Phoneme](terms/phoneme.md)
- [Root motion](terms/root-motion.md)
- [In-place animation](terms/in-place-animation.md)

#### Organic modeling / sculpting
- [Sculpting](terms/sculpting.md)
- [Base mesh](terms/base-mesh.md)
- [Blockout volumes](terms/blockout-volumes.md)
- [Voxel sculpting](terms/voxel-sculpting.md)
- [Dynamic topology / Dyntopo](terms/dynamic-topology-dyntopo.md)
- [Multiresolution](terms/multiresolution.md)
- [Anatomy](terms/anatomy.md)
- [Landmarks](terms/landmarks.md)
- [Muscle insertion](terms/muscle-insertion.md)
- [Fat pads](terms/fat-pads.md)
- [Facial landmarks](terms/facial-landmarks.md)
- [Primary forms](terms/primary-forms.md)
- [Secondary forms](terms/secondary-forms.md)
- [Tertiary details](terms/tertiary-details.md)
- [Asymmetry](terms/asymmetry.md)
- [Wrinkle map](terms/wrinkle-map.md)
- [Blend shapes / shape keys](terms/blend-shapes-shape-keys.md)
- [Corrective shape key](terms/corrective-shape-key.md)
- [Cloth folds](terms/cloth-folds.md)
- [Gravity folds](terms/gravity-folds.md)
- [Microfiber / fuzz](terms/microfiber-fuzz.md)
- [Hair cards](terms/hair-cards.md)
- [Groom](terms/groom.md)
- [Feather cards](terms/feather-cards.md)
- [Scale cards](terms/scale-cards.md)
- [Pores](terms/pores.md)

#### Materials & surfaces / UV & texturing
- [UV mapping](terms/uv-mapping.md)
- [UV unwrap](terms/uv-unwrap.md)
- [UV island](terms/uv-island.md)
- [UV seam](terms/uv-seam.md)
- [Texel density](terms/texel-density.md)
- [UDIM](terms/udim.md)
- [Overlapping UVs](terms/overlapping-uvs.md)
- [UV packing](terms/uv-packing.md)
- [Lightmap UV](terms/lightmap-uv.md)
- [Texture map](terms/texture-map.md)
- [Albedo / Base Color](terms/albedo-base-color.md)
- [Diffuse](terms/diffuse.md)
- [Roughness](terms/roughness.md)
- [Metallic](terms/metallic.md)
- [Specular](terms/specular.md)
- [Glossiness](terms/glossiness.md)
- [Normal map](terms/normal-map.md)
- [Bump map](terms/bump-map.md)
- [Height map](terms/height-map.md)
- [Curvature map](terms/curvature-map.md)
- [Position map](terms/position-map.md)
- [Thickness map](terms/thickness-map.md)
- [ID map](terms/id-map.md)
- [Opacity / Alpha](terms/opacity-alpha.md)
- [Emission](terms/emission.md)
- [Transmission](terms/transmission.md)
- [IOR](terms/ior.md)
- [Clearcoat](terms/clearcoat.md)
- [Sheen](terms/sheen.md)
- [Anisotropy](terms/anisotropy.md)
- [Metalness/roughness workflow](terms/metalness-roughness-workflow.md)
- [Specular/glossiness workflow](terms/specular-glossiness-workflow.md)
- [Shader](terms/shader.md)
- [Node graph](terms/node-graph.md)
- [Texture baking](terms/texture-baking.md)
- [Bake cage](terms/bake-cage.md)
- [Trim sheet](terms/trim-sheet.md)
- [Texture atlas](terms/texture-atlas.md)
- [Decal](terms/decal.md)
- [Material ID](terms/material-id.md)
- [Wear and tear](terms/wear-and-tear.md)
- [Cavity dirt](terms/cavity-dirt.md)
- [Rust streaks](terms/rust-streaks.md)
- [Grime gradient](terms/grime-gradient.md)
- [Roughness breakup](terms/roughness-breakup.md)

#### Lighting, camera & rendering
- [Render](terms/render.md)
- [Render engine](terms/render-engine.md)
- [Rasterization](terms/rasterization.md)
- [Ray tracing](terms/ray-tracing.md)
- [Path tracing](terms/path-tracing.md)
- [Direct light](terms/direct-light.md)
- [Indirect light](terms/indirect-light.md)
- [HDRI](terms/hdri.md)
- [Environment map](terms/environment-map.md)
- [Key light](terms/key-light.md)
- [Fill light](terms/fill-light.md)
- [Rim light](terms/rim-light.md)
- [Practical light](terms/practical-light.md)
- [Area light](terms/area-light.md)
- [Spot light](terms/spot-light.md)
- [Point light](terms/point-light.md)
- [Sun light](terms/sun-light.md)
- [Three-point lighting](terms/three-point-lighting.md)
- [God rays](terms/god-rays.md)
- [Caustics](terms/caustics.md)
- [Contact shadow](terms/contact-shadow.md)
- [Exposure](terms/exposure.md)
- [White balance](terms/white-balance.md)
- [Color management](terms/color-management.md)
- [Filmic / AgX](terms/filmic-agx.md)
- [Bloom](terms/bloom.md)
- [Focal length](terms/focal-length.md)
- [F-stop / aperture](terms/f-stop-aperture.md)
- [Shutter speed](terms/shutter-speed.md)
- [Motion blur](terms/motion-blur.md)
- [Camera angle](terms/camera-angle.md)
- [Three-quarter view](terms/three-quarter-view.md)
- [Orthographic view](terms/orthographic-view.md)
- [Isometric view](terms/isometric-view.md)
- [Hero shot](terms/hero-shot.md)
- [Turntable](terms/turntable.md)
- [Beauty pass](terms/beauty-pass.md)
- [Render pass](terms/render-pass.md)
- [Compositing](terms/compositing.md)
- [Denoising](terms/denoising.md)
- [Sample count](terms/sample-count.md)
- [Noise](terms/noise.md)
- [Fireflies](terms/fireflies.md)

#### Unreal Engine / real-time
- [Control Rig (Unreal)](terms/control-rig-unreal.md)
- [Unreal Engine](terms/unreal-engine.md)
- [Blueprint](terms/blueprint.md)
- [Actor](terms/actor.md)
- [Component](terms/component.md)
- [Level](terms/level.md)
- [World Partition](terms/world-partition.md)
- [Nanite](terms/nanite.md)
- [Lumen](terms/lumen.md)
- [Virtual Shadow Maps](terms/virtual-shadow-maps.md)
- [Material Editor](terms/material-editor.md)
- [Material Instance](terms/material-instance.md)
- [Master material](terms/master-material.md)
- [Texture sampler](terms/texture-sampler.md)
- [Post-process volume](terms/post-process-volume.md)
- [Sequencer](terms/sequencer.md)
- [Level Sequence](terms/level-sequence.md)
- [Cine Camera](terms/cine-camera.md)
- [Virtual production](terms/virtual-production.md)
- [MetaHuman](terms/metahuman.md)
- [IK Rig](terms/ik-rig.md)
- [Chaos](terms/chaos.md)
- [Niagara](terms/niagara.md)
- [Landscape](terms/landscape.md)
- [Foliage tool](terms/foliage-tool.md)
- [HLOD](terms/hlod.md)
- [Lightmass](terms/lightmass.md)
- [Source control](terms/source-control.md)
- [Cooking](terms/cooking.md)
- [Packaging](terms/packaging.md)
- [Optimization](terms/optimization.md)
- [Draw call](terms/draw-call.md)
- [Overdraw](terms/overdraw.md)
- [Shader complexity](terms/shader-complexity.md)
- [Frame budget](terms/frame-budget.md)

#### FX, simulation & environment
- [Simulation](terms/simulation.md)
- [Cloth sim](terms/cloth-sim.md)
- [Hair dynamics](terms/hair-dynamics.md)
- [Rigid body](terms/rigid-body.md)
- [Soft body](terms/soft-body.md)
- [Fluid sim](terms/fluid-sim.md)
- [Smoke sim](terms/smoke-sim.md)
- [Fire sim](terms/fire-sim.md)
- [Geometry nodes](terms/geometry-nodes.md)
- [Scatter](terms/scatter.md)
- [Instancing](terms/instancing.md)
- [Foliage](terms/foliage.md)
- [Terrain](terms/terrain.md)
- [Heightmap](terms/heightmap.md)
- [Splat map](terms/splat-map.md)
- [Asset library](terms/asset-library.md)
- [Megascan](terms/megascan.md)
- [Photogrammetry](terms/photogrammetry.md)
- [LiDAR scan](terms/lidar-scan.md)
- [Point cloud](terms/point-cloud.md)
- [Volumetric](terms/volumetric.md)
- [VDB](terms/vdb.md)
- [Destruction sim](terms/destruction-sim.md)
- [Fracture](terms/fracture.md)
- [Debris](terms/debris.md)

#### 3D printing & CAD
- [STL](terms/stl.md)
- [OBJ](terms/obj.md)
- [3MF](terms/3mf.md)
- [STEP](terms/step.md)
- [IGES](terms/iges.md)
- [Solid modeling](terms/solid-modeling.md)
- [Parametric](terms/parametric.md)
- [Draft angle](terms/draft-angle.md)
- [Tolerance](terms/tolerance.md)
- [Clearance](terms/clearance.md)
- [Interference fit](terms/interference-fit.md)
- [Press fit](terms/press-fit.md)
- [Snap fit](terms/snap-fit.md)
- [Living hinge](terms/living-hinge.md)
- [Overhang](terms/overhang.md)
- [Support material](terms/support-material.md)
- [Bridging](terms/bridging.md)
- [Layer height](terms/layer-height.md)
- [Wall count](terms/wall-count.md)
- [Infill](terms/infill.md)
- [Orientation](terms/orientation.md)
- [Slicer](terms/slicer.md)
- [G-code](terms/g-code.md)
- [Resin trap](terms/resin-trap.md)

#### Pipeline, formats & production
- [Asset](terms/asset.md)
- [Pipeline](terms/pipeline.md)
- [High-poly](terms/high-poly.md)
- [Low-poly](terms/low-poly.md)
- [Game-ready](terms/game-ready.md)
- [Bake](terms/bake.md)
- [Look development / Lookdev](terms/look-development-lookdev.md)
- [Wireframe](terms/wireframe.md)
- [Clay render](terms/clay-render.md)
- [Viewport](terms/viewport.md)
- [Scene inspection](terms/scene-inspection.md)
- [GLB / glTF](terms/glb-gltf.md)
- [FBX](terms/fbx.md)
- [USD / USDZ](terms/usd-usdz.md)
- [Alembic](terms/alembic.md)
- [DAE](terms/dae.md)
- [PLY](terms/ply.md)
- [Blend file](terms/blend-file.md)
- [.uasset](terms/uasset.md)
- [.umap](terms/umap.md)
- [Texture resolution](terms/texture-resolution.md)
- [Texel](terms/texel.md)
- [Mipmap](terms/mipmap.md)
- [Compression](terms/compression.md)
- [LOD chain](terms/lod-chain.md)
- [Collision mesh](terms/collision-mesh.md)
- [Convex hull](terms/convex-hull.md)
- [Socket](terms/socket.md)
- [Pivot](terms/pivot.md)
- [Forward axis](terms/forward-axis.md)
- [Up axis](terms/up-axis.md)
- [Unit scale](terms/unit-scale.md)
### Video 4 — Banaras ghat terms (4 new)

Harvested from the 4th source (`sources/video4-banaras-transcript.txt`, Hindi+English). The video's other named keywords (procedural modeling, PBR materials, instancing, emissive lighting, particle systems, bloom) matched existing terms exactly and were updated in place. All 4 new terms below are flagged for clarification in the Video 4 review file.

- [Shadow Mapping](terms/shadow-mapping.md) — checks where sunlight does not reach
- [Water Shader](terms/water-shader.md) — fixes flat blue water: waves + reflections
- [Post Processing](terms/post-processing.md) — the final-touch umbrella step
- [Color Grading](terms/color-grading.md) — cinematic look over the whole scene

### Temple in the sky + ocean bear terms (23 new)

Harvested from the two transcripts on 2026-12-25. The other named keywords matched existing terms exactly and were updated in place. All new files are ambiguous/poetic user terms and are flagged in the review files.

- [Silent Distance Fields](terms/silent-distance-fields.md) — smooth lumps → rocky cliffs
- [Instanced Hurry](terms/instanced-hurry.md) — real trees/grass/ivy
- [Ball Dressing](terms/ball-dressing.md) — lips/flags/people
- [Flowmax](terms/flowmax.md) — blue strip → waterfall
- [Global Regulation](terms/global-regulation.md) — subway + truncated "soft..."
- [Godwaves](terms/godwaves.md) — sunlight streaming past (truncated)
- [Volumetric Clouds](terms/volumetric-clouds.md) — cotton balls → real clouds
- [Procedural Noise](terms/procedural-noise.md) — ocean bear step 1
- [The Flat Fear (flat-to-sand)](terms/flat-to-sand.md) — flat base → sand
- [Smooth Breath](terms/smooth-breath.md) — smooth + real cracks
- [Last Shines / Last Stays Dull](terms/shine-vs-dull.md) — glossy vs matte
- [Some Surface Scattered](terms/surface-scattering.md) — partial scattering
- [One Closed for the Jellyfish](terms/jellyfish-closed-surface.md) — unclear
- [Planner of Fractions](terms/planner-of-fractions.md) — unclear
- [The Dark Pool Becomes a Mirror](terms/dark-pool-mirror.md) — mirror water
- [Water Plastics](terms/water-plastics.md) — unclear
- [Sunlight Ripples Across the Seabird](terms/seabird-ripples.md) — ripples on bird
- [For No Wind Light](terms/no-wind-light.md) — windless light
- [Every Edge Pats](terms/every-edge-pats.md) — unclear
- [The Electric Fog](terms/electric-fog.md) — fog + "deep" feel
- [Emissive Blood](terms/emissive-blood.md) — emissive glow
- [This Is Tornado](terms/tornado.md) — unclear
- [Sound Game](terms/sound-game.md) — unclear + planner swap

## Sources

Raw timestamped transcripts (immutable originals):

- [Video 1 — Snow globe, 9 keywords](sources/video1-snow-globe-transcript.txt)
- [Video 2 — Jungle, 16 keywords](sources/video2-jungle-transcript.txt)
- [Prompt-md glossary — Claude/Blender terminology list](sources/prompt-md-17949658284580534897.md)
- [Video 4 — Banaras ghat (Hindi+English transcript)](sources/video4-banaras-transcript.txt)
- [Temple in the sky (transcript)](sources/temple-sky-transcript.txt)
- [Ocean bear (transcript)](sources/ocean-bear-transcript.txt)

New transcripts are added to `sources/`, extracted into `terms/`, and recorded as workflows — see [AGENTS.md](AGENTS.md).

## License

MIT — see [LICENSE](LICENSE). Short quotes from the source transcripts are fair-use attribution for educational indexing.
