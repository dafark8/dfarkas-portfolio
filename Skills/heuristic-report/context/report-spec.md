---
name: heuristic-report-spec
description: HTML and CSV specification for /heuristic-report, including the multi-date mode (date switcher, Trends view, EVALUATIONS data block). Load when generating or rebuilding a heuristic report.
version: 0.1.0
status: draft
last-updated: 2026-12-18
---

# Heuristic Report Specification

Two artifacts: a self-contained HTML report and a findings CSV. Two modes: **single-evaluation** and **multi-date**.

## 1. CSV specification

### Column order (final)

Original columns first, in the same order as the baseline file. Then the re-evaluation columns, as in the Filament Dashboard v2 CSV. Then the Type and Confidence columns at the END.

**First evaluation (9 columns).** The re-evaluation columns are omitted:

```csv
Category,Issue ID,Supporting Heuristic,Severity,What,So What,Now What,Type,Confidence
```

**Re-evaluation (14 columns):**

```csv
Category,Issue ID,Supporting Heuristic,Severity,What,So What,Now What,Version,First Seen,Status,v1 Severity,Change Note,Type,Confidence
```

Why this order: old CSVs stay joinable on the first seven columns, and spreadsheet formulas that point at columns A to G keep working. New columns only ever append. The Filament Dashboard v2 CSV (`filament-dashboard-heuristic-findings-v2-2026-12-07.csv`) uses the first 12 of these 14 columns; Type and Confidence are appended after them.

### Field rules

* **Category:** `Perception`, `Comprehension`, or `Operation`. For cross-category issues, use the primary category. The Category column, not the Issue ID, carries the category.
* **Issue ID:** a short letter prefix plus a number, unpadded (`C1`, `O4`, `R1`). First-pass findings use P / C / O by category. Later findings use any new letter (by batch or theme) and the next number. IDs are never reused or renamed. All prior IDs are preserved. Origin is in First Seen. The join key between evaluations is the Issue ID.
* **Supporting Heuristic:** the Nielsen and/or Covert codes (for example `NN2 / AC: Communicative`).
* **Severity:** integer only (`0` to `4`). No brackets, no labels. For Open items it is the current severity. For Fixed and Withdrawn items it is the severity before the fix. Leave empty for Positive findings.
* **What / So What / Now What:** plain text. Wrap in double quotes if the field contains commas. No markdown inside field values.
* **Version:** the evaluation the row belongs to (for example `v2`).
* **First Seen:** the evaluation where the Issue ID first appeared (for example `v1`).
* **Status:** `Open`, `Fixed`, or `Withdrawn`, as in the Filament v2 CSV. The evaluation write-up can use six statuses (Open / Fixed / Withdrawn / New / Changed / Unchanged); the CSV carries only the first three, and New, Changed, and Unchanged show up in First Seen and Change Note.
* **v1 Severity:** the severity in the baseline (first) evaluation. Empty for findings first seen later.
* **Change Note:** short text on what changed (for example "Severity lowered 2 -> 1", or the fix date). Empty if nothing changed.
* **Type:** `Pain`, `Positive`, `Opportunity`, or `General Background`.
* **Confidence:** `High`, `Medium`, or `Low`.
* Sort rows: Open items first, then Fixed, then Withdrawn; within each group by Severity descending (4 to 0), then Category (Perception, Comprehension, Operation). This is the order in the Filament v2 CSV. For a first evaluation, sort by Severity then Category only.
* One row per finding.
* **No disclosure line.** A CSV cannot carry a footer, so the CSV is exempt from the AI disclosure (an intentional exception, like the Jira Board Summary). The run summary says so.

See `../examples/sample-findings.csv.md` for the old 7-column sample.

## 2. HTML specification

One standalone `.html` file. No external files except the two Google Fonts stylesheets. Semantic markup, vanilla JavaScript inline, no build step.

### Fonts and icons

* `Roboto` (weights 300, 400, 500, 700) and `Material Symbols Outlined`, both from the Google Fonts CDN.
* **Needs internet for fonts.** Offline, text falls back to the system sans-serif font (`font-family: 'Roboto', sans-serif`), and icon names may show as plain words in place of icons. The report stays readable.

### Color tokens (Material Design 3)

Define as CSS custom properties on `:root`.

| Token | Value |
|---|---|
| `--primary` / `--on-primary` | `#0061A4` / `#FFFFFF` |
| `--primary-container` / `--on-primary-container` | `#D1E4FF` / `#001D36` |
| `--secondary` / `--secondary-container` | `#535F70` / `#D7E3F7` |
| `--surface` | `#F8F9FA` |
| `--surface-variant` / `--on-surface-variant` | `#E1E2EC` / `#44474E` |
| `--on-surface` | `#1A1C1E` |
| `--outline` / `--outline-variant` | `#74777F` / `#C4C6D0` |
| `--error` (severity 3 to 4) | `#BA1A1A`; container `#FFDAD7`; on-container `#410002` |
| `--warning` (severity 1 to 2) | `#795500`; container `#FFDF9E`; on-container `#261900` |
| `--neutral-container` / `--on-neutral-container` | `#E2E2EC` / `#191A23` |

