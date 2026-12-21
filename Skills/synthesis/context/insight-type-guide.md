---
name: Insight Type Guide
description: Definitions, rules, and edge cases for the five insight types (Pain / Positive / Opportunity / Trend / General Background), plus Severity (0-4) and Confidence (High / Medium / Low) definitions. Used in qs-extract, qs-synthesize and qs-knowledge-map.
---

# Insight Type Guide

Every finding extracted by `qs-extract` gets exactly one **Type**: Pain, Positive, Opportunity, Trend, or General Background. Pain and Opportunity findings also get a **Severity** (0-4). Every finding gets a **Confidence** (High / Medium / Low). The Types organize the knowledge map and are the primary lens for cross-participant synthesis.

---

## Type Definitions

### Pain

Something that is currently broken, frustrating, causing friction, or creating a negative experience for the participant. The participant has experienced this problem.

**Characteristics:**

- Describes a current-state negative experience
- Often expressed with frustration, confusion, resignation, or workarounds
- The problem is real and lived — not hypothetical
- Includes exclusion, information gaps, process failures, and mismatch between expectation and reality

**Signals in coded notes:**

- Language of frustration: "annoying", "confusing", "I don't understand why", "I have to", "it's a problem", "I don't like"
- Workaround language: "so I end up", "instead I", "I have to go find someone"
- Exclusion language: "we're not included", "I find out after the fact", "nobody tells us"
- Negative reactions to specific artifacts (e.g., a settings screen, a notification, a help article)

**Examples:**

- "I only found out the setting existed because a coworker showed me"
- "By the time I noticed the change, my work was already affected"
- "The help articles are written for administrators — they don't tell me what I need to actually do my task"

---

### Positive

Something that is working well, valued, or producing a good experience for the participant. The participant has experienced this as effective, helpful, or satisfying.

**Characteristics:**

- Describes a current-state positive experience
- Often expressed as appreciation, preference, or as a contrast to what doesn't work
- Can be about a specific tool, process, person, or interaction
- Includes things participants actively seek out or defend

**Signals in coded notes:**

- Praise language: "I like", "that works well", "I appreciate", "that's helpful", "I prefer"
- Contrast framing: "unlike X, Y actually works"
- Active use: "I always check", "I rely on", "I go to first"

**Examples:**

- "When the app shows a short message right where I'm working, I actually read it"
- "The support team is really good at explaining the 'why' behind a change"
- "The short walkthrough we got before the release was exactly what I needed"

---

### Opportunity

Something that doesn't exist yet but would address a need, improve the experience, or create new value. The participant has expressed a wish, suggestion, or unmet expectation.

**Characteristics:**

- Describes a desired future state
- May be expressed as a direct suggestion or as an implicit need revealed by a pain
- The opportunity is not currently being provided (or not reliably provided)
- Can be inferred from a pain — if someone describes a problem, the absence of a solution is an opportunity

**Signals in coded notes:**

- Wish language: "I wish", "it would be great if", "what I want is", "what would help"
- Conditional language: "if only", "what if", "ideally"
- Comparison to better experiences elsewhere: "at my old company they did X"
- Suggestions framed as observations: "people would actually read it if"

**Examples:**

- "I'd want to know about changes before they're final — even a rough heads-up"
- "A short summary at the top telling me whether this affects my team would save a lot of time"
- "Getting to give feedback before a release would make me feel like my perspective matters"

---

### Trend

A pattern of behavior, habit, or recurring practice that describes how the participant (or their peers) consistently acts. Trends are descriptive — they reveal how the world currently works, not how it feels or should change.

**Characteristics:**

- Describes a repeated or habitual behavior
- Often expressed as "I always", "I typically", "we tend to", "what usually happens is"
- Can be positive or negative in valence, but the Type is about the pattern, not the sentiment
- Includes coping mechanisms, workarounds that have become routine, and communication norms

**Signals in coded notes:**

- Frequency language: "usually", "always", "every time", "typically", "I tend to"
- Established practice: "what we do is", "the way it works is", "our team has a rule"
- Social norms: "most people", "everyone I know", "the common practice"

