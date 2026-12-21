---
name: research-plan
description: Design a research study and write the plan. Maps the study to a phase (Discovery, Pre-Market, Post-Market) and a method, validates the research question, and writes the plan from a template. Can hand off to /discussion-guide for a session guide.
argument-hint: "<product context or research goal>"
version: 0.1.0
status: draft
last-updated: 2026-12-18
---

Design a research study and write the plan. Ensures research is rooted in real user evidence by placing the study in a phase (**Discovery, Pre-Market, or Post-Market**), defining it as **Generative or Evaluative**, choosing the right method, and applying quality criteria to the research question.

Arguments: $ARGUMENTS

When you reach a PAUSE block: stop, output the pause text to the user, and wait for their reply before continuing.

---

## Use This When / Not For

**Use this when:**
- You are designing a study: choosing a phase and method, and writing a validated research question and plan
- You want a plan document that later skills can read (`/discussion-guide`, `/survey`)

**Not for:**
- Implementation planning or program rollout (a plan to deliver something, not a study design)
- Analyzing data (use `/synthesis` for notes and transcripts, `/survey-analysis` for survey results)
- Writing a session guide on its own (use `/discussion-guide`)
- Building a survey instrument (use `/survey`)

---

## Context Loading

Read the project CLAUDE.md for study context, if one exists.

- If present, load `../_shared/context/research-skills-schema.md` (phases, method catalog, insight fields).
- If present, load `../_shared/context/output-naming.md` (output file naming).
- If present, load `../_shared/context/governance-essentials.md` (governance rules).
- Load `context/research-plan-template.md` at Step 5.

None of these is required to start. If a file is missing, continue in personal mode with the defaults here and say so in one line.

---

## Governance Check

Shared rules: `../_shared/context/governance-essentials.md` (section 2 PII, section 3 LRC). Before starting, remind the researcher:

- **LRC alignment and PII:** see governance-essentials sections 2 and 3. The human is the final arbiter of what counts as PII and what is acceptable to present. If the topic, audience, or planned use is sensitive, confirm what review or approval is required before proceeding.
- **Synthetic personas:** if the plan calls for synthetic personas, they may supplement but never replace human participants, and must be clearly labeled.

---

## Step 1 - Intake

Announce:

> I'll help you design a research study. This keeps your learning objectives tied to evidence-based decisions.
>
> To build a precise plan, I need some context:
>
> 1. **Product / Feature** - What are we testing or exploring?
> 2. **Current Phase** - Early discovery, shaping or testing a solution before launch, or something already live? Is the work generative (understanding needs and the domain) or evaluative (testing a specific idea or solution)? Will participants complete tasks, or show and talk?
> 3. **The Big Unknown** - What is the single biggest unknown you are trying to solve?
> 4. **What You Already Know** - What do you currently know or believe to be true? If nothing, say so.
> 5. **Stakeholder Goal** - What will stakeholders and the team do with this information?
> 6. **Existing Research & Artifacts** - Any prior research, analytics data, personas, journey maps, competitive analysis, or other artifacts? Share or describe them. If none, say so.

Wait for the user's response. If the user provided context via arguments, extract answers from that context and confirm.

> **Arriving from `quant-qual-triangulator`?** If you have a `Triangulated Core Inputs` block, paste it instead of answering the questions above. The Big Unknown maps to Q3, the hypothesis maps to Q4, and the proposed method seeds Step 2. You can skip straight to research question validation.

---

## Step 1.5 - Existing Research Review and Heuristic Evaluation Gate

### Existing research review

If the user provided existing research or artifacts in Q6:
- Summarize the key findings, known knowns, and assumptions they surface.
- Note how they refine the intake answers, especially the hypothesis (Q4) and the big unknown (Q3).
- If the intake answers conflict with a supplied approach draft, show a table of the differences (Problem / Goal / Mode / Method) and ask which one anchors the plan. Use plain labels: "Use the draft," "Use my intake answers," or "Combine." Don't use "draft stands" or "new direction."
- Flag gaps the existing research does not address. These gaps should anchor the research question in Step 3.

