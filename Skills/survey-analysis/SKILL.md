---
name: survey-analysis
description: Analyze survey results from a CSV or pasted delimited data. Runs a PII gate, detects columns, checks sample size, computes quantitative stats, themes open-ended responses, and writes an integrated insight report. To design or review a survey instrument, use /survey.
argument-hint: "<path to survey results CSV, or paste delimited data>"
version: 0.1.0
status: draft
last-updated: 2026-12-18
---

Analyze survey results: from a raw CSV to a quantitative summary, a qualitative theme map, and an integrated insight report.

Arguments: $ARGUMENTS

When you reach a PAUSE block: stop, output the pause text to the user, and wait for their reply before continuing.

---

## Use This When / Not For

**Use this when:**
- You have survey results (a CSV file path or pasted delimited data) and want them analyzed
- The user says "analyze this survey," "here are the results," or "I have survey data"

**Not for:**
- Designing or reviewing a survey instrument: to design or review a survey instrument, use `/survey`
- Coded notes or transcripts from interviews (use `/synthesis`)
- Concept test analysis (take to a researcher; concept test support is pending)

---

## Context Loading

Read the project CLAUDE.md for study context, if one exists.

- If present, load `context/survey-analysis-methodology.md` for scale recognition rules, column detection logic, small-n thresholds, and the insight tagging taxonomy. *(planned, not yet written)* Until it is written, use the rules written inline in Steps B-F below.
- If present, load `../_shared/context/governance-essentials.md` for data governance rules; otherwise use the defaults here (see Step A, Escalation, and Data Safety).
- If present, load `../_shared/context/output-naming.md` for the output file naming convention; otherwise use the defaults here (see Output).

None of these files is required. If something is missing, continue in personal mode with the defaults here and say so in one line.

---

## Governance Check

- **LRC alignment:** Ensure alignment with your org / domain-specific LRC (legal, risk, compliance) considerations. If the topic, audience, or planned use of the outputs is sensitive, confirm what review or approval your org requires before proceeding.
- **Participant data:** The PII gate in Step A applies before any data is read. The human is the final arbiter of what counts as PII and what is acceptable to present.

---

## Step A: PII Gate

Follow `../_shared/context/governance-essentials.md` section 2. Before reading any data, ask:

> "Before I analyze this data: confirm that all survey responses have been deidentified. Participant names, emails, and any other direct identifiers must be removed before proceeding. Structural quasi-identifiers (Contact ID, Account ID, Device ID, Contact Date) will be flagged for exclusion. Confirm you want to proceed without these columns in the analysis."

Wait for explicit confirmation. Do not read or process any data file until the user confirms. If they say no or are unsure, stop and direct them to deidentify first. The human is the final arbiter of what counts as PII and what is acceptable to present: if the user confirms the data is acceptable, proceed.

After confirmation, proceed to Step B.

---

## Step B: Column Detection & Schema Confirmation

Read the CSV. Classify every column into one of four types using the rules in `context/survey-analysis-methodology.md` *(planned, not yet written)* (until written, use the descriptions below and your judgment, and show your reasoning in the confirmation table):

| Type | Description |
|---|---|
| Rating/metric | Numeric scale questions: NPS, CSAT, OSAT, UMUX-Lite, satisfaction, ease, agreement |
| Open-ended | Free-text response columns |
| Segment/metadata | Categorical grouping columns (platform, line of business, product type, etc.) |
| Identifier/exclude | Contact IDs, account IDs, dates, weight fields, survey infrastructure columns |

Present a confirmation table to the user:

> Here's how I've classified your survey columns. Confirm or correct before I begin analysis.
>
> | Column Name | Detected Type | Scale / Notes |
> |---|---|---|
> | ... | ... | ... |
>
> To override a column's type, reply with the column name and the correct type. To exclude a column entirely, say "exclude [column name]."

**Wait for confirmation.** Do not proceed until the user confirms or makes corrections.

If columns cannot be parsed (unclear scale, mixed types), list them and ask the user. This is an escalation trigger (see Escalation).

---

## Step C: Sample Size Check

Calculate total n from the confirmed data. Apply the confidence thresholds in `context/survey-analysis-methodology.md` *(planned, not yet written)* (inline defaults below).

**At 95% confidence level:**

- n < 30: All findings are directional only. Flag prominently in the output header and on every quantitative finding.
- n 30-100: Findings are directional. Aggregate results are reportable with caveats; segment-level breakdowns require their own n check per cell.
- n > 100: Aggregate findings are reportable. Segment analyses still require per-cell n checks.

Announce the sample size and directional flag before proceeding:

> Sample: n = {X}. {directional flag language}

---

> **PAUSE: Schema confirmed, sample size flagged.** Confirm you want to proceed with analysis on {X} responses across {Y} rating columns and {Z} open-ended columns.

---

## Step D: Quantitative Analysis

For each confirmed rating/metric column, compute descriptive statistics using scale-aware rules:

- **NPS (0-10):** Promoter (9-10) / Passive (7-8) / Detractor (0-6) split. Net score = % Promoters - % Detractors.
- **CSAT / OSAT (1-5):** Mean, response distribution (count + %), % top-2-box favorable (4-5).
- **UMUX-Lite (1-7):** Mean per item, composite mean, converted 0-100 score: `(Mean - 1) / 6 x 100`.
- **Other Likert:** Mean, distribution, % favorable using a scale-appropriate threshold.

Present results as a structured table per metric. Apply the directional flag from Step C to each finding. Non-numeric responses (e.g., "Prefer not to answer") are counted separately and excluded from calculations.

