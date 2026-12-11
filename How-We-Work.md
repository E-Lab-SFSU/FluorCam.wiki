# How We Work

Short habits for a three-person team. Nothing here is mandatory process — adjust as needed.

## Role rotation

We define roles in [Contacts and Roles](Contacts-and-Roles) but do **not** permanently assign them. Cover critical roles each cycle (minutes, development lead, docs, hardware / software / research / lab) by rotating as required. Optionally note who held which role in that meeting’s notes.

## Capacity

Aim for about **5 hours per team member per week**. (One member spent ~10 hours in their first week — context only, not the ongoing norm.) Plan bringup and logging work against that budget when estimating in meetings.

## Meetings and minutes

| When | Where | Notes |
|------|-------|-------|
| Tuesday 1:00pm | Lab (in person) | Primary standing meeting |
| Thursday 1:00pm | Lab (in person) | As needed |
| Friday 2:00pm | Zoom | Combined RoboCam meeting with Ray and other teams |

- Capture notes with the meeting template (Done · Observations & Issues · Hardware & Design Backlog · Action Items).
- Draft under `local/raw/meeting_notes/` if useful, then promote a dated page and link it from [Meeting Notes](Meeting-Notes).
- Use Tuesday/Thursday time to refresh [Bringup](Bringup) effort estimates when ready.

## Channels

- Day-to-day coordination: **Microsoft Teams** (working for now). Coordination only — **never** instrument dataflow (no Teams/OneDrive file drops for health or imaging).
- Discord or Slack may replace Teams later if the team chooses.
- Campaign 1 health artifacts: git **`data/campaigns/health-logging/runs/`** after `git pull`. See [Campaign-Health-Logging](Campaign-Health-Logging).

## Issues and reviews

- Label and assign issues: `{ISSUE_HABITS}`
- Small reviews: `{REVIEW_HABITS}`

## Wiki

- Note decisions here rather than only in chat.
- Update [Timeline](Timeline), [Project Goals](Project-Goals), and [Bringup](Bringup) when the team agrees on changes — do not invent milestones or hour estimates.