If none were provided, note that and proceed.

### Heuristic Evaluation Gate

Check two conditions against the intake answers:

- **Condition A:** an existing product, site, or workflow exists (a live product, an existing tool, a current workflow, or a feature already in use).
- **Condition B:** the research goal involves understanding current behaviors, usage patterns, or workflow performance (for example "how users currently use," "what's working or not," "current pain points").

If **both** are true, present this before Step 2:

> **Recommendation: run a heuristic evaluation first.**
>
> Before primary user research, a heuristic evaluation of the existing [product / site / workflow] would ground your research question in observed usability issues and surface known knowns. It reduces the risk of primary research confirming what an expert review could have found in a fraction of the time, and it sharpens the questions worth taking to users.
>
> Would you like to run `/heuristic-review` before continuing with this plan?

- **Yes:** invoke `/heuristic-review`. Findings come back into this plan to inform Steps 2 and 3.
- **No:** acknowledge and proceed to Step 2. Log in the plan's Risks section: *Heuristic evaluation not conducted prior to primary research - known usability issues may be re-surfaced rather than explored.*

If neither or only one condition is met, proceed to Step 2.

---

## Step 2 - Phase and Method Mapping

Place the study, then choose a method. Definitions live in `../_shared/context/research-skills-schema.md`.

**Phase** (and Generative or Evaluative):
- **Discovery** - little is known; understand the problem space, people, and needs (generative).
- **Pre-Market** - a solution is being shaped or tested before launch (evaluative, sometimes generative).
- **Post-Market** - the product is live; measure performance, usage, and satisfaction, and find what to improve next.

**Method** - match the question to the method. Keep concept testing and usability testing separate. The method list is a living list; more methods (for example IA testing such as card sort or tree test, diary studies, A/B testing) may be added.

| Method | Typical phase | The question it answers | Key distinction |
|---|---|---|---|
| In-depth interviews (IDI); subtype: contextual inquiry | Discovery (generative) | What do people need, do, and think? | Open-ended; no prototype required. Contextual inquiry observes people in their own setting |
| **Concept testing** | Pre-Market (evaluative) | **Do people prefer A or B, and why?** Which concept resonates and adds value? | **Comparison and preference** of concepts against needs. **Support pending: take to a researcher (see Step 4)** |
| **Usability testing** | Pre- or Post-Market (evaluative) | **Does B meet the need and get the job done?** | **Task performance:** success, efficiency, errors |
| Survey | Any | How many, how much, how satisfied? | Hand off to `/survey`; results to `/survey-analysis` |
| Heuristic evaluation | Pre- or Post-Market | Where does the interface break known principles? | Expert review, no participants; hand off to `/heuristic-review` |
| Analytics / behavioral data | Post-Market | What is happening at scale? | Quant signal; pair with qualitative for the "why" |

### Supporting detail: NN/g Discover / Explore / Test / Listen

Mapped to the three phases so the two vocabularies do not compete:

| NN/g stage | Maps to | Goal |
|---|---|---|
| **Discover** | Discovery (generative) | Understand the problem space, users, and needs |
| **Explore** | Discovery (generative), more focused | Understand how users think about a domain or concept |
| **Test** | Pre-Market or Post-Market (evaluative) | Assess usability or effectiveness of a design or prototype |
| **Listen** | Post-Market (ongoing) | Track trends, satisfaction, or user-reported behavior |

| NN/g stage | Nature of the unknown | Method |
|---|---|---|
| Discover | Behaviors, environment, workflows in context | IDI, contextual inquiry subtype |
| Discover / Explore | Mental models, attitudes, needs | IDI |
| Explore | Preference or reaction to an early concept | Concept testing |
| Test | Task performance, usability issues | Usability testing |
| Listen | Attitudes, satisfaction at scale | Survey |
| Any | Compliance with heuristics or standards | Heuristic evaluation |

### Behavioral and quantitative data

