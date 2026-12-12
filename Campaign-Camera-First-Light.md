# Campaign 2: Camera first-light

First useful photons from the gateway camera (Player One Uranus-M PRO), below saturation, with a small preview publishable in git. Not a full fluorescent imaging pipeline.

Tech: [instrument/camera/](https://github.com/E-Lab-SFSU/FluorCam/tree/main/instrument/camera) · SDK install: [scripts/install-playerone-sdk.sh](https://github.com/E-Lab-SFSU/FluorCam/blob/main/scripts/install-playerone-sdk.sh) · Data: [data/campaigns/camera-first-light/](https://github.com/E-Lab-SFSU/FluorCam/tree/main/data/campaigns/camera-first-light) · Vendor: [docs/vendors/player-one-uranus-m-pro.md](https://github.com/E-Lab-SFSU/FluorCam/blob/main/docs/vendors/player-one-uranus-m-pro.md)

Later bulk imaging stays under the separate [imaging](https://github.com/E-Lab-SFSU/FluorCam/tree/main/data/campaigns/imaging) stub (**metadata only** in git). Campaign 1 health logging: [Campaign-Health-Logging](Campaign-Health-Logging).

## Goals

- Install Player One Linux Camera SDK on the gateway and load `libPlayerOneCamera.so`.
- Grab one mono frame via `fluorcam_camera grab-mean` with mean **strictly below 255** (not saturated).
- Publish a **small** preview PNG + manifest under `data/campaigns/camera-first-light/runs/` so the team reviews with `git pull`.
- Document exposure/gain that worked on the bench.

Microsoft Teams is coordination only — never for frame drops.

## Status (11 December 2026)

| Milestone | Status | Notes |
|-----------|--------|-------|
| SDK install script + package | Done | `bash scripts/install-playerone-sdk.sh` |
| First grab (default settings) | Done / saturated | mean 255, std 0 |
| First sub-saturation photons | Done | gain 0, exposure 1000 µs → mean ~11.6 |
| Git publish under `camera-first-light/` | In progress | Formalize run folder if preview still only on Pi (`/tmp/fluorcam-*.png`) |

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

## Definition of Done (core)

- SDK loads; camera enumerates (USB `a0a0:5855` observed)
- At least one non-saturated mono frame with recorded exposure/gain
- Small preview + `manifest.json` under `data/campaigns/camera-first-light/runs/` on GitHub (or publish steps documented until first commit)
- No Teams/OneDrive data path; no bulk raw stacks in git

## Out of scope

- Focused / calibrated fluorescent science imaging
- Objective lens and modular mounts (tracked on [Bringup](Bringup))
- Committing large `raw/` / `processed/` trees (use later `imaging` campaign policy)
