# Workflow — SPK_1 performance/optimization (12 named techniques)

**Source:** `sources/spk1-performance-transcript.txt` (SPK_1 timestamped transcript, kept verbatim; SPK_1/timestamp lines as given)

## The 12 named techniques (user's own count)
1. Frustum culling — "Deletes everything behind you." → [frustum-culling](../terms/frustum-culling.md) (updated)
2. Occlusion culling — "everything behind the walls." → [occlusion-culling](../terms/occlusion-culling.md) (updated)
3. Draw call / Batching — "sends the street as one order, but that tiny car has more triangles than pixels." → [draw-call](../terms/draw-call.md) (updated)
4. Level of detail — "strips it." → [lod](../terms/lod.md) (updated)
5. Billboard imposters — "turn the skyline into cardboard, but this tunnel has 40 lamps." → [billboard-imposter](../terms/billboard-imposter.md) (NEW)
6. Light baking — "paints them on, but every spark leaves garbage." → [light-baking](../terms/light-baking.md) (NEW)
7. Object pooling — "reuses them." → [object-pooling](../terms/object-pooling.md) (NEW)
8. Mesh quantization — "shrinks the trash can" (line garbled: 'file S Mesh quantization') → [mesh-quantization](../terms/mesh-quantization.md) (NEW, flagged)
9. Trim sheets — "Cover the street with one picture." → existing [trim-sheet](../terms/trim-sheet.md) (label only; not appended — see review)
10. Tree shaking — "drops dead." → [tree-shaking](../terms/tree-shaking.md) (NEW)
11. Procedural generation — "One thing left the whole city. Now it's one number, same race." → [procedural-generation](../terms/procedural-generation.md) (NEW)
12. Code Audio synthesis — "plays the music from maths." → [audio-synth](../terms/audio-synth.md) (NEW)

**Count flag:** the user says 12; the 12 named techniques match, but the transcript also has a garbled 'file S' fragment inside the mesh-quantization line plus context lines (60 frames/140 MB, 1.4 MB) and a CTA — so there are more lines than 12, though not more named techniques.

## Order logic
Culling/batching (remove/draw less) → LOD/imposters (simplify) → baking (precompute light) → pooling/quantization/shaking (reuse/compress/eliminate) → procedural generation/audio synthesis (generate instead of author). It reads as a performance toolkit from "stop drawing" to "generate/author less".

## Compiled keyword-stacked prompt (same scene: a fast city race, optimized)
```
A fast city race that runs smoothly (fix the lag).
Frustum culling: delete everything behind you.
Occlusion culling: skip everything behind the walls.
Draw-call batching: send the street as one order (watch the tiny car's triangle count vs pixels).
Level of detail: strip geometry as distance grows.
Billboard imposters: skyline as flat cardboard sprites (cheap), but a 40-lamp tunnel needs real lighting.
Light baking: paint the lamps' light on (baked), but keep dynamic sparks on a separate path.
Object pooling: reuse objects instead of recreating them.
Mesh quantization: shrink mesh data (e.g. the trash can); 'file S' unclear in the source.
Trim sheets: cover the street with one picture.
Tree shaking: drop dead/unused code.
Procedural generation: generate the whole city from one number/seed (same race).
Code audio synthesis: play the music from maths (procedural audio).
Target: 60 FPS (the source notes 60 frames but >140 MB; the result is 1.4 MB after these techniques).
```
Note: size/CTA lines and the 'file S' fragment are context/flags, not terms.

Raw transcript: [`../sources/spk1-performance-transcript.txt`](../sources/spk1-performance-transcript.txt)
