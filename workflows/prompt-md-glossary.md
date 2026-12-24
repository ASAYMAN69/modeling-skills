# Workflow — Prompt-md glossary: brief Claude like a technical director

**Source:** `sources/prompt-md-17949658284580534897.md` — a long markdown answer listing the terminology Claude/Blender users give Claude, plus a copy-paste prompt for a shoe.

**Core lesson from the source:** the creators are not using a secret vocabulary. Claude writes Blender Python (or drives Blender, e.g. via MCP) and works in disciplined passes, inspecting renders between passes. Vague prompts produce a generic shoe; a studio-style brief produces detail.

## The prompt formula (as given in the source)

1. Role — "You are a senior hard-surface 3D artist."
2. Task — exactly what to build.
3. Use case — game asset, cinematic render, product visualization, 3D print.
4. Style — realistic, low-poly, toy, clay, stylized, sci-fi industrial.
5. Real-world dimensions — "UK size 9, 30 cm long, 11 cm wide."
6. Construction method — primitives and booleans, subdivision, sculpting, curve-based, etc.
7. Topology rules — quad-dominant, edge flow, no n-gons, manifold.
8. Detail hierarchy — primary forms, secondary forms, tertiary details.
9. Materials — PBR values, not just colors.
10. Lighting and camera — key/fill/rim, focal length, angle.
11. Deliverable — GLB, FBX, USD, blend file, poly budget.
12. Verification — render front, side, and three-quarter views after each pass.

Strongest workflow named in the source: four passes — blockout with primitives, real shapes, bevel every hard edge, then materials and lighting — rendering and inspecting after each pass.

## Terminology harvested

Every bulleted term in the source's master terminology list was extracted into `terms/` (see `terms.json`): 378 brand-new term files, 12 existing terms updated with the new source line instead of duplicated, and 17 items flagged in `reviews/review-2026-12-24-prompt-md.md` as similar-but-not-the-same for the user to clarify. Object-specific shoe parts in the example prompt (toe cap, vamp, eyestay, heel counter, welt, etc.) are recorded here as an example brief only; they are parts of one object, not general modeling terms, so they were not made into term files.

## Relation to the earlier videos

Same pipeline order as Video 1 (form → surfaces → light → atmosphere/camera → post) and same core rule as Video 2 (give each keyword a job, on a specific element). This source adds the production vocabulary around that pipeline: topology, UVs, rigging/animation, FX/simulation, Unreal Engine, 3D printing/CAD, and pipeline/formats.

Raw source: [`../sources/prompt-md-17949658284580534897.md`](../sources/prompt-md-17949658284580534897.md)