**Examples:**

- "I skip the release notes and only look when someone mentions something specific"
- "Most of the time I hear about changes through a colleague, not through official channels"
- "I scroll the community forum but I've never posted — I browse"

---

### General Background

Context that is not a finding in itself — the participant's role, environment, history, or setting — but that frames how the other findings should be read. General Background is not a pain, positive, opportunity, or trend.

**Characteristics:**

- Describes who the participant is or the situation they work in, without a judgment, wish, or recurring behavior
- Frames other findings (for example, "has managed this product for six years" changes how a pain is read)
- Is not clustered as an insight at synthesis; it is summarized as framing context
- Severity is "n/a"

**Examples:**

- "I've been on this team for six years and mostly support two products"
- "We were reorganized last spring, so most of my contacts are new"

---

## Severity

Severity applies **only to Pain and Opportunity**. For Positive, Trend and General Background, write "n/a".

| Score | Label | Meaning |
|---|---|---|
| 0 | None | No real impact |
| 1 | Cosmetic | Noticed, but does not affect the work |
| 2 | Minor | Causes friction or delay; the participant works around it |
| 3 | Major | Significantly blocks or degrades the work |
| 4 | Catastrophe | Prevents the work or causes serious harm; must be fixed |

For an Opportunity, rate the severity of the unmet need (the cost of the gap staying open), not the effort to build a solution.

---

## Confidence

Confidence applies to **every** finding and insight. It describes how well the evidence supports the finding, using the provenance rules already in this skill.

**Per finding (Pass 1):**

- **High:** supported by a verbatim Quote (from a transcript, or a note passage the user confirmed is a direct quote)
- **Medium:** supported by coded notes or unstructured notes only, as a Summary (no confirmed Quote)
- **Low:** flagged low-confidence at extraction — brief or ambiguous source, provisional Type, or only a secondary source in a mixed-source participant

**Per insight (synthesis and knowledge map):**

- **High:** strong convergence (◆◆◆) with Quote evidence
- **Medium:** medium or threshold convergence (◆◆ or ◆), or strong convergence supported only by Summaries
- **Low:** single participant (○), or evidence limited to flagged low-confidence findings

A 2-participant insight (◆) is directional, not conclusive, even when the quotes are strong. Confidence rises when a transcript confirms coded-notes-only evidence.

---

## Edge Cases and Hard Calls

### Pain or Trend?

A workaround that's become routine can be both. If the emphasis is on the frustration or inadequacy of the workaround → pain. If the emphasis is on the established behavior pattern with no emotional charge → trend. When in doubt, check the rationale field: does it reveal a breakdown or just a behavior?

### Positive or Trend?

A positive behavior that's become habitual can be both. If the emphasis is on the value or satisfaction → positive. If the emphasis is on the consistent pattern of action → trend. A preference ("I like X") is a positive. A habit ("I always check X first") is a trend.

### Opportunity from Pain?

Do not automatically convert a pain into an opportunity. Extract them separately. A pain is evidence that something is broken; an opportunity requires the participant to express (explicitly or implicitly) what they would want instead. If the participant only describes the problem without suggesting a direction, give it the Pain Type. If they suggest a direction, extract two findings: one Pain, one Opportunity.

### Background or a finding?

If the observation only describes who the participant is or the setting they work in, use General Background. If it also carries a judgment, wish, or habit, extract it with the matching Type instead.

### Ambiguous observations?

If a coded note is too brief or ambiguous to classify confidently, extract it with Low Confidence and flag the Type as provisional. Note what additional context would resolve the ambiguity. Types can be corrected at review.

---

## Type Distribution as a Signal

After extraction, the Type distribution (X pain / X positive / X opportunity / X trend / X general background) is reported to the researcher. An unusually skewed distribution is a signal worth naming:

- Heavy pain skew: the interview may have focused on problems — check whether positives and opportunities were probed
- Few trends: the interview may not have probed for habitual behaviors — may warrant targeted probing in remaining sessions
- Few opportunities: participants may not have been asked "what would help" — check the discussion guide