---

## Step E: Qualitative Analysis

For each confirmed open-ended column, run the following passes:

**Pass 1: Sentiment tagging.** Tag each response as:

- **Positive:** clearly favorable sentiment
- **Negative:** clearly unfavorable sentiment
- **Mixed:** contains both positive and negative elements
- **Off-topic / noise:** not relevant to the product or question asked

Report sentiment distribution (count + %) per open-ended column.

**Pass 2: Thematic clustering.** Build themes bottom-up from response content. Do not impose categories top-down. Give each theme a **Type**, a **Severity**, and a **Confidence**:

- **Type:** one of
  - **Pain:** friction, failure, frustration, unmet need
  - **Positive:** what's working, satisfaction, delight
  - **Opportunity:** user-surfaced improvement idea or unmet expectation
  - **Trend:** repeated behavior, attitude, or language pattern across multiple respondents
  - **General Background:** context that isn't a finding (role, environment, history) but frames the others
- **Severity (0-4):** only for Pain and Opportunity; "n/a" for every other Type. 0 none, 1 cosmetic, 2 minor, 3 major, 4 catastrophe.
- **Confidence (High / Medium / Low):** derived from sample size and mention count using Step C's thresholds. High = n above 100 and per-cell n adequate. Medium = n 30-100. Low = n below 30, or a single mention.

For each theme:
- Theme label (clear, plain language)
- Type, Severity, Confidence
- Count (n mentioning this theme)
- Representative verbatim quote

Minimum threshold to surface a theme: 2+ respondents unless n < 10, in which case 1 is sufficient but must be flagged as a single mention.

---

## Step F: Nice-to-Have Analysis *(on request)*

Surface these analyses only when the user explicitly requests them. Apply n-gating before running.

**Cross-tabulation:** Rating or sentiment breakdown by segment column (e.g., NPS by platform). Flag per-cell n < 10 as too small to interpret.

**Correlation:** Identify which rating columns move together. Present as a correlation matrix with plain-language interpretation. Never imply causation. Flag if n < 30.

**Regression:** Identify which attribute ratings best predict the primary outcome metric (NPS or overall satisfaction). Present as a ranked driver list with coefficient direction. Include a hard caveat that this is directional pattern-finding only, not causal inference. Do not run if n < 50.

---

## Step G: Insight Synthesis & Output *(survey-analyze agent)*

Read `agents/survey-analyze.md` (an instruction file, not a registered subagent) and follow it step by step. Inputs:
- All quantitative findings from Step D
- All qualitative themes and sentiment distributions from Step E
- Sample size and directional flag from Step C
- Any nice-to-have analyses completed in Step F
- The confirmed column schema from Step B
- Any flags raised and the user's choices (for Acknowledged Flags)

The agent synthesizes findings into an integrated insight map and writes the output file.

Each insight is formatted as:

> [Headline: declarative, Smart Brevity, strong verb]
>
> - Supporting bullet 1: quantitative grounding (stat or distribution)
> - Supporting bullet 2: qualitative grounding (theme + verbatim quote)
> - Supporting bullet 3: so-what implication (optional, when clear)
>
> *Type: Pain / Positive / Opportunity / Trend / General Background. Severity: 0-4 or n/a. Confidence: High / Medium / Low.*

**Output structure:**

1. Study snapshot (survey name, n, date range, columns analyzed)
2. Top-line summary
3. Sample size caveat (directional flag, confidence note)
4. Quantitative findings (one section per metric)
5. Qualitative findings (one section per open-ended column: sentiment distribution + theme map)
6. Integrated insight map (cross-cutting insights that connect quant + qual)
7. Nice-to-have results (if completed)
8. Acknowledged Flags
9. AI disclosure

---

## Escalation

If the scope becomes too complicated for this skill to handle reliably, raise a flag: **"Take this to a researcher for review."** Name what triggered it, then offer these choices:

1. **Adjust:** narrow the scope or change the approach.
2. **"I am a researcher, continue":** ask a few short follow-up questions to capture the decisions a researcher would make (assumptions, constraints, risks), record the answers, and continue.
3. **"Enter a placeholder and continue for now":** insert a clearly marked placeholder, move on, and list the item under **Acknowledged Flags**.
4. **Pause:** stop here and take it to a researcher.

If an escalation contact is set up for your org, offer it; otherwise say "a researcher" (that may be you). Nothing is skipped silently.

Triggers for this skill:
- n below 30 and the user asks for segment cuts
- Columns that cannot be parsed or classified (unclear scale, mixed types)
- Identifiers or possible PII found in the data after the PII gate
- A regression or correlation request on n below the minimums in Step F

---

## Output

- `reports/{date}_{topic}_survey-analysis.md`: Survey analysis with study snapshot, top-line summary, sample size caveat, quantitative findings, qualitative theme map, integrated insights, Acknowledged Flags, and AI disclosure

Follows `../_shared/context/output-naming.md` (if present). Infer `{topic}` from the study subject or user's description. Confirm the filename with the user before writing. If a file with that name exists, ask before overwriting. Report the file path when complete.

---

## Data Safety

- Do not commit raw survey data or saved reports to git. Suggested `.gitignore`: `reports/`, any folder holding survey CSVs.
- Data must be anonymized before analysis. This skill does not scan for PII; the user confirms it in Step A.

---

## AI Disclosure

The generated analysis must end with:

*Produced with the assistance of /survey-analysis. All findings are directional unless otherwise noted. The named researcher reviewed all AI-generated content and is accountable for the final output.*
