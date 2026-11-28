---
title: Lessons Learned Documentation
owner: project-manager
---

## Lessons

<!--
One short entry per lesson, newest first. Record only insights that
generalize beyond a single task: mistake patterns, convention gaps,
validator blind spots. Format: date, one-line lesson, one-line
consequence ("therefore, from now on ...").
-->

- 2026-11-28 · review-lead · validator blind spot · No check flags annotated-but-unmapped spans: a labelled span with no map node passes all validators silently (found: C-opening-resentment).
  - Therefore: when annotating spans outside a mapping pass, add a plan task to map or explicitly document them; don't rely on alignment-validate to catch orphans.
- 2026-11-28 · project · survey/inventory omissions slip through prose lists: a 39-item partition proposed from memory summed to 38 (one argument in neither list) and only arithmetic checking surfaced it.
  - Therefore: inventories must be built by enumerating all node titles (file-grep `\x3C...\x3E:` on the map), not recalled; PM cross-checks counts against map-stats before recording a decision.
- 2026-11-28 · mapper · Argdown node metadata blocks are fragile: a relation or comment line placed between a statement and its `{...}` metadata block silently disassociates the block (map-lint passes; alignment-validate then reports cross-refs on wrong nodes).
  - Therefore: from now on, place edges/comments only after the full metadata block; keep the file's pattern (definitions+metadata in definition sections, edges on bare re-references in the map section).
- 2026-11-28 · project · Grounding mechanics constrain map sketching: a claim supports an argument only via same-statement grounding (premise carries the claim's title) or a declared relation; argument-to-argument attacks must target a *premise*, and the relation set has no weak-support/doubt/concession type — such moves must be dropped or routed through bridge claims.
  - Therefore: before sketching claim chains ahead of reconstructions, check which premises the target argument can title, and prefer bridge claims/arguments over direct relations that no reconstruction will declare.
- 2026-11-28 · project · Shared synopsis labels across multiple annotated items cause alignment.asymmetric/kind-mismatch errors (labels must be unique and kind-consistent).
  - Therefore: coin one label per map node at synopsis time; when several annotation items express one node, split labels early and record the mapping in the plan.
- 2026-11-28 · project · Nested Argdown edges read child→head; flat top-level claim→claim edges fail parsing with an unhelpful error.
  - Therefore: always write relation edges as node-led blocks (target first, `<-`/`+>` children below); don't nest under the wrong head.

## Tooling and method feedback

<!--
Feature requests for the boilerplate (toolkit, recipes, skills, guidelines,
agent permissions), collected from the agents' "Tooling feedback" reports
(invariants §3) and harvested by the boilerplate maintainer after a run.
Not for this project's spec or constraints (those go to the
governance-steward). One entry per issue, newest first; merge duplicates.
Format:
- date · reporting role · impact (blocking | costly | nice-to-have)
  - situation: what blocked or was cumbersome (recipe/skill, case, error id)
  - workaround: what was done instead, or "none"
  - suggestion: the improvement that would have helped
-->

- 2026-11-28 · review-lead · nice-to-have
  - situation: `just map-export SECTION` produced blank/white PNGs for every subdebate (full-map export rendered fine).
  - workaround: fell back to `map-inspect` outline per the procedure's alternative.
  - suggestion: fix per-section export rendering.
- 2026-11-28 · review-lead · nice-to-have
  - situation: cross-artifact line-number citations inside comments (e.g. "map.argdown L513" in a reconstruction header) go stale on every map edit, producing stale-comment findings each review.
  - workaround: manual stale-comment sweeps each consolidation pass (F6-type minors).
  - suggestion: prefer node-label references over line numbers in cross-artifact comments; document in argdown-core.md.
- 2026-11-28 · review-lead · nice-to-have
  - situation: `just map-stats` gives only a global commentLines count; the M5→M6 growth of map comment bulk was invisible until grep (251/1210 lines).
  - workaround: manual grep counting.
  - suggestion: per-file comment count/ratio in map-stats (and annotation-stats).
- 2026-11-28 · mapper/reconstructor · nice-to-have
  - situation: the `read` tool intermittently ignored the `offset` parameter on repeated calls (two sessions).
  - workaround: targeted `file-grep` patterns, retries.
  - suggestion: investigate offset handling in the read adapter.
- 2026-11-28 · reconstructor · costly
  - situation: writes to `work/tmp/` are refused for the reconstructor role ("Permission denied: edit"), though AGENTS.md names it as the scratch location.
  - workaround: shared vocabulary went inline in delegation prompts.
  - suggestion: grant `work/tmp/` writes to reconstructor (and other content roles) or restrict the AGENTS.md claim to roles that may write there.
- 2026-11-28 · mapper · nice-to-have
  - situation: `read-annotation` named in assignments is not granted to mapper; `just map-inspect` handles one node per call (multi-node wish from review-lead too).
  - workaround: raw YAML reads via file-grep; per-node inspect calls.
  - suggestion: either grant read-annotation to mapper or drop it from mapper assignments; add multi-node map-inspect and a component-listing variant.
- 2026-11-28 · reconstructor · nice-to-have
  - situation: `reconcile-relations` named in assignments is mapper-side; the reconstructor counterpart (check-dialectical-function) covers the grounding table.
  - workaround: used check-dialectical-function.
  - suggestion: align assignment vocabulary with per-role skill lists.
- 2026-11-28 · mapper/reconstructor · nice-to-have
  - situation: adjacent inline declaration blocks without a blank line fail Argdown parsing silently/unhelpfully; map-lint once reported a wrong line number for a paragraph break.
  - workaround: blank lines between blocks; re-read files after suspicious edits.
  - suggestion: document both in argdown-core.md / validate-argdown; consider a lint rule and line-number check in map-lint.
- 2026-11-28 · mapper · nice-to-have
  - situation: the edit tool once matched despite a mismatched anchor, producing `#longley{` (metadata-mixed hazard); caught on read-back.
  - workaround: read-back after edits.
  - suggestion: strict-match-only edits when oldString includes line endings.
- 2026-11-28 · mapper · nice-to-have
  - situation: the model's relation set (support/attack/entails/contrary/contradictory/undercut) lacks doubt/concession/weak-support, so agnostic and defeasible moves can only be dropped.
  - workaround: documented-in-comment drops.
  - suggestion: consider whether the grounding model should admit a defeasible-support relation (method-level change; for the boilerplate maintainer).
