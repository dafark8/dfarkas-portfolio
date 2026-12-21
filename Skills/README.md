[Back Home](../README.md)

# Agentic Skills

Reusable AI skills for UX research. Each skill is a folder with a `SKILL.md` and, where needed, supporting `agents/`, `context/`, `references/`, and `examples/` files. They are written for Claude Code and stored as plain markdown, so they can be adapted to other AI tools.

**Status key:** Piloted = run end to end on a fictional study. Built = written and reviewed, not yet piloted. Incomplete = draft outline, labeled `[INCOMPLETE]`.

## The skills

| Skill | What it does | Status |
|---|---|---|
| [`/research-plan`](research-plan/SKILL.md) | Designs a study: maps it to a phase and method, validates the research question, writes the plan. | Built |
| [`/discussion-guide`](discussion-guide/SKILL.md) | Drafts a lean session guide for interviews, concept tests, or usability tests. | Built |
| [`/survey`](survey/SKILL.md) | Builds a survey, or audits a draft with a scorecard and question-by-question fixes. | Built |
| [`/survey-analysis`](survey-analysis/SKILL.md) | Analyzes survey results: PII gate, stats, themes, and an insight report. | Built |
| [`/synthesis`](synthesis/SKILL.md) | Turns coded notes or transcripts into a living knowledge map of pain points, positives, opportunities, and trends. | Piloted |
| [`/heuristic-review`](heuristic-review/SKILL.md) | Expert heuristic evaluation against Nielsen's 10 and Abby Covert's IA heuristics. | Built |
| [`/heuristic-report`](heuristic-report/SKILL.md) | Formats a finished evaluation as an HTML report and a findings CSV. [Sample from the Filament Dashboard](https://htmlpreview.github.io/?https://github.com/dafark8/filament-dashboard/blob/main/filament-dashboard-heuristic-report.html). | Built |
| [`/insights-to-action`](insights-to-action/SKILL.md) | Turns findings into a stakeholder readout: Observation, Insight, Recommended Action. | Built |
| [`/quant-qual-triangulator`](quant-qual-triangulator/SKILL.md) | Turns a quantitative signal (such as a funnel drop-off) into qualitative hypotheses and a research path. | **Incomplete** |

Shared rules (governance, file naming, definitions) live in [`_shared/context/`](_shared/context/research-skills-schema.md).

## How they connect

```
/research-plan ─► /discussion-guide ─► (run sessions) ─► /synthesis ─► /insights-to-action
       │
       └────────► /survey ─► (field it) ─► /survey-analysis ─► /insights-to-action

/heuristic-review ─► /heuristic-report        /quant-qual-triangulator ─► a qualitative method
```

Each skill can also run on its own. Handoffs pass the previous skill's output file as the starting point.

## Not included in this repository

| Item | Why |
|---|---|
| `/opportunity-solution-tree`, `/ia-testing-architect` | Incomplete stubs. Kept local until finished. |
| Jira workforce multipliers | Need a Jira connection and local setup. See the [overview](_workforce-multipliers/README.md). |

## Gemini Gem origins

Before Claude Code skills, I prototyped in Gemini Gems. Two pages keep that history.

| Page | What it covers |
|---|---|
| [Scaling and Degrading Skills](Skill-Scaling-and-Degrading.md) | How to decide what a skill needs now and what to remove as models improve. Began as a Gem that sorted tasks into Gemini Gems or Claude skills. |
| [Origin of `/survey`](Survey-Evaluation-Gem.md) | The Survey Evaluation Gem (a Gemini Gem) that became the `/survey` skill. |

## Context files

[`about-me.md`](about-me.md), [`voice.md`](voice.md), and [`calibration-samples.md`](calibration-samples.md) are the portable context I pair with any AI assistant.
