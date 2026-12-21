---
name: Data Intake Guide
description: Rules for parsing all supported input types in qs-extract — coded CSV (per-participant or study-wide), unstructured notes, raw transcripts, and mixed sources. Includes deduplication rules, verbatim quote policy, and researcher markup conventions (italics, IDEA).
---

# Data Intake Guide

Parsing rules for every input type that `qs-extract` accepts. Read the relevant section for each source type identified in Step 3 of qs-extract.

---

## A. Coded CSV

A spreadsheet export where each row represents one coded observation.

### A.0 Study-Wide vs. Per-Participant File

Coded notes may arrive as:

- **One file per participant** — the file contains only that participant's observations
- **One file for all participants** — a single CSV covering all sessions in the study

**Detecting a study-wide file:** Inspect the metadata columns. If a "Participant", "P#", "Session", or similar column is present with multiple distinct values, it is study-wide.

**Handling a study-wide file:**

1. Confirm the participant column with the user
2. Filter rows to only the current participant's data before parsing
3. Report: "Study-wide coded file detected. Filtering to [P-code] ([N] rows of [total] total). Remaining rows will be available when extracting other participants."
4. Proceed with the filtered row set as if it were a per-participant file

When all participants are ready for synthesis, the study-wide file does not need to be re-parsed — each participant's `findings.md` is the synthesis input. The study-wide CSV is a source file, not a synthesis file.

### A.1 Inspect Before Parsing

Read the first 5 rows and report the structure to the user:

> "The CSV has [N] rows and [N] columns. Headers: [list]. The first data row looks like: [brief summary]. Which column contains the coded observation?"

Do not assume column meanings from headers. Common patterns:

- **Observation column:** "Note", "Observation", "Finding", "Quote", "Coded note", "Comment", "What they said"
- **Code/tag columns:** "Code", "Tag", "Category", "Theme", "Code 1", "Theme 1"
- **Metadata columns:** "Participant", "Session", "Date", "Timestamp", "Question", "Topic", "Section", "Guide section"

### A.2 Confirm Column Mapping

Show your best guess as a table and ask the user to confirm or correct by column:

| Column | Proposed role | Sample value (row 1) |
|---|---|---|
| [column name] | Primary observation (required) / Existing code or tag (optional, preserve if present) / Metadata for enrichment (participant ID, guide section, timestamp) / Ignore | [value] |

Reply "yes" to accept, or name the columns to change.

If researcher-applied codes exist, map common codes to insight Types — but never override the agent's independent judgment:

- "pain point", "friction", "issue", "frustration" → **Pain**
- "positive", "strength", "what works", "delight" → **Positive**
- "opportunity", "recommendation", "what would help", "wish" → **Opportunity**
- "pattern", "habit", "recurring", "trend", "behavior" → **Trend**
- "background", "context", "role", "environment" → **General Background**

If a "Guide section" or "Question" column exists, use it to pre-populate the Guide section field on each finding — but verify it against the discussion guide structure confirmed in Step 2 of qs-extract.

### A.3 Row Handling

**Include:** Rows with substantive observations (more than 5 words, or researcher-coded even if brief).

**Skip:** Blank rows; metadata/header rows; notes like "end of session", "technical issue", "need to follow up".

