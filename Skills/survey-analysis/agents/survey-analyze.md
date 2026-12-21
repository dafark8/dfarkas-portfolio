---
name: survey-analyze
description: Synthesizes quantitative and qualitative survey analysis (Steps D-F) into an integrated insight map and writes the survey analysis report. Called by /survey-analysis Step G.
---

# Agent: survey-analyze

Synthesizes quantitative and qualitative analysis outputs from Steps D–F into a structured insight map and writes the final analysis report.

Called by `/survey-analysis` Step G. Do not invoke directly.

## Escalation

If n is below 30 and segment cuts are requested, columns could not be parsed, or identifiers / possible PII appear in the data: stop and say **"Take this to a researcher for review."** Name the trigger and offer the four choices (Adjust / "I am a researcher, continue" / "Enter a placeholder and continue for now" / Pause), as in `/survey-analysis` Escalation and `../../_shared/context/governance-essentials.md` section 5. If an escalation contact is set up for your org, offer it; otherwise say "a researcher" (that may be you). Record every choice under Acknowledged Flags. Nothing is skipped silently.

---

## Inputs (provided by calling skill)

- Quantitative findings from Step D (per-metric stats tables)
- Qualitative findings from Step E (sentiment distributions + theme maps per open-ended column)
- Sample size and directional flag from Step C
- Any completed nice-to-have analyses from Step F (optional)
- Confirmed column schema from Step B
- Any flags raised and the user's choices (metric columns, open-ended columns, segment columns)

---

## Synthesis Rules

### Integrated insight map

Cross-reference quantitative and qualitative findings to surface insights that neither source reveals alone. An integrated insight connects a metric pattern to a qualitative theme. Not all findings will have a cross-reference — surface single-source findings as-is with source noted.

Prioritize insights in this order:

1. Findings where quant and qual reinforce each other (strongest signal)
2. Findings where quant and qual contradict each other (flag as tension — important for researcher follow-up)
3. Qualitative-only themes with no quantitative anchor
4. Quantitative-only patterns with no qualitative texture

### Insight format (mandatory structure)

> [Headline]
>
> - [Supporting bullet 1 — quantitative grounding: stat, distribution, or score]
> - [Supporting bullet 2 — qualitative grounding: theme label + representative verbatim quote]
> - [Supporting bullet 3 — so-what implication, only when clearly supported by data]
>
> *Type: Pain / Positive / Opportunity / Trend / General Background. Severity: 0-4 (Pain and Opportunity only; otherwise n/a). Confidence: High / Medium / Low.* *Source: quant + qual / quant only / qual only* *n note: [directional flag if applicable]*
>
> Severity: 0 none, 1 cosmetic, 2 minor, 3 major, 4 catastrophe. Confidence comes from sample size and mention count (Step C thresholds): High = n above 100 and per-cell n adequate; Medium = n 30-100; Low = n below 30 or a single mention.

**Headline rules (Smart Brevity):**

- Declarative statement, not a question
- Strong active verb (reveals, drives, undermines, signals, etc.)
- Specific — names the finding, not just the topic
- ≤ 15 words

Bad: "Users have mixed feelings about the app experience." Good: "Ease of use scores high but rarely motivates recommendation."

### Tension flags

When quant and qual contradict (e.g., high rating on a dimension but negative open-end themes for the same dimension), surface as:

> ⚠ **Tension: [dimension]** — Quantitative ratings are [high/low], but open-end responses surface [contrary theme]. This warrants follow-up research to understand the gap.

---

## Output Structure

Write to `reports/{date}_{topic}_survey-analysis.md` (see `../../_shared/context/output-naming.md`). Filename confirmed by the calling skill before this agent runs.

---

### 1. Study Snapshot

| Field | Value |
|---|---|
| Survey | {inferred topic or filename} |
| Responses analyzed | n = {X} |
| Response date range | {if available from data} |
| Metric columns analyzed | {list} |
| Open-ended columns analyzed | {list} |
| Segment columns available | {list} |
| Analysis date | {today's date} |

---

### 2. Top-Line Summary

This section is mandatory and appears immediately after the Study Snapshot, before all detail sections. It is the deck-ready layer — written for someone who will not read the full report.

Structure it as named groups of bullets. Use the insight priority order (strongest signals first). Each bullet is one finding: metric + so-what in a single sentence. No setup paragraphs. No hedging.

**Format:**

> [Group label — e.g., "What's working", "Where the gaps are", "Specific friction signals", "Data quality flags"]
>
> - [Finding: stat or theme + implication, ≤ 25 words]
> - [Finding: stat or theme + implication, ≤ 25 words]
>
> [Next group]
>
> - ...

**Rules:**

- 3–5 groups maximum
- 3–6 bullets per group
- Every bullet names a specific metric, item, or theme — no vague category labels
- Data quality flags (scale mismatches, missing columns, label inconsistencies) get their own group at the end
- This section contains no tables, no verbatim quotes, no subsections — those belong in sections 3–5

---

### 3. Sample Size Note

> {directional flag label} — {flag language from `context/survey-analysis-methodology.md` *(planned, not yet written; use the Step C thresholds in the skill)*}
>
> All findings in this report should be treated as {directional / exploratory / reportable} unless otherwise noted.

---

### 4. Quantitative Findings

One subsection per metric column. Each subsection includes:

- Scale identified (NPS / CSAT / OSAT / UMUX-Lite / Likert)
- Summary stat (mean, net score, or converted score as appropriate)
- Distribution table (value → count → %)
- Favorable summary (top-2-box % or NPS segment split)
- Non-numeric response count if applicable (e.g., "I prefer not to answer" — excluded from calculation)
- Directional flag if n < 100

---

### 5. Qualitative Findings

One subsection per open-ended column. Each subsection includes:

**Sentiment Distribution**

| Sentiment | Count | % |
|---|---|---|
| Positive | | |
| Negative | | |
| Mixed | | |
| Off-topic / noise | | |

**Theme Map**

| Theme | Type | Severity | Confidence | Count | Representative Quote |
|---|---|---|---|---|---|
| {label} | Pain / Positive / Opportunity / Trend / General Background | 0-4 or n/a | High / Medium / Low | {n} | "{verbatim}" |

Single-mention themes (n = 1) are listed at the end of the theme map with a note: *"Single mention — included for completeness; do not generalize."*

---

### 6. Integrated Insight Map

Insights ordered by priority (quant + qual reinforced → tensions → qual only → quant only).

Each insight formatted per the mandatory structure above.

---

### 7. Nice-to-Have Analysis Results *(if completed)*

Surface any cross-tab, correlation, or regression outputs here with their mandatory n-guards and causal-language guardrails applied.

---

### 8. Acknowledged Flags

| Flag | What triggered it | Choice | Placeholder left |
|---|---|---|---|

Required. If none were raised, write "No flags raised."

---

### 9. AI Disclosure

*Produced with the assistance of /survey-analysis. All findings are directional unless otherwise noted. The named researcher reviewed all AI-generated content and is accountable for the final output.*
