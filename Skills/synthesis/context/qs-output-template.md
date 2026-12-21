---
name: QS Output Template
description: Markdown template for findings.md written into each participant's folder by qs-extract. Every finding carries participant ID, guide section, Type, Severity, Confidence, and source. Only transcript text produces a Quote field.
---

# QS Output Template

Use this exact structure when writing `findings.md` into a participant's folder.

---

## Template

```markdown
# Findings: [Participant Code]

**Participant:** [P-code]
**Session date:** [date if known, otherwise omit]
**Role / participant type:** [role/type if known, otherwise omit]
**Research approach primed:** [Yes / No]
**Discussion guide primed:** [Yes / No — list guide sections if Yes]
**Primary source:** [Transcript | Coded notes | Unstructured notes | Mixed — list all]
**Deduplication:** [N raw observations → N unique findings, N duplicates collapsed]
**Analyzed:** [today's date]

---

### 1. [Short descriptive label]
- **Participant:** [P-code]
- **Guide section:** [Exact section label from the discussion guide, e.g. "Warm Up" | "Topic 1 Current Comms" | "Uncategorized"]
- **Quote:** "[Exact verbatim words — populate from a transcript, or from a note passage the user confirmed is a direct quote]"
  *(Omit this field entirely if the passage is not a verbatim quote)*
- **Summary:** "[Researcher's coded or noted observation — used when the note passage is not a confirmed direct quote, or when the transcript did not capture a verbatim quote for this moment]"
  *(Omit this field if a Quote is present)*
- **Context:** [1-2 sentences: what was being discussed, what prompted this observation]
- **Rationale:** [1-2 sentences: what insight, tension, breakdown, or pattern does this reveal?]
- **Type:** Pain | Positive | Opportunity | Trend | General Background
- **Severity:** [0-4 for Pain and Opportunity only; "n/a" otherwise]
- **Confidence:** High | Medium | Low
- **Source:** [attribution string — see source formats below]

### 2. [Short descriptive label]
- **Participant:** [P-code]
- **Guide section:** [...]
- **Quote / Summary:** [...]
- **Context:** [...]
- **Rationale:** [...]
- **Type:** Pain | Positive | Opportunity | Trend | General Background
- **Severity:** [0-4 or n/a]
- **Confidence:** High | Medium | Low
- **Source:** [...]

*(continue numbering sequentially)*

---

## Summary

**Participant:** [P-code]
**Total findings:** X
**Type breakdown:** X pain / X positive / X opportunity / X trend / X general background
**Source breakdown:** X verbatim quotes (transcript) / X summaries (coded or unstructured notes)
**Guide section coverage:**
| Section | Findings |
|---------|----------|
| [Section label] | X |
| [Section label] | X |
| Uncategorized | X |

---

## Acknowledged Flags

*(Include only if a flag was raised or overridden. Omit this section otherwise.)*

| Flag | Trigger | Choice | Placeholder left |
|---|---|---|---|
| [flag] | [what triggered it] | [Adjust / "I am a researcher, continue" / Placeholder and continue / Pause] | [placeholder text, or "none"] |

---

*Produced with the assistance of /synthesis. The named researcher reviewed all AI-generated content against source material and is accountable for the findings.*
```

---

## Source Attribution Formats

| Scenario | Source field value |
|---|---|
| Transcript only | `transcript, 14:32` |
| Coded notes, summary | `coded-notes (summary), row 7` |
| Coded notes, confirmed direct quote | `coded-notes (quote), row 7` |
| Unstructured notes, summary | `unstructured-notes (summary), mid session` |
| Unstructured notes, confirmed direct quote | `unstructured-notes (quote), mid session` |
| Transcript confirmed by coded notes | `transcript 14:32 + coded-notes (summary) row 7` |
| Unstructured notes confirmed by coded notes | `unstructured-notes, mid session + coded-notes (summary) row 7` |
| Split from a multi-observation row | `coded-notes (summary), row 7 (split)` |

---

## Rules

- **Participant is required on every finding.** The P-code appears both in the file header and on each individual finding. At synthesis, findings are attributed by participant — a finding without a P-code is not usable.
- **Guide section is required on every finding.** Use the exact section label from the discussion guide as confirmed in Step 2. Use "Uncategorized" only when no guide was provided or when the observation genuinely does not map to any section.
- **Quote vs. Summary is mutually exclusive.** A finding has either a Quote or a Summary — never both, never neither. Use Quote when you have the participant's exact words, from a transcript or from a note passage the user confirmed is a direct quote. Use Summary for everything else.
- **Quotes must be verbatim.** Copy exactly from the transcript or the confirmed note passage. Use `...` for omissions. Never paraphrase a quote.
- **Summaries must be grounded.** Do not construct summaries from inference. The summary reflects what was coded or noted — not what the participant "probably meant."
- **Rationale is the "so what."** See `context/rationale-writing-guide.md`. *(planned, not yet written)* Do not restate the quote or context.
- **Type is singular.** One Type per finding. See `context/insight-type-guide.md`.
- **Severity only for Pain and Opportunity.** Use 0-4 (0 none, 1 cosmetic, 2 minor, 3 major, 4 catastrophe). Write "n/a" for every other Type.
- **Confidence on every finding.** High | Medium | Low, per `context/insight-type-guide.md`.
- **Acknowledged Flags.** If any escalation flag was raised, include the Acknowledged Flags table before the disclosure line.
- **Findings are atomic.** Participant, guide section, quote/summary, context, rationale, Type, Severity, Confidence, and source always travel together. Never separate them.