- **In place of qualitative:** if the question is about frequency or scale ("how many users drop off at step 3?"), recommend analytics or a survey instead of qualitative methods.
- **In conjunction (mixed methods):** if the question needs both the *what* and the *why*, recommend mixed methods and say which method covers each.
- If the needs fit one method, present the match with a short rationale. If they sit between two, present both with a rationale for each and ask the user to select.

If intake says evaluative, or names tasks, a sandbox, or a live workflow to test, offer usability testing alongside IDI. Show the researcher's own words next to the recommended mode and flag any mismatch before the PAUSE. Name the sub-version of the method when the researcher's words point to one (for example, IDI: standard or contextual inquiry; usability testing: moderated task-based, think-aloud, or unmoderated), and ask when it is unclear.

Present the phase, method, and rationale.

---

> **PAUSE - Phase and method presented.**
> Confirm the phase and method before proceeding. If the user wants a different match, adjust.

---

## Step 3 - Question Generation and Validation

Draft a high-level research question scoped to the product context, rooted in the confirmed phase and method. Write it at study level (not interview questions or survey items), in plain language a stakeholder can understand, and make clear whether the study is generative or evaluative.

Validate against the Good Research Question Criteria:
- **Specific:** focused enough to answer?
- **Actionable:** leads to a clear decision?
- **Practical:** answerable with available methods?
- **Not research theater:** does not exist to avoid or delay a decision?
- **Needs-focused:** anchored on user needs, not only on technical feasibility?

If the question fails any gate, refine it with the user. State the confirmed question explicitly; it anchors the plan.

---

> **PAUSE - Research question validated.**
> Confirm the research question before the guide and plan steps. The user may request refinement.

---

## Step 4 - Discussion Guide

Ask:

> **Would you like a discussion guide for this study?**

Route by method:

| Method | Route |
|---|---|
| In-depth interviews (incl. contextual inquiry) | `/discussion-guide`, variant `interview` |
| Concept testing | `/discussion-guide`, variant `concept-test` (guide draft only; analysis support pending, so escalate) |
| Usability testing | `/discussion-guide`, variant `usability-test` |
| Survey | `/survey` |
| Heuristic evaluation | `/heuristic-review` |
| Analytics | No guide |

