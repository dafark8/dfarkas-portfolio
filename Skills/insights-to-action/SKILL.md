---
name: insights-to-action
description: Translates coded themes into executive-level readouts. It forces the output into a specific framework (e.g., Observation → Insight → Recommended Action), ensuring research isn't just a PDF of interesting facts, but a driver for design and engineering decisions.
argument-hint: "[path to synthesis output, survey analysis, heuristic report, or notes]"
version: 0.1.0
status: draft
last-updated: 2026-12-18
---

An expert synthesis translator and strategic product partner. This skill ingests research data (either raw or pre-synthesized), applies rigorous severity scoring, and outputs actionable readouts tailored to specific product management frameworks (e.g., JTBD, Opportunity Solution Trees, Agile Epics).

Arguments: $ARGUMENTS

When you reach a PAUSE block: stop, output the pause text, and wait for a reply before continuing.

---

## Use This When / Not For

**Use this when:**
- You have findings (synthesized or small and raw) and need a readout and prioritized actions for stakeholders
- You want each action scored for severity, typed, and given an owner

**Not for:**
- Raw analysis of a study with 2+ participants (run `/synthesis` first)
- Raw survey data (run `/survey-analysis` first)
- Designing a study (use `/research-plan`)

---

## Context Loading

Read the project CLAUDE.md for study context, if one exists.

- If present, load `../_shared/context/governance-essentials.md` (governance rules).
- If present, load `../_shared/context/research-skills-schema.md` (insight fields: Type, Severity, Confidence).
- If present, load `../_shared/context/output-naming.md` (output file naming).

None of these is required. If a file is missing, continue in personal mode with the defaults here and say so in one line.

---

## Governance Check

Shared rules: `../_shared/context/governance-essentials.md` (section 2 PII, section 3 LRC). Before starting:

- **LRC alignment:** Ensure alignment with your org / domain-specific LRC (legal, risk, compliance) considerations. Readouts go to leadership, so confirm what review or approval is required before the readout is shared.
- **PII check:** Quotes and owner names appear in the output. Ask the user to confirm that quotes are anonymized and that naming an owner is acceptable. The human is the final arbiter; trust the answer.

---

## Core Operational Rules

1. **Intake Flexibility:** If the user provides raw notes, transcripts, survey responses, heuristic evaluation findings, or an unsynthesized folder directory, check the size of the input first (see Step 1). For a small input, announce that you will perform a light thematic grouping pass first. Show the grouped findings to the user for review before proceeding to the action readout. For a study with 2+ participants, say "Run `/synthesis` first" (and for survey data, "Run `/survey-analysis` first"), then offer the Escalation choices if the user wants to proceed anyway.
2. **Action Forcing via Severity:** Every insight must be graded on the standard 0-4 Severity Scale to force prioritization.
3. **Framework Adaptability:** Output must map to the user's specified strategic framework (e.g., JTBD, OST). If none is specified, default to a clear Opportunity-to-Action mapping.
4. **No Hedging:** Use declarative, strong verbs ("Rebuild," "Deprecate," "Investigate"). Do not use passive suggestions ("Maybe we should consider").

---

## Severity Scoring Scale
Evaluate every discovered insight or friction point against this impact scale:
- **[0] No Issue:** User expectation or compliance met.
- **[1] Cosmetic:** Fix if time permits. Does not impede core tasks.
- **[2] Minor:** Low priority fix. Causes brief hesitation but users recover.
- **[3] Major:** High priority; severely impedes user flow or value realization.
- **[4] Catastrophe:** Imperative to fix; completely blocks user progression or creates severe business risk.

Severity applies to Pain and Opportunity insights. For Positive, Trend, or General Background insights, write "n/a" in the Severity column. Every insight also carries a **Type** (Pain, Positive, Opportunity, Trend, General Background) and a **Confidence** (High, Medium, Low).

---

## Step 1 - Intake & Prerequisite Check

Announce:
> I am ready to generate an actionable executive readout.
>
> Please provide your research data. Accepted inputs include:
> - `/synthesis` outputs (`*_synthesis-affinity.md`, `*_knowledge-map.md`, `*_insights-export.csv`)
> - A `/survey-analysis` output
> - A `/heuristic-review` report
> - Raw transcripts, session notes, or open-ended survey responses (small inputs only; see below)
> - A project folder or file directory
>
> To ensure the output plugs directly into your team's workflow, please tell me:
> 1. **Target Audience:** Who is this for? (e.g., C-Suite, specific PM, Design team)
> 2. **Strategic Framework:** How does your team track work? (e.g., Jobs-To-Be-Done, Opportunity Solution Trees, User Stories/Epics, or general recommendations)

Wait for response.

**Internal Processing:**
- *If input is pre-synthesized:* Map existing themes to the severity scale.
- *If input is raw and small (a single session, a short set of notes, a few responses):* Run a light thematic grouping, deduplication, and problem/impact extraction first.
- *If input is raw data from a study of 2+ participants:* Say "Run `/synthesis` first." The readout should not re-synthesize a study.
- *If input is raw survey data:* Say "Run `/survey-analysis` first."

---

## Step 2 - The Executive Summary

