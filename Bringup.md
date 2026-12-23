# Bringup

Growing list of basic instrument bringup work. Enumerated from team chat and [meeting notes](Meeting-Notes). Fill **Effort** in Tuesday/Thursday sessions within the ~5 h/member/week capacity — leave `{TBD}` rather than invent hours.

| Item | Area | Source | Status | Effort | Notes |
|------|------|--------|--------|--------|-------|
| System log and health monitoring | Software | Team chat; meeting 11 Dec | Campaign 1 deployed / first run published | `{TBD}` | [Campaign-Health-Logging](Campaign-Health-Logging); run `2026-12-12-0014` |
| Camera first-light (SDK + non-saturated grab) | Software | Meeting 11 Dec | Campaign 2 imaging — first-light done | `{TBD}` | [Campaign-Imaging](Campaign-Imaging); `auto-expose` picks exposure/gain for the current light (21 Dec) |
| Objective lens | Optics / hardware | Meetings 10, 18 & 22 Dec; team chat | **Current lens not viable** (22 Dec 2026); replacement to test | `{TBD}` | Without lens, camera cannot resolve an image. Unmarked lab lens tested 18 Dec: almost in focus at ~25 cm at f/22 (smallest aperture); 12 mm FA lens (1/1.2″ format, matches IMX585) on hand to try; want a much shorter working distance for low light ([notes](Meeting-Notes-2026-12-18)). 21 Dec: Z focus sweep with the lens as mounted found best focus on the Siemens star about 122 mm above the session's start, depth of focus about 4 mm ([run](https://github.com/E-Lab-SFSU/FluorCam/tree/main/data/campaigns/imaging/runs/2026-12-22-0049)). 22 Dec: the 75 mm lens focuses on the bed only near maximum Z, and a card on the well plate ran out of headroom and stalled the Z motors. Other lenses tried but not focused, because the mount hits the bed first and a hand-held card was too unsteady. Next: 35 mm lens with the card on a box ([notes](Meeting-Notes-2026-12-22)) |
| Lighting | Optics / hardware | Meeting 8 Dec; team chat | Inventory started | `{TBD}` | Assorted LEDs, deep-red LEDs, LED driver PSUs cataloged |
| Excitation source and emission filter | Optics / hardware | 18 Dec progress deck; Ray, 19 Dec | Target set (GFP); choosing source | `{TBD}` | Target is GFP ([Project Goals](Project-Goals#sample-and-optics)). v1 baseline: 488 nm 5 mW laser diode + Edmund Optics 525/15 nm bandpass. Proposed for the camera cap: 470 nm blue LED strip with a GFP emission filter. Ray prefers trying lab LEDs (no speckle, more even light); may need inexpensive acrylic lenses, to order once we know what we need. LED output is broader than a laser's, so check whether its tail leaks into the emission band (an excitation cleanup filter would fix this) |
| FluorCam v1 documentation | Optics / research | Ray, 19 Dec | Not yet located | `{TBD}` | We are v2. Known so far: 488 nm 5 mW laser diode, Edmund Optics 525/15 nm bandpass, earlier stacked Roscolux #312 gels. Ask Ray where v1 builds, images, settings, or results are kept |
| GFP test plate | Samples | Ray, 19 Dec | Requested (Ray arranging) | `{TBD}` | Plate of GFP protein in grape-juice medium, no eggs. Stable target for tuning excitation and detection before GFP-tagged *Drosophila* eggs (Nystul lab, UCSF) |
| Camera / lighting mounts | Hardware / design | Meetings 8, 10 & 22 Dec; team chat | Mock-up drawn, not printed (23 Dec 2026) | `{TBD}` | Flats-based / modular mount; longer filter mount; swap filters, lenses, gratings, polarizers. 22 Dec: the current mount hits the bed before a short lens can focus. New "L" bracket holds the camera lower by its flat face; it needs a shorter lens, because the 75 mm lens would run out of Z height |
| Camera power supply (12V 3A) | Power | Meeting 10 Dec; team chat | Needed | `{TBD}` | Replace current 2A supply |
| Power strip | Power / lab | Team chat | Needed | `{TBD}` | |
| Powered USB hub | Power | Meeting 10 Dec; team chat | Needed | `{TBD}` | Stable bus power for peripherals |
| Z-axis limit switch | Hardware | Meeting 8 Dec; session 21 Dec | Needed — soon; plan below | `{TBD}` | Physical hard stop after nozzle/limit removal. Until then **never home Z** (it homes on the removed print head's probe). Without it, focus heights cannot be recorded or reused. See [Z stop plan](#z-stop-plan) |
| Camera control | Software | Team chat; meeting 11 Dec | First-light path working; expand later | `{TBD}` | SDK install + `grab-mean`; `auto-expose` and `focus-sweep` added 21 Dec; see [Campaign-Imaging](Campaign-Imaging) |
| Image processing | Software | Team chat | Needed | `{TBD}` | |
| Gantry control | Software / motion | Team chat | Z only (21 Dec 2026) | `{TBD}` | Pi reaches Sovol SV08 through Moonraker on the link. `focus-sweep` does relative Z moves (never homes, never moves X/Y); fuller control TBD. Klipper config mirrored 21 Dec: `printer.cfg` and all six files it includes are in [instrument/gantry/config/](https://github.com/E-Lab-SFSU/FluorCam/tree/main/instrument/gantry/config). The live files on SPI-XI are authoritative, so re-mirror after editing there ([what is and isn't mirrored](https://github.com/E-Lab-SFSU/FluorCam/tree/main/instrument/gantry#mirrored-config)) |
| Nozzle heater lockout | Hardware / safety | Session 21 Dec | Applied (21 Dec 2026) | `{TBD}` | Print head is detached on the bench but still wired to the toolhead board. [`printer.cfg`](https://github.com/E-Lab-SFSU/FluorCam/blob/main/instrument/gantry/config/printer.cfg) `[extruder]` now has `max_temp: 50` (was 305) and `min_extrude_temp: 50` (was 150), so Klipper caps the nozzle at 50 °C and refuses extrusion. Original kept on SPI-XI as `printer-2026-12-21-pre-lockout.cfg`. After the restart, both heaters read target 0, power 0 at room temperature. Not tested by commanding heat. Stronger option: unplug the heater cartridge. The bed heater is unchanged (`max_temp` 105) |
| Sovol SV08 idle-crash triage | Hardware / reliability | Meetings 8 & 10 Dec | Closed (18 Dec 2026) | `{TBD}` | No crash in ~98 h of logging: Klipper `ready` throughout, single boot (run `2026-12-16-0031`) |
| Shared remote access (backchannel) | Software / ops | Meetings 18 & 21 Dec | In progress (21 Dec 2026) | `{TBD}` | Raspberry Pi Connect free tier allows one user. Tailscale set up 21 Dec: admin SSH to `tag:robocam` works; development, operation, and observation levels to define. See [Remote Access](Remote-Access) |
| 24-hour burn-in (printer on + camera streaming) | Reliability | Meetings 8 & 10 Dec | Closed (18 Dec 2026) | `{TBD}` | ~98 h continuous health logging, 11–16 Dec UTC (run `2026-12-16-0031`); longest gap between sample cycles 65 s. Camera checked for USB presence only, not frame streaming |

## Z stop plan

**Why now:** Z has no reference since the print head and its probe came off. Klipper cannot home Z, its Z limits protect nothing, and the 21 Dec focus result ("about 122 mm above the session start") cannot be repeated. Every Z move relies on the operator's envelope.

**Today (from the mirrored [`printer.cfg`](https://github.com/E-Lab-SFSU/FluorCam/blob/main/instrument/gantry/config/printer.cfg)):** `stepper_z` uses `endstop_pin: probe:z_virtual_endstop`. The probe input (`extra_mcu:PB6`) is on the detached toolhead board. `[homing_override]` moves X/Y to the bed centre (X191 Y165) and homes Z downward. `[quad_gantry_level]` also needs that probe.

| Step | What | Decision / owner |
|------|------|------------------|
| 1 | Choose the switch and where it mounts | `{TBD}`: mechanical microswitch or optical. Homing **up** to Z max keeps the camera away from the bed and target during homing. Homing down to Z min needs clearance below the lens. |
| 2 | Choose a free MCU input and wire the switch | `{TBD}`: pick a pin free on the main board or `extra_mcu` |
| 3 | Edit `printer.cfg` on SPI-XI: `stepper_z` `endstop_pin`, `position_endstop`, and `homing_positive_dir` if homing up. Replace the `[homing_override]` Z branch, which assumes the probe. | Re-mirror into `instrument/gantry/config/` afterwards |
| 4 | First homing with someone at the e-stop: check the switch state with `QUERY_ENDSTOPS` before any `G28 Z`, then home slowly | Attended only |
| 5 | Decide gantry levelling: QGL needs a probe. Either fit one or retire QGL and level the four Z motors mechanically. | `{TBD}` |
| 6 | Use the reference: record the focus height as an absolute Z, set real Klipper Z limits, and let `focus-sweep` keep real homing (it already does when Z is homed) | Repeat the Siemens-star sweep to set the working Z |

**Unblocks:** a repeatable focus height, real soft limits instead of operator envelopes, and unattended runs.

## How to use this page

1. Add new items as they appear in meetings or chat.
2. Estimate Effort as a team (hours or rough size) against weekly capacity.
3. Keep high-level phase status on [Timeline](Timeline); keep detail here.
