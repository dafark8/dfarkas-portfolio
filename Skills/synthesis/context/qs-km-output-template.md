---
name: Knowledge Map Output Template
description: Markdown template for {date}_{topic}_knowledge-map.md written into the study's reports/ folder by qs-knowledge-map. Organizes synthesized findings by insight type (Pain / Positive / Opportunity / Trend), each with Severity and Confidence, mapped to discussion guide topic areas.
---

# Knowledge Map Output Template

Use this exact structure when writing `{date}_{topic}_knowledge-map.md` into the study's `reports/` folder (default).

---

## Template

```
# Knowledge Map: [Study Name]

**Study:** [Study name from research approach]
**Research question:** [Primary research question, verbatim from approach doc]
**Participants:** [N] ([list participant codes]) | [N] transcripts / [N] coded notes only
**Synthesized:** [today's date] | Wave [N]
**Researcher:** [name — researcher fills in]

---

## Wave Summary *(omit on first run)*

> **Wave [N] — [date]. Participants added: [list].**
> **What changed:** [2-4 bullet points — new clusters, clusters that strengthened or weakened, new connections]
> **What held:** [1-2 sentences on stable patterns]

---

## Pain Points

*What is broken, frustrating, or causing negative experiences today.*

### [Discussion Guide Topic Area]

#### [Cluster headline — written as an insight, 5-12 words] ◆◆◆
> "[Verbatim quote from transcript]" — P01, [Guide section]
> "[Verbatim quote from transcript]" — P03, [Guide section]
*Or, when no transcript quote is available:*
> **Summary:** [summary text] — P02, [Guide section]

*[So what: 1-2 sentences on why this pattern matters for the research objectives]*

*[N] participants: [IDs] | Guide sections: [list] | Source: [transcripts / coded notes / mixed]*

**Type:** Pain | **Severity:** [0-4] | **Confidence:** [High / Medium / Low]

---

#### [Cluster headline] ◆◆
> "[Quote or summary]" — P02, [Guide section]

*[So what]*

*[N] participants: [IDs] | Guide sections: [list] | Source: [...]*

**Type:** Pain | **Severity:** [0-4] | **Confidence:** [High / Medium / Low]

---

**Early signals (1 participant — not yet confirmed):**
- "[Finding label]" — P04, [Guide section]: "[brief quote or summary]"

---

### [Next Discussion Guide Topic Area]

*(same structure)*

---

## Positives

*What is working well, valued, or producing a good experience today.*

### [Discussion Guide Topic Area]

#### [Cluster headline] ◆◆◆
> "[Quote or summary]" — P02, [Guide section]
> "[Quote or summary]" — P01, [Guide section]

*[So what]*

*[N] participants: [IDs] | Guide sections: [list] | Source: [...]*

**Type:** Positive | **Severity:** n/a | **Confidence:** [High / Medium / Low]

---

*(continue for all positive clusters)*

---

## Opportunities

*What doesn't exist yet but would address a need, improve the experience, or create new value.*

### [Discussion Guide Topic Area]

#### [Cluster headline] ◆◆
> "[Quote or summary]" — P01, [Guide section]

*[So what]*

*[N] participants: [IDs] | Guide sections: [list] | Source: [...]*

**Type:** Opportunity | **Severity:** [0-4] | **Confidence:** [High / Medium / Low]

---

*(continue for all opportunity clusters)*

---

## Trends

*Patterns of behavior, habits, and recurring practices — how the world currently works.*

### [Discussion Guide Topic Area]

#### [Cluster headline] ◆◆◆
> "[Quote or summary]" — P03, [Guide section]
> "[Quote or summary]" — P02, [Guide section]

*[So what]*

*[N] participants: [IDs] | Guide sections: [list] | Source: [...]*

**Type:** Trend | **Severity:** n/a | **Confidence:** [High / Medium / Low]

---

*(continue for all trend clusters)*

---

## Cross-Type Connections

*Where a pain and an opportunity are directly related, or a positive directly offsets a pain.*

### [Connection headline]
[Pain cluster X] ↔ [Opportunity cluster Y]: [2-3 sentences explaining the relationship and its implication for the research.]

*(continue for each identified connection)*

---

## Discussion Guide Coverage

| Topic Area | Pain | Positive | Opportunity | Trend | Total | Coverage |
|---|---|---|---|---|---|---|
| [Each section label from the guide, one row per section, in guide order] | X | X | X | X | X | Strong / Thin / Absent |
| Uncategorized | X | X | X | X | X | — |

*Thin or absent areas to probe in remaining sessions:*
- [Topic area]: [1 sentence on what's missing and why it matters]

---

## Research Question Alignment

### [Primary research question]
**Status:** Addressed / Partially addressed / Not yet addressed
- [Key finding 1 — cite specific cluster]
- [Key finding 2]
- [Key finding 3]
*Confidence note: [how many participants, transcript vs. coded notes mix, what's pending]*

### [Sub-question 1]
*(same structure)*

---

## Methodology Notes

**Convergence key:**
- ◆◆◆ Strong (4+ participants)
- ◆◆ Medium (3 participants)
- ◆ Threshold (2 participants)
- ○ Early signal (1 participant — listed separately, not elevated to cluster)

**Type / Severity / Confidence key:**
- **Type:** Pain | Positive | Opportunity | Trend. General Background is summarized as framing context, not clustered.
- **Severity (Pain and Opportunity only):** 0 none, 1 cosmetic, 2 minor, 3 major, 4 catastrophe. "n/a" for Positive and Trend.
- **Confidence:** High | Medium | Low (see `context/insight-type-guide.md`).

**Source note:** Findings marked "summary only" are provisional — verbatim quotes will be added when transcripts arrive or when the researcher confirms direct quotes.

**Remaining sessions:** [N] sessions remaining. [Any known gaps to probe.]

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

## Rules

- **The map is regenerated, not appended.** Overwrite the previous version on each update. The wave summary captures the delta.
- **Every evidence entry carries participant ID and guide section.** Format: `"[quote or summary]" — P01, [Guide section]`. No evidence entry is acceptable without both. This is the traceability requirement — every claim in the map must be traceable to a specific participant and a specific point in the session.
- **Verbatim quotes are labeled differently from summaries.** When evidence is a Quote (transcript, or a note passage confirmed as a direct quote), render it in blockquote format. When it is a summary, render it with a bold label in plain text, not italics: **Summary:** [summary text] — P01, [Guide section]. This preserves the evidential distinction in the final output.
- **Cluster headlines are insights, not topics.** "I don't find out about changes until it's too late" — not "Timing of communications."
- **Sort by convergence within each section.** Strongest clusters first. Early signals always last, clearly labeled.
- **Type, Severity and Confidence are mandatory on every cluster.** Severity is 0-4 for Pain and Opportunity, "n/a" otherwise.
- **So what is mandatory.** Every cluster must have a so-what. If you can't write one, the cluster may not be synthesis-ready — flag it.
- **Cross-type connections are named relationships.** Only relationships where the connection itself reveals an insight the individual sections don't.
- **Coverage table is honest.** If a topic area is absent, say so.
- **Acknowledged Flags.** If any escalation flag was raised, include the Acknowledged Flags table before the disclosure line.
- **AI disclosure is required.** The map must end with the disclosure statement verbatim.
