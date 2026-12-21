---
name: Acronym Handling Guide
description: Rules for detecting, classifying, and storing acronym definitions encountered during qualitative synthesis. Applies to all qs-* agents.
---

# Acronym Handling Guide

Qualitative research data in organizational contexts is dense with acronyms. This guide defines how to handle unknown acronyms at every stage of the pipeline.

---

## When to Trigger

Flag an acronym when:

- It appears in coded notes, a transcript, a discussion guide, or a research approach document
- It has not been previously defined in `references/org-acronyms.md` (if that file is present) or the project's acronym file (if it exists)
- It is not an obvious English abbreviation (e.g., "FYI", "ASAP", "TBD")

Do not interrupt extraction to ask about every acronym. Collect unknowns first, then ask in a single batch at the end of the step where they appear.

---

## How to Ask

At the end of any step where unknown acronyms are encountered, pause and present them as a single list:

> "I encountered [N] unfamiliar acronyms in this data. For each one, please provide the definition and tell me whether it's **org-wide** (used across your organization broadly) or **domain-specific** (specific to this study, product area, or team):
>
> 1. [ACRONYM] — definition? org-wide or domain-specific?
> 2. [ACRONYM] — definition? org-wide or domain-specific? ..."

Wait for the user's response before continuing.

**Never block on missing files.** If `references/org-acronyms.md` is not present (personal or team use), skip it silently. If the project's `context/acronyms.md` does not exist either, go straight to the batch-ask above.

---

## Where to Store Definitions

Org-wide acronyms → append to `references/org-acronyms.md` only if that file is present (it is loaded only when an org setup says so). If it is absent, store them in the project's acronym file below instead.

Format:

```
| ACRONYM | Full form | Brief description (1 sentence) |
```

**Domain-specific acronyms** → append to the project's acronym file. The project acronym file lives at:

```
[project folder]/context/acronyms.md
```

If that file does not exist yet, create it using this header:

```
# Project Acronyms: [Study Name]

Domain-specific acronyms for this study. Added incrementally as they are encountered.

| Acronym | Full form | Description |
|---------|-----------|-------------|
```

---

## At Synthesis and Map Stages

Before running Pass 2 (synthesis) or Pass 3 (knowledge map), check that all acronyms in the collected findings files are resolved. If any unresolved acronyms appear in findings, pause and ask before proceeding — synthesis quality degrades when cluster labels or quotes contain undefined terms.

---

## Using Known Acronyms

When an acronym has a definition in any available file:

- Use the full form on first mention in any output document, with the acronym in parentheses: "Service Level Objective (SLO)"
- Use the acronym freely in subsequent mentions within the same document
- Never silently expand an acronym without confirming the definition — expansion errors are harder to catch than the original acronym

---

## Disambiguation

If the same acronym appears in both the org-wide and project dictionaries with different meanings, flag the conflict to the user before using it:

> "I see [ACRONYM] defined as '[meaning A]' in the org dictionary and '[meaning B]' in the project dictionary. Which meaning applies in this context?"
