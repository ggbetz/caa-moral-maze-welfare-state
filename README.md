<div align="center">

<img src="docs/assets/logo.png" alt="Argunauts logo" width="120"/>

# Argunauts: Moral Maze — Rethinking the Welfare State

[![ci](https://github.com/ggbetz/caa-moral-maze-welfare-state/actions/workflows/ci.yml/badge.svg)](https://github.com/ggbetz/caa-moral-maze-welfare-state/actions/workflows/ci.yml)
[![License: AGPL-3.0](https://img.shields.io/badge/license-AGPL--3.0-blue.svg)](LICENSE)
[![Open in GitHub Codespaces](https://img.shields.io/badge/open%20in-Codespaces-24292f?logo=github)](https://codespaces.new/ggbetz/caa-moral-maze-welfare-state)
[![Built with argunauts-starter](https://img.shields.io/badge/built%20with-argunauts--starter-6f42c1)](https://github.com/debatelab/argunauts-starter)
[![View in argunauts-atlas](https://img.shields.io/badge/view_in-argunauts--atlas-3e8eaf)](https://debatelab.github.io/argunauts-atlas/caa/ggbetz-caa-moral-maze-welfare-state-showcase-1/)

</div>

## About this repository

A comprehensive argumentation analysis of a **multi-speaker radio debate on the welfare state**: what are the key questions in the BBC Radio 4 *Moral Maze* debate "Rethinking the welfare state" (27 June 2012), which arguments do the speakers put forward, and *who* argues what against whom? The argument map tags every claim and argument with its speaker, so the debate's speaker structure becomes visible at a glance. Built with the [argunauts-starter template](https://github.com/debatelab/argunauts-starter).

**Source.** One text in [`corpus/`](corpus/), verbatim, with source note:

- [`moral-maze-welfare-state-2012.md`](corpus/moral-maze-welfare-state-2012.md): transcript of *The Moral Maze*, BBC Radio 4, 27 June 2012, "Rethinking the welfare state" (~8,900 words). Chair Michael Buerk; panel Claire Fox, Anne McElvoy, Clifford Longley, Kenan Malik; witnesses James Bartholomew, Romin Sutherland, Neil O'Brien, Owen Jones. From the BBC Radio 4 Moral Maze Transcripts corpus collected by Simon Wells (University of Aberdeen, 2013; CC BY 3.0).

**What's in the debate.** Prompted by David Cameron's call for a radical rethink of the welfare state, the programme asks what its underlying principle is (relieving need, achieving social justice, or promoting virtue) and how negative its consequences have been. One side holds that welfare has gone beyond a safety net and creates perverse incentives and a trap of dependency; the other replies that people are naturally industrious, that welfare answers the failures of the market, and that talk of "strivers and skivers" stirs up resentment against those in need and harms their children. The format is spoken dialogue: an opening round of the panel, four witness cross-examinations, and a closing panel discussion.

**Setup.** The *systematic* profile in [`work/spec.md`](work/spec.md), tailored in onboarding; decisions and the principal's answers are recorded in the [project charter](work/rfcs/0000-project-charter.md). The one change from the profile defaults is a principal requirement, **speaker attribution in the map**:

```diff
 The overarching goals of this project are to understand:
 - What are the most important key questions discussed in the primary corpus?
 - What are the most plausible and interesting argumentative contributions to these issues?
+
+Speaker attribution in the map (prominent requirement): every claim and every
+argument in the Argdown map shall carry a speaker tag of the form #speakername
+(e.g. #buerk, #fox, #mcelvoy, #longley, #malik, #bartholomew, #sutherland,
+#obrien, #jones), marking the speaker who put it forward.
```

The requirement is operationalized in scope (every mapped node carries a tag; the chair's moderation remarks need no nodes and are covered by sections) and exactness (one canonical tag per speaker, applied wherever attribution holds, also in reconstructions). The speaker-tag scheme is to be documented in an early RFC. Rationality standard (deductive validity in classical logic), documentation, scale and accuracy are the profile defaults. Formalization coverage is `selected`; breaking spec changes need no approval during the run.

**Results.** Complete run: `just all-validate` passes (0 errors, 0 warnings), all milestones in [`work/plan.md`](work/plan.md) are closed, and the review-lead's closing re-review confirmed the spec as met. The [synopsis](work/synopsis.md) organizes the debate around one central question (what is the welfare state for, and do its negative consequences call for abolition, reform, or retaining and rebuilding it?) and several key issues:
- perverse incentives against people's natural industry
- conditionality and workfare
- whether jobs must exist before claimants can be compelled to work
- low pay and in-work poverty
- housing benefit
- demoralisation
- solidarity against demonisation

Three thematic groups structure the map: a *dependency* side, a *structural* side, and a *desert-and-children* middle position. Per [RFC 0001](work/rfcs/0001-no-anonymous-claim-nodes-poles-as-group-headings.md) they are group headings, not claims, because no speaker asserts them as such.

The [argument map](work/reconstructions/map.argdown) has 39 arguments and 63 claims of its own, all of them speaker-tagged. With the reconstructions folded in, it has 147 claims, 146 support and 43 attack relations.

How the speakers line up:
- The dependency side is carried by Bartholomew (9 arguments, 10 claims), O'Brien (8 arguments) and Fox.
- The structural reply comes from Jones, Malik and Longley. Longley mostly objects through claims (16) rather than arguments (3).
- Sutherland sits between the sides, open to desert-based welfare but structural on housing.
- McElvoy puts forward claims only (9), and Buerk only relays Cameron's positions (the perverse-incentives charge and the under-25 housing-benefit plan).

[RFC 0002](work/rfcs/0002-main-auxiliary-inventory-for-r2-restructuring.md) records which of the 39 arguments are main. [27 arguments are reconstructed](work/reconstructions/arguments/): all main arguments, with 12 auxiliary ones left unreconstructed. Two of them, Malik's abolition-feasibility objection and Longley's innate-industry objection, are formalized and checked with Z3.

The annotation divides the transcript into 31 sections and marks 100 spans (39 arguments, 61 claims) with 59 relations; the spans cover 66% of the text.

After onboarding, the run took two unattended project-manager sessions (101 agent sessions, about 115 minutes) with GLM-5.3-Flash (low reasoning effort, medium for the review-lead). The logs are in [`runs/`](runs/).

Known weaknesses, measured against the spec:

- **The map is less connected than documented.** The spec's goals call for "a single, connected argument map". [RFC 0003](work/rfcs/0003-connectivity-interpretation-documented-isolated-clusters.md) reads this as one connected dialectical core plus a few small clusters, each with a documented reason for its isolation. It documents only two 3-node clusters (Longley's solidarity objection; jobs and unemployment curves) and two isolated claims. In fact the main component holds 153 of 186 nodes. Two whole subdebates also sit apart:
  - Jones's housing-benefit argument, together with McElvoy's dependency charge against housing benefit (18 nodes)
  - Sutherland's board-and-lodgings precedent against Cameron's under-25 plan (7 nodes)
- **Formalization is thin.** With `formalize: selected`, the spec asks for fine-scale analysis with "consistent formalizations" for select key arguments. Only 2 of the 27 reconstructions carry formulas, and neither is from the dependency side. Bartholomew's and O'Brien's central arguments (welfare state causes mass unemployment, compulsion to work, conditionality) are reconstructed informally, so the Z3 checks cover little of the debate.
- **Onboarding follow-ups were dropped.** The project-manager logged at M0 that there was no charter (wrongly) and so never added the charter's follow-ups to the plan:
  - an RFC documenting the speaker-tag scheme
  - a stage-two scope/scale checkpoint after the synopsis

  The tags themselves are applied consistently, since the spec states the requirement directly. Premises and conclusions that appear only in reconstructions carry no speaker tag.

[![Argument map of the Moral Maze debate on the welfare state, coloured by speaker](docs/assets/argument-map.png)](docs/assets/argument-map.svg)

*Argument map rendered from [`work/reconstructions/map.argdown`](work/reconstructions/map.argdown), without the reconstructions. Coloured nodes are arguments and white nodes claims. Fill or border colour marks the speaker: Bartholomew vermilion, O'Brien brown, Sutherland dark blue, Jones purple, Longley green, Malik pink, Fox amber, McElvoy light blue, Buerk black. Green arrows are supports, red arrows attacks. Grey boxes are the mapper's groups (Sutherland, O'Brien, Jones, panel review); Bartholomew's round has no heading and stays ungrouped. Click for the zoomable SVG.*

**Licence note.** The corpus transcript is part of the BBC Radio 4 Moral Maze Transcripts by Simon Wells (University of Aberdeen), licensed under [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/); it is not covered by this repository's AGPL-3.0 licence. Showcase bundles attached to this repository's GitHub releases (the analysis in `work/` and the run logs in `runs/`) are licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), except for the corpus text they reproduce, which remains under its original licence.

---

> [!WARNING]
> Early development.

A team of AI agents that analyses the argumentation in your texts. You put source texts in `corpus/`; the agents produce, in `work/`:

1. **Annotations**: the texts divided into sections, arguments and claims, with the supports and attacks between them.
2. **An argument map** in [Argdown](https://argdown.org): which arguments there are and how they support or attack each other.
3. **Reconstructions**: each argument as premises and conclusion, formalized and checked for validity with Z3.

All three are cross-linked with each other and with the text. The method is *comprehensive argumentation analysis* (CAA). The [system overview](docs/overview.md) shows the parts in figures.


## Quickstart

> [!TIP]
> **Setting up with an AI coding agent?** Point it to [docs/setup.md](https://raw.githubusercontent.com/debatelab/argunauts-starter/main/docs/setup.md).

### 1. Create your repository

*Use this template → Create a new repository* on GitHub, or:

```sh
gh repo create <name> --template debatelab/argunauts-starter --private --clone
cd <name>
```

### 2. Add your API key

```sh
cp .env.example .env
```

Write your key into `OPENROUTER_API_KEY` in `.env` ([OpenRouter](https://openrouter.ai), the default provider). Never commit `.env`.

Another provider: declare it in `models.yaml`, or in `models.local.yaml` (gitignored) to leave the committed file unchanged, and put its key in `.env` ([environment.md](docs/environment.md#models)).

### 3. Open the environment

Choose one. All three install the same tools ([environment.md](docs/environment.md)).

| Environment | You need | Open |
|---|---|---|
| GitHub Codespaces | a GitHub account | *Code → Codespaces → Create codespace*; do step 2 in its terminal |
| Devcontainer | Docker, VS Code | *Reopen in Container* |
| Devbox | [Devbox](https://www.jetify.com/devbox) | nothing extra |

Then, in a terminal at the repository root:

```sh
devbox shell
just env-doctor
```

The first `devbox shell` installs everything and takes a few minutes. `env-doctor` must report no errors; if it says `node_modules missing`, run `just env-setup` and check again.

`devbox shell` reads `.env` only when it starts. After changing `.env`, leave the shell (`exit`) and start it again.

### 4. Add your texts

1. Delete the sample text: `rm corpus/vaccines.md`. Every `*.md` file in `corpus/` is analysed.
2. Add one Markdown file per document, `corpus/<name>.md`: the exact source text, one paragraph per line, a blank line between paragraphs, `#` headings for title and sections.
3. Normalize and check:

   ```sh
   just corpus-fix
   just corpus-lint
   just corpus-stats
   ```

Don't change the corpus after the analysis has started: annotations point into it.

### 5. Optional: tailor the spec

The shipped spec runs the *systematic* profile. To change it, see [Tailoring the spec](#tailoring-the-spec). Check with `just spec-validate`.

### 6. Run the analysis

In the devbox shell:

```sh
opencode run --agent project-manager "Run the comprehensive argumentation analysis of the corpus without asking the user."
```

A session can end before the analysis is complete. Run the same command again: the project-manager picks up from `work/plan.md`.

To keep going until the analysis is complete (at most 20 sessions in a [ralph loop](https://ghuntley.com/loop/)):

```sh
for i in $(seq 20); do
  opencode run --agent project-manager "Run the comprehensive argumentation analysis of the corpus without asking the user."
  just all-validate && ! grep -qE '^- \[[ ~]\] \*\*[MR][0-9]' work/plan.md && break
done
opencode service stop
```

The loop stops when `all-validate` passes and `work/plan.md` has no open milestone. `opencode service stop` ends opencode's background service.

### 7. Check the results

```sh
just all-validate
just all-stats
```

The analysis is complete when `all-validate` passes and `work/plan.md` has no open milestone (`- [ ]` or `- [~]`).

| Path | Contents |
|---|---|
| `work/plan.md` | Plan and milestones |
| `work/annotations/` | Annotated texts |
| `work/reconstructions/map.argdown` | Argument map |
| `work/reconstructions/arguments/` | Reconstructions and formalizations |
| `work/LESSONS_LEARNED.md` | Problems the agents ran into |

## The agents

| Agent | Does |
|---|---|
| project-manager | Plans the run and delegates; never edits artifacts |
| annotator | Synopsis and annotations |
| mapper | Argument map |
| reconstructor | Reconstructions and formalizations |
| review-lead | Runs the checks and reviews quality |
| governance-steward | Spec, project constraints, RFCs |
| research-assistant | Looks things up in the method, docs and on the web |
| onboarding | Tailors the spec with you (optional) |

Each agent may read and write only its own files and run only its own [recipes](docs/recipes.md). The rules all agents follow are in [invariants.md](method/guidelines/invariants.md).

## Tailoring the spec

`work/spec.md` describes the analysis to produce: scope, depth, rationality standard. It ships complete (the *systematic* profile), so you can skip this step. To change it, switch to the **onboarding** agent in opencode (Shift+Tab) before the analysis starts. It interviews you, writes the spec and records your answers in `work/rfcs/0000-project-charter.md`. Later changes go through the governance-steward as RFCs.

By default the governance-steward records breaking spec changes as RFCs in `work/rfcs/` and goes on without asking you. To approve them before they apply, set `approve_breaking_changes: true` in the front matter of `work/spec.md`; an unattended run then waits for you at each one.

## Repository

| Path | Contents |
|---|---|
| `corpus/` | Your source texts |
| `work/` | The analysis: spec, plan, annotations, reconstructions |
| `models.yaml` | LLM providers and models ([environment.md](docs/environment.md#models)) |
| `method/` | Guidelines, schemas, templates and a worked example ([index](method/index.md)) |
| `harness/` | The machinery: agent definitions (`agents/`) and skills (`skills/`), independent of the agent framework; the checks behind the recipes (`toolkit/`, [README](harness/toolkit/README.md)); the generator of the opencode config (`adapters/`, [adapters.md](docs/adapters.md)) |
| `justfile` | The [recipes](docs/recipes.md) |
| `docs/` | [System overview](docs/overview.md), environment, recipes, adapters, [contributing](docs/contributing.md), design RFCs |

## License

[GNU Affero General Public License v3.0](LICENSE)
