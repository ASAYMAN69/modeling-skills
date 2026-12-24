# Workflow — Video 4: Banaras ghat, 8 keywords (Hindi + English)

**Source:** `sources/video4-banaras-transcript.txt` (saved verbatim; Hindi kept in Devanagari, English terms in Latin as spoken)
**Core claim in the video:** two Banaras-ghat scenes differ by only 8 keywords ("इन दोनों में बस 8 keywords का फर्क है").

## Extraction note (the 8-count)

The speaker names 8 step-keywords: procedural modeling → PBR materials → instancing → shadow mapping → water shader → emissive lighting → particle systems → post processing. Under the 8th step (post processing) he also names bloom and color grading separately, so 10 distinct term names were extracted in total. Every other modelling word in the speech (detailing, smooth, copies, waves, reflection, glow, smoke, sparks, cinematic look) is a description of an effect, not a named keyword, and was not made into a term.

| Step | Keyword as written | What the speaker says it does (verbatim anchor) | Term file |
|------|--------------------|---------------------------------------------------|-----------|
| 1 | procedural modeling | "इसे इन box जैसी shapes में detailing आती है, अब ये मंदिर जैसे तो दिखने लगे" | [procedural-modeling](../terms/procedural-modeling.md) (updated) |
| 2 | PBR materials | "इसे हर चीज light को अलग तरह reflect करती है" | [pbr-materials](../terms/pbr-materials.md) (updated) |
| 3 | instancing | "इससे कुछ लोगों की धेर साली copies बन जाती है, और पूरा घाट भर जाता है" | [instancing](../terms/instancing.md) (updated) |
| 4 | shadow mapping | "ये देखता है कि sunlight कहां नहीं पहुँच रही" | [shadow-mapping](../terms/shadow-mapping.md) (NEW — review) |
| 5 | water shader | "इसे ठीक करेगा water shader, अब इसमें लहरें भी हैं, और मंदिरों का reflection भी" | [water-shader](../terms/water-shader.md) (NEW — review) |
| 6 | एमिसिव लाइटिंग (emissive lighting) | "एमिसिव लाइटिंग से दिये खुद ग्लो करने लगते हैं" | [emissive-lighting](../terms/emissive-lighting.md) (updated) |
| 7 | particle systems | "इसके लिए हैं particle systems" … "बना देते हैं धुआ, चिंगारियां और फूनों की बारिश" | [particle-system](../terms/particle-system.md) (updated) |
| 8 | post processing | "बस अब एक final touch बाकी है, post processing" | [post-processing](../terms/post-processing.md) (NEW — review) |
| 8a | bloom (under post processing) | "bloom से lights के आसपास हलका सा glow आता है" | [bloom](../terms/bloom.md) (updated) |
| 8b | color grading (under post processing) | "color grading से पूरे scene को cinematic look मिल जाता है" | [color-grading](../terms/color-grading.md) (NEW — review) |

## Order logic

Same pipeline order as Videos 1–2: form/detail → materials → repetition/population → shadows → water surface → light sources → atmosphere particles → post last. No new general rule appears in this video (it reuses the pipeline order and the give-each-keyword-a-job rule), so `PROMPTING.md` rules were left unchanged (count line only).

## Unclear spots

Several transcript spots are garbled/cut off (opening tool name, two chunk-boundary truncations, the crowd-count phrase, the particles line, and the final tail). They are listed in `reviews/review-2026-12-24-video4.md` under UNCLEAR and were not guessed or corrected anywhere.

Raw transcript: [`../sources/video4-banaras-transcript.txt`](../sources/video4-banaras-transcript.txt)
