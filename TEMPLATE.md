# TEMPLATE — how to tune this wiki

This wiki follows the open-research collaboration template. **Structure is suggested, not required.** Drop, rename, or add pages as the team needs.

## Principles

1. Lightweight over comprehensive — every page must earn its place.
2. Suggest, don’t require.
3. Wiki = collaboration SSOT (people, goals, notes, habits). Deep technical detail can live in the code repo’s `docs/` later.
4. Leave unknowns as `{PLACEHOLDERS}`; do not invent science, hardware, or timelines.
5. Prefer headings and empty tables over boilerplate essays.

## What we kept (this scaffold)

| Page | Why |
|------|-----|
| Home | Overview, standing meetings, links (partially filled from team chat) |
| Project Goals | Primary fluorescence-imaging objective + core technical goals; near-term campaign aims |
| Contacts and Roles | Roster + rotating role catalog (unassigned); Teams channel noted |
| Timeline | Near-term logging + bringup phases (no invented dates) |
| Campaign-Health-Logging | Campaign 1 status, access/deploy, sensor inventory |
| Campaign-Imaging | Campaign 2 imaging (first-light phase + later bulk) |
| Bringup | Enumerated bringup backlog; Effort left `{TBD}` for team estimates |
| Remote Access | Tailscale setup, access levels, onboarding; shareable with other RoboCam teams |
| Meeting Notes (+ dated pages) | Index and published minutes |
| How We Work | Rotation, meetings, Teams, ~5 h/member/week capacity |
| TEMPLATE | This page |
| `_Sidebar` | Nav matching generated pages |

## What we deferred

- Team Charter
- Spiral / cycle log
- Definition of Done
- Instrument add-ons beyond Bringup (full BOM, calibration, protocols, assembly)

Add any of these when they earn a place.

## How to add or drop a page

1. Add or delete the `.md` file in the wiki root.
2. Update `_Sidebar.md` to match.
3. Link from Home if it is a primary page.
4. Record the change in the “kept / deferred” tables above if useful.

## Meeting notes pipeline

1. Draft with the meeting template under `local/raw/meeting_notes/` (gitignored).
2. Promote to `Meeting-Notes-YYYY-MM-DD.md` in the wiki root.
3. Link from [Meeting Notes](Meeting-Notes).
