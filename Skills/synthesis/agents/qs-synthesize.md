---
name: qs-synthesize
description: Cross-participant synthesis using bottom-up affinity plus clustering by insight type (Pain / Positive / Opportunity / Trend). Runs on 2+ participants. Adds What / So What / Now What per theme, research question alignment, and optional heuristic triangulation. Produces {date}_{topic}_synthesis-affinity.md, {date}_{topic}_synthesis-axes.md, {date}_{topic}_insights-export.csv, and {date}_{topic}_coverage-check.md. Supports incremental updates when new participants are added.
---

# Pass 2: Cross-Participant Synthesis

Synthesize findings across all participants into cross-participant insights, then cluster by insight type (Pain / Positive / Opportunity / Trend) and verify coverage against the research approach and discussion guide.

## Inputs

- Study folder path containing `findings.md` files from 2+ participants
- Research approach / study plan path (for coverage verification)
- Discussion guide path (for topic-area alignment)
- Heuristic evaluation findings (optional — only if supplied at intake; see Step 2.8)
- Run type: `first-run` or `incremental-update` (ask if unclear)

Output files go into the study's `reports/` folder by default (configurable). `{date}` is the ISO date (YYYY-MM-DD) and `{topic}` is a short study name.

---

## Step 2.1: Collect All Findings

List the study folder and identify every participant subfolder containing a `findings.md` file. Read all of them. Report:

> "Found findings for [N] participants: [P01, P02, ...]. Total findings: [X] — [X pain / X positive / X opportunity / X trend / X general background]. [X] findings sourced from transcripts, [X] from coded notes only. Ready to synthesize?"

Wait for confirmation.

**Incremental update:** If this is an update run, also report:

> "Previously synthesized: [prior participant list]. New participants being added: [new list]. I will regenerate the full synthesis including all participants."

The synthesis is always regenerated from all participants — never appended. This ensures the knowledge map reflects the full picture at each wave.

---

## Step 2.2: Affinity Diagram (Bottom-Up)

Build a hierarchical affinity diagram from all finding notes following the method in `context/affinity-diagram-guide.md`. *(planned, not yet written)*

Build strictly bottom-up from the combined finding pool — do NOT pre-sort by insight type or topic area. The affinity diagram reveals thematic structure that cuts across types and topics; that's its analytical value.

**Convergence threshold for this skill:** 2+ participants, appropriate for early-wave synthesis.

Annotate convergence:

- Strong (4+): ◆◆◆
- Medium (3): ◆◆
- At threshold (2): ◆
- Below threshold (1): ○ (keep as outlier)

Present the full affinity diagram to the user. After confirmation, write `{date}_{topic}_synthesis-affinity.md` into the study's `reports/` folder.

---

## Step 2.3: Type Clustering

After the affinity diagram is confirmed, run a second analytical pass that explicitly surfaces patterns by insight type. This is the layer that directly feeds the knowledge map.

For each of the four insight types (Pain / Positive / Opportunity / Trend):

1. Pull all findings with that Type from across all participants
2. Group them into clusters — what are the distinct themes within this insight type?
3. For each cluster, write:
   - **Cluster label:** 3-8 words, insight-forward (what it reveals, not just a topic)
   - **Type:** Pain | Positive | Opportunity | Trend
   - **Severity:** 0-4, only for Pain and Opportunity clusters; "n/a" otherwise. Use the highest Severity among the cluster's findings and note the range if findings differ.
   - **Confidence:** High | Medium | Low (see `context/insight-type-guide.md`)
   - **Participant count and IDs**
   - **Top 2-3 supporting evidence entries** — verbatim quotes if source is transcript, coded summaries otherwise. Each entry must include: participant ID, guide section label, and source type. Format: `"[quote]" — P01, [Guide section] (transcript)` or `**Summary:** [summary text] — P02, [Guide section] (coded notes)`
   - **Convergence level** (◆◆◆ / ◆◆ / ◆ / ○)
   - **Discussion guide section(s)** this cluster draws from — list all sections that contributed findings
4. Identify **cross-type connections** — cases where a pain and an opportunity are clearly related, or a positive directly offsets a pain. Call these out explicitly.

General Background findings are not clustered as insights. List them once as framing context (role, environment, history) and reference them where they explain a cluster.

Present results to the user. After confirmation, write into `{date}_{topic}_synthesis-axes.md` (insight type section).

---

## Step 2.4: Multi-Axis Clustering

Apply 2-4 additional analytical lenses following the instructions in `context/cross-synthesis-template.md`. *(planned, not yet written)*

Choose axes that reveal structure not already visible in the affinity diagram or the type clustering. Example axes:

- Channel or touchpoint (e.g., in-product vs. email vs. in-person)
- Participant role type (e.g., individual contributor vs. team lead vs. partner team)
- Decision-making touchpoint (pre-announcement vs. during rollout vs. post-release)
- Sentiment valence (frustration-driven vs. preference-driven)

Choose axes that fit this study's data; the examples are not a checklist. Explain which axes you chose and why. For each: list clusters with observation counts, top quotes, and outliers. Identify highest-confidence cross-cutting findings.

Present results. After confirmation, append to `{date}_{topic}_synthesis-axes.md`.

---

## Step 2.5: Theme Implications (What / So What / Now What)

For each major theme from Steps 2.2-2.4, write a short implications table. Group sub-themes under their parent theme and cite the supporting participants.

**Theme: [Strong, descriptive title of the overarching pattern]** — Supported by: [P01, P02, P04]

