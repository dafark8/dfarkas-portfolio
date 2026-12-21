# Survey skills: /survey and /survey-analysis

| Field | Value |
|---|---|
| version | 0.1.0 |
| status | draft |
| last-updated | 2026-12-18 |

## What they do

- **`/survey`**: build a survey from a goal, or review an existing draft. Gives a three-status scorecard (Bias & Neutrality, Clarity & Readability, Completion Risk), question-by-question fixes, a 5-minute completion flag, and an output file. Works for Researcher and Non-Researcher users (track detected silently).
- **`/survey-analysis`**: analyze survey results from a CSV or pasted data. PII gate, column detection, sample size check, quantitative stats, qualitative themes (Type, Severity, Confidence), and an integrated insight report.

## How to use

- Build: `/survey help me build a survey for [topic]`
- Review: `/survey` then paste your draft questions
- Analyze: `/survey-analysis path/to/results.csv`
- Handoff: `/survey` can start from a research plan (`*_research-plan.md`), heuristic report (`*_heuristic-report.md`), or synthesis output (`*_knowledge-map.md` or `*_synthesis-affinity.md`). If you give `/survey` results data, it hands you to `/survey-analysis`.

Outputs: `reports/{date}_{topic}_survey.md` and `reports/{date}_{topic}_survey-analysis.md`.

## Files

| File | Status |
|---|---|
| `survey/SKILL.md`, `survey/agents/survey-generate.md` | Drafted |
| `survey-analysis/SKILL.md`, `survey-analysis/agents/survey-analyze.md` | Drafted |
| `survey/context/survey-methodology.md` | Drafted (generic, marked draft; confirm) |
| `survey/context/survey-escalation.md` | Drafted (generic, marked draft; confirm) |
| `survey-analysis/context/survey-analysis-methodology.md` | Planned, not yet written; the skill keeps the rules inline |
| `output-examples/` | Planned, not yet written (optional) |
| `../_shared/context/governance-essentials.md`, `output-naming.md` | Present |

## Key design decisions

- Researcher vs. Non-Researcher is detected silently and never announced.
- Escalation is a warning, not a hard stop: four choices, all recorded under Acknowledged Flags.
- Length numbers: target 3-5 (micro) / max 7 (standard) / escalate above 10. The 5-minute check is a flag, not an escalation.
- No NPS unless it is a stated leadership requirement; UMUX-Lite for usability.

## Open questions

- The methodology and escalation files, the general protected-class bullet, and the Type / Severity / Confidence rules in `/survey-analysis` were accepted as drafted on 2026-12-21.
