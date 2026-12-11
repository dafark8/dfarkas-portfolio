[Back Home](../README.md)
# Agentic Research Operations: Doing More with a Lean Team

## Executive Summary
At **Capital One** (2025 to 2026), research demand in Developer Experience outpaced the team. Requests arrived for questions we had often already answered, and researchers spent hours on repetitive work: synthesis, heuristic reviews, status updates, finding past insights.

I treated this as a research-operations problem and built **agentic tools** to fix it. An audit of **500+ research requests** surfaced existing work and cut new requests by **80%**. **Claude Code skills** I built and shared now save an estimated **5 to 10 hours per team each week**, with adoption across **5+ departments**. I've carried this approach into Capital One's Enterprise Supply Management team, where agentic operations help a lean team move faster.

## Approach (The What)
1. **Start with the work, not the tool.** I looked for the steps that were repetitive and rule-based enough to hand to an agent. They came from two places: senior leadership asking for weekly status and work-in-progress updates, and my own push to streamline intake and consultations.
2. **Audit what we already know.** Using agentic tooling and Jobs to Be Done framing, I audited 500+ research requests and matched them to existing studies and knowledge. I paired the audit with mapping and prioritization exercises that looked at dependencies and cross-referenced known data (See [Case Study 3](../Case-Study-3-Jobs-to-be-Done/README.md))
3. **Build small, reusable skills.** Instead of one large tool, I built focused skills for survey review, overlap detection, and weekly status, and paired them with the organization's skills for method selection, synthesis, heuristic analysis, and insight retrieval. My public versions of several research skills are in [Agentic Skills & Gems](https://github.com/dafark8/dfarkas-portfolio/blob/main/Sample-Gems/README.md).
4. **Stay tool-agnostic.** I stored the work in plain, structured markdown with consistent front matter and tags, so it works across AI tools and survives tool changes.
5. **Keep a person in the loop.** Every skill expects human review, and outputs point back to their sources so researchers can check them.

## The Outcomes (The So What)
- New research requests down **80%** after the 500+ request audit within the first 6 months of use. 
- An estimated **5 to 10 hours saved per team each week** from the skills
- Adoption across **5+ departments**, spreading team to team without a mandate
- Continuous listening that triangulates UMUX-Lite, developer sentiment surveys, Slack listening, and discovery interviews, so root causes reach roadmaps

## The Impact (The Now What)
- **Researchers spend time on the interesting questions.** Repetitive work moved to agents; judgment stayed with people.
- **Knowledge compounds.** Each study becomes easier to find and reuse, so the org asks better questions instead of repeating old ones.
- **A lean team scales.** The same tools now support a new, smaller team in Enterprise Supply Management.

## Lessons Learned
- **Trust is the product.** Teams adopt AI tools they can check. Citing sources and re-anchoring on the original material is slower, but it's what earns repeat use.
- **Structure beats tools.** The AI tools changed several times in a year; well-structured, tagged content kept working.
- **Adoption spreads through usefulness.** The skills spread because they saved someone an afternoon, not because anyone was told to use them.


[Back Home](../README.md)
