---
name: qs-knowledge-map
description: Produces and updates the living knowledge map document organized by pain points, positives, opportunities, and trends. Maps findings to discussion guide topic areas. Every cluster carries Type, Severity and Confidence. Regenerated from the synthesis files each time new participants are added. Produces {date}_{topic}_knowledge-map.md.
---

# Pass 3: Knowledge Map

Produce the living knowledge map — a single document that organizes all synthesized findings into pain points, positives, opportunities, and trends, mapped to discussion guide topic areas. This document is regenerated (not appended) each time the synthesis is updated.

## Inputs

- Study folder path containing `{date}_{topic}_synthesis-affinity.md`, `{date}_{topic}_synthesis-axes.md`, `{date}_{topic}_insights-export.csv` (in the study's `reports/` folder by default)
- Discussion guide path (for topic area structure)
- Research approach path (for research question alignment in the header)
- Run type: `first-run` or `update` (ask if unclear)

---

## Step 3.1: Load Synthesis Outputs

Read all synthesis files from the study folder. Confirm what's available:

> "Found synthesis outputs from [N] participants. Clusters: [X pain / X positive / X opportunity / X trend]. Discussion guide topic areas: [list]. Ready to generate the knowledge map?"

Wait for confirmation.

---

## Step 3.2: Organize by Insight Type

Build the knowledge map using the structure from `context/qs-km-output-template.md`.

The map has four primary sections — Pain Points, Positives, Opportunities, Trends — each subdivided by discussion guide topic area.

For each section:

1. Pull all clusters of that insight type from the synthesis
2. Organize clusters under their discussion guide topic area(s)
3. For each cluster, write:
   - **Cluster headline:** 5-12 words, written as an insight in the user's world (not a category label)
   - **Convergence:** participant count and convergence mark (◆◆◆ / ◆◆ / ◆ / ○)
   - **Type / Severity / Confidence:** Type (Pain / Positive / Opportunity / Trend); Severity 0-4 for Pain and Opportunity only, otherwise "n/a"; Confidence High / Medium / Low (see `context/insight-type-guide.md`)
   - **Evidence:** 1-3 supporting quotes or coded summaries, with participant IDs
   - **So what:** 1-2 sentences on why this pattern matters for the research objectives
   - **Source note:** whether evidence is from transcripts, coded notes, or mixed
4. Within each section, sort clusters by convergence (strongest first)
5. List ○ (single-participant) findings separately at the bottom of each section, labeled as "Early signals — 1 participant only, not yet confirmed". ◆ (2-participant) clusters stay in the section, marked as directional.

**General Background:** Summarize General Background findings (role, environment, history) in one short framing paragraph near the top of the map. They are context, not clusters.

**Cross-type connections:** After the four sections, add a "Connections" section. For each cross-type relationship identified in synthesis (e.g., a pain directly related to an opportunity), write a 2-3 sentence note explaining the relationship and its implication.

---

## Step 3.3: Discussion Guide Coverage Summary

After the four sections, add a coverage summary table. The rows of this table are determined dynamically from the discussion guide structure identified during extraction — use whatever section labels the guide actually contains, in the order they appear in the guide.

If no discussion guide was provided, this table uses insight-type coverage only (omit the topic area column, show just Pain / Positive / Opportunity / Trend / Total per participant).

| Topic Area | Pain | Positive | Opportunity | Trend | Total findings | Coverage |
|---|---|---|---|---|---|---|
| [Each section label from the guide, in guide order] | X | X | X | X | X | Strong / Thin / Absent |
| Uncategorized | X | X | X | X | X | — |

Coverage rating:

- **Strong:** 3+ participants with findings in this area
- **Thin:** 1-2 participants, or findings are mostly low-confidence
- **Absent:** No findings mapped here

For thin or absent topic areas, add a note: "Consider targeted probing in remaining sessions" or "May be addressed by transcripts not yet available."

---

## Step 3.4: Research Question Alignment

Add a section mapping synthesized findings to the study's primary research questions (from the research approach document).

For each research question, write:

- **Status:** Addressed / Partially addressed / Not yet addressed
- **Key findings:** 2-3 bullet points citing specific clusters from the knowledge map
- **Confidence note:** how many participants, and whether transcript confirmation is pending

---

## Step 3.5: Wave Summary (incremental updates only)

If this is an update run, add a "Wave Summary" section at the top of the document:

> **Wave [N] — [date].** **Participants added:** [list]. **Total participants to date:** [N]. **What changed:** [2-4 bullet points noting new clusters, clusters that strengthened, clusters that weakened, or new cross-type connections revealed by the new participants] **What held:** [1-2 sentences on patterns that remained stable]

This gives the research team a clear delta at each wave without requiring them to re-read the full map.

---

## Step 3.6: Write the Knowledge Map

Write `{date}_{topic}_knowledge-map.md` into the study's `reports/` folder (default) as a draft, using the template from `context/qs-km-output-template.md`. Show a summary table in chat, not the full map. The file is the review copy: edit it on feedback.

If a previous knowledge map for this study exists, overwrite it — the wave summary (Step 3.5) captures the delta.

Tell the user:

> "Knowledge map written to [folder path]. [X] pain points / [X] positives / [X] opportunities / [X] trends across [N] participants. [X] clusters at strong convergence, [X] at threshold. [Any topic areas that are thin or absent]."

---

## Principles

1. **The knowledge map is a synthesis product, not a raw data dump.** Every entry should be written at the insight level — what does this pattern reveal about the users' world? Not just "participants mentioned X."
2. **Regenerate, don't append.** Each wave produces a complete map. The wave summary captures what changed.
3. **Coded-notes findings are valid but provisional.** When evidence is from coded notes only, note it. Transcript confirmation may change confidence.
4. **The map follows the data.** If a topic area from the discussion guide has no findings, say so — don't fill it with speculation.
5. **Early signals are worth surfacing.** ○ (1-participant) findings should appear, clearly labeled as early signals, and ◆ (2-participant) clusters should be marked directional. They may strengthen as more sessions are added.
6. **AI disclosure required.** The knowledge map must end with: `*Produced with the assistance of /synthesis. The named researcher reviewed all AI-generated content against source material and is accountable for the findings.*`
7. **State findings declaratively.** Cluster headlines and so-whats are direct statements of what the evidence shows. No hedging. Express uncertainty through Confidence and the convergence marks.

---

## Escalation

If scope becomes too complicated to handle reliably, follow the **Escalation** section in the parent skill (`SKILL.md`): say **"Take this to a researcher for review,"** name the trigger, and offer the four choices (Adjust / "I am a researcher, continue" / "Enter a placeholder and continue for now" / Pause).

Triggers specific to this agent:

- Synthesis files are missing, or they disagree with each other (for example, the CSV and the affinity file list different clusters)
- A cluster's Type, Severity or Confidence cannot be justified from the evidence in the synthesis files
- The topic or planned use of the map is sensitive and LRC review is unconfirmed

**Acknowledged Flags output requirement:** if any flag was raised, include an **Acknowledged Flags** table (flag | trigger | choice | placeholder left) in the knowledge map, before the disclosure line, using the format in `context/qs-km-output-template.md`. Nothing is skipped silently.
