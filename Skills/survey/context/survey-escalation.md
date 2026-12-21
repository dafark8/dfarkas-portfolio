---
name: survey-escalation
description: Complexity thresholds and escalation triggers for /survey, plus the 5-minute completion flag.
version: 0.1.0
status: draft
last-updated: 2026-12-18
---


# Survey Escalation (generic)

Loaded by `/survey` at Step 3. If this file is missing, use the thresholds written in Step 3 of the skill.

## Escalate when (all users)

- More than 10 questions are needed to meet the stated goal.
- Complex multi-path branching logic is required, beyond simple skip logic.
- The stated goal will not be answerable by survey data alone (needs interviews, observation, or log analysis).
- The topic touches regulated decisioning or protected-class audience targeting (LRC-sensitive).

## Extra triggers for Non-Researcher users

- The survey would need a moderator guide to interpret responses.
- The goal implies causality that survey data cannot establish.

## What to do

Say "Take this to a researcher for review," name the trigger, and offer the four choices (Adjust / "I am a researcher, continue" / "Enter a placeholder and continue for now" / Pause). The full wording and Acknowledged Flags handling are in `../../_shared/context/governance-essentials.md`, section 5. Record every choice in Acknowledged Flags.

## Flag, not an escalation: the 5-minute completion check

At Review time, flag surveys likely to take more than about 5 minutes (more than 15 closed or more than 2 open-ended questions, or an estimate above 5 minutes using 30 s per closed and 90 s per open question). This is a flag shown in the scorecard. It does not trigger the four choices.
