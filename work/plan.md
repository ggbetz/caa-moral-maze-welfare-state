---
title: Dynamic Project Plan
owner: project-manager
---

# How To Use This Plan

This plan defines current and near-term work. It grows iteratively — start with a few tasks, add more as work unfolds.

**Status markers**: `[ ]` planned, `[~]` delegated / in progress, `[x]` completed

**Task format**: One task per line, short verb phrase. Optional tags in parentheses:
- `agent:` project-manager | research-assistant | annotator | mapper | reconstructor | governance-steward | review-lead
- `milestone:` M0–M7, R<n>

**As you work**: Mark progress, adapt dynamically, delete obsolete tasks (keep `[x]` tasks in place until their milestone is reached), reopen completed ones when later work warrants it, add new tasks or milestones, make generic tasks concrete with specific targets (file names, section IDs, page ranges).

# Current Project Phase

*Label:* complete

*Legend:* nascent (initialization) → growing (building toward first viable prototype) → mature (iterating with fallback) → complete (stable)

# Project Milestones

Milestones count as reached only when the named validators are green (definition of done — attach validator output when marking complete).

**Adapting milestones.** Revise milestones freely — reword, split, merge, add, re-sequence, redefine what counts as reaching one. They're your tool for tracking progress toward the spec. Just two limits: never edit `work/spec.md` (if it needs to change, propose an RFC via the governance-steward — `invariants.md §4`); and keep milestones honest — reaching one must mean real progress on actual spec requirements, so that finishing them all means the spec is met. Milestones measure coverage, not freeze points: reaching M3 or M4 may reopen the synopsis, annotations or map, and such revision tasks belong in the plan like any other.

**Restructuring milestones.** An accepted major revision opens one: `R<n> <what changes>`, with the current `just all-stats` and the numbers you expect to drop. While it is open, validate checks may be red; lint stays green. It closes when `just all-validate` is green again and the review-lead confirms the finding is resolved; a consolidation pass follows.

