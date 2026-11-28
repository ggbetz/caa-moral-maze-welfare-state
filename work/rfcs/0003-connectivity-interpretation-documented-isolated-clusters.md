---
title: "RFC 0003: Connectivity Interpretation: Documented Isolated Clusters"
status: accepted
owner: governance-steward
---

# Context

Spec Goal 2 (`work/spec.md:104`) requires "a single, connected argument map". After justified pruning of topical-only edges, the map (`work/reconstructions/map.argdown`, via `main.argdown`) has one main connected component plus two documented 3-node clusters outside it:

- the **[Solidarity Objection]** cluster: Longley L11 warning, [Resentment Endangers Solidarity], [Solidarity Objection];
- the **[Jobs-Unemployment Curves]** cluster: C-twice-as-many-jobs, C-curves-move, C-short-term-only, corpus L129–139.

The mapper searched for genuine corpus-grounded bridges and found none: all candidate links are thematic parallelism, not inferential support or attack. Adding them would violate the map's grounding rules — every edge must claim entailment or incompatibility, not mere relevance — and the Alignment Requirements (`work/spec.md:225-242`), which require map edges to be grounded in annotated/reconstructed relations. The current state is `just map-validate` / `just alignment-validate`: 0/0.

Goal 2 as literally read ("connected") is in tension with grounding discipline as literally read. This RFC records the interpretation that resolves the tension.

# Proposal

Interpret Goal 2 as follows — **clarifying** (invariants §4): the interpretation makes the already-declared goal determinate without changing goals, targets, or the rationality standard.

- **"Single"** = one map document (the single central entrypoint `work/reconstructions/main.argdown`), which the map already satisfies.
- **"Connected"** = the map's *dialectical core* forms one connected component. A small number of **documented isolated clusters** are permitted where the corpus itself contains no inferential link between the cluster and the core (only thematic parallelism).
- Each isolated cluster carries a documented reason in the map (established precedent: [Circumstances of Having Children], [Debate Is Moralising]).
- **Grounding discipline takes precedence over formal connectivity**: the Alignment/Accuracy requirements rule; no edge may be added merely to connect components.

**Alternative considered and rejected**: topical bridge edges to force one graph-theoretic component. This violates *Accuracy of Argument Map* (`work/spec.md:214-217`) and the framework's accuracy attribute, where "edges between nodes reflect superficial associations (e.g. topical similarity)" is a low-accuracy indicator and edges must not be introduced "where the corpus provides no plausible basis".

# Method basis

- **Follows** `method/guidelines/framework_of_reference/Section-II_DEFINITIONS.md:44-49`: an argument map represents *(part of)* the argumentation and nodes "may be grouped into clusters or subgraphs" — nothing requires graph-theoretic connectivity.
- **Follows** `method/guidelines/framework_of_reference/Section-IV_D_ACCURACY.md:51,58` and `method/guidelines/argdown-mapping.md:186-189,206`: edges must claim entailment/incompatibility grounded in declared logical relations; topical-similarity edges are a low-accuracy failure — so force-connecting is ruled out by the method itself.
- **Follows** `method/profiles/systematic.md:46-48,86-89`: auxiliary material may be omitted; traceability of nodes to the corpus is required. Keeping grounded clusters as isolates is the more inclusive, still-accurate alternative to omitting them.
- **Silent**: research-assistant asked "does any method source require an argument map to be fully connected as a graph, or expressly permit/forbid isolated components?"; no guidance found — the interpretation is a project-level parameter decision, which is exactly the RFC route (`method/guidelines/invariants.md:143-157`).

# Implications

- `work/spec.md`: **no edit** (per delegation). Goal 2's wording stays; this RFC is its authoritative interpretation. (Optional future clarification, not made here: a "*Connectivity of Argument Map*" subsection recording this reading; `method/guidelines/invariants.md:159` already anticipates such a heading in a citation example.)
- `work/plan.md`: project-manager marks this RFC accepted and notes that no bridging work is owed for the two clusters; the documented-reason convention for isolates continues.
- CUE constraints: none needed — connectivity is not currently machine-checked, and the interpretation deliberately keeps it that way (grounding checks in `just alignment-validate` take precedence).
- Artifacts: map and annotations remain owned by content agents; no changes owed. Any future cluster must likewise carry a documented reason for its isolation.

**check-spec-consistency (loaded; R1–R6 against the interpretation):**

| Rule | Spec says | Verdict |
|---|---|---|
| R1 Scope | Annotate/map what is related to key issues; auxiliary material may be omitted | Consistent — clusters stay in scope, unconnected |
| R2 Scale | Annotated relations follow map granularity | Consistent — no new edges |
| R3 Accuracy | Map may depart from textually indicated structure; departures revised in annotations | Consistent — no departures introduced |
| R4 Scope | Edges with unreconstructed arguments wait | Consistent — no forced edges |
| R5 Scale | Map edges attach to reconstructed premises/conclusions | Consistent |
| R6 Exactness | Gists fit reconstructions | Consistent |

No rule is strained; the interpretation resolves the Goal-2/grounding tension in favour of the immutable Alignment Requirements.

# Decision

**Accepted** — 2026-11-28, proposed by the governance-steward on the mapper's corpus-justified finding; to be marked accepted by the project-manager per delegation. The interpretation above is authoritative for Goal 2.
