[Back Home](../../README.md) | [All Case Studies](../README.md)
# Agentic Research Operations: Doing More with a Lean Team

## Executive Summary
At **Capital One** (2025 to 2026), research demand in Developer Experience outpaced team capacity. Requests arrived for questions we had often already answered, and researchers spent hours on repetitive work: synthesis, heuristic reviews, status updates, finding past insights.

I treated this as a research-operations problem and built **agentic tools** to fix it. An audit of **500+ research requests** surfaced existing work and **cut new research by 80%**. I built Jira-based workforce multipliers **saving an estimated 5 to 10 hours per team each week**, with adoption across 5+ departments. In conjunction with my own and department research skills, we addressed the end to end research process. I've carried this approach into Capital One's Enterprise Supplier Management team, where agentic operations help a lean team move faster.

## Approach (The What)
1. **Start with the work, not the tool.** I looked for the steps that were repetitive and rule-based enough to hand to an agent. They came from two places: senior leadership asking for weekly status and work-in-progress updates, and my own push to streamline intake and consultations.
2. **Audit what we already know.** Using agentic tooling and Jobs to Be Done framing, I audited 500+ research requests and matched them to existing studies and knowledge. I paired the audit with mapping and prioritization exercises that looked at dependencies and cross-referenced known data (See [Case Study 3](../Case-Study-3-Jobs-to-be-Done/README.md))
3. **Build small, reusable tools.** I built workforce multipliers for weekly status and research overlap (Jira-based) and a Slack to-do (used internally), and rebuilt personal versions of research skills for planning, discussion guides, surveys, synthesis, heuristic review, and insights-to-action. My public versions are in [Agentic Skills](../../Skills/README.md).
4. **Stay tool-agnostic.** I stored the work in plain, structured markdown with consistent front matter and tags, so it works across AI tools and survives tool changes.
5. **Keep a person in the loop.** Every skill expects human review, and outputs point back to their sources so researchers can check them.

## The Outcomes (The So What)
- New research down **80%** within six months of the 500+ request audit. 
- An estimated **5 to 10 hours saved per team each week** from the workforce multipliers
- Adoption across **5+ departments**, spreading team to team without a mandate
- Continuous listening that triangulates UMUX-Lite, developer sentiment surveys, Slack listening, and discovery interviews, so root causes reach roadmaps

## The Impact (The Now What)
- **Researchers spend time on the interesting questions.** Repetitive work moved to agents; judgment stayed with people.
- **Knowledge compounds.** Each study becomes easier to find and reuse, so the org asks better questions instead of repeating old ones.
- **A lean team scales.** The same tools now support a new, smaller team in Enterprise Supplier Management.

## Testing the Skills (December 2026)
I rebuilt personal versions of 13 skills, informed by organization drafts. Nine are public in [Agentic Skills](../../Skills/README.md); one of them (`/quant-qual-triangulator`) is flagged `[INCOMPLETE]` rather than faked. Two incomplete stubs and the two Jira workforce multipliers stay local.

**How I tested.** A fictional study (no real data), run through the core skill chain in a 16-stage conversational walkthrough, with three edge checks for rule-level behavior. I logged every issue in a structured feedback file. Skills were not edited during the run.

| Result | Detail |
|---|---|
| **17 feedback items** | 7 ideas, 5 wording, 2 missing steps, 2 bugs, 1 "works well" |
| **10 edits applied** | Mostly confirmation questions that were vague, lacked the text under review, or rejected plain approvals like "confirm" |
| **Applied, pending full retest** | All 10 edits are applied; a full retest is pending. Treat the edited skills as unverified until then |
| **Two bugs found in the pilot** | Agent instruction files were never loaded ("delegate to the agent" gave no file path), and one context-file path was incomplete. Both fixed; pending the full integration retest |
| **Works well** | The PII gate stopped the survey analysis when a file with names and emails turned up after the researcher had confirmed |

**A design decision from the run: quote policy.** Coded notes produce summaries by default. The researcher confirms, per quoted passage, whether it is a direct quote. Three consistent answers in one file set that file's default. Moderator observations (italics) and team ideas (`IDEA`) are logged as researcher markup, never as participant wants or needs.

## In Practice: Applying the Skills (in progress)
Skills only matter if they hold up on real work. Two current examples, in general terms:

- **A new discovery effort** (Enterprise Supplier Management, December 2026 to present). I'm the only full-time researcher, working with five part-time teammates. I run the project on a structured working model: files are long-term memory, every claim cites its source, conflicts are flagged rather than overwritten, and routines (session start, weekly condense, end of day) are written once instead of re-prompted. The AI proposes while I retain decision privileges.
- **A measurement program design** (December 2026). I used my survey review skill to finalize the questions for a proposed quarterly product-experience survey and benchmark.

**What I've learned so far:** AI review is only useful if a person can check it. When automated reviews of an interview guide grew too long to audit, I wrote the final guide myself. Length decided usefulness, not accuracy.

I'll add results as the work moves forward.

## Lessons Learned
- **Trust is the product.** Teams adopt AI tools they can check. Citing sources and re-anchoring on the original material is slower, but it's what earns repeat use.
- **Structure beats tools.** The AI tools changed several times in a year; well-structured, tagged content kept working.
- **Adoption spreads through usefulness.** The multipliers spread because they saved someone an afternoon, not because anyone was told to use them.


## Skills Used in This Study
- [`/research-plan`](../../Skills/research-plan/SKILL.md)
- [`/discussion-guide`](../../Skills/discussion-guide/SKILL.md)
- [`/survey`](../../Skills/survey/SKILL.md)
- [`/survey-analysis`](../../Skills/survey-analysis/SKILL.md)
- [`/synthesis`](../../Skills/synthesis/SKILL.md)
- [`/insights-to-action`](../../Skills/insights-to-action/SKILL.md)
- [Workforce multipliers](../../Skills/_workforce-multipliers/README.md) (described, not shared)

[Back Home](../../README.md) | [All Case Studies](../README.md)
