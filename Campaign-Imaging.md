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
| Later science / bulk | Focused / calibrated imaging; stacks | Not started — `raw/` / `processed/` gitignored |

## First-light status (11 December 2026)

| Milestone | Status | Notes |
|-----------|--------|-------|
| SDK install script + package | Done | `bash scripts/install-playerone-sdk.sh` |
| First grab (default settings) | Done / saturated | mean 255, std 0 |
| First sub-saturation photons | Done | gain 0, exposure 1000 µs → mean ~11.6 |
| Git publish under `imaging/runs/` | In progress | Preview may still be on Pi (`/tmp/fluorcam-*.png`) |

Meeting: [Meeting-Notes-2026-12-11](Meeting-Notes-2026-12-11).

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

Aim for mid-range mean (not stuck at 0 or 255). Default `--exposure-us 50000` / `--gain 100` overexposes under room light.

## Definition of Done (first-light)

- SDK loads; camera enumerates (USB `a0a0:5855` observed)
- At least one non-saturated mono frame with recorded exposure/gain
- Small preview + `manifest.json` under `data/campaigns/imaging/runs/` on GitHub (or publish steps documented until first commit)
- No Teams/OneDrive data path; no bulk raw stacks in git

## Out of scope (for now)

- Full fluorescence science pipeline (later phase of this campaign)
- Objective lens and modular mounts (tracked on [Bringup](Bringup))
- Committing large `raw/` / `processed/` trees (gitignored; metadata only)
