# Meeting Status — 11 December 2026

**Location:** Zoom (~2.5 h; RoboCam Friday slot canceled → FluorCam-only)  
**Attendees:** Brent Thorne, Nehemiah Nishi Setiawan  
**Absent:** Kevin Son Le  

## Done

* **Project management / docs:** Discussed developing project-management plan, wiki, main-repo structure (`instrument/`, `data/`, `docs/`), and continuing bringup.
* **Deploy path:** Public repo `git pull` on the gateway RPi to deploy Campaign 1; shared key set up so Nehemiah can push collected data from the device.
* **Campaign 1 (health logging):** Health monitoring service deployed on the gateway. First published run under `data/campaigns/health-logging/runs/2026-12-12-0014/` (telemetry spanning 11–12 Dec UTC). Pushed to GitHub for public / team review via `git pull`.
* **Campaign 2 (imaging — first-light phase):** Installed Player One Linux Camera SDK on the gateway; ran `fluorcam_camera grab-mean`. First frame heavily overexposed (mean 255 / saturated). Reduced exposure and gain (e.g. gain 0, `--exposure-us 1000`) and collected first photons below saturation (mean ~11.6). First-light is a phase of imaging, not a separate campaign (clarified after the meeting; see [Campaign-Imaging](Campaign-Imaging)).
* **Roles:** Discussed weekly team role rotations. Nehemiah agreed to **Meeting scribe** next week and standing coverage for **parts and materials requisitioning** (Lab / ops).

## Observations & Issues

* Default grab settings (`--exposure-us 50000`, `--gain 100`) saturate the Uranus-M PRO under room light; smoke tests need explicit low exposure/gain.
* Without an objective lens, spatial resolution remains limited (prior bringup); first-light confirms USB + SDK + intensity path, not focused imaging.
* Teams remains coordination-only; campaign data goes through git `data/campaigns/`.

## Hardware & Design Backlog

* Carried from prior meetings: 12 V 3 A camera PSU, powered USB hub, objective lens, modular camera/lighting mounts, SV08 idle-crash triage, formal 24-hour burn-in.
* Parts/materials requisitioning: Nehemiah covering Lab / ops (confirm process with Ray as needed).

## Action Items / Next Steps

* **Nehemiah:** Meeting scribe for the next meeting; cover parts/materials requisitioning (Lab / ops).
* **Team:** Continue bringup items (PSU, hub, objective, mounts) via requisition path.
* **Ops:** Keep shared-key / push-from-gateway workflow reliable for publishing runs.
* **Campaign 2 (imaging):** Formalize first-light publish under `data/campaigns/imaging/runs/` (small PNG previews + manifest only).
* **Carried over (open):** Sovol SV08 idle-crash triage; 24-hour burn-in (printer on + camera streaming).
