---
title: "RFC 0000: Project Charter"
status: living
owner: governance-steward
---

# RFC 0000: Project Charter

This charter records the onboarding decisions behind `work/spec.md`. The
spec itself is authoritative for what the rules *are*; this charter records
*where they came from* and *what was considered*.

The principal's interview answers are recorded here **verbatim** — the
charter is the audit trail of onboarding; there is no other record of the
interview. The onboarding agent's close-out check requires a Section
Decision row per parameter section and a Compiled Sources entry per
source; a decision without a recorded answer fails it.

## Profile

- Chosen profile: systematic (2026-11-28)
- Corpus at onboarding time: one file, `corpus/moral-maze-welfare-state-2012.md` (~8,900 words) — verbatim BBC Radio 4 *Moral Maze* transcript, 27 June 2012, "Rethinking the welfare state" (chair Michael Buerk; panel Fox, McElvoy, Longley, Malik; witnesses Bartholomew, Sutherland, O'Brien, Jones). Spoken-dialogue format with bold speaker labels, four witness cross-examinations and a panel discussion.
- Approval setting: `approve_breaking_changes: false` (principal chose the default; breaking spec changes do not wait for approval).
- Screens: `screening.enabled: true` (principal chose the default).
- Principal requirement compiled into the spec (not from a method source): **speaker tags** — every claim and argument in the map carries a `#speakername` tag (e.g. `#buerk`, `#fox`, `#mcelvoy`, `#longley`, `#malik`, `#bartholomew`, `#sutherland`, `#obrien`, `#jones`) marking who put it forward; tags translate to node colors in the map and must be prominently stated. Principal confirmed placement: Goals (prominent statement) + Scope + Exactness (operationalization). Tag syntax validated by `just reconstruction-lint work/tmp/snippet.argdown` (passed).

## Section Decisions

One row per parameter section of the spec.

| Section | Decision | Principal's answer (verbatim) | Rationale |
|---|---|---|---|
| goals | deviation (baseline + principal requirement) | "keep" (with the recommendation: add the speaker-tag requirement to the goal that the map visualize who said what) | Systematic baseline stands; prominent speaker-attribution requirement added. |
| rationality-standard | profile default | "keep" | Deductive validity in classical logic; no dialogue-specific concerns. |
| documentation | deviation (baseline + principal requirement) | "keep" (with the recommendation: document the speaker-tag scheme itself as an early major decision in an RFC) | Baseline stands; speaker-tag scheme to be RFC-documented. |
| scope | deviation (baseline + principal requirement) | "keep" (with the recommendation: chair moderation, interruptions and non-argumentative remarks covered by spans/sections) | Baseline stands; speaker tags operationalized in map scope; moderation remarks need no nodes. |
| scale | profile default | "keep" | Fine/coarse split suits the rapid short exchanges of the cross-examinations. |
| exactness | deviation (baseline + principal requirement) | "keep" (with the recommendation: speaker tags precise and consistent — one tag per speaker, used wherever attribution holds) | Baseline stands; tag consistency requirement added. |
| accuracy | profile default | "keep" | Attribution stays faithful to the transcript, which the speaker-tag requirement ensures. |

## Compiled Sources

None. The principal named no sources to compile.

## Follow-ups for the Plan

Tasks the project-manager shall mirror into `work/plan.md` (checked off
there, not here):

- [ ] After M1 (coarse synopsis exists): stage-two spec checkpoint —
      revisit `scope` and `scale` against the synopsis with the principal
      (governance-steward, RFC route); record changes here and in the spec.
- [ ] Early major decision: document the speaker-tag scheme (canonical
      speaker list and tag spellings) in an RFC, per the Documentation
      section.
