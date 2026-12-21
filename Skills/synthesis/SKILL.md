---
name: synthesis
description: >
  Qualitative synthesis pipeline for IDI and contextual inquiry studies. Accepts coded notes
  (CSV) as a primary input when transcripts are not yet available, and layers in transcripts
  when they arrive. Produces a living knowledge map organized by pain points, positives,
  opportunities, and trends across all participants. Optionally maps findings to a blueprint
  instead, when the user supplies one. Three-pass workflow with gates between
  each pass. Use when the user mentions coded notes, knowledge mapping, qualitative synthesis,
  IDI analysis, pain points, opportunities, trends, affinity diagram, blueprint mapping, or says "run synthesis."
argument-hint: "[path to participant folder or study folder]"
version: 0.1.0
status: draft
last-updated: 2026-12-18
---

Qualitative synthesis pipeline for IDI and contextual inquiry research — from individual coded notes (and/or transcripts) to a cross-participant knowledge map organized by pain points, positives, opportunities, and trends.

This skill is built on verbatim grounding, bottom-up affinity, and verification checks, and extends them for:
- **Coded notes as primary input** — works before transcripts arrive
- **Explicit insight types** — every finding gets a **Type** (Pain / Positive / Opportunity / Trend / General Background), a **Severity** (0-4, Pain and Opportunity only) and a **Confidence** (High / Medium / Low)
- **Lower convergence threshold** — runs on 2+ participants, appropriate for early/incremental waves
- **Living knowledge map** — a single document updated incrementally as sessions are added
- **Discussion guide alignment** — findings map to discussion guide topic areas, not just the research brief
- **Optional blueprint mapping** — Pass 3 can map findings to a blueprint or process map when you supply one

Arguments: $ARGUMENTS

When you reach a PAUSE block: stop, output the pause text to the user, and wait for their reply before continuing.

---

## Use This When / Not For

**Use this when:**
- You have coded notes or transcripts (or both) from 2+ participants
- You want a cross-participant synthesis and a knowledge map (or a blueprint map)

**Not for:**
- Survey analysis (use `/survey`)
- Concept test analysis (take to a researcher; concept test support is pending)
- Fewer than 2 participants (see Escalation)

---

## Context Loading

Read the project CLAUDE.md for study context, if one exists.

- If present, load `../_shared/context/output-naming.md` for the output file naming convention; otherwise use the defaults in this skill (see Output Naming).
- If present, load `../_shared/context/governance-essentials.md` for data governance rules; otherwise use the defaults in this skill (see Data Safety).
- If `references/org-acronyms.md` is present and your org setup says to use it, load it for org-wide acronym definitions. If it is absent, skip it silently. (`references/org-acronyms.example.md` shows the format.)
- Load the project's `context/acronyms.md` if it exists (domain-specific acronyms for this study).

None of these files is required. If something is missing, continue in personal mode with the defaults here and say so in one line.

---

## Startup: PII Confirmation

Every time this skill is invoked, before doing any work, ask:

> **"Before proceeding: confirm that all coded notes and transcripts in this folder have been anonymized (PII stripped). This skill does not scan for PII — it is your responsibility to ensure data is clean before analysis. Participant names, emails, roles, and team identifiers must be replaced with participant codes (P01, P02, etc.)."**

**Wait for explicit confirmation.** Do not read any data file until the user confirms. If they say no or are unsure, stop and direct them to anonymize first. The human is the final arbiter of what counts as PII and what is acceptable to present: if the user confirms the data is acceptable, proceed; if they are unsure, stop and direct them to anonymize first.

This check runs once per session. If the user returns to add more participants or continue a subsequent pass, the check runs again at startup.

---

## Study Setup (first run only)

On first invocation for a study, show one table and ask the user to fill the gaps. Fill "Already supplied" from arguments or earlier context; don't re-ask for it.

| # | Item | Already supplied | Need from you | Options |
|---|---|---|---|---|
| 1 | **Research approach / study plan path** — strongly recommended. Provides the research questions, objectives, participant types, and hypotheses that frame extraction. | [path or none] | [path] | Path / "none" |
| 2 | **Discussion guide path** — strongly recommended. The topic areas in the guide become the section structure for the knowledge map. | [path or none] | [path] | Path / "none" |
| 3 | **Study folder path** — where participant folders live and where synthesis outputs will be written. | [path or none] | [path] | Path |
| 4 | **Blueprint or process map path** — optional. Only needed if you want Pass 3 to map findings to a blueprint instead of producing a knowledge map. | [path or none] | [path or skip] | Path / "none" (knowledge map) |
| 5 | **Heuristic evaluation findings** — optional. If you ran a heuristic evaluation (see `/heuristic-review`), supply it and the synthesis will flag where participant data reinforces or contradicts it. | [path or none] | [path or skip] | Path / "none" |

