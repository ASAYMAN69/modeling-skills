# Completion report — Realism keywords (2026-12-25)

## The eight keywords (most plausible identification)
The user claims "these eight ones do the work." The most plausible eight, in order:
1. **Darkness** — "Darkness gives the light a joy." (dark areas giving the light contrast/mood)
2. **Light** — same line (the light that darkness gives "a joy" to)
3. **Heads Falling** — "Now everything is Heads Falling away..."
4. **Things Fade** — "...things fade"
5. **Shower** — "...Shower thinkers..."
6. **Thinkers** — "...Shower thinkers..." (unclear; possibly a fragment)
7. **Your Eye Knows What I Am** — "Your eye knows what I am"
8. **Comment Milkshake / free quad screen** — closing line (a CTA/deliverable offer, not a technique)

**Count caveat:** the transcript does not clearly delimit the phrases, so this eight is an interpretation. "Realistic" is context (the user says it does almost nothing), not a keyword. Every ambiguous line is listed in the review file for the user to clarify.

## Files added
- `sources/realism-keywords-transcript.txt` — raw transcript, verbatim.
- `terms/darkness.md`, `terms/light.md`, `terms/heads-falling.md`, `terms/things-fade.md`, `terms/shower.md`, `terms/thinkers.md`, `terms/your-eye.md`, `terms/comment-milkshake.md` — 8 new term files, each with the user's exact source line and a best-effort gloss.
- `workflows/realism-eight-keywords.md` — the sequence, the idea, a count caveat, and a compiled keyword-stacked prompt using the user's words with "(confirm)" markers.
- `reviews/review-2026-12-25-realism.md` — 8 REVIEW_NEEDED items (one per file) plus the eight-keyword identification and the "realistic = context" note.
- `AGENTS/COMPLETIONS/realism-keywords.md` — this report.
- `README.md` / `PROMPTING.md` — counts updated (517 terms) and a note on poetic/ambiguous transcripts.

## Updates / merges
- **Existing terms updated: 0** — none of the transcript's lines matched a saved term with the same meaning exactly (closest: darkness/shadows, fade/opacity, shower/particles, eye/camera — all different scope or wording).
- **Duplicates merged: 0.**

## Ambiguities / unclear lines (flagged, not invented)
- "Heads Falling away things fade" — the grouping of these two phrases is unclear (where one ends and the next begins).
- "Shower thinkers" — "thinkers" is not a modeling/rendering term; possibly a fragment/typo.
- "Your eye knows what I am" — not a standard term; possibly a stylistic line.
- "Comment milkshake and I'll send you a free quad screen" — a CTA/deliverable line; "quad screen" meaning unconfirmed.
- "Darkness gives the light a joy" — poetic; "joy" meaning unconfirmed.

## Commit / push
- Branch: `feat/temple-ocean-batch`; commits: `cb469fc` (ingest: 8 terms, workflow, review) and `1438d15` (docs).
- **Push blocked:** GitHub credentials are invalid in this environment (`git push` → "could not read Username"; `gh auth token` → no oauth token). All work is committed locally; re-auth (`gh auth login`) or a valid token is needed to push/open the PR.

## Repo totals after this batch
- Terms: 517 unique (429 before temple/ocean; 509 after Unreal; +8 realism).
- Sources: 8 (adds realism-keywords).
- Workflows: 8 (adds realism-eight-keywords).
