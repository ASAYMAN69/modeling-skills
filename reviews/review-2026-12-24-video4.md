# REVIEW_NEEDED — Video 4: Banaras ghat (2026-12-24)

Source file: `sources/video4-banaras-transcript.txt` (saved verbatim under `sources/`; Hindi in Devanagari kept as-is, English terms in Latin as spoken).

## REVIEW_NEEDED items (similar but not the same — user to re-prompt/clarify)

Each item below was saved as its own separate term file and was **not** merged into the closest existing term. Nothing was silently merged.

### 1. Shadow Mapping
- **Closest existing term:** Soft Shadows (existing) · Ambient Occlusion (existing) · Virtual Shadow Maps (prompt-md)
- **Why it did not match:** No saved file has this exact term. The speaker's own definition — it 'देखता है कि sunlight कहां नहीं पहुँच रही' (checks where sunlight is not reaching) — sounds closer to occlusion/contact darkening than to soft shadow edges, and the name is a technique of its own. Unsure which saved concept the speaker means, so it is kept separate.
- **Exact source line (verbatim):** "एक चीज नोटिस की, किसी की shadow ही नहीं है, तो उसके लिए shadow mapping, ये देखता है कि sunlight कहां नहीं पहुँच रही"
- **Where:** Video 4, 20.98–38.02 segment · saved as `terms/shadow-mapping.md`

### 2. Water Shader
- **Closest existing term:** Shader (existing, prompt-md) · Planar Reflection + Flow Map Distortion (existing, Video 2)
- **Why it did not match:** A water-specific shader vs the generic saved 'Shader' (the program defining how a material responds to light). The speaker credits it with both waves and temple reflections, which in the saved vocabulary are handled by separate water terms. Kept separate.
- **Exact source line (verbatim):** "अब जरा गंगा जी को देखो, ब्लू फ्लोर लग रहा है, इसे ठीक करेगा water shader, अब इसमें लहरें भी हैं, और मंदिरों का reflection भी"
- **Where:** Video 4, 38.98–55.34 segment · saved as `terms/water-shader.md`

### 3. Post Processing
- **Closest existing term:** Bloom and Color Grading (existing, Video 1) · Post-process volume (prompt-md, Unreal)
- **Why it did not match:** The speaker uses 'post processing' as the umbrella 'final touch' step that contains bloom and color grading. The existing combined term covers exactly bloom + grading, and the prompt-md term is an Unreal-specific volume — both different scopes from the umbrella step. Kept separate.
- **Exact source line (verbatim):** "बस अब एक final touch बाकी है, post processing, bloom से lights के आसपास हलका सा glow आता है, और color grading से पूरे scene को cinematic look मिल जाता है"
- **Where:** Video 4, 55.34–74.70 segment · saved as `terms/post-processing.md`

### 4. Color Grading
- **Closest existing term:** Bloom and Color Grading (existing, Video 1)
- **Why it did not match:** Color grading standing alone (cinematic look for the whole scene) vs the saved combined bloom + grading term. Separated for the same strict reason Bloom was separated during the prompt-md harvest: a part is not the combined term. Note the speaker's standalone Bloom usage in this same video was merged into the existing `bloom.md` file, which supports keeping the parts separate — but the prompt-md review decision is still the user's to confirm.
- **Exact source line (verbatim):** "color grading से पूरे scene को cinematic look मिल जाता है"
- **Where:** Video 4, 55.34–74.70 segment · saved as `terms/color-grading.md`

## UNCLEAR transcript spots (flagged, not guessed — wording kept verbatim everywhere)

These spots in `transcript.txt` / `transcript.json` are garbled or cut off. No term definition, workflow step, or count relies on them:

- **'cloud code' (opening, 0:00 segment):** ये बनारस का घाट cloud code ने बनाया है — the tool name as transcribed is unclear; kept verbatim, not relied on.
- **Cut-off words after the PBR sentence (end of 0:00–20.98 segment):** 'तो पत्थर पत्थर �' is truncated/garbled at the chunk boundary, followed by 'और लकडी, लकडी' at the start of the next segment. The saved PBR source-line excerpt stops before the garble.
- **Cut-off at end of 20.98–38.02 segment:** 'और �' (replacement character), then a gap before the next segment starts at 38.98. Missing words are unknown.
- **'धेर साली' (instancing line):** इससे कुछ लोगों की धेर साली copies बन जाती है — this word pair is unclear/garbled in the transcript. Kept verbatim in the instancing source line; the meaning of the sentence (many copies fill the ghat) does not depend on it.
- **Split word 'हज' / 'जारों' (particle segment boundary):** The quantity word before 'छोटे-छोटे particles' appears broken across the 38.98–55.34 / 55.34–74.70 segment boundary ('हज' then 'जारों'). Kept verbatim; not relied on.
- **'फूनों की बारिश' (particle line):** चिंगारियां और फूनों की बारिश — the word 'फूनों' is unclear/garbled. Kept verbatim; no definition relies on it.
- **Final tail: 'AI बेकार ह' + 'उन्यादे का ओकी' (74.70–75.94):** The closing sentence is cut off ('और जो 2-4 try में बोल देता हैं कि AI बेकार ह') and the last segment 'उन्यादे का ओकी' is garbled. No terms were extracted from the tail.
- **Minor spelling: 'अरती' vs 'आरती':** The aarti word is spelled 'अरती' in the emissive-lighting line and 'आरती' a few seconds later. Meaning is clear from context; both spellings kept verbatim where quoted.

## NEW terms from this source (brand-new files)

The 4 REVIEW_NEEDED items above are also the only brand-new term files from Video 4: `shadow-mapping`, `water-shader`, `post-processing`, `color-grading`. All other named keywords in the video matched existing terms exactly and were updated in place (see workflow file).