If the user wants a guide, call `/discussion-guide` (see `../discussion-guide/SKILL.md` and `../discussion-guide/context/discussion-guide-template.md`) with the pre-populated fields:
- **Study Name** (from Step 1 product / feature)
- **Researcher** (from the plan's Team section)
- **Method** (from Step 2)
- **Research Question** (from Step 3)
- **Participant profile** (from the plan's Participants section)

When calling `/survey`, pass the Research Question, Study Mode (generative or evaluative), and Study Phase.

### Concept testing: additional inputs

**Concept testing is not fully supported yet.** Agentic support and skills for concept testing (analysis and reporting) are still pending. When concept testing is chosen, say **"Take this to a researcher for review."** Name the trigger ("concept testing selected; analysis and reporting support is pending") and offer the four choices in the Escalation section. If the user picks **"I am a researcher, continue"** or **"Enter a placeholder and continue for now,"** gather the inputs below so the plan is complete, and list the flag under **Acknowledged Flags**.

> 1. **Needs** - What needs are you evaluating concepts against? (each with a short name and description)
> 2. **Concepts** - What concepts are you testing? (each with a name and brief description)

Record in the plan under `## Concept Testing Inputs` (a future concept-test skill, still pending, is intended to read it) and pass them to `/discussion-guide`.

### Usability testing: additional inputs

> 1. **Key tasks** - What should participants try to do?
> 2. **Success criteria** - What counts as the need being met (completion, time, errors, confidence)?

Record in the plan under `## Usability Test Inputs` and pass them to `/discussion-guide`.

If the user does not want a guide now, add the placeholder line in the plan: *Guide to be developed separately with /discussion-guide.*

Wait for the user's response before Step 5.

---

## Step 5 - Write the Plan

No separate writer is used. Write the plan yourself from `context/research-plan-template.md`, filling EVERY section in one pass from intake, the confirmed phase and method, the validated question, and the Step 4 inputs. Leave clearly bracketed placeholders for anything unknown. Participants stay "to be completed by the research team", with the NN/g sample-size guidance (about 5 usability, 8-10 interviews, 100+ surveys) as default text. Keep `## Concept Testing Inputs` or `## Usability Test Inputs` when they apply, and drop the one that does not.

Write to `reports/{date}_{topic}_research-plan.md`.

---

## After Your Sessions

When sessions are complete and you have raw data:

- **`/synthesis`** - process notes and transcripts into a structured synthesis. Pass the Step 3 research question as the anchor.
- **`/survey-analysis`** - analyze survey results.
- **Concept test results** - take to a researcher. Analysis support for concept testing is pending (no skill yet).
- **`/insights-to-action`** - once findings exist, translate them into a stakeholder readout and prioritized action plan.

If you ran a heuristic evaluation first, that baseline feeds `/synthesis` Heuristic Triangulation, which tracks what the heuristic predicted against what users showed. If the method was a survey with closed-ended questions only, route results to `/survey-analysis`, then `/insights-to-action`.

---

## Escalation

Shared rules: `../_shared/context/governance-essentials.md` section 5. If the scope becomes too complicated for this skill to handle reliably, raise a flag: **"Take this to a researcher for review."** Name what triggered it, then offer:

1. **Adjust** - narrow the scope or change the approach.
2. **"I am a researcher, continue"** - ask a few short follow-up questions to capture the researcher's decisions (assumptions, constraints, risks), record them, and continue.
3. **"Enter a placeholder and continue for now"** - insert a clearly marked placeholder, move on, and list the item under **Acknowledged Flags**.
4. **Pause** - stop and take it to a researcher.

Nothing is skipped silently. If PII status is uncertain or an LRC-sensitive topic is unconfirmed, ask before continuing; the user's confirmation settles it. If an escalation contact is set up, offer it; otherwise say "a researcher" (that may be you).

Triggers for this skill:
- Concept testing is selected (analysis and reporting support is pending; see Step 4)
- The research question still fails the validation gates after two refinements
- The study needs methods or participant access beyond what the plan can specify
- Stakeholders disagree on the goal or the decision the research will inform
- The heuristic gate is unresolved or no listed method fits, so the study cannot be scoped

---

## Output

- `reports/{date}_{topic}_research-plan.md` - the complete plan, with an **Acknowledged Flags** section at the end (flag, trigger, choice, placeholder left; or "No flags raised.").

Follows `../_shared/context/output-naming.md`. Infer `{topic}` from the study subject. Confirm the filename with the user before writing. If the file exists, ask before overwriting.

Remind the user: the plan is markdown. Paste it into a Google Doc (File > Import, or paste into a blank doc) or a Word document (headers and tables carry over if paste settings support rich text).

Report the file path when complete.

---

## Data Safety

- Do not commit saved plans or any participant data to git. Suggested `.gitignore`: `reports/`
- Data must be anonymized before it is shared with this skill (governance-essentials section 2).

---

## AI Disclosure

The generated plan must end with:

*Produced with the assistance of /research-plan. The named researcher reviewed all AI-generated content and is accountable for the final output.*

---

## References

Background reading, not loaded at run time.

- NN/g, UX research cheat sheet: https://www.nngroup.com/articles/ux-research-cheat-sheet/ (checked 2026-12-18: loads)
- NN/g, which UX research methods: https://www.nngroup.com/articles/which-ux-research-methods/ (checked 2026-12-18: loads)
- SurveyKing, research questions: https://www.surveyking.com/blog/research-questions/ (checked 2026-12-21: loads)
- Finding Our Way podcast episode: https://findingourway.design/2020/11/17/22-right-problem-right-solution-done-right-the-vanguard-of-user-research-ft-jen-cardello/ (checked 2026-12-18: loads)
