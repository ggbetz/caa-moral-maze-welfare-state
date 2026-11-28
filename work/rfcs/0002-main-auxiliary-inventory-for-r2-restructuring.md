---
title: "RFC 0002: Main/Auxiliary Inventory for R2 Restructuring"
status: accepted
owner: governance-steward
---

# Context

Review finding **Major M1**: the RRS scope "Main arguments are logically reconstructed" was under-documented — the map contains 39 arguments, but which of them count as *main* (hence requiring logical reconstruction under the spec's Scope of Logical Reconstructions) and which are *auxiliary* (permitted to remain unreconstructed) was never recorded. Restructuring milestone R2 (work/plan.md) needs an explicit inventory so the 11 existing reconstructions can be checked for coverage.

# Proposal

Record the following main/auxiliary inventory, decided 2026-11-28 by the project-manager on the reconstructor's corpus-justified proposal. Classification is **clarifying** (invariants §4): it makes the already-declared "main arguments are logically reconstructed" scope determinate; it does not change goals, targets, or the rationality standard.

**MAIN tier 1** (M6-flagged + round anchors) — arguments kept as main, requiring reconstruction:

- `<Compulsion Presumes Unwillingness>` (L321)
- `<Fairness of Any Job>` (L241)
- `<Entrenchment Question>` (L159)
- `<Social Goods Argument>` (L155)
- `<Contributory Principle Proposal>` (L151)
- `<Beveridge Two-Tier Design>` (L209)
- `<Build Housing Instead>` (L299)

**MAIN tier 2** — arguments kept as main, requiring reconstruction:

- `<One Pound More>` (L123)
- `<Board and Lodgings Precedent>` (L145)
- `<Passive Recipients Objection>` (L181)
- `<Incentives Over Labels>` (L215)
- `<Five Million Workless>` (L231)
- `<Proper Jobs Presupposition>` (L235)
- `<Working Tax Credit Counterexample>` (L243)
- `<No Jobs To Take Objection>` (L265)
- `<Utopian Illusion Argument>` (L53) — added 2026-11-28 per PM decision: Bartholomew's flagship "illusion…perverse results" argument; omitted in the original inventory proposal (unreconstructed, in neither list).

**AUXILIARY** — remain unreconstructed, with one-line corpus reasons:

- `<Government Should Provide Jobs>` (L99)
- `<Safety Net Persistence Argument>` (L103) — content already carried by reconstructed `<Compulsion to Work>` / `<Realist Reframe Argument>`
- `<Wisconsin Evidence>` (L107)
- `<Structural Barriers to Work>` (L183)
- `<Entitlement Critique>` (L185)
- `<Troubled Families Argument>` (L199)
- `<DWP Survey 30 Percent>` (L219)
- `<Paternalism Argument>` (L223)
- `<Tax Credit Restructure>` (L245)
- `<Royal Mail Evidence>` (L269)
- `<Passive Dependence Evidence>` (L327)
- `<Low-Pay Subsidy Objection>` (L335–339)

**No demotions** among the 11 existing reconstructions; `<Realist Reframe Argument>`, `<Conditionality Argument>`, and `<Abolition Feasibility Objection>` were explicitly considered and kept main.

# Method basis

- **Follows** `method/profiles/systematic.md:50-52`: "Main arguments in argument map are logically reconstructed. Auxiliary arguments in map that are judged to be of minor relevance do not have to be reconstructed in standard form." Consistent with the Framework of Reference's Scope attribute (`method/guidelines/framework_of_reference/Section-IV_A_SCOPE.md:58-69, 77`), which ties reconstruction requirements to major/mapped arguments, not to all map nodes, and treats scope as a project-declared level.

# Implications

- `work/spec.md`: no change needed — this RFC only makes the existing Scope of Logical Reconstructions determinate for this corpus. Coverage check (corrected 2026-11-28): 16 main arguments (7 tier 1 + 9 tier 2), 12 auxiliary, none overlapping the 11 existing reconstructions → 16 new reconstruction files owed in R2 (39 map arguments = 11 + 16 + 12) (plan-level task, not a spec change).
- `work/plan.md`: project-manager should carry R2 tasks "reconstruct remaining main tier 1/2 arguments" per this inventory.
- CUE constraints: no immediate constraint; if stable, a machine-checkable rule ("every main argument has a reconstruction") could be encoded later in `work/constraints/`.
- Artifacts: reconstruction files and map remain owned by content agents; this RFC only fixes the inventory they work against.

# Decision

**Accepted** — 2026-11-28, by the project-manager on the reconstructor's corpus-justified proposal (opened 2026-11-28; restructuring milestone R2 in work/plan.md). The inventory above is the project's authoritative main/auxiliary classification.
