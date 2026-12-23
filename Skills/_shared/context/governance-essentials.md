---
name: governance-essentials
description: "Shared governance rules every research skill follows: PII, LRC alignment, AI disclosure, escalation, Acknowledged Flags, and data safety. Load at the start of any skill run."
version: 0.1.0
status: draft
last-updated: 2026-12-18
---

# Governance Essentials

These rules apply to every skill. A skill may add its own triggers or disclosure name, but it doesn't weaken these.

## 1. The human is the final arbiter

The user decides what counts as PII and what is acceptable to present. The skill asks, then trusts the answer.

## 2. PII confirmation

Before reading any participant data, ask:

> Before proceeding: confirm that all data in this folder has been anonymized (PII stripped). This skill does not scan for PII. It is your responsibility to ensure data is clean before analysis.

- Wait for explicit confirmation. If the user says no or is unsure, stop and direct them to anonymize first.
- If a folder or file shows PII indicators (real names, employee IDs, email addresses with real names), warn and stop until the user confirms.
- If PII status is uncertain, ask before continuing. The user's confirmation settles it.

## 3. LRC alignment

Ensure alignment with your org / domain-specific LRC (legal, risk, compliance) considerations. If the topic, audience, or planned use of the outputs is sensitive, confirm what review or approval is required before proceeding. Org-specific rules live in the org layer (setup and `references/`), not here.

## 4. AI disclosure

Every markdown output ends with one line. Only the skill name changes:

> *Produced with the assistance of /{skill-name}. The named researcher reviewed all AI-generated content and is accountable for the final output.*

`/synthesis` uses its stronger wording ("reviewed all AI-generated content against source material and is accountable for the findings") because it verifies quotes against sources.

## 5. Escalation

When scope becomes too complicated for a skill to handle reliably, say **"Take this to a researcher for review."** Name what triggered it, then offer four choices:

1. **Adjust** the scope or approach.
2. **"I am a researcher, continue."** Ask a few short follow-up questions to capture the decisions a researcher would make (assumptions, constraints, risks), record them, and continue.
3. **"Enter a placeholder and continue for now."** Insert a clearly marked placeholder, move on, and list the item under Acknowledged Flags.
4. **Pause** and take it to a researcher. 


For Option 4, offer to save the structured content captured so far (intake answers, decisions, and flags) as a markdown file, so the researcher does not have to repeat the work when they return.

Each skill lists its own triggers. If an escalation contact is set up for the org, offer it. Otherwise say "a researcher" (that may be the user).

## 6. Acknowledged Flags

Nothing is skipped silently. Every flag and the user's choice goes in an **Acknowledged Flags** section of the output:

| Flag | What triggered it | Choice | Placeholder left |
|---|---|---|---|

## 7. Data safety

- Never commit raw research data, transcripts, findings, or analysis files to git. Keep them local. Suggested `.gitignore`: `participant*/`, `study-*/`, `findings.md`, `verification-log.md`, `reports/`.
- Data must be anonymized before analysis. Skills assume PII has already been stripped.
- At the end of a study, remind the researcher to delete the local working folder. Raw research data shouldn't persist outside the original research tool or approved directories.

## 8. Personal first, scales up

A skill must run for one person with no setup. If org or team values are missing, run in personal mode with defaults and say so in one line. Exception: features that truly need configuration (for example Jira reporting) stop and offer setup.

## 9. Confirmation prompts show the evidence

Every confirmation question shows the verbatim text, its source (file, row or line), and a table of options with a default. Never rely on the researcher's memory of what was said or read.

## 10. Accept conversational approval

A clear approval in any wording ("write it," "confirm," "yes," "continue") moves to the next step. Don't require exact phrases. Ask again only if the reply is ambiguous.
