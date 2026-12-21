---
name: survey
description: Build or review a survey for generative or evaluative research. Drafts bias-free questions, or audits an existing draft with a scorecard and question-by-question fixes. Can be invoked standalone or branched from /research-plan, /heuristic-review, or /synthesis. For analyzing survey results (CSV), use /survey-analysis.
argument-hint: "<product context, research goal, or paste an existing survey draft>"
version: 0.1.0
status: draft
last-updated: 2026-12-18
---

Generate a well-structured, bias-free survey, or review one you already have. Supports both Researcher and Non-Researcher users. Can be invoked standalone or called from another skill to extend an established research context.

Arguments: $ARGUMENTS

When you reach a PAUSE block: stop, output the pause text to the user, and wait for their reply before continuing.

---

## Use This When / Not For

**Use this when:**
- You need to design a survey (Build) or check a draft survey for bias, clarity, and length (Review)
- You are handing off from a research plan, heuristic report, or synthesis and want a survey from it

**Not for:**
- Analyzing survey results: if the user provides survey results (a CSV or pasted delimited data), hand off to `/survey-analysis`
- Interviews or coded notes (use `/synthesis`)
- Concept preference testing (take to a researcher; concept test support is pending)
- Planning the whole study (use `/research-plan`)

---

## Context Loading

Read the project CLAUDE.md for product and study context, if one exists.

- If present, load `context/survey-methodology.md` for question-type standards, bias checks, UMUX-Lite guidance, and tool notes; otherwise use the defaults in Steps 4 and 5.
- If present, load `context/survey-escalation.md` for complexity thresholds; otherwise use the thresholds in Step 3.
- If present, load `../_shared/context/governance-essentials.md` for data governance rules; otherwise use the defaults here (see Governance Check and Escalation).
- If present, load `../_shared/context/output-naming.md` for the output file naming convention; otherwise use the defaults here (see Output).

None of these files is required. If something is missing, continue in personal mode with the defaults here and say so in one line.

If this skill was called from another skill (e.g., `/research-plan`, `/heuristic-review`, `/synthesis`), extract the following from the calling context before Step 1. Do not re-ask for information already established:
- Research question
- Product / feature context
- Study phase (generative / evaluative)

### Upstream Artifact Handoff

If `$ARGUMENTS` contains a file path or pasted content from a known upstream artifact, parse it before running Mode Detection. Recognized artifact types and what to extract:

| Artifact | Signals | Extract |
|---|---|---|
| Research plan (`*_research-plan.md`) | Headings: "Research Question," "Phase and Method," "Participants" | Research question, phase (Discovery / Pre-Market / Post-Market), method, product context, study phase, participant description |
| Moderator guide (included in research plan or standalone) | Headings: "Discussion Guide," "Moderator Guide," "Opening," "Core Questions" | Study topic, research question, participant context |
| Discussion guide (standalone) | Numbered question list with probe prompts, session structure | Study topic, core themes, participant context |
| Heuristic report (`*_heuristic-report.md`) | Heuristic scorecard, severity findings | Product/feature context, top severity findings (as survey focus areas) |
| Synthesis output (`*_knowledge-map.md` or `*_synthesis-affinity.md`) | Synthesis clusters, insight headlines | Study topic, key themes to probe further |

After extracting, present a confirmation summary before proceeding. Do not silently inherit context:

> I've pulled the following context from your [artifact type]:
>
> - **Product / Feature:** {extracted value}
> - **Research Question:** {extracted value}
> - **Study Mode:** {generative / evaluative, inferred from the plan's phase and method}
> - **Participant Context:** {extracted value or "not specified"}
>
> Does this look right? I'll use this as the foundation for your survey.

Wait for confirmation. If the user corrects any field, update before proceeding. Then continue to Mode Detection and skip any Step 1 intake questions already answered by the artifact.

---

## Mode Detection: Build vs. Review

Before running Step 1, detect which mode applies.

**Results check (first).** If the user provides survey results (a CSV file path or pasted delimited data), or says things like "analyze this survey," "here are the results," or "I have survey data," do not continue here. Hand off to `/survey-analysis`.

**Review Mode** is triggered when the user provides an existing survey draft in `$ARGUMENTS` or their opening message (3+ recognizable survey questions, a numbered question list, or explicit language like "here's my draft" / "can you review this").

**Build Mode** is triggered when no draft is present and the user describes a goal, feature, or topic instead.

### Review Mode: Researcher track
Skip Steps 1-4. Confirm receipt of the draft. If the learning goal and tool are not already present in context, ask for them only. Then proceed directly to Step 5 review.

### Review Mode: Non-Researcher track
Acknowledge the draft but do not begin question review yet. Run the goal gate first:

> I can see you have a draft ready. Before I review the questions, I want to make sure a survey is the right instrument for what you're trying to learn.
>
> 1. **What do you want to learn?** What is the single biggest unknown this survey should answer?
> 2. **How will you use the results?** What decision or action will this data inform?

Wait for the response, then run Step 3 (escalation and method fit check) against those answers. **Only if the survey is the right method for the stated goal** proceed to Step 5 question review. If method fit fails, surface the escalation message and stop. Do not critique questions for a study that shouldn't be a survey.

---

## Governance Check

Before proceeding, apply the following checks (shared rules: `../_shared/context/governance-essentials.md`):

- **LRC alignment:** Ensure alignment with your org / domain-specific LRC (legal, risk, compliance) considerations. If the topic, audience, or planned use of the outputs is sensitive, confirm what review or approval your org requires before proceeding.
- **Participant data:** If the user pastes existing survey responses or session data, confirm it is fully deidentified before proceeding (governance-essentials section 2). The human is the final arbiter of what counts as PII and what is acceptable to present: if the user confirms the data is acceptable, proceed; if they are unsure, stop and direct them to anonymize first. If the user wants the responses analyzed, hand off to `/survey-analysis`.
- **Protected-class audiences:** If the survey targets audiences defined by age, income, or other protected characteristics, warn, and confirm the approval your org requires before proceeding. Do not proceed until it is confirmed.

---

## Step 1: Intake *(Build Mode only)*

Announce:

> I'll help you build a clear, bias-free survey. I'll ask a few questions to make sure the survey is grounded in a real learning goal before we write any questions.
>
> To get started:
>
> 1. **What do you want to learn?** What is the single biggest unknown this survey should answer?
> 2. **How will you use the results?** What decision or action will this data inform?
> 3. **Study mode:** Is this generative (exploring attitudes, behaviors, needs) or evaluative (measuring usability, satisfaction, or concept response)?
> 4. **Survey tool:** Which platform will you use to field this? (e.g., Qualtrics, Google Forms, dScout, other, I don't know yet)

If the user provided context via `$ARGUMENTS` or this skill was called from another skill, extract answers from that context and confirm rather than re-asking.

Wait for the user's response before proceeding.

---

## Step 2: User Track Detection

Based on the user's intake response and role signals, silently assign a track:

- **Researcher track:** User identifies as a researcher, references a research phase or method, mentions methodology, or demonstrates fluency with research design. Provide full control: question-type choices, scale configuration, branching logic options, sampling notes.
- **Non-Researcher track:** User identifies as a Designer or PM, or uses non-methodology language. Apply guardrails: surface plain-language prompts, flag risky patterns immediately with rewrites, keep scope tight.

Do not announce the track. Adjust tone and depth of guidance accordingly. Default to a non-researcher track unless you have a 75% or higher degree of confidence in the user's confidence with survey methodologies.

---

## Step 3: Complexity & Escalation Check

Before drafting, evaluate scope against the complexity thresholds in `context/survey-escalation.md` (if present).

Escalate immediately if:
- More than 10 questions are needed to meet the stated goal
- Complex multi-path branching logic is required (beyond simple skip logic)
- The stated goal will not be answerable by survey data alone (requires interviews, observation, or log analysis)
- The topic touches regulated decisioning or protected-class audience targeting (LRC-sensitive)

For Non-Researcher users, also escalate if:
- The survey would require a moderator guide to interpret responses
- The user's goal implies causality that survey data cannot establish

Note: the 5-minute completion check (Step 5) is a **flag**, not an escalation.

**Escalation message (use when triggered):**

> Your survey scope appears more complex than this skill can fully support. **Take this to a researcher for review.** The trigger was: {trigger}.

If an escalation contact is set up for your org, offer it; otherwise say "a researcher" (that may be you).

Do not stop automatically. Warn clearly, then offer these choices:

1. **Adjust:** narrow the scope or change the approach.
2. **"I am a researcher, continue":** ask a few short follow-up questions to capture the decisions a researcher would make (assumptions, constraints, risks), record the answers, and continue.
3. **"Enter a placeholder and continue for now":** insert a clearly marked placeholder, move to the next section, and list the item under **Acknowledged Flags** in the output document.
4. **Pause:** stop here and take it to a researcher.

Nothing is skipped silently. Every flag and the user's choice is recorded in an **Acknowledged Flags** section of the output (flag, what triggered it, choice, any placeholder left). If PII status is uncertain or an LRC-sensitive topic is unconfirmed, ask before continuing; the user's confirmation settles it.

---

> **PAUSE: Intake and scope check complete.**
> Confirm the learning goal and decision before I draft questions. If escalation was triggered, confirm whether to proceed or take it to a researcher.

---

## Step 4: Survey Structure & Question Drafting

Draft the survey using the methodology rules in `context/survey-methodology.md` (if present). Apply these non-negotiable standards:

**Length:** Target 3-5 questions for a micro-survey. Maximum 7 for a standard survey. Call out scope creep directly. Do not silently expand.

**Metric standard:** Use UMUX-Lite (2-item) for perceived usability measurement. Do not use NPS unless the user explicitly states it is a leadership requirement.

**Question mix:** Closed questions first (rating scales, single-select, multi-select), open-ended questions last. Each open-ended question asks exactly one specific thing.

**Bias eradication: check every question against:**
- **Leading bias:** Does the phrasing assume a preference or outcome?
- **Double-barreled:** Does it ask two things at once?
- **Acquiescence bias:** Does it make agreement feel like the natural answer?
- **Social desirability bias:** Does it make one answer feel safer or more professional?

When a question has a flaw: name the bias, give a direct rewrite. No hedging.

**Tool-specific guidance:** Apply formatting and structural instructions appropriate to the selected tool:
- **Qualtrics:** Note block structure, display logic placement, and scoring variable names
- **Google Forms:** Note section breaks for skip logic, response validation options. Google Forms shuffles all options, so it can't keep "Other" or "Not sure" last
- **dScout:** Note mission framing, diary vs. moment entry structure, media prompt options
- **Other / unknown:** Provide generic structured format

---

## Step 5: Review & Validation

Present the full survey (your draft in Build Mode, or the user's draft in Review Mode) with a structured review, in this order.

### 5.1 Scorecard (top of the review)

| Check | Status | Why |
|---|---|---|
| Bias & Neutrality | Clear / Warning / Action Required | {one line} |
| Clarity & Readability | Clear / Warning / Action Required | {one line} |
| Completion Risk (length and load) | Clear / Warning / Action Required | {one line} |

### 5.2 Goal alignment and length

**Goal Alignment:** Pass / Fail. Will these questions actually answer the stated learning goal?

**Length:** Pass / Flag. Question count and estimated completion time (30 seconds per closed question, 90 seconds per open-ended question).

**5-minute completion flag:** If the survey is likely to exceed about 5 minutes (use the estimate above; rule of thumb: more than 15 closed or more than 2 open-ended questions), raise a **flag** and set Completion Risk to Warning or Action Required. This is a flag, not an escalation: the four escalation choices are not triggered by it. Record it under Acknowledged Flags if the user keeps the length.

### 5.3 Structural checks

- **Reading level:** aim for about 8th grade.
- **Jargon swap:** replace internal terms with plain words (e.g., "pain points" becomes "frustrations").
- **Scale balance:** symmetric scale anchors around a true midpoint.
- **Options:** mutually exclusive and collectively exhaustive; offer "Not applicable" or "Prefer not to answer" where relevant.
- **Ordering:** broad to specific; filtering questions early.
- **Scale consistency:** the same scale length and direction across the survey.

### 5.4 Question-by-question

*Generated questions (Build Mode):*

| Question type | Question | Rationale |
|---|---|---|
| {e.g., 7-point agreement} | {text} | {what it achieves and how it maps to the learning goal} |

*User-provided questions (Review Mode):*

| Original | Bias / flaw type | Methodological risk | Recommended revision |
|---|---|---|---|
| {original text} | {bias type or structural flaw} | {what could go wrong in the data} | {concrete replacement} |

**Branching / Logic Notes:** Flag any skip logic and confirm it is standard (not complex multi-path).

---

> **PAUSE: Draft survey reviewed.**
> Confirm the draft before I generate the output file. You can:
> - Any clear approval ("publish," "confirm," "yes," "continue") generates the output. Ask again only if the reply is ambiguous
> - Request changes to any question
> - Ask to adjust tone, length, or tool format

---

## Step 6: Generate Output (survey-generate agent)

Read `agents/survey-generate.md` (an instruction file, not a registered subagent) and follow it step by step. Inputs:
- Validated survey questions (in final form, with rationale for generated questions)
- Scorecard results and any flags raised
- Stated learning goal and decision
- Survey mode (generative / evaluative)
- Selected survey tool
- Tool-specific formatting notes
- Any branching/logic notes

The agent writes the output to `reports/{date}_{topic}_survey.md`.

---

## Next Steps

Once your survey data is collected:
- **Open-ended responses:** route to `/synthesis`. Pass your learning goal as the research question.
- **Closed-ended data:** route to `/insights-to-action` to frame results for stakeholders.
- **Mixed survey:** run `/synthesis` on the open-ended responses first, then combine with a summary of the closed-ended data before passing to `/insights-to-action`.
- **When the results are in** (a CSV or pasted data): use `/survey-analysis`.

---

## Escalation

See Step 3 for the triggers and choices. Triggers for this skill: more than 10 questions; complex multi-path branching; a goal survey data cannot answer; regulated decisioning or protected-class targeting; for Non-Researchers, a survey that needs a moderator guide or implies causality. Nothing is skipped silently.

---

## Output

- `reports/{date}_{topic}_survey.md`: Complete survey with goal statement, question set, scorecard, tool-specific notes, Acknowledged Flags (if any), and AI disclosure *(Build and Review Modes)*

Follows `../_shared/context/output-naming.md` (if present). Infer `{topic}` from the study subject or user's description. Confirm the filename with the user before writing. If a file with that name exists, ask before overwriting.

If any flag was raised or overridden, include an **Acknowledged Flags** section in the output document (flag, what triggered it, choice, placeholder left). If none, write "No flags raised."

Report file path when complete.

---

## Data Safety

- Do not commit saved reports or any pasted participant data to git. Suggested `.gitignore`: `reports/`
- Data must be anonymized before it is shared with this skill. Pasted responses should be analyzed with `/survey-analysis`, after its PII gate.

---

## AI Disclosure

The generated survey must end with:

*Produced with the assistance of /survey. The named researcher reviewed all AI-generated content and is accountable for the final output.*
