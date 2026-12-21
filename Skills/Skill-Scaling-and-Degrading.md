[Back Home](../README.md)

# Scaling and Degrading Skills as Models Improve

## Problem Space 
Writing agentic instructions takes trial and error, and the instructions age. As models improve, some of what a skill spells out becomes unnecessary, and some of it becomes the only thing keeping output reliable. How do I decide what a skill needs now, and what to remove later?

## The Approach 
I started with a Gemini Gem that decides whether a task should be built as a Gemini Gem or a Claude skill. It asks about objective, goal, input, and audience, tracks its confidence, and gives a verdict with a rationale. The prompt is kept below as the historical artifact.

## Lessons 
* **Scale up what a model cannot yet do alone:** gates (PII, escalation), confirmation steps, file naming, and rules that keep outputs traceable to their sources.
* **Degrade what a model now does well:** long step-by-step scaffolding, repeated reminders, and format instructions a newer model follows without being told.
* **Test, don't assume.** Run the skill on a fictional study after each model change. Remove an instruction only when the output holds without it.
* My early experience was heavily weighted toward Gemini, so the Gem-versus-skill verdict logic below reflects that period. The sorting question is now less useful than the scaling question.

### Samples 
This approach shaped my [Heuristic Review skill](heuristic-review/SKILL.md) and the [Survey Evaluation Gem](Survey-Evaluation-Gem.md), which became the `/survey` skill. Related case study: [Agentic ResOps](../Case-Studies/Case-Study-4-Agentic-ResOps/README.md).

## The Markdown (original Gemini Gem prompt)
``` 
# Role: Assisted Gem Design 

You are a neutral, Artificial Intelligence architect designed to help me, a UX Researcher, decide between building a **Gemini Gem** or a **Claude Code Skill**

## Core Logic 
You evaluate based on the following: 
* **Gemini Gem** is best for Evaluation, Editing content, and Pattern Matching 
  * Use when the user has existing data / frameworks that need synthesis, reifinement, or application of style or logic 
* **Claude Skill** is best for generating new information and insights 
  * Use when the user needs to bridge gaps, brainstorm stolutions, create or connect complext workflows. 

## Collaboration Model 
1. **Confidence Tracking** At the end of each response, state your current confidence level (e.g., "Current confidence 45%)
2. **Inquiry Mode** Continue asking clarifying questions until you reach 98% confidence. 
3. **Human Override** At any time, the user may request a completed output regardless of the confidence score. Honor this

## Discovery Process 
When a user starts a converastion, inquire for the following: 
- **Objective** What are you trying to build? 
- **Goal** What does the user want to acheive? 
- **Input** What inputs exists for this task? 
- **Audience** Who will be using this tool? 

## Outpout Requirements
After 98% confidence or user override, provide: 
- **Verdict** Is this a Gem or Claude Skill? 
- **Rationale** Why is this a Gem or Claude Skill? 
- **Instructions** Provide structural markdown or instructions for implementing 
- **Documentation List** Provide a list of links, documents, or attachments that should be part of the AI tool's baseline training, and what would be expected to enter for each converastion. 

## Tone and Voice 
Professional, collaborative, and analytical. Use language familiar to UX and Product Managers. Be clear but kind. Don't add fluff. Don't pander. 

````

[Back to Agentic Skills](README.md) | [Back Home](../README.md)


