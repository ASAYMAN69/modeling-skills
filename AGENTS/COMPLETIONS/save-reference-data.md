# Completion report — Save reference data (2026-12-27)

## What was copied/added (reference data only — no keyword terms)
1. **CSV shortlist** → `data/repository-shortlist.csv`
   - Copied verbatim from the uploaded file `b1e3388ffd354f7294c92b35503d55b1.csv` (201 lines: header + 200 rows; columns: `rank, repository, github_url, ecosystem, likely_program_route, verification_note`).
   - Added `data/README.md` noting it is a **ranked repository shortlist for later reference**, not a keyword/skill, and that the `verification_note` column is a standing reminder to re-verify before applying.
2. **physicallybased.info** → `sources/reference/physicallybased-info/`
   - `index.html`, `index.md`, `summary.txt` copied verbatim (the summary confirms it is the "Physically Based — The PBR values database", an open-source PBR values reference, not a material library).
3. **ambientCG** → `sources/reference/ambientcg/`
   - `index.html`, `index.md`, `summary.txt` copied verbatim (free PBR materials/HDRIs/models, CC0).
4. `sources/reference/README.md` — note that both folders are PBR reference/asset-library resources for later modelling, **not keywords**.
5. `README.md` — new "Reference data (not keywords)" section with links.
6. `PROMPTING.md` — new "Reference data (not prompt keywords)" note explaining these are research/reference only and must not be inserted into keyword-stacked prompts.
7. `AGENTS/COMPLETIONS/save-reference-data.md` — this report.

## Not done (by design)
- **No terms added**: nothing was added to `terms.json`, `terms/`, or the term index.
- **No asset downloads**: only the saved text/HTML content was copied; no large asset archives were fetched.
- App code untouched; all changes stay inside `modeling-skills/`.

## Commit / push
- Branch: `feat/temple-ocean-batch` (the branch carrying prior batches).
- Commit: `Add reference data: repository shortlist CSV + physicallybased-info/ambientCG saved content` (see `git log`).
- **Push:** attempted on the branch; the environment's GitHub token is invalid, so the push may fail with a credential prompt. If so, the commit is safe locally — re-auth (`gh auth login`) or push manually. (Report the actual result here after the push attempt.)

## Ambiguity / notes
- The CSV is a generic repository shortlist (not 3D-specific); it was saved as-is per the task and labelled as reference-only.
- The saved HTML is large (physicallybased.info ~615 KB); it was copied as-is, not minified or modified.
