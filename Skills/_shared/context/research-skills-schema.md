---
name: research-skills-schema
description: "Shared definitions for the research skills: phases, method catalog (in progress), insight fields, Acknowledged Flags format, slash commands, and output type names. Load at the start of a skill run."
version: 0.1.0
status: draft
last-updated: 2026-12-18
---

# Research Skills Schema

One place for the definitions the skills share. A skill may add detail, but it does not redefine these.

## 1. Phases

Every study sits in one phase and is Generative or Evaluative.

| Phase | Meaning | Usually |
|---|---|---|
| **Discovery** | Little is known; understand the problem space, people, and needs | Generative |
| **Pre-Market** | A solution is being shaped or tested before launch | Evaluative (sometimes generative) |
| **Post-Market** | The product is live; measure performance, usage, satisfaction; find what to improve next | Evaluative |

- **Generative:** understand needs and the domain.
- **Evaluative:** test a specific idea or solution.

## 2. Method catalog (IN PROGRESS)


This is a living list. Concept testing and usability testing stay separate methods with separate guide variants and separate analysis. Concept testing analysis and reporting support is pending: when it is chosen, escalate to a researcher.

| Method | Typical phase | The question it answers | Guide variant | Routes to |
|---|---|---|---|---|
| In-depth interviews (IDI); subtype: contextual inquiry | Discovery (generative) | What do people need, do, and think? | `interview` (contextual inquiry is a subtype section) | `/discussion-guide`, then `/synthesis` |
| Concept testing | Pre-Market (evaluative) | Do people prefer A or B, and why? | `concept-test` | `/discussion-guide` (guide draft only). Analysis support **pending: take to a researcher** |
| Usability testing | Pre- or Post-Market (evaluative) | Does B meet the need and get the job done? | `usability-test` | `/discussion-guide`, then `/synthesis` |
| Survey | Any | How many, how much, how satisfied? | none | `/survey`, then `/survey-analysis` |
| Heuristic evaluation | Pre- or Post-Market | Where does the interface break known principles? | none | `/heuristic-review` |
| Analytics / behavioral data | Post-Market | What is happening at scale? | none | `/quant-qual-triangulator`, then pair with a qualitative method for the "why" |
| IA testing (card sort / tree test) | Pending | Pending | none | **Pending:** `/ia-testing-architect` is not included in this repository (incomplete, local only). Take to a researcher |

## 3. Insight fields

Three separate fields on every insight.

| Field | Values | Applies to |
|---|---|---|
| **Type** | Pain, Positive, Opportunity, Trend, General Background | Every insight |
| **Severity** | 0-4 (0 none, 1 cosmetic, 2 minor, 3 major, 4 catastrophe) | Pain and Opportunity only. Not applicable to Positive, Trend, or General Background |
| **Confidence** | High, Medium, Low | Every insight |

General Background is context that is not a finding (role, environment, history) but frames the others.

## 4. Acknowledged Flags

Escalation choices and the Acknowledged Flags rule live in `governance-essentials.md` (sections 5 and 6). Format in every output:

| Flag | What triggered it | Choice | Placeholder left |
|---|---|---|---|

## 5. Slash commands

| Command | Purpose |
|---|---|
| `/research-plan` | Design a study: phase, method, validated research question, plan document |
| `/discussion-guide` | Draft a session guide (interview, concept test, usability test) |
| `/survey` | Build or review a survey |
| `/survey-analysis` | Analyze survey results |
| `/synthesis` | Synthesize coded notes or transcripts into a knowledge map |
| `/concept-test` | **Pending, not built.** Concept testing is escalated to a researcher |
| `/heuristic-review` | Expert review of an interface against known principles |
| `/heuristic-report` | Format a heuristic evaluation as an HTML report and CSV |
| `/quant-qual-triangulator` | **Incomplete (draft outline).** Turn a quantitative signal into hypotheses and a research path |
| `/opportunity-solution-tree` | **Incomplete.** Not included in this repository (local only) |
| `/ia-testing-architect` | **Incomplete.** Not included in this repository (local only) |
| `/insights-to-action` | Turn findings into a stakeholder readout and action plan |
| `/jira-board-summary` | Summarize a Jira board. **Local only**, not included in this repository (see `../../_workforce-multipliers/README.md`) |
| `/jira-research-overlap` | Find research overlap in Jira. **Local only**, not included in this repository (see `../../_workforce-multipliers/README.md`) |

## 6. Output type names

File pattern and type names live in `output-naming.md`. Do not duplicate them here.
