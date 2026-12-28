# Prompting Rules — How to Use These Keywords

Distilled from both source videos. This is the operating manual for turning a scene request into a photoreal-looking result.

## Rule 1 — Layer cumulatively, in pipeline order
Don't ask for everything at once. Build in this order, keeping each improvement:

1. **Form:** bevel + subdivision, procedural modeling
2. **Surfaces:** PBR materials, procedural texture, displacement, alpha masks
3. **Light:** emissive, soft shadows, ambient occlusion, volumetrics, GI
4. **Atmosphere:** particle systems, scattering placement
5. **Camera:** depth of field
6. **Post:** bloom + color grading ("the movie look")

## Rule 2 — Give each keyword a job (Video 2's core lesson)
- ❌ Generic: "soft shadows, particles, nice materials"
- ✅ Specific: "soft shadows falling across the planks", "particle system kicking up spray at the waterfall base", "Poisson-disc scattered ferns along the banks"

Every keyword in the prompt must name **the element it acts on** and **the visible effect**.

## Rule 3 — Name material behavior, not just material names
- ❌ "a metal bridge"
- ✅ "PBR materials — metal that shines like metal, wood that looks like wood"

## Rule 4 — Give light a source and a time of day
- "Turn off the sun, and somebody is home" — if you want emissive warmth, say it's dusk/night and where the light comes from.

## Rule 5 — Post is last, never first
Bloom/grading/DOF cannot rescue blocky geometry. They are the final two steps.

## Rule 6 — Brief it like a technical director (prompt-md glossary)

From the Claude/Blender workflow in the 3rd source: don't just name the object and keywords. Give the brief a studio would give: role, task, use case, style, real-world dimensions, construction method, topology rules (quad-dominant, edge flow, no n-gons, manifold), detail hierarchy (primary → secondary → tertiary), materials as PBR values, lighting/camera (key/fill/rim, focal length), deliverable (format + poly budget), and verification (render front/side/three-quarter after each pass and inspect before continuing). Work in passes: blockout → real shapes → bevel → materials/lighting. Full formula: [workflows/prompt-md-glossary.md](workflows/prompt-md-glossary.md).

## Rule 7 — Use the Unreal/technical-art vocabulary layer when the target is real-time production

For Unreal/technical-art briefs, use the production-vocabulary terms (World Partition/HLOD/streaming, Lumen vs baked lighting, VSM/CSM, SSR vs ray-traced reflections, ORM/mask maps, Control Rig vs IK/FK, Nanite/LOD/draw-call budgets, Niagara/Chaos, etc.). The full list is in `terms/` (147 entries tagged `unreal-glossary`) and the six ready-to-use blocks are in [workflows/unreal-tech-art-brief.md](workflows/unreal-tech-art-brief.md). Version-specific behavior (Lumen, Lightmass, Nanite, VSM, DLSS/FSR/TSR) is flagged in term notes rather than assumed.

## Note — poetic/ambiguous transcripts (realism keywords)

When a transcript is poetic or unclear (e.g. the realism transcript), save the user's exact wording and a best-effort gloss, but do **not** invent standard techniques: file ambiguous lines as their own entries with a REVIEW_NEEDED flag. The realism batch added 8 such files (`darkness`, `light`, `heads-falling`, `things-fade`, `shower`, `thinkers`, `your-eye`, `comment-milkshake`); the transcript's line boundaries do not clearly delimit the user's claimed eight.

## Reference data (not prompt keywords)

For later modelling, saved non-keyword reference material lives outside the term index:
`data/repository-shortlist.csv` (ranked repository shortlist) and `sources/reference/`
(physicallybased.info and ambientCG saved content). Use these as research/reference only —
they are not keywords and should not be inserted into keyword-stacked prompts.

## Note — performance/optimization vocabulary (SPK_1)

For performance/optimization briefs, the SPK_1 transcript added terms for culling (frustum/occlusion), draw-call batching, LOD, billboard imposters, light baking, object pooling, mesh quantization, tree shaking, procedural generation, and code audio synthesis. Use them with the existing pipeline/job rules; the transcript is informal, so ambiguous/garbled lines (e.g. 'file S') are kept verbatim and flagged rather than invented.

## Template — keyword-stacked prompt

```
[Subject], [setting]. Procedurally modeled piece by piece ([parts]),
beveled and subdivided smooth forms. PBR materials: [wood/metal/stone behavior].
[Glass/water/leaves treatment: transmission / planar reflection / SSS].
Lighting: [key light + shadows across X], [emissive sources], [volumetric/GI bounce from Y].
Atmosphere: [particle system doing Z at location], [scatter method] along [edges].
Camera: shallow depth of field, background melts away. Bloom and warm color grading — movie look.
```

## Term index
All 429 terms live in [`terms/`](terms/) — one file per term with category, source line, "use it where", and prompt-ready phrasing. Start with the [README index](README.md#term-index). Similar-but-not-the-same entries are flagged for clarification in [reviews/review-2026-12-24-prompt-md.md](reviews/review-2026-12-24-prompt-md.md) (17 items), [reviews/review-2026-12-24-video4.md](reviews/review-2026-12-24-video4.md) (4), [reviews/review-2026-12-25-temple-sky.md](reviews/review-2026-12-25-temple-sky.md) (7), and [reviews/review-2026-12-25-ocean-bear.md](reviews/review-2026-12-25-ocean-bear.md) (16). The temple and ocean bear transcripts add no new general prompting rule — only the existing pipeline order and job-assignment rule; their ambiguous keywords are kept as the user's wording with a "confirm" marker instead of invented techniques.
