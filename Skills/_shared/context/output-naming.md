---
name: output-naming
description: Shared file-naming convention for study-level outputs from all research skills. Load when writing any report, plan, knowledge map, or export.
version: 0.1.0
status: draft
last-updated: 2026-12-18
---

# Output Naming

Every skill writes study-level outputs the same way, so files sort by date and are easy to find.

## The pattern

`{date}_{topic}_{type}.md`

| Part | Rule | Example |
|---|---|---|
| `{date}` | ISO date, `YYYY-MM-DD`, first so files sort by time | `2026-12-04` |
| `{topic}` | Short study or subject name. Lowercase, words joined by hyphens | `checkout-flow` |
| `{type}` | What the file is (table below) | `survey` |

Full example: `2026-12-04_checkout-flow_survey.md`

## Default folder

`reports/` inside the study folder. The setup can change it. If the folder doesn't exist, create it and say so.

## Type names

Plain names only. No phase or pass numbers (for example, no `phase3a`).

| Skill | Types |
|---|---|
| `/research-plan` | `research-plan`, `research-brief-check` |
| `/discussion-guide` | `discussion-guide` |
| `/survey` | `survey`, `survey-analysis` |
| `/concept-test` (pending skill) | `concept-test` (`.html` and `.md`) |
| `/synthesis` | `synthesis-affinity`, `synthesis-axes`, `insights-export` (`.csv`), `coverage-check`, `knowledge-map`, `blueprint-reframe` |
| `/jira-board-summary` (local only) | `board-summary` |
| `/jira-research-overlap` (local only) | `research-overlap` |
| `/heuristic-review` | `heuristic-report` (`.md`) |
| `/heuristic-report` | `heuristic-report` (`.html`), `heuristic-findings` (`.csv`) |
| `/quant-qual-triangulator` | `triangulation` |
| `/insights-to-action` | `readout` |

## Exceptions

- **Participant-level working files** keep short fixed names inside each participant folder (`findings.md`, `verification-log.md`). The folder already says who and when.
- **Exports that are not markdown** keep the same pattern with their own extension (for example `.csv`, `.html`).

## If a file with that name exists

Don't overwrite silently. Ask the user whether to replace it or save a new copy with `-v2` added before the type (for example `2026-12-04_checkout-flow_v2_survey.md`).

## Flags in the file

If any flag was raised or overridden during the run, the output includes an **Acknowledged Flags** section (see `governance-essentials.md`).
