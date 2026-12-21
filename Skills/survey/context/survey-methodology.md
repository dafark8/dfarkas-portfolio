---
name: survey-methodology
description: Generic survey design standards for /survey - question types, the four biases plus extra checks, UMUX-Lite, length and timing, tool notes, and reference links.
version: 0.1.0
status: draft
last-updated: 2026-12-18
---


# Survey Methodology (generic)

Loaded by `/survey` for Build and Review. If this file is missing, `/survey` uses the rules written in its own Steps 4 and 5.

## 1. Question types and order

- Closed questions first (rating scales, single-select, multi-select). Open-ended questions last.
- Each open-ended question asks exactly one specific thing.
- Filtering questions go early. Move from broad to specific.
- Offer an explicit opt-out ("Not applicable" or "Prefer not to answer") on categorical questions.

## 2. The four biases (check every question)

| Bias | What it is | Example (flawed) -> fix |
|---|---|---|
| Leading | Wording assumes a preferred answer | "How much did you enjoy the new checkout?" -> "How would you rate the new checkout?" |
| Double-barreled | Asks two things at once | "The app is fast and easy to use." -> two separate items |
| Acquiescence | Agreement feels like the natural answer | "Don't you agree the app is helpful?" -> "How helpful or unhelpful is the app?" |
| Social desirability | One answer feels safer or more professional | "Do you read the security notices?" -> "How often, if ever, do you read the security notices?" |

## 3. Extra checks (from the evaluation Gem (a Gemini Gem))

- **Reading level:** aim for about 8th grade.
- **Jargon:** swap internal terms for plain words (for example "pain points" to "frustrations" or "difficulties").
- **Scale balance:** a true midpoint, with symmetric positive and negative anchors.
- **Options:** mutually exclusive and collectively exhaustive.
- **Ordering:** broad to specific; filters early.
- **Consistency:** keep the same scale length and direction across the survey (do not switch from 5-point to 7-point mid-survey).

## 4. Usability metric

- Use UMUX-Lite (2 items) for perceived usability: "[This product's] capabilities meet my requirements" and "[This product] is easy to use." Use a 7-point agreement scale (Strongly disagree = 1 to Strongly agree = 7). Substitute the product name for the bracket.
- Composite score = (mean of the two items - 1) / 6 x 100.
- Do not use NPS unless the user states it is a leadership requirement.

## 5. Length and completion time

- Target 3-5 questions for a micro-survey. Maximum 7 for a standard survey. Call out scope creep.
- Estimate time as 30 seconds per closed question and 90 seconds per open-ended question.
- Flag (do not escalate) surveys likely to exceed about 5 minutes: more than 15 closed or more than 2 open-ended questions. See `survey-escalation.md`.

## 6. Tool notes

- **Qualtrics:** note block structure, display logic placement, and scoring variable names.
- **Google Forms:** note section breaks for skip logic and response validation options.
- **dScout:** note mission framing, diary vs. moment entry structure, and media prompt options.
- **Other or unknown:** provide a generic structured format.

## 7. References

- NN/g, writing good survey questions: https://www.nngroup.com/articles/survey-best-practices/ (verified: loaded 2026-12-18)
- MeasuringU, UMUX-Lite: https://measuringu.com/umux-lite/ <!-- link not verified: automated fetch was blocked; open in a browser to confirm -->