If any document was already provided, confirm you've read it and summarize the study in 2 sentences before proceeding. Wait for the user to confirm before starting extraction.

---

## Pass 1 — Extract Findings (qs-extract)

Read `agents/qs-extract.md` (an instruction file, not a registered subagent) and follow it step by step. Inputs:
- The participant folder path (from $ARGUMENTS or ask the user)
- All data files available for this participant (coded CSV, unstructured notes, transcript, or any combination)
- The research approach path (if available)
- The discussion guide path (if available)

That file will:
1. Classify the available data files by input type (coded CSV / unstructured notes / transcript / mixed)
2. Parse each source and extract structured findings (label, quote or summary, context, rationale, source)
3. Assign each finding a **Type** (Pain / Positive / Opportunity / Trend / General Background), a **Severity** (0-4, Pain and Opportunity only; otherwise n/a) and a **Confidence** (High / Medium / Low)
4. Align each finding to a discussion guide section (dynamically read from the guide)
5. Run acronym check — ask user to define and classify any unknown acronyms
6. Present findings for researcher review
7. Run verification pass (adapted to the input type(s) used)
8. Write `findings.md` + `verification-log.md` into the participant folder

---

> **PAUSE — Pass 1 complete.**
> Extraction is done for this participant. To extract another participant, provide the next folder path. When you are ready to synthesize across participants, say **"ready for synthesis."**
> Note: synthesis runs on 2+ participants — you do not need to wait for all sessions.

---

## Pass 2 — Cross-Participant Synthesis (qs-synthesize)

Only proceed when the user explicitly says "ready for synthesis" or equivalent. A plain "continue" or "confirm" counts.

Read `agents/qs-synthesize.md` (an instruction file, not a registered subagent) and follow it step by step. Inputs:
- The study folder path containing all participant `findings.md` files
- The research approach path (for verification check)
- The discussion guide path (for topic-area alignment)
- The heuristic findings (if supplied at setup)
- Whether this is a first run or an update to existing synthesis (incremental wave)

That file will:
1. Collect all participant findings (minimum 2 participants)
2. Build a bottom-up affinity diagram (method in `context/affinity-diagram-guide.md` *(planned, not yet written)*; until then, group bottom-up from the finding notes)
3. Run type clustering: group findings by insight type (Pain / Positive / Opportunity / Trend) and identify patterns within each
4. Run multi-axis clustering for highest-confidence cross-cutting themes
5. Write What / So What / Now What for each theme, with Severity
6. Export flat CSV for Google Sheets
7. Verification check: assess research question and discussion guide coverage (Answered / Partially Answered / Not Answered)
8. If heuristic findings were supplied: triangulate (Reinforced / Contradicted / Not Addressed)
9. Write `{date}_{topic}_synthesis-affinity.md`, `{date}_{topic}_synthesis-axes.md`, `{date}_{topic}_insights-export.csv`, `{date}_{topic}_coverage-check.md`

---

> **PAUSE — Pass 2 complete.**
> Synthesis is done. To run Pass 3, say **"ready to map."** If you supplied a blueprint path, the map will be a blueprint map; otherwise it will be the knowledge map.
> To add more participants later and update the synthesis, provide new participant folders and say **"add participants."**

---

## Pass 3 — Map

Only proceed when the user explicitly says "ready to map" or equivalent. A plain "continue" or "confirm" counts.

Pass 3 has two branches. **Default: knowledge map.** Use the blueprint branch only when the user supplied a blueprint or process map path.

### Branch A (default) — Knowledge Map (qs-knowledge-map)

Read `agents/qs-knowledge-map.md` (an instruction file, not a registered subagent) and follow it step by step. Inputs:
- The study folder path (containing the synthesis files from Pass 2)
- Whether this is a first-run map or an update to an existing map

That file will:
1. Organize all synthesized findings into four sections: Pain Points / Positives / Opportunities / Trends (General Background findings are summarized as framing context)
2. Within each section, map findings to discussion guide topic areas
3. Surface convergence counts, Severity and Confidence per theme
4. Identify which discussion guide topic areas are data-rich vs. thin
5. Write or update `{date}_{topic}_knowledge-map.md` into the study's `reports/` folder (default)

