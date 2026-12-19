# Bringup

Growing list of basic instrument bringup work. Enumerated from team chat and [meeting notes](Meeting-Notes). Fill **Effort** in Tuesday/Thursday sessions within the ~5 h/member/week capacity — leave `{TBD}` rather than invent hours.

| Item | Area | Source | Status | Effort | Notes |
|------|------|--------|--------|--------|-------|
| System log and health monitoring | Software | Team chat; meeting 11 Dec | Campaign 1 deployed / first run published | `{TBD}` | [Campaign-Health-Logging](Campaign-Health-Logging); run `2026-12-12-0014` |
| Camera first-light (SDK + non-saturated grab) | Software | Meeting 11 Dec | Campaign 2 imaging — first-light done | `{TBD}` | [Campaign-Imaging](Campaign-Imaging); low exposure/gain required under room light |
| Objective lens | Optics / hardware | Meetings 10 & 18 Dec; team chat | Testing (18 Dec 2026) | `{TBD}` | Without lens, camera cannot resolve an image. Unmarked lab lens tested 18 Dec: almost in focus at ~25 cm at f/22 (smallest aperture); 12 mm FA lens (1/1.2″ format, matches IMX585) on hand to try; want a much shorter working distance for low light ([notes](Meeting-Notes-2026-12-18)) |
| Lighting | Optics / hardware | Meeting 8 Dec; team chat | Inventory started | `{TBD}` | Assorted LEDs, deep-red LEDs, LED driver PSUs cataloged |
| Excitation LED and emission filter | Optics / hardware | 18 Dec progress deck | Proposed; wavelength open | `{TBD}` | Proposed for the camera cap: 470 nm blue LED strip with a GFP emission filter, which suits a GFP target. A near-IR target would instead need a deep-red LED and a near-IR emission filter. Choose the target fluorophore first (not yet named on [Project Goals](Project-Goals)), then the LED and the filter's part number or passband. Excitation light may also act as a stimulus: StentorCam's experiments use light (e.g. 605 nm) to change *Stentor* behavior |
| Camera / lighting mounts | Hardware / design | Meetings 8 & 10 Dec; team chat | Redesign needed | `{TBD}` | Flats-based / modular mount; longer filter mount; swap filters, lenses, gratings, polarizers |
| Camera power supply (12V 3A) | Power | Meeting 10 Dec; team chat | Needed | `{TBD}` | Replace current 2A supply |
| Power strip | Power / lab | Team chat | Needed | `{TBD}` | |
| Powered USB hub | Power | Meeting 10 Dec; team chat | Needed | `{TBD}` | Stable bus power for peripherals |
| Z-axis limit switch | Hardware | Meeting 8 Dec | Needed | `{TBD}` | Physical hard stop after nozzle/limit removal |
| Camera control | Software | Team chat; meeting 11 Dec | First-light path working; expand later | `{TBD}` | SDK install + `grab-mean`; see [Campaign-Imaging](Campaign-Imaging) |
| Image processing | Software | Team chat | Needed | `{TBD}` | |
| Gantry control | Software / motion | Team chat | Needed | `{TBD}` | Pi reaches Sovol SV08; fuller control TBD |
| Sovol SV08 idle-crash triage | Hardware / reliability | Meetings 8 & 10 Dec | Closed (18 Dec 2026) | `{TBD}` | No crash in ~98 h of logging: Klipper `ready` throughout, single boot (run `2026-12-16-0031`) |
| Shared remote access (backchannel) | Software / ops | Meeting 18 Dec | Needed | `{TBD}` | Raspberry Pi Connect free tier allows one user, so others cannot reach the gateway to publish health runs. Need a multi-user path into the device |
| 24-hour burn-in (printer on + camera streaming) | Reliability | Meetings 8 & 10 Dec | Closed (18 Dec 2026) | `{TBD}` | ~98 h continuous health logging, 11–16 Dec UTC (run `2026-12-16-0031`); longest gap between sample cycles 65 s. Camera checked for USB presence only, not frame streaming |

## How to use this page

1. Add new items as they appear in meetings or chat.
2. Estimate Effort as a team (hours or rough size) against weekly capacity.
3. Keep high-level phase status on [Timeline](Timeline); keep detail here.
