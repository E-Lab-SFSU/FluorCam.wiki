# Timeline

Rough milestones or phases. Fill dates as the team agrees — leave blank rather than invent them.

| Milestone / phase | Target | Status | Notes |
|-------------------|--------|--------|-------|
| Campaign 1: System log and health monitoring | 11 Dec 2026 (first publish) | Deployed / first run published | [Campaign-Health-Logging](Campaign-Health-Logging). Run `2026-12-12-0014` under `data/campaigns/health-logging/`. |
| Campaign 2: Imaging (first-light phase) | 11 Dec 2026 | First photons (sub-saturation) | [Campaign-Imaging](Campaign-Imaging). SDK + `grab-mean`; publish under `data/campaigns/imaging/`. Later bulk stays metadata-only in git. |
| Z stop (Z reference for the gantry) | `{DATE_OR_TBD}` | Needed — soon | No Z reference since the print head came off: Z can't be homed, and focus heights can't be repeated. Blocks a recorded working Z and unattended runs. Steps in the [Bringup Z stop plan](Bringup#z-stop-plan). |
| Basic instrument bringup (optics, power, mounts, control) | `{DATE_OR_TBD}` | Ongoing | Enumerated on [Bringup](Bringup); estimate effort in meetings within weekly capacity. |

## Roadmap notes

- Prefer logging/health as an early, plottable win while hardware bringup continues in parallel.
- Campaign 2 imaging starts with first-light; science/bulk imaging is a later phase of the same campaign.
- Keep the [Bringup](Bringup) list as the working backlog; this page stays high-level.
- Team review of campaign runs uses git `data/campaigns/…/runs/`, not Connect screenshots or Teams files.