### Branch B (only when a blueprint path is supplied) — Blueprint Map

Provide the study folder path (containing the synthesis files from Pass 2) and the blueprint/process map path (required). The blueprint pass will:
1. Map each synthesized finding or cluster to the relevant blueprint steps
2. Identify structural gaps (blueprint steps with no findings) and hot spots (dense clusters of findings)
3. Note reframing observations the blueprint reveals
4. Write `{date}_{topic}_blueprint-reframe.md` into the study's `reports/` folder (default)

Detailed agent instructions for this branch are planned in `references/gap-context-layer.md` *(not yet written)*. Until then, follow the four steps above and confirm the output with the user.

Escalation applies to both branches. If no blueprint path is given, run Branch A.

---

## Incremental Updates

This skill supports adding participants mid-study without restarting:

- **"Add participant [folder]"** → Run Pass 1 on the new folder, then say "update synthesis" to re-run Pass 2 and Pass 3 on all participants including the new one
- **"Transcript arrived for [participant]"** or **"Richer data available for [participant]"** → Re-run Pass 1 on that folder with the new source — agent upgrades coded summaries to verbatim quotes where possible and flags any contradictions
- **"Update synthesis"** → Re-run Pass 2 + Pass 3 with all current findings files. The map is regenerated, not appended.

---

## Entry Points

- **"Extract findings from [participant folder]"** → Start at Pass 1
- **"Ready for synthesis"** (with 2+ findings files) → Start at Pass 2
- **"Ready to map"** (with existing synthesis) → Start at Pass 3 (knowledge map, or blueprint map if a blueprint path was supplied)
- **"Run the full pipeline on [study folder]"** → All passes with gates
- **"Add participant [folder]"** → Incremental Pass 1 only
- **"Update synthesis"** → Incremental Pass 2 + Pass 3

---

## Escalation

If the scope becomes too complicated for this skill to handle reliably, raise a flag: **"Take this to a researcher for review."** Name what triggered it, then offer these choices:

1. **Adjust** — narrow the scope or change the approach.
2. **"I am a researcher, continue"** — ask a few short follow-up questions to capture the decisions a researcher would make (assumptions, constraints, risks), record the answers, and continue.
3. **"Enter a placeholder and continue for now"** — insert a clearly marked placeholder, move to the next phase or section, and list the item under **Acknowledged Flags** in the output document so it isn't forgotten.
4. **Pause** — stop here and take it to a researcher.

Nothing is skipped silently. Every flag and the user's choice is recorded in an **Acknowledged Flags** section of the output document (flag, what triggered it, choice, any placeholder left). If PII status is uncertain or an LRC-sensitive topic is unconfirmed, ask before continuing; the user's confirmation settles it (the human is the final arbiter). If an escalation contact is set up for your org, offer it; otherwise say "a researcher" (that may be you).

Examples for this skill:
- Fewer than 2 participants are available for synthesis
- Coded notes and transcripts conflict in ways the skill cannot reconcile
- The data touches sensitive topics the skill cannot handle reliably

---

## Output Naming

Study-level outputs follow `reports/{date}_{topic}_{type}.md`. Participant-level working files (`findings.md`, `verification-log.md`) keep short fixed names inside each participant folder.

If any flag was raised or overridden, include an **Acknowledged Flags** section in the output document (flag · what triggered it · choice · placeholder left).

---

## Data Safety

- **LRC alignment:** Ensure alignment with your org / domain-specific LRC (legal, risk, compliance) considerations. If the topic, audience, or planned use of the outputs is sensitive, confirm what review or approval your org requires before proceeding.
- **NEVER commit coded notes, findings, transcripts, or analysis files to git.** All data lives locally only.
- **Data must be anonymized before analysis.** The skill assumes PII has already been stripped.
- **If pointed at a folder containing PII indicators** (real names, employee IDs, email addresses with real names), warn the user and stop.
- **Data retention:** At the end of the study, remind the researcher to delete their local working folder. Raw research data should not persist outside the original research tool.
- **AI disclosure:** All markdown output files must end with: `*Produced with the assistance of /synthesis. The named researcher reviewed all AI-generated content against source material and is accountable for the findings.*`

Recommended `.gitignore` patterns for the researcher's workspace:
```
participant*/
study-*/
findings.md
verification-log.md
reports/
```
