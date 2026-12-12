# Timeline

Rough milestones or phases. Fill dates as the team agrees — leave blank rather than invent them.

| Milestone / phase | Target | Status | Notes |
|-------------------|--------|--------|-------|
| Campaign 1: System log and health monitoring | 11 Dec 2026 (first publish) | Deployed / first run published | [Campaign-Health-Logging](Campaign-Health-Logging). Run `2026-12-12-0014` under `data/campaigns/health-logging/`. |
| Campaign 2: Camera first-light | 11 Dec 2026 | First photons (sub-saturation) | [Campaign-Camera-First-Light](Campaign-Camera-First-Light). SDK + `grab-mean`; formalize `data/campaigns/camera-first-light/` publish. |
| Basic instrument bringup (optics, power, mounts, control) | `{DATE_OR_TBD}` | Ongoing | Enumerated on [Bringup](Bringup); estimate effort in meetings within weekly capacity. |
| Later: bulk fluorescent imaging (metadata-only in git) | `{DATE_OR_TBD}` | Not started | `data/campaigns/imaging/` stub — not Campaign 2. |

## Roadmap notes

- Prefer logging/health as an early, plottable win while hardware bringup continues in parallel.
- Campaign 2 is first-light only (SDK + non-saturated grab); science imaging comes later.
- Keep the [Bringup](Bringup) list as the working backlog; this page stays high-level.
- Team review of campaign runs uses git `data/campaigns/…/runs/`, not Connect screenshots or Teams files.
