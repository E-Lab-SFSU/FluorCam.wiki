# Campaign 2: Imaging

Gateway camera path for FluorCam (Player One Uranus-M PRO). **First-light** (SDK + first sub-saturation photons) is an early phase of this campaign, not a separate campaign.

Tech: [instrument/camera/](https://github.com/E-Lab-SFSU/FluorCam/tree/main/instrument/camera) · SDK install: [scripts/install-playerone-sdk.sh](https://github.com/E-Lab-SFSU/FluorCam/blob/main/scripts/install-playerone-sdk.sh) · Data: [data/campaigns/imaging/](https://github.com/E-Lab-SFSU/FluorCam/tree/main/data/campaigns/imaging) · Vendor: [docs/vendors/player-one-uranus-m-pro.md](https://github.com/E-Lab-SFSU/FluorCam/blob/main/docs/vendors/player-one-uranus-m-pro.md)

Campaign 1 health logging: [Campaign-Health-Logging](Campaign-Health-Logging).

## Goals

- Install Player One Linux Camera SDK on the gateway and load `libPlayerOneCamera.so`.
- Grab mono frames via `fluorcam_camera grab-mean` with mean **strictly below 255** (not saturated) for first-light.
- Publish under `data/campaigns/imaging/runs/` so the team reviews with `git pull` (small preview + manifest for first-light; metadata-only for later bulk).
- Document exposure/gain that worked on the bench; grow toward science imaging as optics/bringup allow.

Microsoft Teams is coordination only — never for frame drops.

## Phases

| Phase | Scope | Status |
|-------|--------|--------|
| First-light | SDK + non-saturated grab; small preview in git | First photons 11 Dec 2026; formalize `runs/` publish |
| Focus | Auto exposure + Z focus sweep on the Siemens star | First focus found 21 Dec 2026 ([run](https://github.com/E-Lab-SFSU/FluorCam/tree/main/data/campaigns/imaging/runs/2026-12-22-0049)); needs a Z reference to be repeatable |
| Later science / bulk | Focused / calibrated imaging; stacks | Not started — `raw/` / `processed/` gitignored |

## First-light status (11 December 2026)

| Milestone | Status | Notes |
|-----------|--------|-------|
| SDK install script + package | Done | `bash scripts/install-playerone-sdk.sh` |
| First grab (default settings) | Done / saturated | mean 255, std 0 |
| First sub-saturation photons | Done | gain 0, exposure 1000 µs → mean ~11.6 |
| Git publish under `imaging/runs/` | In progress | Preview may still be on Pi (`/tmp/fluorcam-*.png`) |

Meeting: [Meeting-Notes-2026-12-11](Meeting-Notes-2026-12-11).

## Lens status (22 December 2026)

**The current 75 mm lens is not viable.** It focuses on the bed only near the gantry's maximum Z height. With the card on the well plate, the gantry ran out of headroom and stalled the Z motors. The other lenses tried have not been in focus yet, but the test wasn't a fair one: the camera mount hits the bed first, and a hand-held card was too unsteady. Next is a repeat with the card on a box, starting with the 35 mm lens. Details: [22 December notes](Meeting-Notes-2026-12-22) · [FA 12 mm run](https://github.com/E-Lab-SFSU/FluorCam/tree/main/data/campaigns/imaging/runs/2026-12-22-2230).

## Focus status (21 December 2026)

First Z focus session, run remotely over Tailscale SSH on ambient light. Published run: [`2026-12-22-0049`](https://github.com/E-Lab-SFSU/FluorCam/tree/main/data/campaigns/imaging/runs/2026-12-22-0049) ([notes](https://github.com/E-Lab-SFSU/FluorCam/blob/main/data/campaigns/imaging/runs/2026-12-22-0049/NOTES.md)).

![Best focus on the Siemens star, 21 Dec 2026 (contrast-stretched)](https://raw.githubusercontent.com/E-Lab-SFSU/FluorCam/main/data/campaigns/imaging/runs/2026-12-22-0049/preview.png)

| Milestone | Status | Notes |
|-----------|--------|-------|
| Auto exposure (`auto-expose`) | Done | Holds gain at 210 (HCG, unity gain) and lengthens exposure first. Raises gain only past 5 s. Ambient room light needed 5 s at gain 380–460. |
| Z focus sweep (`focus-sweep`) | Done | Z only, never homes, operator-set envelope, nozzle heater target must be 0 |
| Best focus | Found | About **122 mm above the session's starting height**; depth of focus about 4 mm |
| Light-drift robustness | Fixed | Fading light biased the first score by up to 70%. The score now uses 4×4 binning normalized by contrast² (+3% for 3× less light), and each fine pass is bracketed by a reference measurement for drift. |
| Repeatable focus height | Blocked | No Z stop, so heights are relative to wherever a session starts ([Bringup](Bringup)) |

Lessons: run sweeps in steady light (ambient light is gone after sunset). The image shifts slightly sideways with Z, so the camera or gantry axis is probably not quite vertical.

## How to run (gateway)

```bash
cd ~/src/FluorCam
bash scripts/install-playerone-sdk.sh   # once
. ~/fluorcam-data/sdk/playerone/env.sh

python3 -m venv ~/fluorcam-data/live/camera-test/venv
~/fluorcam-data/live/camera-test/venv/bin/pip install -e './instrument/camera[dev]'

~/fluorcam-data/live/camera-test/venv/bin/python -m fluorcam_camera grab-mean \
  --gain 0 --exposure-us 1000 --save /tmp/fluorcam-1ms.png
```

Aim for mid-range mean (not stuck at 0 or 255). Fixed settings depend on the light: 1 ms at gain 0 worked on 11 Dec, while on 21 Dec the defaults gave a near-black frame. Let the camera choose instead:

```bash
python -m fluorcam_camera auto-expose --save /tmp/ae.png     # prints exposure/gain JSON
python -m fluorcam_camera grab-mean --auto --save /tmp/f.png  # auto-expose, then grab
```

Focus sweep (moves the gantry in Z; never homes; read the safety rules in [instrument/camera/](https://github.com/E-Lab-SFSU/FluorCam/tree/main/instrument/camera#focus-sweep-z-on-the-gantry) first):

```bash
python -m fluorcam_camera focus-sweep --up-mm 20 --down-mm 20 \
  --out ~/fluorcam-data/live/focus-sweep-$(date +%F)
```

## Definition of Done (first-light)

- SDK loads; camera enumerates (USB `a0a0:5855` observed)
- At least one non-saturated mono frame with recorded exposure/gain
- Small preview + `manifest.json` under `data/campaigns/imaging/runs/` on GitHub (or publish steps documented until first commit)
- No Teams/OneDrive data path; no bulk raw stacks in git

## Out of scope (for now)

- Full fluorescence science pipeline (later phase of this campaign)
- Objective lens and modular mounts (tracked on [Bringup](Bringup))
- Committing large `raw/` / `processed/` trees (gitignored; metadata only)
