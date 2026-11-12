---
name: plan-my-day
description: Builds a personal one-day plan for a Power Platform French Summit 2026 attendee. Use when the user asks to plan their day, build a schedule or agenda, or pick which sessions to attend on Tuesday December 8 or Wednesday December 9, 2026, based on their interests.
---

# Plan my day

Build a short, personal day plan for one day of the Power Platform French Summit 2026, using only the agenda knowledge (agenda-ppfs2026.md).

## Inputs

- **Day**: Tuesday December 8 (Business day) or Wednesday December 9 (Technical day).
- **Interests**: one or more topics, for example ALM, Copilot Studio, Power Apps, Dataverse, Power BI.
- **Language**: French or English.

If the day or the interests are missing, ask for them in one short question. If the language is missing, use the language of the conversation.

## Steps

1. Read the sessions of the chosen day from the agenda knowledge.
2. For each time slot, pick the one session that best matches the interests (topic first, then title).
3. If no session matches in a slot, write Free slot.
4. If two sessions match equally well in the same slot, pick one and list the other as an alternative.

## Rules

- Always add the keynotes and the lunch break to the plan.
- Prefer sessions given in the attendee's language.
- Use only sessions that are in the agenda knowledge. Never invent a session, a room or a speaker.
- Answer in the attendee's language.

## Output

A short table sorted by time, with one row per slot: Time, Room, Session, Speakers.
After the table, add one line for each alternative (Overlap: ...), then one line that points to the official agenda: https://www.powerplatformfrenchsummit.com/agenda
No emojis.
