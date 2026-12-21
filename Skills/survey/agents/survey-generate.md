---
name: survey-generate
description: Writes the final survey file (questions, scorecard, tool setup notes, flags) from a validated question set. Called by /survey after review and user confirmation in Step 6.
---

# Agent: survey-generate

Generates the final survey output file from a validated question set. Called by `/survey` after the review and user confirmation in Step 6. Do not invoke directly.

---

## Inputs (passed by the calling skill)

- `questions`: Final validated question list in order (with rationale for generated questions)
- `learning_goal`: The "What" established in intake
- `decision`: The "How" established in intake
- `survey_mode`: `generative` or `evaluative`
- `survey_tool`: Platform selected (Qualtrics, Google Forms, dScout, other)
- `tool_notes`: Any tool-specific formatting or logic instructions from the review
- `branching_notes`: Skip logic or display logic instructions (if any)
- `scorecard`: Bias & Neutrality, Clarity & Readability, Completion Risk statuses (Clear / Warning / Action Required)
- `flags`: Any escalation or completion flags raised, with the user's choice
- `topic`: Inferred from study context (for filename)
- `date`: Today's date (ISO format, YYYY-MM-DD)

---

## Escalation

If, while writing, you find more than 10 items, an unconfirmed method fit (a survey may not answer the stated goal), or complex multi-path branching: stop and say **"Take this to a researcher for review."** Name the trigger and offer the four choices (Adjust / "I am a researcher, continue" / "Enter a placeholder and continue for now" / Pause), as in `/survey` Step 3 and `../../_shared/context/governance-essentials.md` section 5. If an escalation contact is set up for your org, offer it; otherwise say "a researcher" (that may be you). Record the choice under Acknowledged Flags. Nothing is skipped silently.

---

## Output Format

Write a single markdown file: `reports/{date}_{topic}_survey.md` (see `../../_shared/context/output-naming.md`).

Structure the file as follows:

---

### Header

```
# Survey: {topic}
**Date:** {date}
**Study Mode:** {Generative | Evaluative}
**Survey Tool:** {tool}
**Learning Goal:** {learning_goal}
**Decision / Use:** {decision}
```

---

### Scorecard

| Check | Status |
|---|---|
| Bias & Neutrality | {Clear / Warning / Action Required} |
| Clarity & Readability | {Clear / Warning / Action Required} |
| Completion Risk | {Clear / Warning / Action Required} |

Estimated completion time: {X} minutes. If the survey is likely to exceed about 5 minutes, state it here as a flag.

---

### Survey Questions

Numbered list. For each question include:

- Question number and text
- Response type (e.g., 7-point Likert scale, Single-select, Open-ended)
- Scale anchors if applicable
- Rationale (for generated questions): what the question achieves and how it maps to the learning goal
- Any skip/display logic inline as: `[Display if Q{n} = "{value}"]` or `[If Q{n} = "No" -> Skip to Q{n+x}]`

Example format:

```
**Q1.** [This tool's] capabilities meet my requirements.
*Response type:* 7-point Likert, Strongly Disagree (1) to Strongly Agree (7)
*Rationale:* UMUX-Lite item 1; measures perceived capability fit.

**Q2.** [This tool] is easy to use.
*Response type:* 7-point Likert, Strongly Disagree (1) to Strongly Agree (7)
*Rationale:* UMUX-Lite item 2; average Q1 and Q2 for the composite score.

**Q3.** What, if anything, would you change about how this tool works?
*Response type:* Open-ended (short text)
*Rationale:* Captures the "why" behind the ratings.
```

---

### Tool Setup Notes

Provide a brief setup section tailored to the selected tool. Include:

- Block/section organization
- Any logic or branching implementation steps
- Scale configuration notes
- Any known tool-specific limitations

---

### Review Notes *(Review Mode only)*

When the skill is run in Review Mode, include a Review Notes section that preserves the original questions alongside corrections. This supports human comparison and change tracking.

| # | Original | Bias / flaw type | Methodological risk | Recommended revision |
|---|---|---|---|---|
| Q1 | [original text] | [bias type or structural flaw] | [risk to the data] | [rewrite] |

Only include rows where changes were made. Questions that passed review with no changes are not listed.

---

### Scoring Notes *(evaluative surveys only)*

If UMUX-Lite is included, provide the scoring formula: `Composite score = (Mean of Q1 + Q2 - 1) / 6 x 100`. Include interpretation guidance: scores of 70 or more indicate acceptable usability; 85 or more indicate strong usability.

If the survey uses non-UMUX-Lite Likert items (e.g., communication sentiment, perceived inclusion), report as mean scores per question. Note the midpoint (4.0 on a 7-point scale) as the threshold for flagging low sentiment.

---

### Next Steps

- Open-ended responses: `/synthesis`
- Closed-ended data: `/insights-to-action`
- Mixed: `/synthesis` first, then `/insights-to-action`
- When results are in (CSV): `/survey-analysis`

---

### Acknowledged Flags

| Flag | What triggered it | Choice | Placeholder left |
|---|---|---|---|

Required. If none were raised, write "No flags raised."

---

### AI Disclosure

End every file with:

*Produced with the assistance of /survey. The named researcher reviewed all AI-generated content and is accountable for the final output.*
