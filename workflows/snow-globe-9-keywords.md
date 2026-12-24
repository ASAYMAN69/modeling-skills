# Workflow — Snow Globe: 9 Keywords (Video 1)

**Source:** "Same snow globe. 9 keywords later, it looks like a movie." (48s)
**Core lesson:** Start from the ugly blocky AI default, then apply keywords **one at a time, cumulatively** — each layer keeps all previous improvements.

| Step | Keyword | Transformation (from transcript) | Term file |
|------|---------|----------------------------------|-----------|
| v0 | — (baseline) | Blocky snow globe: box cabin, cone tree, opaque ball | — |
| v1 | Bevel + subdivision | "Sharp blocks turn smooth and round" | [bevel](../terms/bevel.md) · [subdivision](../terms/subdivision.md) |
| v2 | Procedural modeling | "The box becomes a log cabin built piece by piece" | [procedural modeling](../terms/procedural-modeling.md) |
| v3 | PBR materials | "Now wood looks like wood, and metal shines like metal" | [pbr materials](../terms/pbr-materials.md) |
| v4 | Glass transmission | "The plastic ball becomes real glass that bends the light" | [glass transmission](../terms/glass-transmission.md) |
| v5 | Emissive lighting | "Turn off the sun, and somebody is home" | [emissive lighting](../terms/emissive-lighting.md) |
| v6 | Soft shadows | "Now it really sits on the table" | [soft shadows](../terms/soft-shadows.md) |
| v7 | Particle system | "Give it a shake, and it snows" | [particle system](../terms/particle-system.md) |
| v8 | Depth of field | "The background melts away, and your eye goes to the globe" | [depth of field](../terms/depth-of-field.md) |
| v9 | Bloom + color grading | "And that is the movie look. From this to this." | [bloom + grading](../terms/bloom-color-grading.md) |

## Order logic
Geometry first (bevel/subdivision → procedural build), then surfaces (PBR → glass), then light (emissive → shadows), then atmosphere/camera (particles → DOF), then post (bloom/grade). Never start with post.

## Full transcript
> Ask AI for a snow globe, and you get this. Pretty ugly, right? Now watch what nine keywords can do. Bevel and subdivision. Sharp blocks turn smooth and round. Procedural modeling. The box becomes a log cabin built piece by piece. PBR materials. Now wood looks like wood, and metal shines like metal. Glass transmission. The plastic ball becomes real glass that bends the light. Emissive lighting. Turn off the sun, and somebody is home. Soft shadows. Now it really sits on the table. Particle system. Give it a shake, and it snows. Depth of field. The background melts away, and your eye goes to the globe. Bloom and color grading. And that is the movie look. From this to this. What should we build next?

Raw transcript: [`../sources/video1-snow-globe-transcript.txt`](../sources/video1-snow-globe-transcript.txt)