Trend chart series (color plus a distinct marker shape, so color is not the only cue): Perception `#2a78d6` circle, Comprehension `#eb6834` square, Operation `#1baf7a` diamond.

### Layout (both modes)

* **Top app bar:** an icon, the title "Heuristic Evaluation", and a right-hand block with the project name, the target, and the evaluation date.
* **Hero:** subtitle (Evaluator and Framework), headline (finding counts), a row of **grade cards**, and a row of stat chips (counts by severity, plus Resolved and New when comparing).
* **Grade cards** (one each for Perception, Comprehension, Operation): a large letter grade (A to F with plus and minus), the category name, and a one-line primary driver. In a comparison, show the prior grade beside the category name. Label the grades "evaluator's judgment, not a calibrated score."
* **Tabs:** Summary / Perception / Comprehension / Operation. Each category tab shows its count. Vanilla JavaScript switches panels. Use `role="tablist"`, `role="tab"`, `role="tabpanel"`, and `aria-selected`.
* **Summary tab:** the Recommended Priority Order banner, an Open Findings overview (one card per category listing ID badge and short text), any extra blocks (tables or banners), and a Severity Reference table.
* **Finding cards** (rounded corners, 12px or 24px, subtle elevation or outline): a header with the Issue ID badge (colored by severity), a title, and chips for severity, Status, and a "NEW" label; a body with three columns **What**, **So What**, **Now What**, each with a Material Symbol (`search`, `trending_down`, `build`); an optional comparison note; and a footer of heuristic tags (for example `NN6 — Recognition rather than Recall`, `AC: Findable`). Cards for Fixed or Withdrawn findings render visually muted.
* **Type and Confidence** (new): show as two small chips on each card, next to the severity chip. Hide the severity chip for Positive findings.
* **Footer:** the disclosure line (see below). The Filament Dashboard report has no footer; this is an addition.
* Responsive: the three-column What / So What / Now What collapses to one column at 600px.

### Single-evaluation mode

Everything above, for one evaluation. No date switcher, no Trends view. Data can be inlined directly, or placed in an `EVALUATIONS` array with one object (recommended, so the file can be upgraded to multi-date later by adding blocks).

### Multi-date mode

Built from the Filament Dashboard report (`filament-dashboard-heuristic-report.html`, in the `filament-dashboard` project). Structure, rendering, and hover behavior confirmed against that file.

**Principles**

* One self-contained HTML file. Data lives in one JavaScript constant, `EVALUATIONS`, an array with **one object per dated evaluation, oldest first**. Adding a new version means adding one block.
* Above the data, keep a comment titled "HOW TO ADD A NEW EVALUATION" with these steps:
  1. Copy the last object in `EVALUATIONS` and change `id` (YYYY-MM-DD), `label`, `grades`, `chips`, `priority`, `overview`, `categories` (findings), `highlights`, and the summary extras.
  2. Keep Issue IDs stable: reuse an ID when it is the same finding as in an earlier evaluation.
  3. Add a `flow` block (what was resolved, new, or carried since the previous evaluation).
  4. The date switcher, the Trends chart, and the grade cards update automatically from this list.
  Grades use letters A+ to F. The chart plots them on a 4-point scale (A+ 4.3, A 4.0, A- 3.7, B+ 3.3, B 3.0, B- 2.7, C+ 2.3, C 2.0, C- 1.7, D+ 1.3, D 1.0, D- 0.7, F 0).

**View switcher**

* A navigation bar labelled "View" with one button per view: **Trends** first, then one button per evaluation, **newest first** (button label = date, sub-label = `label`).
* Routing by URL hash: `#trends` (also the default when the hash is empty or unknown), `#YYYY-MM-DD` (that evaluation, Summary tab), `#YYYY-MM-DD/perception` (or `comprehension`, `operation`, `summary`). Changing the hash re-renders the page and scrolls to the top. The page title updates per view.
* The app bar's right-hand block shows the current view (for Trends: project and "Trends, N evaluations"; for a date: that evaluation's `headerRight` lines).

**Trends view** (default landing page)

