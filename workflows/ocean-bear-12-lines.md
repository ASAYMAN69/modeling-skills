# Workflow — Ocean bear, 12 lines (as the user counted them)

**Source:** `sources/ocean-bear-transcript.txt` (saved verbatim; the user's wording is poetic and kept exactly as written)
**User's own claim:** "I stopped typing 'make it beautiful' and used 12 lines instead."

## Count check (explicit, per the task)
The transcript does NOT contain exactly 12 keyword lines. It contains many short lines: procedural noise / flat-to-sand / smooth breath + cracks / roughness maps / shine-vs-dull / ambient inclusion / soft shadows / surface scattered / jellyfish / planner of fractions / dark pool mirror / water plastics / seabird ripples / no wind light / edge pats / electric fog + deep / emissive blood + labs glow / tornado + movie color / sound game / trade your planner / send this for an episode. I kept every line as a separate item rather than forcing a 12-line count. The "12" is the user's framing; the actual list is longer (roughly 20 distinct items). Report: **not 12 distinct lines — ~20 items, all kept.**

## Sequence (user's order, with described effect where given)

| # | Line as written | Term file | Status |
|---|-----------------|-----------|--------|
| 1 | Procedural noise. | [procedural-noise](../terms/procedural-noise.md) | NEW, review |
| 1b | The flat fear turns into sand. | [flat-to-sand](../terms/flat-to-sand.md) | NEW, review |
| 2 | Smooth breath. get real cracks. | [smooth-breath](../terms/smooth-breath.md) | NEW, review |
| 3 | Roughness maps. | [roughness](../terms/roughness.md) | UPDATED (existing) |
| 4 | Last shines. Last stays dull. | [shine-vs-dull](../terms/shine-vs-dull.md) | NEW, review |
| 5 | Ambient inclusion. Every gap gets depth. | [ambient-occlusion](../terms/ambient-occlusion.md) | UPDATED (existing) |
| 6 | Soft shadows. The soap finally sits in the way. | [soft-shadows](../terms/soft-shadows.md) | UPDATED (existing) |
| 7 | Some surface scattered. | [surface-scattering](../terms/surface-scattering.md) | NEW, review |
| 7b | One closed for the jellyfish. | [jellyfish-closed-surface](../terms/jellyfish-closed-surface.md) | NEW, review |
| 8 | Planner of fractions. | [planner-of-fractions](../terms/planner-of-fractions.md) | NEW, review |
| 8b | The dark pool becomes a mirror. | [dark-pool-mirror](../terms/dark-pool-mirror.md) | NEW, review |
| 9 | Water plastics. | [water-plastics](../terms/water-plastics.md) | NEW, review |
| 9b | Sunlight ripples across the seabird. | [seabird-ripples](../terms/seabird-ripples.md) | NEW, review |
| 10 | For no wind light. | [no-wind-light](../terms/no-wind-light.md) | NEW, review |
| 10b | Every edge pats. | [every-edge-pats](../terms/every-edge-pats.md) | NEW, review |
| 11 | The electric fog. Now it feels deep. | [electric-fog](../terms/electric-fog.md) | NEW, review |
| 12 | Emissive blood. The labs actually glow. | [emissive-blood](../terms/emissive-blood.md) | NEW, review |
| 13 | This is tornado. The color looks like a movie. | [tornado](../terms/tornado.md) | NEW, review |
| 14 | Sound game. Trade your planner. Send this for an episode. | [sound-game](../terms/sound-game.md) | NEW, review |

## Order logic
The sequence runs: surface/detail variation (noise → cracks) → material response (roughness, shine/dull, scattering, mirror, water) → lighting (ambient/gaps, soft shadows, emissive glow, electric fog) → atmosphere (fog/deep) → color/look (movie) → and closing notes (sound/trade planner/send). It reads like an escalating pass over the same bear, not a strict pipeline, so it is recorded as a pass sequence rather than forced into the standard form → surface → light → post order.

## Compiled keyword-stacked prompt (same ocean bear scene)

```
An ocean bear on a seabed/beach: flat base turning into sand (the flat fear), smooth surfaces with real cracks.
Roughness maps: one surface glossy (last shines), another matte/dull (last stays dull).
Ambient occlusion/ambient inclusion so every gap gets depth; soft shadows so the bear finally sits properly.
Partial surface scattering on some surface; a closed surface for the jellyfish (confirm meaning).
Planner of fractions (confirm); dark pool becomes a mirror; water plastics (confirm).
Sunlight rippling across the seabird; lighting with no wind (confirm); every edge pats (confirm).
Electric fog with a deep feel (confirm what 'deep' means); emissive surfaces that actually glow ('blood'/'labs').
A tornado-like look (confirm); color grading that looks like a movie.
```
Notes: ambiguous lines are kept as the user's words with a "(confirm)" marker rather than invented. Several phrases were NOT merged into existing terms (see review file). If the user confirms standard meanings, replace the confirm markers with the matching technique (e.g. subsurface scattering, planar reflection, volumetric fog, emissive lighting).

Raw transcript: [`../sources/ocean-bear-transcript.txt`](../sources/ocean-bear-transcript.txt)
