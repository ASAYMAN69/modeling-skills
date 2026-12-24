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
All 23 terms live in [`terms/`](terms/) — one file per term with category, source line, "use it where", and prompt-ready phrasing. Start with the [README index](README.md#term-index).
