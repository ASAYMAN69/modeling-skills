# Workflow — Temple in the sky, 9 keywords

**Source:** `sources/temple-sky-transcript.txt` (saved verbatim; truncated lines kept as written)
**User's own claim:** "Same temple, just nine keywords."

## The 9 keyword steps (user's wording)

| # | Keyword as written | What it changed (user's wording) | Term file |
|---|--------------------|-----------------------------------|-----------|
| 1 | silent distance fields | "turned smooth lumps into rocky cliffs" | [silent-distance-fields](../terms/silent-distance-fields.md) — NEW, REVIEW_NEEDED (ambiguous) |
| 2 | Procedural architecture | "added real cards, statues and marble" | [procedural-modeling](../terms/procedural-modeling.md) (updated) |
| 3 | Instanced hurry | "added real trees, grass and hanging ivy" | [instanced-hurry](../terms/instanced-hurry.md) — NEW, REVIEW_NEEDED (ambiguous) |
| 4 | Ball dressing | "added lips, flags and people" | [ball-dressing](../terms/ball-dressing.md) — NEW, REVIEW_NEEDED (ambiguous) |
| 5 | Flowmax | "turned the blue strip into a real waterfall" | [flowmax](../terms/flowmax.md) — NEW, REVIEW_NEEDED (ambiguous) |
| 6 | Global regulation | "added real subway and soft..." (truncated) | [global-regulation](../terms/global-regulation.md) — NEW, REVIEW_NEEDED (ambiguous + truncated) |
| 7 | Volumetric clouds | "turn the cotton balls into real clouds" | [volumetric-clouds](../terms/volumetric-clouds.md) — NEW, REVIEW_NEEDED (similar to Particle System); Particle System also updated with the same line |
| 8 | (second part of step 7) | cloud block-out ("cotton balls") → real clouds | see row 7 |
| 9 | Godwaves | "sense sunlight streaming past the-" (truncated) | [godwaves](../terms/godwaves.md) — NEW, REVIEW_NEEDED (ambiguous + truncated) |

**Count check:** the user says 9 keywords. The transcript names 9 distinct keywords: silent distance fields, procedural architecture, instanced hurry, ball dressing, flowmax, global regulation, volumetric clouds, godwaves, and — step 7 and step 9 as counted by the user — with the structure "step 1..6 then volumetric clouds then godwaves" giving 8 named keyword steps if 'volumetric clouds' is one step. The transcript's own phrasing reads: 1 silent distance fields, 2 procedural architecture, 3 instanced hurry, 4 ball dressing, 5 flowmax, 6 global regulation, 7 volumetric clouds, 9 godwaves (the user's numbering is not explicit). Either way: 8 clearly distinct keyword names are visible (silent distance fields, procedural architecture, instanced hurry, ball dressing, flowmax, global regulation, volumetric clouds, godwaves) — one fewer than the user's stated 9, most likely because 'volumetric clouds' was intended as two steps (cloud material + cloud lighting/movement) or the 'soft...' truncation hides a keyword. I did not invent a 9th keyword to match the count; this is reported as a gap.

## Compiled keyword-stacked prompt (same temple-in-the-sky scene)

Uses the user's 9 keyword names exactly as given, each with a specific job (repo Rule 2). Ambiguous keywords are kept as the user's words with their described effect rather than renamed; the REVIEW_NEEDED file asks the user to confirm what they mean.

```
A temple floating in the sky, built like a stone structure with marble and carved cards, statues, and real architectural detail — not a smooth placeholder.
1) Silent distance fields: replace the smooth blockout lumps with rocky cliff geometry (keep the temple's silhouette readable).
2) Procedural architecture: rebuild the form from real parts — panel/card surfaces, statues, and marble — instead of one primitive.
3) Instanced hurry: populate the surroundings with real trees, grass, and hanging ivy via instancing, filling the sky-garden quickly.
4) Ball dressing: add small scene detail — lips (character mouths/faces), flags, and people — as tiny elements.
5) Flowmax: turn the flat blue strip into a real waterfall with motion.
6) Global regulation: add a real subway (large-scale element) and the unspecified "soft..." detail the source cuts off (confirm before using).
7) Volumetric clouds: replace the cotton-ball cloud block-out with real volumetric clouds; keep them in the sky backdrop.
9) Godwaves: make sunlight visibly stream past the scene (the source cuts off at "the-"; confirm the full phrase).
```

Notes:
- Keep each keyword's job on its specific element (Rule 2). If any ambiguous term is confirmed to merge into a standard technique (e.g. Silent distance fields → Displacement mapping, Instanced hurry → Instancing, Godwaves → Volumetric lighting), swap the name and keep the described effect.
- The 8th keyword is unaccounted: the user said 9, the transcript shows 8 distinct names. Either 'volumetric clouds' was meant as two steps or the truncated 'soft...' hides a keyword — do not invent one until the user clarifies.
- Render/inspect after each step (repo verification habit).