- [x] **M0** Project initialized (corpus normalization checked, working files in place) — `just corpus-lint` green; project charter `work/rfcs/0000-project-charter.md` consulted if present (its absence means the shipped spec defaults are in effect)
- [x] **M1** Corpus surveyed, key issues identified (coarse synopsis) — survey (work/tmp/survey-m1.md) + coarse synopsis green; *reached 2026-11-28*
- Decision: first target slice = Bartholomew round, corpus L23–140 (densest cross-exchange; flagship candidates: Innate Industry, Compulsion to Work, Malik's moralising/any-job objection); F panel review L301–355 second.
- [x] **M2** First aligned slice (annotations + argument map) — all five validators green (annotation-lint, annotation-validate, map-lint, map-validate, alignment-validate); *reached 2026-11-28*
- [x] **M3** First end-to-end slice (1–3 reconstructions, grounded, no formalization) — M2 validators plus reconstruction-lint, reconstruction-validate green; all checks 0 errors/0 warnings; *reached 2026-11-28*
- [x] **M4** Formalization of key arguments — formalization-lint/formalization-validate green; AFO + Innate Industry formalized, Compulsion justified informal (deontic contrast, no route-exhaustiveness premise); *reached 2026-11-28*
- [x] **R1** Recast pole hubs as group headings — Major A confirmed RESOLVED by review-lead; RFC 0001 accepted; all checks 0/0; minor #6 upheld (concession-as-explanandum edge kept); *R1 closed 2026-11-28*
- [x] **M5** Baseline CAA coverage — all-validate green; consolidation pass done at baseline; *closed 2026-11-28*
- [x] Extend argument map to whole corpus — 61 new nodes + pole hubs, one connected component; all relabel decisions decided (agent: mapper; milestone: M5)
- [x] Apply mapper's 8 relabels — alignment-validate 0 errors; final tax-credit edge added, all three checks 0/0 (agent: annotator, mapper; milestone: M5)
- [x] Consolidation pass before closing M5: review-lead critic assessment — all checks green; 12 minor revisions, 2 major findings, no rejected findings (agent: review-lead; milestone: M5)
- Decision (Major A, accepted): pole-hub claims ([Dependency Pole], [Structural Pole], [Desert-and-Children Mediator]) violate spec speaker-tag requirement → recast as group headings, not claim nodes; cross-witness connectivity via speaker-attributed claim edges. Opens R1.
- Decision (Major B, accepted): reconstruction scope not met (3/37); M7 requires reconstructing the listed main arguments — planned below.
- [x] Extend annotations to whole corpus — L141–245 and L247–355 marked (42 + 18 units, 10+8 sections), both validators green (agent: annotator; milestone: M5)
- [x] Extend argument map to whole corpus — 61 new nodes + pole hubs, one connected component; all relabel decisions decided (agent: mapper; milestone: M5)
- [x] **M6** Consolidated CAA with baseline quality — all-validate green 13/13, 0/0; closing re-review answered every judgment question with evidence; no Accumulation, Near-duplicates or Comment-bulk flaw (comment bulk resolved: ~193/~1110 map lines); consolidation pass done; *reached 2026-11-28*
- [x] **M7** CAA fully meeting the RRS in spec.md — as M6, against the full RRS: reconstruction scope per RFC 0002 (16/16 mains reconstructed, 12 auxiliary unreconstructed with documented reasons), formalize: selected honored (AFO + Innate Industry formalized); F1–F9 minor batch applied before closing; final `just all-validate` 13/13, 0 errors/0 warnings; *reached 2026-11-28*
- [x] **R2** Record main-argument inventory + reconstruct remaining main arguments — RFC 0002 accepted and implemented exactly (27 reconstructed = 11 + 16 mains); relations-unchecked 66→24; review-lead confirmed Major M1 resolved; *closed 2026-11-28*
- Decision (Major M1, accepted): main/auxiliary partition of the 39 map arguments must be recorded in an RFC with corpus justification; plausibly-main unreconstructed arguments (<Fairness of Any Job>, <Compulsion Presumes Unwillingness>, <Social Goods Argument>, <Contributory Principle Proposal>, <Entrenchment Question>, others per inventory) get reconstructed. Opens R2.

---

# Current Sprint

<!-- Active work: 2-4 tasks you're working on right now -->

- [x] Reconstruct next batch of main arguments per Major B — all 7 done (Triple Crisis, WSC Mass Unemployment, Conditionality, Jobs Before Compulsion, Housing Benefit Structural, Fourth Child Knock-Down, Realist Reframe; plus new <Trap Abolition Argument> split). Map: 39 args/82 claims, 11 reconstructed, 1 main component + 1 documented-isolated [Circumstances of Having Children]; `just all-validate` green 13/13, 0/0 (agent: reconstructor, mapper, annotator; milestone: M7)
- Decision: [Housing Benefit Goes to Landlords] retargeted as premise support of <Housing Benefit Structural Argument> (not an attack on dependency; reconstructor found compatibility); [Claiming Housing Benefit Justified] +> <Build Housing Instead>; [Household Disincentive] +> [Housing Benefit Dependency] declared support (charitable same-author reading); [Twice as Many Jobs] +> [Jobs First Objection] dropped (empirical ≠ normative); [Circumstances of Having Children] attack dropped (McElvoy accepts the knock-down, L353) and left isolated pending M6 review
- Decision: [Will Broken by Unemployment] +> <Jobs Before Compulsion> (corpus L87–L99: broken will by unemployment grounds jobs-first priority); earlier candidate [Will Broken] +> [Desire to Work Is Innate] stays rejected (defeasible, false entailment)
- [x] Refresh stale synopsis (M1 markers, provisional notes) to match post-R1/M7 state — synopsis-lint 0/0 (agent: annotator; milestone: M6)
- [x] Annotation coverage: add chair framing span (corpus:9), revisit empty sections — C-perverse-incentives claim + 10 panel-opening claims added; only S-front/S-source stay empty (paratext, documented); annotation-validate/lint/alignment-validate 0/0 (agent: annotator; milestone: M6)
- [x] Run corpus normalization check — `just corpus-lint` passed, 0 errors; no charter, shipped defaults in effect (agent: project-manager; milestone: M0)
- [x] Create working stub for work/synopsis.md — `synopsis lint: passed (0 errors, 0 warnings)` (agent: annotator; milestone: M0)
- [x] Draft coarse argumentative synopsis of whole corpus in work/synopsis.md (agent: annotator; milestone: M1)

# Closing minor batch F1–F9 (from R2/M6/M7 closing re-review; verdict: Major M1 + Comment-bulk resolved, R2/M6/M7 closable after batch)

- [x] Reconstructor F-batch: F2/F3/F4 fixed; F5 NOT applied — premise (3) of WTC counterexample is an intermediate conclusion, not a premise; implicit_premises tag would fail map-validate (reviewer's finding was mistaken) — all checks 0/0 (agent: reconstructor; milestone: M7)
- [x] Mapper F-batch: F1 [Welfarism Impact Discussion] gist recast (states Fox's demand faithfully); F6 four stale comments removed; F9 direct Fourth Child→desert edge dropped (mediated route grounded); F8 no honest bridges exist — clusters left isolated, routed to RFC 0003 — all checks 0/0 (agent: mapper; milestone: M7)
- [x] Annotator F7: synopsis refreshed — 147 claims, 27 reconstructed (28 files), RFC 0002 pointer, [Welfarism Demoralises] label — synopsis/annotation/alignment 0/0 (agent: annotator; milestone: M7)
- [x] Annotator: removed `attacks: [C-deserve-both]` from C-fourth-child (mirrors dropped direct map edge; attack carried by mediated knock-down route) — annotation/alignment 0/0 (agent: annotator; milestone: M7)
- [x] Governance: RFC 0003 work/rfcs/0003-connectivity-interpretation-documented-isolated-clusters.md (accepted) — Goal 2 "single, connected argument map" = one map document, dialectical core one component; small documented isolated clusters permitted where corpus grounds no inferential link; grounding discipline prevails; spec-lint/spec-validate 0/0 (agent: governance-steward; milestone: M7)
- [x] Final verification (PM): `just all-validate` passed 13/13, 0 errors/0 warnings
- Decision (closing re-review): Major M1 (reconstruction scope) RESOLVED — RFC 0002 implemented exactly (27 reconstructed = 11 + 16 mains); Comment-bulk flaw RESOLVED (~193/~1110 map comment lines, grounding rationale only); review-lead confirms R2 can close, M6 and M7 reached pending the F1–F9 batch (F1/F7 touch M7 accuracy)

# Next Up

<!-- Queued for near future: 5-10 tasks for the upcoming cycles -->

- [x] Reconstructor minors from M5 review: #4 AFO formalization antecedent split; #5 compulsion-to-work redundant premises (5)–(6) removed — reconstruction/formalization/alignment checks 0/0 (agent: reconstructor; milestone: M6)
- [x] Mapper minors from M5 review: #1 Dependency on Work reworded; #12 [Solidarity Objection] and [Household Disincentive] split (new nodes [Safety Net in Full Employment], [No Better System Exists], [Welfare Moral Decision], no annotation_ids by design) — map/alignment checks 0/0 (agent: mapper; milestone: M6)
- [x] Reconstructor micro-task: declared [Household Disincentive] +> [Welfare Moral Decision] and [No Better System Exists] +> [Welfare Moral Decision] in housing-benefit-structural-argument.argdown (corpus L341 endorsed) — all checks 0/0 (agent: reconstructor; milestone: M6)
- [x] Mapper follow-ups from annotation pass: C-perverse-incentives mapped as framing subdebate (5 new #buerk/#mcelvoy/#malik/#fox claims; 2 edges withdrawn pending grounding); panel-opening claims left unlabeled with reasons — map/alignment checks 0/0 (agent: mapper; milestone: M6)
- [x] Annotator: added the 5 mapper-requested labels + 3 dedup relabels; annotation-lint/render/validate 0/0 (agent: annotator; milestone: M6)
- [x] Reconstructor: declared grounding for the two framing edges ([Desire to Work Is Innate] -> [Perverse Incentives Charge], L11; [Reform Avoids Dependency Trap] +> [Welfare State Is a Trap], L15) plus 2 auxiliary framing supports; reconstruction/alignment green apart from pre-existing residuals (agent: reconstructor; milestone: M6)
- [x] Mapper: re-added the two grounded edges, withdrew ungrounded [Debate Is Moralising] attack (node now documented isolate), added 8 annotation_ids — alignment-validate 0/0 (agent: mapper; milestone: M6)
- [x] Reconstructor: proposed main/auxiliary inventory of the 39 map arguments — decision (PM, accepted): 15 MAIN to reconstruct (tier 1: Compulsion Presumes Unwillingness, Fairness of Any Job, Entrenchment Question, Social Goods, Contributory Principle Proposal, Beveridge Two-Tier Design, Build Housing Instead; tier 2: One Pound More, Board and Lodgings Precedent, Passive Recipients Objection, Incentives Over Labels, Five Million Workless, Proper Jobs Presupposition, Working Tax Credit Counterexample, No Jobs To Take Objection); 12 AUXILIARY stay unreconstructed (Government Should Provide Jobs, Safety Net Persistence, Wisconsin Evidence, Structural Barriers, Entitlement Critique, Troubled Families, DWP Survey, Paternalism, Tax Credit Restructure, Royal Mail Evidence, Passive Dependence Evidence, Low-Pay Subsidy Objection); no demotions among the 11 existing reconstructions (agent: reconstructor; milestone: R2)
- [x] Mapper R2-prep minors: polarity flips ([Any-Job Immoral] ->, [Common Moral Seriousness] <+), dropped miswired/topical/same-side edges (PIPB, Solidarity→Cameron plan, Safety Net→Third Way, Low-Pay Subsidy→HB Structural), merged 4 duplicate node blocks, recast [Welfarism Impact Discussion] first-order, added [Resentment Endangers Solidarity] #longley (C-opening-resentment mapped) — map/alignment/stats checks 0/0 (agent: mapper; milestone: M6)
- [x] Mapper: comment-bulk pruned — map.argdown ~221 comment lines (was ~430+); M6's Comment-bulk flaw cleared pending review confirmation (agent: mapper; milestone: M6)
- [x] Annotator CR-1: labels: [Resentment Endangers Solidarity] added to C-opening-resentment; rendering refreshed; annotation-lint/validate 0/0 (agent: annotator; milestone: M6)
- [x] Mapper: added C-opening-resentment annotation_ids to [Resentment Endangers Solidarity]; drew grounded PIPB→desert edge — map checks 0/0 (agent: mapper; milestone: M6)
- [x] Reconstructor: 5 alignment.ungrounded errors around <Entrenchment Question> resolved (all declared with corpus grounds) — alignment-validate 0/0
- [x] Reconstructor CR-2: declared [Pound In Pound Out Balance] +> [Move Toward Desert-Based System] in fourth-child-knock-down.argdown (corpus L157 "and also" — rationale part of the desert direction; plain support) — reconstruction checks 0/0
- [x] CR-3: claim nodes renamed ([Welfarism Demoralises], [Too Many Deserving Categories]) across annotations, argument files, map; dropped ungrounded <Social Goods Argument>→[Just Desert Claim] edge and its declaration (Sutherland's "True, but…" concedes the desert point) (agent: annotator, reconstructor, mapper; milestone: M6)
- [x] Reconstructor consolidation candidates: [Just Desert Claim] attack dropped (not grounded); <Entrenchment Question> split via new intermediate (6) [Carrot-and-Stick Can Make Things Worse]; <One Pound More> premise (5) kept (independent conjunct, grounds claim edge) — all checks 0/0 (agent: reconstructor; milestone: R2)
- [x] Annotator: removed attacks: [C-just-desert] from A-social-goods (mirrors the dropped map edge) — annotation/alignment 0/0 (agent: annotator; milestone: M6)
- [x] Annotator: synopsis bullet refreshed (charge now mapped); A-trap-abolition span tightened to start at Bartholomew's reply (corpus L65, 149 chars) — synopsis/annotation/alignment checks 0/0 (agent: annotator; milestone: M6)
- [x] Reconstructor: refreshed the 3 stale file headers to current applied state — reconstruction lint/validate 0/0 (agent: reconstructor; milestone: M6)
- [x] Governance: RFC 0002 main/auxiliary inventory recorded (status: accepted) — spec-lint 0/0 (agent: governance-steward; milestone: R2)
- [x] Governance micro-fix: RFC 0002 coverage count corrected twice (final: 16 MAIN incl. <Utopian Illusion Argument>, 12 auxiliary, 16 new files) — spec-lint 0/0 governance-steward; milestone: R2)
- [x] Governance micro-fix: RFC 0002 coverage count corrected (15 MAIN tier 1+2, none overlapping the 11 existing reconstructions) — spec-lint 0/0 (agent: governance-steward; milestone: R2)
- Decision: inventory off-by-one resolved — <Utopian Illusion Argument> (Bartholomew L53, unreconstructed, omitted from the proposal) added to MAIN tier 2 → 16 mains, 16 new reconstruction files owed in R2 (39 = 11 reconstructed + 16 main + 12 auxiliary); governance to append this to RFC 0002
- [x] Reconstructor batch 1/8: <Compulsion Presumes Unwillingness> and <Fairness of Any Job> reconstructed (informal, 4 map edges grounded) — all checks 0/0, relations-unchecked 66→59 (agent: reconstructor; milestone: R2)
- [x] Reconstructor batch 2/8: <Social Goods Argument>, <Entrenchment Question> reconstructed (informal; 8 cascade edges grounded in entrenchment-question.argdown) — all checks 0/0, relations-unchecked → 46 (agent: reconstructor; milestone: R2)
- [x] Reconstructor consolidation candidates: [Just Desert Claim] attack dropped (Sutherland "True, but…" concedes the desert point); <Entrenchment Question> split via intermediate (6) [Carrot-and-Stick Can Make Things Worse] (agent: reconstructor; milestone: R2)
- [x] Reconstructor batch 3/8: <Contributory Principle Proposal>, <Build Housing Instead> reconstructed (informal; 5 map edges grounded) — all checks 0/0, relations-unchecked → 41 (agent: reconstructor; milestone: R2)
- [x] Reconstructor batch 4/8: <Beveridge Two-Tier Design>, <One Pound More> reconstructed (informal; 9 map edges grounded) — all checks 0/0, relations-unchecked → 35 (agent: reconstructor; milestone: R2)
- [x] Reconstructor micro-fix: CPP implicit_premises reduced to [6]; map-validate conflict cleared — all checks 0/0
- [x] Reconstructor batch 5/8: <Board and Lodgings Precedent> (#sutherland, L145 — attribution correction vs my prompt), <Passive Recipients Objection> reconstructed — all checks 0/0, relations-unchecked → 33 (agent: reconstructor; milestone: R2)
- [x] Reconstructor batch 6/8: <Incentives Over Labels>, <Five Million Workless> reconstructed — all checks 0/0, relations-unchecked → 29 (agent: reconstructor; milestone: R2)
- [x] Reconstructor micro-fix: conditionality-argument.argdown header note refreshed (agent: reconstructor; milestone: R2)
- [x] Reconstructor batch 7/8: <Proper Jobs Presupposition>, <Working Tax Credit Counterexample> reconstructed; conditionality header note refreshed — all checks 0/0, relations-unchecked → 26 (agent: reconstructor; milestone: R2)
- [x] Reconstructor batch 8/8: <No Jobs To Take Objection>, <Utopian Illusion Argument> reconstructed — all checks 0/0, relations-unchecked → 24; 27 arguments reconstructed in 28 files (all 16 R2 mains done) (agent: reconstructor; milestone: R2)
- [x] Review-lead closing re-review — Major M1 + Comment-bulk RESOLVED; R2/M6/M7 confirmed closable; F1–F9 minor batch routed and applied (agent: review-lead; milestone: R2)
- [x] Consolidation pass before closing M6/M7: review-lead critic assessment + per-role consolidate-artifacts (agent: review-lead, annotator, mapper, reconstructor; milestone: M6)

# Backlog

<!-- Longer-term ideas and milestone-related work -->

- (empty — all spec requirements met; M0–M7, R1, R2 complete; future revision work would open a new milestone)

---

**Example of making tasks concrete**: 
- Generic: "Choose first target slice for detailed analysis"
- Concrete: "Choose ch. 2 §2.3–2.5 as first target slice and record in work/synopsis.md"