**Flag (don't skip):** Observations under 5 words; rows that appear to be interviewer questions rather than participant observations; rows with conflicting multi-column content.

If more than 15% of rows are skipped or flagged, pause and show the user the skipped rows before continuing.

### A.4 Multi-Code Rows

If a row has multiple codes on the same observation, use the primary code and note secondary codes in the context field.

If a row contains clearly distinct observations merged into one cell (semicolons, line breaks, "and also"), split into separate findings and note "(split from row [N])" in the source field.

### A.5 Coded Notes: Summary by Default, Quote on Confirmation

Coded notes produce a Summary by default. When a row contains text in quotation marks, ask the user whether it is a direct quote (closed captions or verbatim note-taker capture) or the note-taker's wording of a broader sentiment. Confirmed direct quotes produce a Quote. See Section F for the full policy, including the 3-answer session-level override.

Source format: `coded-notes (summary), row [N]` or `coded-notes (quote), row [N]`

Also apply Section G (italics, IDEA) before extracting.

### A.6 Report Before Extracting

> "Parsed [N] rows for [P-code]. [N] with substantive observations, [N] skipped, [N] flagged. [N] quoted passages need direct-quote confirmation; all other rows treated as summaries. [N] italic/IDEA rows logged as researcher markup. Proceeding to extract."

---

## B. Unstructured Notes

Free-form text without a row-per-observation structure — paragraph notes, bullet notes, raw session observations, or exported meeting notes.

### B.1 Read the Full Document

Read the complete file before extracting anything. Note:

- Overall length and density
- Whether the notes follow rough chronological order (most common) or topical order
- Whether the note-taker included direct quotes, paraphrases, or their own interpretations
- Any structural signals: headers, separators, timestamps, question numbers, guide section labels

If guide section labels or question numbers appear in the notes, use them to pre-populate the Guide section field on each finding.

### B.2 Segment Into Candidate Observations

Segment the text into discrete observations — moments where a distinct point is made. Criteria for a segment boundary:

- Topic shift (participant moves to a different subject)
- Evaluative shift (moves from describing to assessing, or vice versa)
- Clear quote starts/ends
- New paragraph or bullet (soft signal, not a hard rule)

Do not force one-observation-per-bullet. A dense paragraph may yield multiple findings; a long anecdote may be one.

### B.3 Handle Ambiguous Passages

Passages too brief, incomplete, or ambiguous to extract cleanly:

- Extract as a low-confidence finding, note what context would resolve the ambiguity
- Do not skip — surface to the researcher who may remember session context

Passages clearly in the interviewer's voice ("I should probe on this", "interesting"):

- Skip — not participant observations
- Note in the verification log if they point to questions worth probing in remaining sessions

### B.4 Unstructured Notes: Summary by Default, Quote on Confirmation

Unstructured notes produce a Summary by default. When a passage is in quotation marks, ask the user whether it is a direct quote (closed captions or verbatim note-taker capture) or the note-taker's wording of a broader sentiment. Confirmed direct quotes produce a Quote. See Section F.

Source format: `unstructured-notes (summary), [early/mid/late session or section header if present]` or `unstructured-notes (quote), [location]`

Also apply Section G (italics, IDEA) before extracting.

### B.5 Report Before Extracting

> "Read [N]-word notes document for [P-code]. Identified approximately [N] candidate observations. [N] quoted passages need direct-quote confirmation; all other observations treated as summaries. [N] italic/IDEA passages logged as researcher markup. Proceeding to extract."

---

## C. Transcript

A verbatim record of the session.

### C.1 Transcripts Are the Default Source of Verbatim Quotes

Text extracted directly from a transcript produces a verbatim Quote without confirmation. Notes can also produce Quotes, but only after the user confirms the passage is a direct quote. See Section F.

### C.2 Extraction Process

Key rules:

- Verbatim quotes only — use `...` for omissions, never paraphrase
- Preserve hedges, qualifiers, and emotional language
- One finding per distinct observation — split compound quotes. Split at sentence boundaries. Never end a quote mid-sentence.
- Source: `transcript, [timestamp or line number]`
- Present findings in transcript order

### C.3 Guide Section Alignment

If the transcript includes section headers, guide question numbers, or timestamps that map to session phases, use them to pre-populate the Guide section field. Otherwise, infer from content.

---

## D. Mixed Sources

When a participant has more than one source file:

1. Identify the primary source (transcript > coded CSV > unstructured notes)
2. Parse each source independently into a candidate list (do not merge yet)
3. Deduplicate across sources following qs-extract Step 4B
4. Extract findings from the merged, deduplicated candidate list
5. In the verification pass, note which findings came from which source(s)

**Source attribution for merged findings:**

- Confirmed by both transcript and coded notes: `transcript [timestamp] + coded-notes ([summary|quote]) row [N]`
- From transcript only: `transcript, [timestamp]`
- From coded notes only (no transcript confirmation): `coded-notes ([summary|quote]), row [N]`
- From unstructured notes only: `unstructured-notes ([summary|quote]), [location]`

**Report format for mixed sources:**

> "Parsed [N] sources for [P-code]: [types]. After deduplication: [N] unique findings from [N] raw candidates. Proceeding to extract."

---

## E. Verification by Input Type

Run the verification pass appropriate to the input type(s) used.

### E.1 Transcript as Primary

Full quote verification:

- Confirm each quote exists verbatim in the source transcript
- Paraphrases: flag and provide actual wording
- NOT FOUND: mark and remove from findings
- Check for contradictions within the session
- Flag single-mention or ambiguous findings as low-confidence

### E.2 Coded CSV as Primary (No Transcript)

- **Coding consistency check:** Scan for Type inconsistencies — findings given the same Type that seem substantively different, or findings that seem to belong to a different Type. Flag and suggest corrections.
- **Completeness check:** Flag if more than 10% of rows were skipped.
- **Low-confidence flags:** Flag findings where the coded note is too brief or ambiguous to be usable at synthesis.
- **Quote status:** List every note-based Quote as awaiting transcript verification.

### E.3 Unstructured Notes as Primary (No Transcript)

- **Segmentation review:** Confirm each finding represents one distinct observation. Flag any that merged two separate points.
- **Fabrication check:** Confirm no finding contains invented or inferred language not in the source. Flag any finding where the rationale does more work than the source supports.
- **Low-confidence flags:** Flag findings based on brief or ambiguous passages.
- **Quote status:** List every note-based Quote as awaiting transcript verification.

### E.4 Mixed Sources

Run the primary source verification. Additionally:

- Flag any finding sourced from a secondary source only as provisional until the primary source confirms it
- Note the source attribution for every finding in the verification log

---

## F. Verbatim Quote Policy

**A Quote is either transcript text or a note passage the user confirms is a direct quote. Everything else is a Summary.**

| Source | Quote field | Condition |
|---|---|---|
| Transcript | ✅ Allowed | Verbatim record of the participant's words |
| Coded notes | ⚠️ Qualify | Quote only if the user confirms the passage is a direct quote; otherwise Summary |
| Unstructured notes | ⚠️ Qualify | Same |

### F.1 The Qualifying Question

When coded or unstructured notes contain text in quotation marks, ask once per quoted passage:

> "[Row N / location] reads: *'[passage]'*. Is this a direct quote (closed captions or verbatim capture by the note-taker), or the note-taker's wording of a broader sentiment?"

| Answer | Result |
|---|---|
| Direct quote | Quote. Trusted as a Quote with no extra tag. |
| Sentiment / paraphrase | Summary |

Unquoted note text stays a Summary. Do not ask about it.

### F.2 Session-Level Override

Track answers per session. A session is one Claude conversation. Closing Claude or opening a new terminal or window starts a new session, even on the same day.

- After **3 consistent answers** in the session (all direct quote, or all sentiment), apply that answer to the remaining quoted passages in this and later files in the session without asking.
- Tell the user once when the override kicks in: "Last 3 quoted passages were [direct quotes / sentiment]. Applying that to the rest of this session, across files and participants. Say 'ask again' to turn it off."
- One answer that breaks the pattern, or the user saying "ask again," resets the count and the system asks per quote again.
- The override never carries into a new session. Ask again at the first quoted passage, because the note-taker, the file, or the context may have shifted.

### F.3 Transcript Upgrade

When a transcript arrives for a participant, the source upgrade step attempts to find and verify the actual verbatim wording of every note-based Quote. Wording that differs from the transcript is replaced with the transcript wording.

**Why this matters:** Verbatim quotes carry the highest evidential weight at synthesis and in the knowledge map. The Quote/Summary label is the researcher's call, and the qualifying question is how the system gets that call instead of guessing. The distinction must be preserved throughout the pipeline.

---

## G. Researcher Markup Conventions

Note-takers often use formatting and shorthand to mark text that is not participant data. Treat these as descriptive signals, not prescriptive rules.

### G.1 Italics

Italicized text in notes is often (not always) a **moderator observation**: the researcher's read on what's happening in the session.

- Do not extract italicized text as a participant finding, Quote, Want, or Need.
- Log it as researcher markup (see G.3).
- Use it as a hint about how synthesis might be structured: moments of tension, hesitation, workarounds, or emerging patterns the moderator noticed.
- Because "often, not always" applies, confirm on first use in a file. Show each italic passage verbatim with its row or line, then a table (default: moderator observation):

  | Row | Passage | Treat as | Confirm |
  |---|---|---|---|
  | [row] | *[italic text]* | Moderator observation (default) / Participant emphasis | Yes / No |

  If the user says italics mean something else in this file (for example, emphasis in a participant quote), follow that for the file.
- Exception: italics inside a confirmed direct Quote are emphasis, not markup.

### G.2 IDEA

`IDEA` is shorthand for **the team's idea** (a solution, feature, or direction raised by the researcher or observers).

- Never extract an IDEA as a participant Want or Need, even when it sits next to a participant observation.
- If an IDEA appears to respond to something the participant said, log that link. Do not merge the two.
- Log it as researcher markup (see G.3).

### G.3 Logging and Use

Log every italic and IDEA passage in the verification log under **Researcher Markup**, with:

| Field | Content |
|---|---|
| Type | Moderator observation / Team idea |
| Source | File and location (row, line, or section) |
| Text | The passage, as written |
| Linked finding | Finding ID if it sits beside a participant observation, otherwise none |

At synthesis, offer this log as candidate themes and structure ideas. It is descriptive input that can suggest groupings or open questions. It is not evidence, and it does not change a finding's Type or confidence.
