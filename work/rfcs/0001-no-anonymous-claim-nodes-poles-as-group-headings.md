---
title: "RFC 0001: No Anonymous Claim Nodes: Poles as Group Headings"
status: accepted
owner: governance-steward
---

# Context

The R1 coarse synopsis originally recast its three framing claims —
`[Dependency Pole]`, `[Structural Pole]`, `[Desert-and-Children Mediator]` —
as claim nodes in `work/reconstructions/map.argdown`, acting as connectivity
hubs for the witness positions gathered under them.

This collides with the spec's speaker-attribution requirement (Goals and
Rationale; operationalized in Scope and Exactness, see charter RFC 0000,
"Profile"): every claim and argument node in the map must carry exactly one
`#speakername` tag marking who put it forward. The poles are synopsis
coinages — no single corpus speaker puts forward "Dependency Pole" as a
claim — so they cannot carry a faithful tag. Tagging them anyway would
fabricate attribution; leaving them untagged would violate the requirement.
Their in/out edges were likewise declared by fiat rather than grounded in
the transcript.

Affected: spec Documentation section (major design decision → RFC route),
map scope and exactness (speaker-tag operationalization), and
`work/reconstructions/map.argdown`.

# Proposal

Recast the three pole nodes as Argdown `#` group headings in
`work/reconstructions/map.argdown`, not claim nodes; express cross-witness
connectivity through direct, speaker-attributed support/attack edges with
corpus-line grounding.

**Interpretive rule confirmed:** no anonymous claim nodes — thematic or
framing structure is represented by group headings, which carry no
attribution obligation, never by unattributable claim nodes. If a framing
thought is actually asserted by a corpus speaker, it may additionally
appear as an attributed claim node inside the group.

**Classification (invariants §4):** breaking — it alters the map's node
structure (3 claim nodes and 15 hub edges removed) and fixes an
interpretive rule with path dependency for all future map work. Accepted
under `approve_breaking_changes: false` (charter RFC 0000, "Profile"): the
RFC is recorded as accepted without principal approval, per spec.

# Method basis

- **Follows** `method/guidelines/argdown-mapping.md:40-65` (esp. :43, :50):
  headings (`#`, `##`, …) are the sanctioned device for grouping a map into
  subdebates; the Good/Bad examples use thematic headings like
  `# Harm principle` — no claim node, no attribution.
- **Follows** `method/guidelines/argdown-core.md:113-116`
  ([CLAIM-SINGLE-SENTENCE]): claim labels are single, truth-apt sentences;
  a pole label like "Welfare-state scepticism" is not one put forward by
  anyone.
- **Follows** `work/spec.md:116-125` (speaker-tag requirement): tags apply
  to claims and arguments; headings are outside its scope, so a group
  heading needs no tag.
- **Follows** `method/guidelines/framework_of_reference/Section-IV_D_ACCURACY.md:15`:
  analysis units must correspond to what can reasonably be attributed to
  corpus texts and authors — a synthetic framing claim fails this.
- Research-assistant found no guidance in `method/background/` (Bowell &
  Kemp) on thematic framing of maps; background is silent.

# Implications

- `work/reconstructions/map.argdown`: 3 claim nodes and 15 hub edges
  removed; cross-witness connectivity restored via 13 new direct,
  speaker-attributed edges, each grounded in corpus lines. All
  `just all-validate` checks green at time of writing.
- `work/spec.md`: no change needed — the decision applies the existing
  speaker-attribution requirement; the "no anonymous claim nodes" rule is
  recorded here rather than added to the spec (it follows from
  [CLAIM-SINGLE-SENTENCE] + the tag requirement).
- CUE constraints: none touched; `just spec-lint` not applicable.
- `work/plan.md`: project-manager may note the rule as settled for future
  map and reconstruction work (no new task required).
- Precedent: later syntheses (stage-two checkpoint, charter follow-up) must
  use group headings, not unattributable claim nodes, for thematic framing.

# Decision

**Accepted** (2026-11-28, governance-steward, R1). The poles
`[Dependency Pole]`, `[Structural Pole]`, `[Desert-and-Children Mediator]`
are group headings, not claim nodes; no anonymous claim nodes in the map.
Accepted without principal approval per `approve_breaking_changes: false`.
Change applied and validated by the mapper (all `just all-validate` green).
