# Maintaining this repository

This repo is a growing knowledge base of 3D-modeling prompt keywords, harvested one video at a time. The dedicated **modeling** sub-agent owns all modeling-related work so the main experiments session stays lightweight.

## Ownership
- **Owner agent:** `modeling` (persistent AgentBus sub-agent, created 2026-12-24)
- **Local path:** `/mnt/ee/aprojects/experiments/modeling-skills`
- **GitHub:** https://github.com/ASAYMAN69/modeling-skills
- Delegate here whenever: a new transcript/video arrives, terms need adding/updating, a modeling prompt needs compiling from these terms, or a 3D modeling task should be planned against this vocabulary.

## When a new transcript arrives
1. Save the raw transcript (timestamped + plain) under `sources/` — never edit the original wording.
2. Extract every modeling keyword/term into `terms/<slug>.md` using the established format in existing term files:
   - Title, Category, Source (video + timestamp), Source line (verbatim), Round, What it does, Use it where, Prompt-ready phrasing, Notes.
3. If a term already exists, append the new source usage; do not duplicate the file.
4. Record the full keyword sequence as a workflow in `workflows/<slug>.md`.
5. Update `README.md` counts/index and `PROMPTING.md` if a new rule appears.
6. Commit and push; report: terms added, terms updated, duplicates merged.

## Conventions
- Source lines stay verbatim from transcripts, even when spelling is non-standard (e.g. "Edgeware" → filed as [edgewear](terms/edgewear.md), source line unchanged).
- One term = one file in `terms/`. Workflows and sources are separate.
- Keep the two source videos already in `sources/` immutable.
