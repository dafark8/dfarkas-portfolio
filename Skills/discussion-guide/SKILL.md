---
name: discussion-guide
description: Draft a lean session guide for qualitative research (in-depth interviews with a contextual-inquiry subtype, concept testing, usability testing) from a template. Runs a length and usability gate before presenting. Can be called from /research-plan or used on its own.
argument-hint: "<method, research question, participant profile, session length>"
version: 0.1.0
status: draft
last-updated: 2026-12-18
---

Draft a discussion (moderator) guide the researcher can use in one sitting. Lean first; depth only on request.

Arguments: $ARGUMENTS

When you reach a PAUSE block: stop, output the pause text to the user, and wait for their reply before continuing.

---

## Use This When / Not For

**Use this when:**
- You need a session guide for interviews (including contextual inquiry), concept tests, or usability tests
- `/research-plan` hands off with pre-filled fields

**Not for:**
- Survey instruments (use `/survey`)
- Study planning: phase, method, research question (use `/research-plan`)
- Analyzing sessions (use `/synthesis`; concept test analysis support is pending, so take it to a researcher)

---

## Context Loading

Read the project CLAUDE.md for study context, if one exists.

- Load `context/discussion-guide-template.md` (the guide structure).
- If present, load `../_shared/context/governance-essentials.md`, `../_shared/context/output-naming.md`, and `../_shared/context/research-skills-schema.md` (method catalog, which is a living list).
- If called from `/research-plan`, or given a plan file, extract Study Name, Researcher, Method, Research Question, Participant profile, and any `## Concept Testing Inputs` or `## Usability Test Inputs`. Confirm rather than re-ask.

None of these is required. If something is missing, continue in personal mode and say so in one line.

---

## Governance Check

Shared rules: `../_shared/context/governance-essentials.md`.

- **LRC and PII:** ensure alignment with your org / domain-specific LRC considerations. The human is the final arbiter of what counts as PII and what is acceptable to present.
- **Consent and recording statements:** these are policy statements. Do not state them as fact. Use bracketed tokens (for example `[consent wording: to be confirmed by the team]`) until the user confirms the wording and the recording policy.

---

## Step 1 - Intake

Ask only what is missing:

> 1. **Method** - interviews (incl. contextual inquiry), concept testing, or usability testing?
> 2. **Research question** - what should the sessions answer?
> 3. **Participant profile** - who will you talk to?
> 4. **Session length** - 30 or 60 minutes?
> 5. **Inputs** - concept testing: needs and concepts. Usability testing: tasks and success criteria. Interviews: topics or domain terms, and whether sessions are in the participant's own setting. Do participants complete tasks (usability test) or show and talk (contextual inquiry)? A sandbox session can be either.

---

## Step 2 - Pick the Variant

| Method | Variant | Focus |
|---|---|---|
| In-depth interviews | `interview` | Open-ended needs, behaviors, attitudes. Add the contextual-inquiry subtype section when observing in the participant's own setting |
| Concept testing | `concept-test` | Reactions to, and preference between, concepts against needs. **Analysis support pending: take to a researcher** |
| Usability testing | `usability-test` | Task performance, efficiency, errors |

Each method has sub-versions (for example, interviews: standard or contextual inquiry; usability testing: moderated task-based, think-aloud, or unmoderated). When the researcher's words point to one, name it, show their words next to it, and confirm. If the sub-version is unclear, ask.

Survey and heuristic evaluation have no guide: route to `/survey` or `/heuristic-review`. The method list is in progress; more methods (for example IA testing such as card sort or tree test, diary studies, A/B testing) may be added later. Concept testing and usability testing never share one set of questions.

Confirm the variant with the user.

---

## Step 3 - Draft from the Template

Copy `context/discussion-guide-template.md`. Keep the Session Header, Introduction, Consent, Warm-Up, the ONE matching Main Discussion section, and Closing. Delete the unused method sections. Fill the fields you have; leave the rest as bracketed placeholders.

Defaults (adjust only if the user asks):
- **Lean.** No moderator tiers, slots, flags, or appendices.
- **One owner per item.** Give each question or task one home in the guide; do not repeat it in several sections. If you split the work into parts, assign each item to a single owner before building.
- **Bracketed tokens** for any policy or consent statement the team has not confirmed.

---

## Step 4 - Length and Usability Gate (run before any other check)

Run this first, before checking coverage or wording.

| Check | Rule |
|---|---|
| Word budget | About 3-6 pages in total |
| Minutes budget | Section times add up to the session length (30 or 60 minutes, including intro and closing) |
| One-sitting test | Can the researcher read it once and run the session without a second document? |

If the guide fails, trim once (cut repeated probes, merge overlapping questions, remove optional material) and re-check. If it still exceeds the time budget after one trim, escalate (see Escalation).

---

## Step 5 - Present

Show the guide with a short summary: variant, minutes by section, page estimate, and open placeholders (consent wording, tasks, concepts).

---

> **PAUSE - Draft guide presented.**
> Confirm, or ask for changes. Any clear approval ("write it," "confirm," "yes," "continue") creates the file. Ask again only if the reply is ambiguous. Depth (extra probes, alternates) is added only if you ask.

---

## Step 6 - Write the File

Write to `reports/{date}_{topic}_discussion-guide.md`. Follows `../_shared/context/output-naming.md`. Confirm the filename first. If the file exists, ask before overwriting.

If an audit trail exists (checks, critiques, revision notes), keep it behind the guide: put it in a separate file and link it once at the end. The user should never need to read it to run the session.

Include an **Acknowledged Flags** section (see below). Report the file path when complete.

### After the sessions

Treat the user's final edits to the guide as the style guide. Offer to read the diff between the draft and the final version and extract rules for next time. Offer this; do not do it unasked.

---

## Escalation

Shared rules: `../_shared/context/governance-essentials.md` section 5. When scope becomes too complicated, say **"Take this to a researcher for review."** Name the trigger, then offer:

1. **Adjust** - narrow the scope or change the approach.
2. **"I am a researcher, continue"** - ask a few short follow-up questions to capture the researcher's decisions (assumptions, constraints, risks), record them, and continue.
3. **"Enter a placeholder and continue for now"** - insert a marked placeholder, move on, and list it under Acknowledged Flags.
4. **Pause** - stop and take it to a researcher.

Triggers for this skill:
- The `concept-test` variant is chosen (analysis and reporting support is pending): offer the four choices; drafting the guide may continue under choice 2 or 3
- The guide exceeds the time budget after one trim
- Consent or recording policy is unconfirmed
- The topic is sensitive or regulated

Nothing is skipped silently. If an escalation contact is set up, offer it; otherwise say "a researcher" (that may be you).

---

## Acknowledged Flags

Every flag and choice goes at the end of the output:

| Flag | What triggered it | Choice | Placeholder left |
|---|---|---|---|

If none, write "No flags raised."

---

## Output

- `reports/{date}_{topic}_discussion-guide.md`

---

## Data Safety

- Do not commit guides or participant data to git. Suggested `.gitignore`: `reports/`
- Guides should not contain participant PII.

---

## AI Disclosure

The generated guide must end with:

*Produced with the assistance of /discussion-guide. The named researcher reviewed all AI-generated content and is accountable for the final output.*
