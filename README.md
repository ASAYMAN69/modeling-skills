# Modeling Skills

A growing knowledge base of 3D-modeling / photorealism prompt keywords, harvested from videos one transcript at a time. Each term gets its own file: what it does, where to use it, the exact source line, and a prompt-ready phrasing.

**Maintained by:** the dedicated `modeling` AgentBus sub-agent (see [AGENTS.md](AGENTS.md)). Send new transcripts to the main experiments session and they get delegated here.

## The core rule (Video 2)

> "Give each keyword a job. Tell the AI exactly where to use it."

Generic keywords still look like a game. Keywords paired with a **specific fix on a specific element** are what make a scene look real.

## Workflows

- [Snow globe — 9 keywords](workflows/snow-globe-9-keywords.md) — cumulative layering: form → surfaces → light → atmosphere → camera → post. Ends in "the movie look."
- [Jungle — 16 keywords in two rounds](workflows/jungle-16-keywords.md) — round 1 generic terms, round 2 term+fix, and the rule above.

## Prompting rules

See [PROMPTING.md](PROMPTING.md) for the pipeline order, the job-assignment rule, and a copy-paste prompt template.

## Term index

**24 unique terms** from 26 keyword occurrences across 2 source videos. Terms marked ★ appear in both videos.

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

## Sources

Raw timestamped transcripts (immutable originals):

- [Video 1 — Snow globe, 9 keywords](sources/video1-snow-globe-transcript.txt)
- [Video 2 — Jungle, 16 keywords](sources/video2-jungle-transcript.txt)

New transcripts are added to `sources/`, extracted into `terms/`, and recorded as workflows — see [AGENTS.md](AGENTS.md).

## License

MIT — see [LICENSE](LICENSE). Short quotes from the source transcripts are fair-use attribution for educational indexing.