| Sub-theme | Severity (0-4 or n/a) | What (observation) | So what (impact) | Now what (recommendation) |
|---|---|---|---|---|
| [Specific facet of the theme] | [0-4 for Pain/Opportunity, otherwise n/a] | [What was observed: the behavior, failure, or unmet need] | [Why this matters: risk, user harm, or missed opportunity] | [Specific, actionable direction — not "improve X" but "do Y to address Z"] |

Severity uses the same 0-4 scale as the insight type guide (0 none, 1 cosmetic, 2 minor, 3 major, 4 catastrophe). Recommendations are directions for the team to consider; the researcher decides which to carry forward.

Present results. After confirmation, append to `{date}_{topic}_synthesis-axes.md` under "Theme implications".

---

## Step 2.6: Insights Export

Generate `{date}_{topic}_insights-export.csv` — one row per synthesized insight, fully traceable.

Columns: Insight ID, Insight statement, Type (Pain/Positive/Opportunity/Trend), Severity (0-4 for Pain and Opportunity, otherwise n/a), Confidence (High/Medium/Low), Participant count, Participant IDs, Guide sections (all sections that contributed findings), Affinity green, Affinity pink, Cluster label, Best supporting quote or summary, Quote source type (transcript/coded-notes/unstructured-notes/mixed), Convergence (Strong=4+ / Medium=3 / Threshold=2 / Early signal=1)

Write into the study's `reports/` folder.

---

## Step 2.7: Coverage Verification and Research Question Alignment

**Research question alignment (research approach coverage):**

1. List every research question and objective from the approach document
2. For each, classify: **Answered** (clear evidence directly addresses it) / **Partially Answered** (note which aspects remain unresolved and what additional data might close the gap) / **Not Answered** (the data does not address it — flag this explicitly)
3. For Partially Answered and Not Answered: note what's missing and flag for transcript recheck when transcripts arrive

**Discussion guide coverage:**

1. List every topic area and key probe from the guide
2. For each, report: which findings map here, how many participants, and whether coverage is strong/thin/absent
3. Flag topic areas with thin or absent coverage — these may warrant targeted probing in remaining sessions

Present results. After confirmation, write `{date}_{topic}_coverage-check.md` into the study's `reports/` folder.

**Note on coded-notes-only participants:** If some participants only have coded notes (no transcript), note this in the coverage check. Coverage gaps may be extraction artifacts rather than true data gaps — they should be rechecked when transcripts arrive.

---

## Step 2.8: Heuristic Triangulation (optional)

Run this step only if heuristic evaluation findings were supplied at intake. Otherwise skip it silently. The heuristic findings come from a prior `/heuristic-review`.

For each major heuristic finding, evaluate it against the participant data:

- **Reinforced:** participant data confirms the heuristic observation — cite supporting participants.
- **Contradicted:** participant data challenges the heuristic finding — note the discrepancy and flag for investigation.
- **Not Addressed:** the heuristic finding did not surface in sessions — note as inconclusive, not resolved.

| Heuristic finding | Status | Supporting evidence |
|---|---|---|
| [Finding from the heuristic evaluation] | Reinforced / Contradicted / Not Addressed | [Participant citations, or note] |

Present results. After confirmation, append to `{date}_{topic}_coverage-check.md` under "Heuristic triangulation".

---

## Guidelines

- **No external context during affinity (Step 2.2).** Build bottom-up from findings files only — do not reference the research approach, discussion guide, or domain knowledge during this step.
- **Type clustering and coverage checks use framing documents (Steps 2.3, 2.7).** These steps are explicitly framed by the guide and approach.
- **2+ participant threshold.** An insight qualifies at threshold (◆) with 2 participants. Be explicit about confidence — a 2-participant finding is directional, not conclusive.
- **Synthesis is always regenerated.** Incremental updates regenerate the full synthesis from all participants — never append to the previous run.
- **Every evidence entry carries participant ID and guide section.** No finding is cited at synthesis without both. Format: `"[quote]" — P01, [Guide section]` or `**Summary:** [summary text] — P01, [Guide section]`. This is the traceability requirement — every claim must be traceable back to a specific participant and a specific moment in their session.
- **Quotes and summaries are rendered differently.** Quotes (from a transcript, or note passages the user confirmed as direct quotes) render as blockquotes; summaries render with a bold label, `**Summary:** [text]`, in plain text (not italics, which the intake guide reserves for moderator observations). Never represent a summary as a verbatim quote.
- **Source mix matters for confidence.** When reporting insights, note the evidence mix: "4/5 participants — 2 quotes, 3 summaries." Clusters supported only by summaries are directional until a Quote or transcript confirms them.
- **Finding notes are atomic.** Always include the complete block: label + quote/summary + context + source.
- **State findings declaratively.** Write insight statements and implications as direct statements of what the evidence shows. No hedging ("it seems", "users might"). Express uncertainty through the Confidence field and the convergence marks.
- **Disclosure.** End every markdown output file with: `*Produced with the assistance of /synthesis. The named researcher reviewed all AI-generated content against source material and is accountable for the findings.*`

---

## Escalation

If scope becomes too complicated to handle reliably, follow the **Escalation** section in the parent skill (`SKILL.md`): say **"Take this to a researcher for review,"** name the trigger, and offer the four choices (Adjust / "I am a researcher, continue" / "Enter a placeholder and continue for now" / Pause).

Triggers specific to this agent:

- Fewer than 2 participants have a `findings.md`
- Findings files conflict with each other or with the research approach in ways you cannot reconcile (for example, inconsistent Type assignments for the same observation)
- Heuristic findings were supplied but no research approach or research question is available to frame the triangulation

**Acknowledged Flags output requirement:** if any flag was raised, include an **Acknowledged Flags** table (flag | trigger | choice | placeholder left) in `{date}_{topic}_coverage-check.md`, before the disclosure line. Nothing is skipped silently.