* Hero: "Parent view, N evaluations, first date to last date"; headline "Change over time: X up, Y flat, Z down" (counting categories whose grade moved between the first and latest evaluation); a short note.
* **Grade by category:** one card per category with the first grade, an arrow, the latest grade, a change word (Improved / No change / Declined), and a list of every evaluation's date, grade, and note.
* **Line chart** of grade by category over time (inline SVG; points placed by evaluation date; legend with marker shapes), with a "View as table" disclosure.
* **"How to read this"** caution box, filled from the latest evaluation's `trendCaveats`.
* **"What changed under the grades":** a table from the latest evaluation's `flow` (rows of step, count, detail), then a box explaining why the open count moved as it did (`flow.rationale`).
* **Key improvements and risks by evaluation:** one card per evaluation, each with an improvements column and a risks column; Issue ID badges link to the finding in that evaluation.
* **Chart tooltip:** each chart point is focusable. On hover or keyboard focus, a small dark tooltip (`role="status"`, max width 260px, clamped inside the chart) shows the category and letter grade, the evaluation date, and that grade's `note`. It hides on mouse-leave and blur.
* **Hero note:** one or two plain sentences under the headline that say what the movement means. In the Filament report this text is written into the page code. In this spec it should come from a data field (`heroNote`, see schema) so a new evaluation can change it.
* **Summary extras:** a `table` extra renders a section header (`title`, `sub`) and a delta table (`cols`, `rows`; columns listed in `numCols` are right-aligned; a row with `total` is emphasized). A `banner` extra renders a section header, then a boxed callout with an icon, a `heading`, and a numbered list of `items`. `where: "before"` places the extra above the Severity Reference; any other value places it after the overview.

**Open question:** should the Trends "improvements and risks" cards and the grade-card date lists flip to newest first, to match the switcher? Today they run oldest first. The chart x-axis stays oldest on the left either way. Not decided.

**Per-evaluation view:** hero, grade cards, stat chips, tabs, finding cards, as in the layout section above. In a comparison, each finding card shows its Status chip, and a note beginning "vs v1".

### The `EVALUATIONS` data schema

Field names are taken from the Filament Dashboard report. Each array element has:

| Field | Holds |
|---|---|
| `id` | Evaluation date, `YYYY-MM-DD`. Also the hash route and the join key for the chart |
| `label` | Short version label (for example "Baseline (v1)", "v2") |
| `headerRight` | Two lines for the app bar: project and target; date and framework |
| `subtitle` | Evaluator and Framework line |
| `headline` | One-line counts |
| `grades` | Per category (`Perception`, `Comprehension`, `Operation`): `letter`, `note` (primary driver), and `prior` (the earlier grade, in a comparison) |
| `chips` | Stat chips: `icon` (Material Symbol name), `n`, `label` |
| `overview` | Per category: a list of `{ sev, id, text }` for the Summary tab |
| `sevRef` | Severity reference rows: `[css class, label, meaning]` |
| `categories` | Per category: `title`, `intro`, and `findings` |
| `categories.<cat>.findings[]` | `id`, `sev`, `title`, `status` (Open / Fixed / Withdrawn; used in comparisons), `newLabel` (for example "NEW"), `what`, `sowhat`, `nowwhat`, `tags` (heuristic labels), `note` (comparison note) |
| `summary` | `priorityTitle`, `prioritySub`, `priority` (ordered list of HTML strings), `overviewTitle`, `overviewSub`, `extras` |
| `summary.extras[]` | Optional blocks: `type` (`table` or `banner`), `where` (`before` or after the overview), `title`, `sub`. Table: `cols`, `numCols` (indexes of numeric columns), `rows` (each `{ cells, total? }`). Banner: `icon` (Material Symbol name), `heading`, `items` (list of strings) |
| `flow` | For comparisons: `sub`, `rows` (`{ label, n, detail }`, optional `total`), `rationale` (list of strings) |
| `trendCaveats` | List of strings for the "How to read this" box (read from the latest evaluation) |
| `heroNote` | One or two sentences for the Trends hero note (read from the latest evaluation). Proposed; the Filament report hard-codes this text |
| `highlights` | `improvementsTitle`, `risksTitle`, `improvements[]` and `risks[]`, each with `text`, `why`, and for linked items `ids`, `sev`, `cat` (the first evaluation uses `meta` and `tag` on improvements) |

**Proposed additions** (not in the Filament report;): on each finding, `type` (Pain / Positive / Opportunity / General Background) and `confidence` (High / Medium / Low); on each evaluation, `evaluatorNote` (the "Evaluator and limits" text) and `method` (what was walked and not tested). Show both in the Summary tab.

### Frozen copies

When a report is rebuilt (a new version added or the template changed), first keep the previous file as a frozen copy with its date in the name (for example `{name}-report-v1-{date}.html`). Never overwrite a prior report. The rebuilt file keeps the base name.

### Footer and disclosure

End every HTML report with a footer containing the disclosure line:

> *Produced with the assistance of /heuristic-report. The named researcher reviewed all AI-generated content and is accountable for the final output.*

### File names

`reports/{date}_{topic}_heuristic-report.html` and `reports/{date}_{topic}_heuristic-findings.csv`. Existing projects keep their own names (the Filament Dashboard files, for example, use `filament-dashboard-heuristic-report.html` and dated `-v2-2026-12-07` copies).
