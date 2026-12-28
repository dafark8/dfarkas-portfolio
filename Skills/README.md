[Back Home](../README.md)

# Agentic Skills

Reusable AI skills for UX research. Each skill is a folder with a `SKILL.md` and, where needed, supporting `agents/`, `context/`, `references/`, and `examples/` files. They are written for Claude Code and stored as plain markdown, so they can be adapted to other AI tools.

I rebuilt personal versions of these skills, informed by organization drafts. Nine are here; three workforce multipliers are described but not shared. 

**Status key:** Piloted = run end to end on a fictional study (full retest of the December edits pending). Built = written and reviewed, not yet piloted. Incomplete = draft outline, labeled `[INCOMPLETE]`.

## The skills

| Skill | What it does | Status |
|---|---|---|
| [`/research-plan`](research-plan/SKILL.md) | Designs a study: maps it to a phase and method, validates the research question, writes the plan. | Piloted |
| [`/discussion-guide`](discussion-guide/SKILL.md) | Drafts a lean session guide for interviews, concept tests, or usability tests. | Piloted |
| [`/survey`](survey/SKILL.md) | Builds a survey, or audits a draft with a scorecard and question-by-question fixes. | Piloted |
| [`/survey-analysis`](survey-analysis/SKILL.md) | Analyzes survey results: PII gate, stats, themes, and an insight report. | Piloted |
| [`/synthesis`](synthesis/SKILL.md) | Turns coded notes or transcripts into a living knowledge map of pain points, positives, opportunities, and trends. | Piloted |
| [`/heuristic-review`](heuristic-review/SKILL.md) | Expert heuristic evaluation against Nielsen's 10 and Abby Covert's IA heuristics. | Built |
| [`/heuristic-report`](heuristic-report/SKILL.md) | Formats a finished evaluation as an HTML report and a findings CSV. [Sample from the Filament Dashboard](https://htmlpreview.github.io/?https://github.com/dafark8/filament-dashboard/blob/main/filament-dashboard-heuristic-report.html). | Built |
| [`/insights-to-action`](insights-to-action/SKILL.md) | Turns findings into a stakeholder readout: Observation, Insight, Recommended Action. | Piloted |
| [`/quant-qual-triangulator`](quant-qual-triangulator/SKILL.md) | Turns a quantitative signal (such as a funnel drop-off) into qualitative hypotheses and a research path. | **Incomplete** |

Shared rules (governance, file naming, definitions) live in [`_shared/context/`](_shared/context/research-skills-schema.md).

## How they connect

```mermaid
flowchart LR
  subgraph internal["Internal at Capital One · described, not shared"]
    ST["Slack to-do"]
    WS["Weekly status"]
    RO["Research overlap"]
  end
  RO -. "check existing work first" .-> RP
  RP["/research-plan"] --> DG["/discussion-guide"] --> RS(["run sessions"]) --> SY["/synthesis"] --> IA["/insights-to-action"]
  RP --> SV["/survey"] --> FD(["field it"]) --> SA["/survey-analysis"] --> IA
  HR["/heuristic-review"] --> HP["/heuristic-report"]
  classDef tested fill:#d9ead3,stroke:#38761d,color:#000
  classDef built fill:#ffffff,stroke:#666,color:#000
  classDef internal fill:#f3f3f3,stroke:#999,stroke-dasharray:4 4,color:#555
  class RP,DG,SV,SA,SY,IA tested
  class HR,HP built
  class ST,WS,RO internal
```

**Green** = piloted on a fictional study · **White** = built, not yet piloted · **Gray, dashed** = internal workforce multipliers (see [overview](_workforce-multipliers/README.md))

Each skill can also run on its own. Handoffs pass the previous skill's output file as the starting point.

## Not included in this repository

| Item | Why |
|---|---|
| Workforce multipliers | Need a Jira or Slack connection and local setup. See the [overview](_workforce-multipliers/README.md).|

## Gemini Gem origins

Before Claude Code skills, I prototyped in Gemini Gems. Two pages keep that history.

| Page | What it covers |
|---|---|
| [Scaling and Degrading Skills](Skill-Scaling-and-Degrading.md) | How to decide what a skill needs now and what to remove as models improve. Began as a Gem that sorted tasks into Gemini Gems or Claude skills. |
| [Origin of `/survey`](Survey-Evaluation-Gem.md) | The Survey Evaluation Gem (a Gemini Gem) that became the `/survey` skill. |

## Context files

[`about-me.md`](about-me.md), [`voice.md`](voice.md), and [`calibration-samples.md`](calibration-samples.md) are the portable context I pair with any AI assistant.