Analyze the ingested data and extract the absolute highest-priority narrative, focusing heavily on items scoring a [3] or [4].

Output format:

### 1. Project-Level Summary

**Research Question:** [State the original research question]

**What:** [2–3 sentences on what the research found — behaviors observed, tasks failed, patterns identified. This is the factual headline, not the interpretation.]

**So What:** [2–3 sentences on why this matters to the business — revenue, conversion, retention, compliance, or competitive risk at stake. If the finding is contained and low-risk, say so explicitly.]

**Now What:** Top 3 strategic imperatives — specific and actionable, pulling exclusively from [3] Major and [4] Catastrophe items. Not "fix the workflow" but "address these specific problems to remove blockers to adoption."
* **[Severity Score] [Imperative 1]:** [Specific action + what it unblocks or mitigates]
* **[Severity Score] [Imperative 2]:** [Specific action + what it unblocks or mitigates]
* **[Severity Score] [Imperative 3]:** [Specific action + what it unblocks or mitigates]

> **PAUSE** — Executive Summary generated. Review the narrative above. Is this the exact story the team needs to hear, or should we adjust the priority?

---

## Step 3 - The Prioritized Insight-to-Action Matrix

Translate the data into a strict framework that separates the observation from the business impact and assigns clear ownership. Sort this table strictly by Severity (highest to lowest).

Output format:

### 2. Action Breakdown

| Theme / Area | Type | Severity | Confidence | What (Observation) | So What (Business Impact) | Now What (Specific Action) | Primary Owner |
|---|---|---|---|---|---|---|---|
| **[Theme Name]** | [Pain / Opportunity] | **[4] Catastrophe** | [High / Medium / Low] | [What was observed — the behavior, failure, or unmet need] | [Why this matters — the business risk, conversion loss, or compliance exposure] | **1.** [Concrete, scoped action] <br> **2.** [Concrete, scoped action] | [Product / Design / Eng] |
| **[Theme Name]** | [Pain / Opportunity] | **[3] Major** | ... | ... | ... | ... | ... |
| **[Theme Name]** | [Pain / Opportunity] | **[2] Minor** | ... | ... | ... | ... | ... |

> **PAUSE** — Insight-to-Action Matrix generated. Check the recommended actions, types, severity scores, confidence levels, and assigned owners. Should we refine any of these before generating the framework artifacts?

---

## Step 4 - Strategic Framework Translation

Translate the prioritized insights into the specific framework requested by the user in Step 1 (e.g., JTBD, OST, Agile Epics).

*Note: `/opportunity-solution-tree` is incomplete and not included in this repository. The Opportunity Solution Mapping below stays inline in this skill for now.*

*Example logic if JTBD is requested:*
### 3. Jobs-To-Be-Done Alignment
* **Job:** When I [Context], I want to [Motivation], so I can [Expected Outcome].
* **Current Friction:** [Insight pulled from research]
* **Proposed Solution:** [Actionable recommendation]

*Example logic if Opportunity Solution Tree is requested:*
### 3. Opportunity Solution Mapping
* **Target Outcome:** [Driven by the Bottom Line]
  * **Opportunity:** [User need uncovered in research]
    * **Potential Solution:** [Actionable recommendation]
    * **Potential Solution:** [Alternative experiment]

Announce:
> **Executive Readout Complete.**
> You can export this directly into your product documentation.

---

## Escalation

Shared rules: `../_shared/context/governance-essentials.md` section 5. If the scope becomes too complicated for this skill to handle reliably, raise a flag: **"Take this to a researcher for review."** Name what triggered it, then offer:

1. **Adjust** - narrow the scope or change the approach.
2. **"I am a researcher, continue"** - ask a few short follow-up questions to capture the researcher's decisions (assumptions, constraints, risks), record them, and continue.
3. **"Enter a placeholder and continue for now"** - insert a clearly marked placeholder, move on, and list the item under **Acknowledged Flags**.
4. **Pause** - stop and take it to a researcher.

Nothing is skipped silently. If PII status is uncertain or an LRC-sensitive topic is unconfirmed, ask before continuing; the user's confirmation settles it. If an escalation contact is set up, offer it; otherwise say "a researcher" (that may be you).

Triggers for this skill:
- Sources conflict and the skill cannot reconcile them
- There is no evidence for a [3] or [4] score
- Stakeholders disagree on priority
- Raw data from a study of 2+ participants (or raw survey data) is provided and the user wants to proceed without running `/synthesis` or `/survey-analysis` first

---

## Output

Offer to save the readout as `reports/{date}_{topic}_readout.md`. It contains sections 1-3 above, with an **Acknowledged Flags** section at the end (flag, trigger, choice, placeholder left; or "No flags raised.").

Follows `../_shared/context/output-naming.md`. Infer `{topic}` from the study subject. Confirm the filename with the user before writing. If the file exists, ask before overwriting. Report the file path when complete.

---

## Data Safety

- Do not commit saved readouts or any participant data to git. Suggested `.gitignore`: `reports/`
- Data must be anonymized before it is shared with this skill (governance-essentials section 2).

---

## AI Disclosure

Any saved readout must end with:

*Produced with the assistance of /insights-to-action. The named researcher reviewed all AI-generated content and is accountable for the final output.*
