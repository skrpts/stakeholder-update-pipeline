# Release Notes

## v1.1.29
GH#1335 — run Stage 1. `metrics-dashboard-narrator` and `risk-highlight-prompt` were documented as a parallel first stage and invoked by nothing: the user read that metrics are narrated and risks identified, and neither happened. Both now run, as a genuine two-member `parallel:` block with a backing skill each (`metrics-narration`, `risk-identification`, named from the stage's own `1a`/`1b` headings) — a skill resolves to exactly one prompt per workflow, so the three existing skills could not host them.

AND THE STAGE IS NOW CONSUMED, which is the half that is easy to miss. `executive-summary-writer` labelled two holes in its body, "Metrics narrative" and "Risk highlights", and BOTH read `{{steps.previous.output}}` — the same reference twice, for two different artefacts, in a prompt that was the first step and so had no previous. They are now two declared, required `context_params` slots bound to the two new steps. Wiring Stage 1 without this would have produced a stage that runs and is read by nothing.

A LEADING INSERTION IS NEVER LOCAL. The step that was first has properties that only held because it was first, and this wave hit that twice:

  1. Here: `executive-summary-writer` read `{{steps.previous.output}}`, which was harmless with no predecessor and would have silently repointed to an arbitrary parallel sibling once this block went in ahead of it.
  2. In the sibling `research-paper-pipeline`: `literature-map-builder` referenced no upstream output at all, which was correct as step 1 and became a warning as step 2.

Anyone adding a Stage 0 to any pipeline should check what the former first step assumed. This package now carries no positional step reference at all, which is the durable fix rather than the local one.

Stage 1's prose also named the wrong skill — it said `data-summarisation`, which serves Stage 2's executive summary. Corrected to the two skills that now run it.

## v1.1.28
GH#845 — republish with American English (en-US) content, completing the source-only GH#805 flip that never reached the Hub. Copy only — no functional or behaviour change.

## v1.1.27
GH#745 — declare per-step `output: {name, type}` on every execution step (summary/text, board_deck/text, stakeholder_email/text, stakeholder_analysis/text, executive_summary/text, polished_update/text, risk_assessment/text, consistency_verdict/decision). Lights up the #744 rich flow-map. Content-only; no bindings or logic changes.

## v1.1.26
GH#645 Row 3b — migrate to K-037 dep-referenced schema. Strip 13 inline shared-content files and declare 13 hub-shared deps (UUID id + slug name + version + checksum from `gen-dep-checksums.mjs`). Closes pre-Step-3 inline-vendoring for this bundle.

## v1.1.25
Wave 2: re-signed with canonical engine signing pipeline.

## v1.1.24
Tags migrated inline into manifest (GH#586). tags.yaml retired.

## v1.1.23
Bundle re-signed with canonical engine signing pipeline (Wave 2 migration).

## v1.1.22
Signature fix — RELEASE_NOTES.md now included in integrity checksum.

## v1.1.21
Initial catalog release with full structural and content-quality validation. All scanner checks pass.
